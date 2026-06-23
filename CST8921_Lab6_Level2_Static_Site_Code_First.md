# CST8921 – Cloud Industry Trends
## Lab 6 (Level 2 / Advanced) – Code-First Static Web Delivery on Azure: SDK Provisioning, a Serverless API, and Edge Distribution

---

### Why this version exists (read first)

The introductory version of this lab is a *click-ops* exercise: you create a storage account in the portal, toggle a setting, drag two HTML files into a deployment extension, and you are done. That teaches you **what** static hosting is, but it does not teach you how cloud platforms are actually operated in industry, where almost nothing is provisioned by hand.

This Level 2 lab keeps the same end product — a static site reachable over the public internet — but rebuilds the path to it the way a cloud engineer would in 2026:

- **Infrastructure is provisioned with code** (Azure SDK for Python), not portal clicks.
- **Authentication is identity-based** (`DefaultAzureCredential`), not copied account keys — and you will see the control-plane vs. data-plane RBAC split that trips up most people.
- **The site is no longer purely static.** You will add a **serverless API** (Azure Functions) that the front end calls at runtime — the "Jamstack" pattern.
- **Delivery happens at the edge** through **Azure Front Door Standard**, the current replacement for the retiring classic Azure CDN.
- **Teardown is also code** — an idempotent cleanup script, because reproducibility is the whole point of infrastructure-as-code.

> **Platform note.** This lab stays on Azure because the original lab targets Azure services. The *concepts* (SDK provisioning, identity-based auth, serverless backends, edge delivery, GitOps) map directly to AWS (S3 + CloudFront + Lambda + boto3) and GCP (Cloud Storage + Cloud CDN + Cloud Functions). If you complete the optional AWS/GCP parity stretch goal, note the conceptual mapping in your report.

---

## 1. Objective

Re-engineer the manual static-hosting workflow into a **reproducible, code-driven deployment** that includes a dynamic serverless component and global edge delivery. By doing so you will reason about the trade-offs between imperative SDK automation and declarative infrastructure-as-code, between account-key and identity-based authentication, and between static and dynamic content delivery.

## 2. Learning outcomes

By the end of this lab you should be able to:

1. **Provision** a resource group and storage account programmatically using the Azure management-plane SDK.
2. **Configure** static website hosting through the storage data-plane SDK, and explain why this is a data-plane (not management-plane) operation.
3. **Authenticate** to Azure using `DefaultAzureCredential` and **distinguish** control-plane RBAC roles (e.g., Contributor) from data-plane roles (e.g., Storage Blob Data Contributor).
4. **Deploy** site assets via the Blob SDK with correct MIME content types and a deliberate cache-control strategy, and **diagnose** the "browser downloads my HTML instead of rendering it" failure.
5. **Build and integrate** a serverless HTTP API and connect it to the front end over CORS (the Jamstack pattern).
6. **Distribute** the site through Azure Front Door, configure the correct origin, and **invalidate** the edge cache.
7. **Tear down** all resources idempotently with code and **justify** why imperative scripts and declarative IaC behave differently on re-runs.

## 3. Target architecture

```
                    ┌─────────────────────────────┐
   Browser  ──────► │   Azure Front Door (edge)    │  HTTPS, global cache
                    └──────────────┬──────────────┘
                                   │ origin = $web primary endpoint
                                   ▼
                    ┌─────────────────────────────┐
                    │  Storage Account ($web)      │  index.html, 404.html, app.js
                    │  Static website hosting       │
                    └─────────────────────────────┘
                                   ▲
              fetch() over CORS    │
                    ┌──────────────┴──────────────┐
                    │  Azure Function (HTTP)       │  /api/visits  → dynamic data
                    └─────────────────────────────┘
```

The front end is static and cached at the edge; the *dynamic* part (e.g., a visit counter) is delegated to a serverless function the browser calls directly. This separation — static shell at the edge, dynamic data from an API — is the core idea of the Jamstack architecture.

## 4. Prerequisites

| Requirement | Notes |
|---|---|
| Azure subscription | With permission to create resource groups (Contributor or Owner at subscription or RG scope). |
| Python 3.10+ | Verify with `python --version`. |
| Azure CLI | For `az login` and Front Door commands. Verify with `az version`. |
| Azure Functions Core Tools v4 | For running/deploying the serverless API locally. |
| VS Code + Azure Functions extension | Editing and debugging. |
| Git + a GitHub account | Required only for the CI/CD stretch goal. |

Sign in once at the start so the SDK and CLI share credentials:

```bash
az login
az account set --subscription "<YOUR_SUBSCRIPTION_ID>"
```

Create and activate a virtual environment, then install the SDK packages:

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install azure-identity azure-mgmt-resource azure-mgmt-storage \
            azure-storage-blob azure-data-tables azure-functions
```

Set the environment variables the scripts read (use a **globally unique, all-lowercase** account name, 3–24 chars):

```bash
export AZURE_SUBSCRIPTION_ID="<YOUR_SUBSCRIPTION_ID>"
export STORAGE_ACCOUNT_NAME="cst8921lab6<your_initials><digits>"
export AZURE_RG="cst8921-lab6-rg"
export AZURE_LOCATION="canadacentral"
```

> On Windows PowerShell use `$env:STORAGE_ACCOUNT_NAME="..."` instead of `export`.

---

## Part A — Authentication and the control-plane / data-plane split (concept)

`DefaultAzureCredential` walks an ordered chain of credential sources (environment variables, managed identity, the Azure CLI session you created with `az login`, etc.) and uses the first one that works. The same credential object is used by every script in this lab.

The critical idea you must internalise here: **Azure has two distinct permission systems.**

- **Control plane** — creating, configuring, and deleting *resources* (the storage account itself). Governed by roles like **Contributor** / **Owner**. These let you make the account exist.
- **Data plane** — reading and writing the *data inside* a resource (blobs, the `$web` container, service properties). Governed by roles like **Storage Blob Data Contributor** / **Storage Blob Data Owner**. **Subscription Contributor does *not* grant these.**

This is why a brand-new account often lets you create a storage account but returns `403 AuthorizationPermissionMismatch` the moment you try to upload a blob with `DefaultAzureCredential`. Grant yourself a data-plane role on the account (replace the placeholders, run after Part B creates the account):

```bash
az role assignment create \
  --assignee "$(az ad signed-in-user show --query id -o tsv)" \
  --role "Storage Blob Data Owner" \
  --scope "/subscriptions/$AZURE_SUBSCRIPTION_ID/resourceGroups/$AZURE_RG/providers/Microsoft.Storage/storageAccounts/$STORAGE_ACCOUNT_NAME"
```

> Role assignments can take **a minute or two to propagate**. If a data-plane call 403s immediately after assignment, wait and retry before assuming the script is wrong.

**In your report:** explain, in your own words, why enabling static website hosting requires a *data-plane* role even though it feels like a "settings" operation.

---

## Part B — Provision infrastructure with the management-plane SDK

This replaces Steps 3–4 of the original lab. Create `provision.py`:

```python
# provision.py — create the resource group and storage account in code
import os
from azure.identity import DefaultAzureCredential
from azure.mgmt.resource import ResourceManagementClient
from azure.mgmt.storage import StorageManagementClient
from azure.mgmt.storage.models import StorageAccountCreateParameters, Sku

SUBSCRIPTION_ID = os.environ["AZURE_SUBSCRIPTION_ID"]
RG = os.environ["AZURE_RG"]
LOCATION = os.environ["AZURE_LOCATION"]
ACCOUNT = os.environ["STORAGE_ACCOUNT_NAME"]

cred = DefaultAzureCredential()
resource_client = ResourceManagementClient(cred, SUBSCRIPTION_ID)
storage_client = StorageManagementClient(cred, SUBSCRIPTION_ID)

# Idempotent: create_or_update will not error if the RG already exists.
resource_client.resource_groups.create_or_update(RG, {"location": LOCATION})
print(f"Resource group '{RG}' ready in {LOCATION}.")

params = StorageAccountCreateParameters(
    sku=Sku(name="Standard_LRS"),
    kind="StorageV2",
    location=LOCATION,
    enable_https_traffic_only=True,
    minimum_tls_version="TLS1_2",
    allow_blob_public_access=False,   # static website does NOT need anonymous blob access
)

print(f"Creating storage account '{ACCOUNT}' (this is a long-running operation)...")
poller = storage_client.storage_accounts.begin_create(RG, ACCOUNT, params)
account = poller.result()   # block until the LRO completes

print("Created:", account.name)
print("Primary web endpoint:", account.primary_endpoints.web)
```

Run it:

```bash
python provision.py
```

**Concepts to capture in your report:**
- `begin_create(...)` returns a **poller** for a *long-running operation (LRO)*. Why does the management SDK model account creation asynchronously rather than blocking on a single call?
- You set `allow_blob_public_access=False`. Static website hosting serves content through the dedicated `$web` endpoint and does **not** require anonymous public blob access. Explain the security benefit.

---

## Part C — Enable static website hosting via the data-plane SDK

This replaces Step 5. Static website settings are *service properties* of the Blob service — a **data-plane** operation — which is why it goes through `BlobServiceClient`, not `StorageManagementClient`. Create `enable_static_website.py`:

```python
# enable_static_website.py
import os
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobServiceClient, StaticWebsite

ACCOUNT = os.environ["STORAGE_ACCOUNT_NAME"]
account_url = f"https://{ACCOUNT}.blob.core.windows.net"

cred = DefaultAzureCredential()
service = BlobServiceClient(account_url, credential=cred)

service.set_service_properties(
    static_website=StaticWebsite(
        enabled=True,
        index_document="index.html",
        error_document404_path="404.html",   # <-- SEE WARNING BELOW
    )
)
print("Static website hosting enabled.")
```

> ⚠️ **Deliberate gotcha — find it and document it.** The keyword is `error_document404_path` (no underscore between `document` and `404`). If you write the "natural" looking `error_document_404_path`, the SDK **does not raise an error** — it silently ignores your value and your 404 page never gets wired up. In your report, explain how you would *detect* a silently-dropped parameter like this (hint: read back the service properties with `service.get_service_properties()` and assert on what you actually set).

Run it:

```bash
python enable_static_website.py
```

---

## Part D — Build the site (now with a dynamic call)

This replaces Steps 6–8, but the site is no longer just "Hello World." Create a `site/` folder with three files. The front end will call your Function from Part F.

`site/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>CST8921 – Code-First Static Site</title>
</head>
<body>
  <h1>Hello from a code-deployed static site</h1>
  <p>Visits to this page: <span id="count">loading…</span></p>
  <script src="config.js"></script>
  <script>
    fetch(`${window.API_BASE}/api/visits`)
      .then(r => r.json())
      .then(d => { document.getElementById("count").textContent = d.count; })
      .catch(() => { document.getElementById("count").textContent = "API unavailable"; });
  </script>
</body>
</html>
```

`site/config.js` (separates the API endpoint from your HTML so you never hard-code environment-specific URLs into markup):

```javascript
// Replaced/updated when the Function is deployed in Part F.
window.API_BASE = "http://localhost:7071";
```

`site/404.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="utf-8" /><title>Not found</title></head>
<body><h1>404 — page not found</h1></body>
</html>
```

---

## Part E — Deploy with the Blob SDK (content types + caching)

This replaces Step 9's right-click deploy. A naïve upload sets every blob's content type to `application/octet-stream`, which makes browsers **download** `index.html` instead of rendering it. You will fix this explicitly. Create `deploy.py`:

```python
# deploy.py — upload site/ to $web with correct content types and cache headers
import os
import mimetypes
import pathlib
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobServiceClient, ContentSettings

ACCOUNT = os.environ["STORAGE_ACCOUNT_NAME"]
SITE_DIR = pathlib.Path("site")
CONTAINER = "$web"   # special container backing the static website

account_url = f"https://{ACCOUNT}.blob.core.windows.net"
cred = DefaultAzureCredential()
container = BlobServiceClient(account_url, credential=cred).get_container_client(CONTAINER)


def cache_control_for(path: pathlib.Path) -> str:
    # Entry HTML must always be revalidated; static assets can cache aggressively.
    if path.suffix == ".html":
        return "no-cache"
    return "public, max-age=31536000, immutable"


for path in SITE_DIR.rglob("*"):
    if not path.is_file():
        continue
    blob_name = path.relative_to(SITE_DIR).as_posix()
    content_type = mimetypes.guess_type(str(path))[0] or "application/octet-stream"
    with path.open("rb") as fh:
        container.upload_blob(
            name=blob_name,
            data=fh,
            overwrite=True,
            content_settings=ContentSettings(
                content_type=content_type,
                cache_control=cache_control_for(path),
            ),
        )
    print(f"uploaded {blob_name:<20} type={content_type:<24} cache={cache_control_for(path)}")

print("\nVisit:", f"https://{ACCOUNT}.z13.web.core.windows.net/   (your exact host is in provision.py output)")
```

Run it, then open the **primary web endpoint** printed by `provision.py`:

```bash
python deploy.py
```

You should see the page; the visit count will say "API unavailable" until Part F. (Open the browser dev-tools Network tab and note the failed call — that is expected, and seeing it is part of the learning.)

**Report:** demonstrate the content-type lesson. Temporarily remove the `content_settings` argument, redeploy, and capture what the browser does with `index.html`. Then restore it. Explain the `Cache-Control` choices: why `no-cache` on HTML but a one-year `immutable` on assets?

---

## Part F — Add a serverless API (the Jamstack part)

Scaffold an Azure Functions app (Python v2 programming model) in a separate `api/` folder:

```bash
mkdir api && cd api
func init --python
```

Replace `function_app.py` with a counter backed by Table Storage:

```python
# api/function_app.py
import os
import json
import azure.functions as func
from azure.data.tables import TableServiceClient

app = func.FunctionApp(http_auth_level=func.AuthLevel.ANONYMOUS)

CONN = os.environ["AzureWebJobsStorage"]   # the Functions storage connection
TABLE = "visits"
PK, RK = "site", "counter"


def _table():
    svc = TableServiceClient.from_connection_string(CONN)
    svc.create_table_if_not_exists(TABLE)
    return svc.get_table_client(TABLE)


@app.route(route="visits", methods=["GET"])
def visits(req: func.HttpRequest) -> func.HttpResponse:
    table = _table()
    try:
        entity = table.get_entity(PK, RK)
        entity["count"] = entity["count"] + 1
        table.update_entity(entity)   # see stretch goal: this update is NOT race-safe
    except Exception:
        entity = {"PartitionKey": PK, "RowKey": RK, "count": 1}
        table.create_entity(entity)

    body = json.dumps({"count": entity["count"]})
    return func.HttpResponse(
        body,
        mimetype="application/json",
        headers={"Access-Control-Allow-Origin": "*"},  # CORS for the browser fetch
    )
```

Run it locally:

```bash
func start
```

Then, in another terminal, serve the site and confirm the counter increments on refresh (the `config.js` already points at `http://localhost:7071`). When you deploy the Function to Azure (`func azure functionapp publish <app-name>`), update `site/config.js` to the deployed Function URL and re-run `python deploy.py`.

**Report:** explain CORS in one short paragraph. Why does the browser block the cross-origin `fetch` *unless* the Function returns `Access-Control-Allow-Origin`, and why is this a browser-enforced (not server-enforced) rule?

---

## Part G — Put the site behind Azure Front Door

The classic Azure CDN is on a retirement path, so this lab uses **Azure Front Door Standard**, the current edge platform. Front Door gives you a global anycast endpoint, managed TLS, and edge caching in front of the storage `$web` endpoint.

The single most common mistake here: the Front Door **origin host must be the static website endpoint** (`<account>.z##.web.core.windows.net`), **not** the blob endpoint (`<account>.blob.core.windows.net`). Pointing at the blob endpoint returns errors because the `$web` routing lives on the web endpoint.

```bash
# Derive the web host (strip the scheme and trailing slash from provision.py's output)
WEB_HOST="<account>.z13.web.core.windows.net"

az afd profile create -g "$AZURE_RG" --profile-name cst8921-afd --sku Standard_AzureFrontDoor
az afd endpoint create -g "$AZURE_RG" --profile-name cst8921-afd --endpoint-name lab6site
az afd origin-group create -g "$AZURE_RG" --profile-name cst8921-afd \
    --origin-group-name og --probe-request-type GET --probe-protocol Https \
    --probe-interval-in-seconds 120 --probe-path / \
    --sample-size 4 --successful-samples-required 3 --additional-latency-in-milliseconds 50
az afd origin create -g "$AZURE_RG" --profile-name cst8921-afd \
    --origin-group-name og --origin-name storage-web \
    --host-name "$WEB_HOST" --origin-host-header "$WEB_HOST" \
    --https-port 443 --priority 1 --weight 1000 --enabled-state Enabled
az afd route create -g "$AZURE_RG" --profile-name cst8921-afd \
    --endpoint-name lab6site --route-name default \
    --origin-group og --supported-protocols Https --https-redirect Enabled \
    --forwarding-protocol HttpsOnly --link-to-default-domain Enabled
```

After propagation, browse the Front Door endpoint host (`az afd endpoint show ...` prints it). Then demonstrate caching: change a visible word in `index.html`, redeploy with `python deploy.py`, and confirm the **old** content is still served from the edge until you purge:

```bash
az afd endpoint purge -g "$AZURE_RG" --profile-name cst8921-afd \
    --endpoint-name lab6site --content-paths '/*'
```

**Report:** with a `no-cache` `Cache-Control` on HTML (Part E), would you still need to purge? Explain the interaction between origin cache headers and Front Door's caching behaviour.

---

## Part H — Idempotent teardown (cleanup as code)

Replaces Step 11. Create `cleanup.py`:

```python
# cleanup.py — delete the whole resource group; safe to run repeatedly
import os
from azure.identity import DefaultAzureCredential
from azure.mgmt.resource import ResourceManagementClient

cred = DefaultAzureCredential()
client = ResourceManagementClient(cred, os.environ["AZURE_SUBSCRIPTION_ID"])
RG = os.environ["AZURE_RG"]

if client.resource_groups.check_existence(RG):
    print(f"Deleting resource group '{RG}'...")
    client.resource_groups.begin_delete(RG).result()
    print("Deleted.")
else:
    print(f"Resource group '{RG}' does not exist — nothing to do.")
```

```bash
python cleanup.py
```

**Report:** `cleanup.py` checks existence before deleting, so a second run is a no-op — it is *idempotent*. Contrast this with `provision.py`: is `begin_create` idempotent? What happens if you run it twice? Tie this back to why declarative IaC tools (Bicep/Terraform) exist.

---

## 5. Stretch goals (required for grades above the base band — pick at least one)

1. **CI/CD with GitHub Actions + OIDC (no stored secrets).** Configure a federated credential so a GitHub Actions workflow authenticates to Azure with a short-lived token (no client secret in the repo) and runs `deploy.py` on every push to `main`. Explain why OIDC federation is more secure than a stored service-principal secret.
2. **Race-safe counter.** The Part F counter has a read-modify-write race: two simultaneous requests can both read `5` and both write `6`, losing a visit. Fix it using ETag optimistic concurrency (`update_entity(..., etag=..., match_condition=MatchConditions.IfNotModified)`) with a retry loop. Demonstrate the bug, then the fix.
3. **Observability.** Add a diagnostic setting routing storage/Front Door logs to a Log Analytics workspace, and write one KQL query (e.g., requests per status code). Add Application Insights to the Function and capture a trace.
4. **Security hardening.** Set `allow_shared_key_access=False` on the account and re-run the data-plane scripts. Document exactly what breaks, what keeps working, and why (this is the control-plane/data-plane lesson made concrete). Discuss when you would issue a least-privilege SAS token instead.
5. **IaC parity.** Reproduce Part B + C in **Bicep** or **Terraform**, deploy it, and write a short comparison: imperative SDK script vs. declarative IaC — drift detection, idempotency, readability, and when you would choose each.
6. **Multi-cloud parity.** Reproduce the static-hosting + edge path on AWS (S3 + CloudFront via boto3) or GCP, and map each Azure concept to its equivalent.

## 6. Analysis questions (answer all in the report)

1. The original lab used the portal and a deploy extension. Identify **three** specific failure modes of that manual approach that the code-first approach eliminates or makes detectable.
2. Static website hosting is a *data-plane* operation but storage account creation is *control-plane*. Explain the security and operational reasons Azure separates these permission systems.
3. You uploaded HTML with `Cache-Control: no-cache` but assets with a one-year `immutable` cache. Describe a deployment in which this strategy causes a user to see a broken page, and how you would prevent it (hint: asset fingerprinting / content hashing).
4. The visit counter moved dynamic logic out of the static site and into a serverless function. What did you gain, and what new failure modes and costs did you introduce by adding the API?
5. Front Door caches at the edge. Give one scenario where edge caching *hurts* correctness and explain how you would mitigate it without disabling caching entirely.

## 7. Deliverables

Submit via the **Assignments** tab in Brightspace:

1. **A link to a Git repository** (or a zip) containing `provision.py`, `enable_static_website.py`, `deploy.py`, `cleanup.py`, the `site/` folder, and the `api/` Function app. Include a `README.md` with your exact run order.
2. **A lab report (PDF or Word)** containing:
   - The objective in your own words.
   - The architecture diagram (you may reproduce or redraw the one above).
   - Screenshots of: the running `provision.py` output, the rendered site served from the **storage web endpoint**, the rendered site served from the **Front Door endpoint**, the working visit counter, and the dev-tools Network tab showing the API call.
   - Your documentation of the **content-type experiment** (Part E) and the **`error_document404_path` gotcha** (Part C).
   - Answers to all five analysis questions.
   - Which stretch goal(s) you completed, with evidence.
   - Issues encountered and how you resolved them.

## 8. Grading rubric (100 points)

| Criterion | Points |
|---|---|
| `provision.py` creates RG + account correctly; LRO/poller explained | 12 |
| Static website enabled via SDK; 404 gotcha found and documented | 10 |
| `deploy.py` uploads with correct content types + cache strategy; content-type experiment shown | 16 |
| Serverless API works and is consumed by the front end over CORS | 16 |
| Front Door fronts the site with correct origin; cache purge demonstrated | 14 |
| Idempotent `cleanup.py`; idempotency contrast with provisioning explained | 8 |
| Analysis questions (5 × 2) | 10 |
| At least one stretch goal completed with evidence | 10 |
| Report quality: clarity, screenshots, architecture diagram, repo hygiene | 4 |

---

### Instructor notes (remove before distributing)

- The `error_document404_path` spelling is correct as written and is verified against `azure-storage-blob`; the "natural" `error_document_404_path` is silently dropped. This is intentional as a debugging exercise — solution key should show the `get_service_properties()` read-back assertion.
- Keyless (`DefaultAzureCredential`) is the primary path. If students hit `403 AuthorizationPermissionMismatch`, the fix is the Part A data-plane role assignment plus propagation wait — not switching to account keys. Resist the temptation to "fix" it by re-enabling shared-key access; that defeats the security lesson (which is itself a stretch goal).
- Front Door Standard incurs a small hourly cost while provisioned. Emphasise the mandatory teardown to avoid surprise charges on student subscriptions.
