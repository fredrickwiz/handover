Datasources site: https://datasources.wizglobal.co.ke
Repo name: https://github.com/fredrickwiz/wiz-pam-datasources

This site is deployed on the **Infra-Test** server at `/var/www/html/wiz-pam-datasources`
The site is deployed using Docker. The `.env` file that the project uses should have the following. See the Handover Documentation & Credentials Google Doc for the REDACTED credentials below

```bash
GOOOGLE_CLIENT_ID = REDACTED
GOOGLE_CLIENT_SECRET = REDACTED
SESSION_SECRET = REDACTED
ALLOWED_DOMAIN = wizglobal.co.ke
BASE_URL = https://datasources.wizglobal.co.ke
BUILD_DIR = dist
PORT = 3000
```

