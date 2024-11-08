# Backend
For our TB services, we follow this convention for the backend:

`[product]-backend-[env].tb.pro`


where `env` is either `stage` or `dev`.

**Example:** send-backend-stage.tb.pro

# Frontend
Follow this convention:

`[product][-env].tb.pro`

where [-env] is either `dev` for dev, `stage` for staging, or ignored for prod
**Example:** send.tb.pro for production, but send-stage.tb.pro for staging