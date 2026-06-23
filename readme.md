```text

        
                    ┌─────────────────────────────┐
   Browser  ──────► │   Azure Front Door (Edge)   │
                    │   Global Cache + HTTPS      │
                    └──────────────┬──────────────┘
                                   │ 
                                   ▼
                    ┌─────────────────────────────┐
                    │  Storage Account ($web)     │
                    │  Static Website Hosting     │
                    │  index.html                 │
                    |  404.html, config.js        │
                    └─────────────────────────────┘
                                   ▲
              fetch() over CORS    │
                    ┌──────────────┴──────────────┐
                    │ Azure Function (Serverless) │
                    │  /api/visits                │
                    └──────────────┬──────────────┘
                                   │ 
                                   ▼
                    ┌─────────────────────────────┐
                    │  Azure Table Storage        │
                    │  Visit Counter              │
                    └─────────────────────────────┘

```