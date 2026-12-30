# From no account to credentials in the project

You run the commands. The person gives decisions and codes, scans one image and pays in the browser. `authaz status` knows what is done, so this works across conversations and closed terminals.

## Get the CLI

Use `authaz` if `authaz --version` answers 0.7.0 or newer. Otherwise, with Node 18 or newer, put `npx -y @authaz/cli@latest` where this page says `authaz`. Without Node, or on Alpine: `dotnet tool install --global Authaz.Cli` (.NET 10 SDK).

## The loop

```bash
authaz status --json
```

Do the step that `next` names, run `authaz status --json` again, and repeat until `ready`. **When the answer has a `command`, it wins over `next`.** After an old login ended, `next` is still `signup` but `command` is `authaz login`: a new signup there would create a second account.

| `next` | You do | The person does |
|---|---|---|
| `signup` | Ask the first questions (below), then `authaz signup start --email <email> --org "<name>" --accept-terms --json` | Answers. Already a customer: `authaz login`, which the person approves in the browser |
| `verify_email` | `authaz signup verify --code <code> --json` | Gives the code from the e-mail |
| `confirm_mfa` | Give the paths of `qrImage` and `secretsFile`, then `authaz signup mfa --code <code> --json` | Scans the image with an authenticator app, saves the file's content in a password manager, gives the 6 digits |
| `save_secrets` | `authaz signup saved --json`, only after the person said that the password and emergency codes are saved | Says so. The file can be deleted then |
| `create_organization` | `authaz org create`, with the name that the person gives | Gives the name |
| `choose_plan` | `authaz billing plans --json`, show the prices, then `authaz billing checkout --plan <code> --interval <month\|year> --json` | Chooses the plan and the interval |
| `pay` | Give the `url`, then `authaz billing wait --json` | Pays in the browser |
| `create_application` | Write `app.yaml` (below), show it as a summary, then `authaz apply --file app.yaml --yes --json` | Agrees to it |
| `create_credential` | `authaz credential create --application-id <id> --name <name> --env-file <file> --json` | Nothing |
| `ready` | Go on to the setup recipe | Nothing |

Commands with `--json` write one object. On an error it has `error`, `message` and `next`.

| Exit code | Do |
|---|---|
| 0 | Go on |
| 1 or 2 | Read `message` and `next`. Do not repeat the same command blindly: the thing may exist already |
| 3 | A person has to act. Tell them what, and wait for their answer |
| 4 | Too many requests. Wait the time that it says, then try once |

## The first questions, in one message

1. Do you have an Authaz account? If not: which e-mail, and which name for the organization?
2. Have you read, and do you accept, <https://authaz.io/terms>?
3. Who uses the app: individual people, or several companies that each have their own users and data? This **cannot be changed later**; the other choice needs a new application.

Say in the same message that they need an authenticator app on the phone, and that Authaz needs a paid plan: the prices come after the account exists, and nothing is charged before they choose and pay.

## Wait for a yes at three points

Each one needs an answer from the person in this conversation. "Do everything for me" is not that answer.

1. **The terms**, with the link, before `signup start`.
2. **The plan**, with its price, currency and interval, before `billing checkout`. The payment page shows the final currency.
3. **The application**, with its name, its organization and who uses it, before `apply --yes`. With more than one organization, choose it first: `authaz org list`, then `authaz org switch <id>`.

## Secrets stay out of the conversation

- Give the paths of the secrets file and of the QR image. The person opens them; you never do.
- Never ask for the password, the emergency codes, a card number or a photo of the QR code. The two short codes are the only ones that the person types here.
- To check the env file, show the names only: `sed 's/=.*/=…/' .env.local`.

## The application

```yaml
# app.yaml
apiVersion: authaz/v1
kind: Application
metadata:
  name: my-app
spec:
  tenancy:
    type: single_tenant       # several companies: multi_tenant, and also "mode: shared"
  authentication:
    providers:
      emailPassword:
        enabled: true
    signup:
      enabled: true
    settings:
      enabled: true           # without this line nobody can sign in
      redirectUris:
        - http://localhost:3000/auth/callback
      postLogoutRedirectUris:  # without it, signing out ends on a page of Authaz
        - http://localhost:3000/
```

Run `authaz validate --file app.yaml` first. The callback address must match exactly, with scheme, port and path:

| Stack | Callback in development | `--env-file` |
|---|---|---|
| Next.js | `http://localhost:3000/auth/callback` | `.env.local` |
| Hono | `http://localhost:3000/auth/callback` | `.env` |
| React (Vite) | `http://localhost:5173/auth/callback` | `.env` of the backend; a browser app has no secret |
| ASP.NET Core | `https://localhost:5001/signin-oidc` | `.env`, then see below |

`postLogoutRedirectUris` must match exactly too. It is the app's address plus `afterLogoutUrl`: `http://localhost:3000/`, or `http://localhost:5173/` with Vite. For ASP.NET Core it is `https://localhost:5001/signout-callback-oidc`.

Add the production addresses to `redirectUris` and `postLogoutRedirectUris` before the first deploy, and apply the file again with `--application-id <id>`.

`--env-file` writes `AUTHAZ_CLIENT_ID` and `AUTHAZ_CLIENT_SECRET`, keeps the other lines, and refuses a file that git does not ignore: add it to `.gitignore` and run it again. The secret cannot be shown a second time.

ASP.NET Core does not read `.env`. Move the values without printing them (`user-secrets set` prints what it saves), then delete the file:

```bash
( . ./.env && dotnet user-secrets init &&
  dotnet user-secrets set "Authaz:ClientId" "$AUTHAZ_CLIENT_ID" &&
  dotnet user-secrets set "Authaz:ClientSecret" "$AUTHAZ_CLIENT_SECRET" ) > /dev/null && rm .env
```

## Finish the job

1. Do the setup recipe of the framework (`setup-*.md`). Its credentials are in the project already.
2. Start the app on the port of the registered callback and check that the login route answers with a redirect to Authaz that is not an error page. In Next.js:

   ```bash
   curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' http://localhost:3000/api/auth/login
   ```
3. Ask the person to open the app, choose **Sign up** on the login page and create a user. **The Authaz account does not work there**: the users of the app are separate from it.
4. It is done when the person says that they are signed in. Until then, say what is not tested yet.

## If something goes wrong

- **The payment does not confirm** (`payment_pending`): run `authaz billing wait --json` again. Do not create another checkout for somebody who may have paid. `--new` is only for a page that no longer works, and then the old page must not be paid.
- **The e-mail code expired**: `status` says `signup` again. Start over with the same e-mail.
- **`account_exists`**: this e-mail has an account. The person signs in with `authaz login`.
- **The project has no secret, but `status` says `ready`**: follow the `message` of `status`.
- **The Management API** needs a key of its own; see `management-api.md`.

## References

- the `authaz-cli` skill: every command, and all the fields of the YAML
- `multi-tenant.md`: for apps used by several companies
- `glossary.md`: organization, application, tenant
