How to register a Microsoft Entra ID (formerly Azure AD) application so that a self-hosted draw.io can open and save diagrams in OneDrive and SharePoint document libraries through Microsoft Graph. It covers what the app registration needs, where draw.io reads the client ID and secret, and how to troubleshoot sign-in. app.diagrams.net already has its own registration; you only need this for your own deployment.

## How sign-in works

To configure the registration correctly, it helps to know what the code does. [OneDriveClient.js](https://github.com/jgraph/drawio/blob/dev/src/main/webapp/js/diagramly/OneDriveClient.js) uses the **OAuth 2.0 authorisation-code flow with a client secret**, and the server exchanges the code:

1. The browser calls `<DRAWIO_SERVER_URL>microsoft?getState=1` to get a one-time state token (`OneDriveClient.prototype.authenticate`).
2. It opens a popup to `https://login.microsoftonline.com/<tenant>/oauth2/v2.0/authorize` with `response_type=code`, your client ID, `redirect_uri=<DRAWIO_SERVER_URL>microsoft` and the scopes `user.read files.readwrite.all sites.read.all`. It adds `offline_access` when the user ticks *Remember me* (`authenticateStep2`).
3. Microsoft redirects to `/microsoft`. That path is [MSGraphAuthServlet](https://github.com/jgraph/drawio/blob/dev/src/main/server/java/com/mxgraph/online/MSGraphAuthServlet.java), whose logic is in [MSGraphAuth](https://github.com/jgraph/drawio/blob/dev/src/main/server/java/com/mxgraph/online/MSGraphAuth.java) and [AbsAuth](https://github.com/jgraph/drawio/blob/dev/src/main/server/java/com/mxgraph/online/AbsAuth.java). The servlet checks the state, then posts the code with the **client secret** to `https://login.microsoftonline.com/<tenant>/oauth2/v2.0/token`. It returns a small page that hands the access token to the editor (`window.opener.onOneDriveCallback`).
4. The refresh token, if any, stays in an `auth-token<clientId>` cookie scoped to `/microsoft`. When the access token is about to expire, the editor calls `/microsoft` again and the servlet refreshes it (`resetTokenRefresh`). The access token is never written to storage.
5. The editor then calls `https://graph.microsoft.com/v1.0` directly with the token, for example `/me` and `/me/drive/root`. The default file picker (`Editor.oneDriveInlinePicker`, built on `mxODPicker`) uses the same token.

So the registration is a **Web** application (not a single-page app) with a client secret, and the redirect URI is `https://<your host>/microsoft`. The implicit grant is not used by this flow.

## Register the application

You need permission to create app registrations in your Microsoft Entra tenant. Open the [Microsoft Entra admin center](https://entra.microsoft.com) (or the Azure portal) and go to **App registrations**.

![Azure portal app registration page](images/app_reg_page.png)

### 1. Create the registration

Click **New registration** and fill in:

- **Name**: any display name, which users see on the consent screen.
- **Supported account types**:
  - *Single tenant* for your organisation only. In that case also configure the tenant ID, see [step 5](#5-configure-drawio).
  - *Multitenant* for any Microsoft Entra organisation.
  - *Multitenant and personal Microsoft accounts* to also allow personal OneDrive.
  - By default draw.io signs in through the `common` endpoint, which serves both work and personal accounts.
- **Redirect URI**: platform **Web**, value `https://<your host>/microsoft`. If draw.io runs under a sub-path, include it, for example `https://www.example.com/drawio/microsoft`.

![Register an application](images/create_new_app.png)

The screenshot uses `https://app.diagrams.net/microsoft`. Enter your own host instead.

After registering, copy the **Application (client) ID** from the **Overview** page. If you chose single tenant, also copy the **Directory (tenant) ID**.

### 2. Redirect URIs

Under **Authentication**, check the **Web** platform:

- `https://<your host>/microsoft` is required.
- `https://<your host>/onedrive3.html` is only needed if you turn off the built-in picker (`"oneDriveInlinePicker": false` in the configuration, or the `inlinePicker=0` URL parameter). draw.io then uses Microsoft's `OneDrive.js` picker, which redirects to [onedrive3.html](https://github.com/jgraph/drawio/blob/dev/src/main/webapp/onedrive3.html).

![Redirect URIs](images/app_redirect_uris.png)

The docker-drawio README also tells you to tick **Access tokens** and **ID tokens** under *Implicit grant and hybrid flows*. The default flow above does not use them. Only `onedrive3.html` reads a token from the URL fragment, which needs the implicit grant, so enable it only together with the legacy picker.

Microsoft only accepts `http://` redirect URIs for `localhost`. For a local test over plain HTTP, register `http://localhost:8080/microsoft` and start the server with `DRAWIO_USE_HTTP=1`, so that `AbsAuth` builds an `http://` redirect URI. Do not use this in production.

### 3. API permissions

Under **API permissions**, add these **Microsoft Graph** delegated permissions. They are the scopes the editor requests (`OneDriveClient.prototype.scopes`):

| Permission | Why |
|---|---|
| `User.Read` | Read the signed-in user (`/me`) for the account display |
| `Files.ReadWrite.All` | Open, create, save and rename diagrams in any drive the user can access, including shared files |
| `Sites.Read.All` | Search SharePoint sites and list their document libraries in the picker (`/sites`) |
| `offline_access` | Get a refresh token when the user chooses to stay signed in |

![Configured permissions](images/app_config_permissions.png)

The screenshot predates `Sites.Read.All`, so add that one too. The editor asks for the scopes when the user signs in. Pre-configuring them lets an administrator **grant admin consent** for the whole tenant, so users are not prompted. Whether users may consent themselves depends on your tenant's consent settings.

### 4. Client secret

Under **Certificates & secrets** → **Client secrets**, click **New client secret**, enter a description and choose an expiry. The portal no longer offers *Never*, which the older screenshot below still shows.

![Client secrets](images/app_client_secrets.png)

![Add a client secret](images/new_client_secret.png)

Copy the secret's **Value**, not its *Secret ID*, straight away. The portal shows it only once. Note the expiry date: once the secret expires, `/microsoft` answers HTTP 401 and nobody can sign in until you create a new secret.

### 5. Configure draw.io

draw.io needs the client ID in the browser and the client ID and secret on the server.

**With the [docker-drawio](https://github.com/jgraph/docker-drawio) image**, set the environment variables:

| Variable | Value |
|---|---|
| `DRAWIO_MSGRAPH_CLIENT_ID` | Application (client) ID. If it is unset, the entrypoint writes `urlParams['od'] = '0'` and OneDrive is disabled. |
| `DRAWIO_MSGRAPH_CLIENT_SECRET` | The secret value |
| `DRAWIO_MSGRAPH_TENANT_ID` | Directory (tenant) ID, for single-tenant registrations |
| `DRAWIO_SERVER_URL` | Public URL with a trailing slash, for example `https://drawio.example.com/` |

The entrypoint writes `window.DRAWIO_MSGRAPH_CLIENT_ID` (and `window.DRAWIO_MSGRAPH_TENANT_ID`) into `PreConfig.js`. It writes the ID and secret into `WEB-INF/msgraph_client_id` and `WEB-INF/msgraph_client_secret`.

**When you build and deploy the WAR yourself** (see [Self-hosting](Self-Hosting)):

1. In `src/main/webapp/js/PreConfig.js`:

   ```javascript
   window.DRAWIO_MSGRAPH_CLIENT_ID = '<application (client) id>';
   // Only for single-tenant registrations, otherwise 'common' is used:
   window.DRAWIO_MSGRAPH_TENANT_ID = '<directory (tenant) id>';
   ```

2. Replace the placeholder contents of these files in `src/main/webapp/WEB-INF/`:
   - `msgraph_client_id`: the client ID;
   - `msgraph_client_secret`: the secret value;
   - optionally `msgraph_tenant_id`: the tenant ID.

   The client-side `authUrl` uses `DRAWIO_MSGRAPH_TENANT_ID`, but the servlet reads its token endpoint tenant from `WEB-INF/msgraph_tenant_id` (default `common`). For a single-tenant registration, set both to the same tenant.
3. Make sure `/microsoft` is mapped to `MSGraphAuthServlet` in `WEB-INF/web.xml`. It is in the public [web.xml](https://github.com/jgraph/drawio/blob/dev/src/main/webapp/WEB-INF/web.xml).
4. Restart the application after changing the `WEB-INF` files. `MSGraphAuth` reads them once and caches them.

Newlines in these files are removed, so a trailing newline does no harm. To serve several registrations from one server, separate the client IDs in `msgraph_client_id` and the secrets in `msgraph_client_secret` with `/:::/`, in the same order. The servlet chooses the secret by the `cId` in the OAuth state.

If you set your own Content-Security-Policy, the editor must be able to reach `https://graph.microsoft.com` and the OneDrive and SharePoint download hosts. The default policy of docker-drawio allows `https://graph.microsoft.com https://*.1drv.com https://*.sharepoint.com` in `connect-src`.

### 6. Microsoft 365 entry

Besides *OneDrive*, the storage dialogs show a *Microsoft 365* entry (`App.MODE_M365`, URL hash prefix `#M`). This is a second `OneDriveClient` in SharePoint mode. It redirects to `<DRAWIO_SERVER_URL>ms365`, which no servlet in this repository handles, so it does not work in a self-hosted build. Hide it with `urlParams['ms365'] = '0';` in `PreConfig.js`. The *OneDrive* entry and its picker still reach SharePoint document libraries through `Sites.Read.All`.

## Test it

1. Open `https://<your host>/?mode=onedrive`, or choose *OneDrive* in the storage dialog.
2. Sign in in the popup. On the first sign-in Microsoft shows the consent screen with your app name.
3. Create a diagram, save it, and reload the page. The URL hash should look like `#W<driveId>%2F<itemId>` and the file should open again.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `AADSTS50011` (redirect URI mismatch) in the popup | The redirect URI sent was `https://` + the host in the browser address bar + `/microsoft`, or the sub-path. Register exactly that URI under the **Web** platform, not *Single-page application*. |
| `AADSTS700016` (application not found in the directory) | Wrong client ID in `PreConfig.js`, or the app is registered in another tenant than the one in the sign-in URL. |
| `AADSTS50194` (application is not configured as multi-tenant) | A single-tenant registration used through the `common` endpoint: set the tenant ID (step 5). |
| `/microsoft` returns 401 and the server log shows `AADSTS7000215` (invalid client secret) | The secret value is wrong or expired, or the *Secret ID* was copied instead of the value. Update `msgraph_client_secret` and restart. |
| Popup ends on a blank page, or the server returns 400 | `msgraph_client_id` / `msgraph_client_secret` still contain the placeholders, or the client ID in the browser has no matching entry in `msgraph_client_id` |
| `/microsoft` returns 401 with nothing in the server log | The state check failed: the `auth-state` cookie was not sent back, for example because a reverse proxy changes the path the cookie is scoped to under a sub-path, or the sign-in took longer than 10 minutes. See the sub-path notes in the [docker-drawio README](https://github.com/jgraph/docker-drawio#deployment-url). |
| OneDrive is missing from the storage dialog | `od=0` is set (for example by the docker entrypoint when `DRAWIO_MSGRAPH_CLIENT_ID` is unset), or the editor runs with `offline=1`, `local=1`, `stealth=1` or `lockdown=1`, which turn off all cloud storage. |
| Signed in, but saving fails with "access denied" | Missing or not-consented `Files.ReadWrite.All`, or your tenant's policies block the app. |

To see where sign-in fails, watch the browser's network panel for the calls to `/microsoft` and `graph.microsoft.com`, and the server log for `AUTH-SERVLET` errors. See [Debugging](Debugging).

## See also

- [Storage backends](Storage-Backends): the file and client classes and the other OAuth providers
- [Self-hosting](Self-Hosting) and [Configuration](Configuration)
- [Security](Security)
- End-user documentation: [OneDrive with draw.io](https://www.drawio.com/docs/integrations/microsoft/microsoft-onedrive-diagrams/)
