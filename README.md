# Hybrid Identity Lab: SAML SSO between Microsoft Entra ID and Keycloak

A hands-on identity lab where users are created in an on-premises Active Directory, synchronized to Microsoft Entra ID, assigned to an enterprise application, and then authenticate to Keycloak through SAML 2.0 with Entra ID acting as the identity provider.

**Technologies:** Microsoft Entra ID (P1) · Active Directory · Microsoft Entra Connect Sync · Keycloak · SAML 2.0 · Docker · PowerShell

---

## Architecture and sign-in flow

```
On-prem AD  --(Entra Connect Sync)-->  Microsoft Entra ID  --(SAML 2.0)-->  Keycloak  -->  Application / account page
```

1. A user account is created in on-premises Active Directory.
2. Microsoft Entra Connect Sync replicates the identity to Entra ID.
3. The user is assigned to a non-gallery enterprise application in Entra ID.
4. The user opens the application. Keycloak (the service provider) redirects them to Entra ID.
5. Entra ID authenticates the user and returns a signed SAML assertion to Keycloak.
6. Keycloak maps the attributes, creates or updates the user in its realm, and grants access.

![Architecture diagram](entra-keycloak-saml-lab/screenshots/architecture.png)

---

## Step-by-step setup

### 1. Create users in on-premises Active Directory
### 1. Create users in on-premises Active Directory
- Domain: `Contoso.com`, running on a Hyper-V virtual machine with Windows Server.
- Created organizational units, groups and test users with a PowerShell script that reads a CSV file.

![Active Directory users](entra-keycloak-saml-lab/screenshots/01-ad-users.png)
![Organizational units](entra-keycloak-saml-lab/screenshots/01-ad-ous.png)


### 2. Synchronize users to Entra ID
- Installed Microsoft Entra Connect Sync and connected it to the lab tenant.
- Confirmed in the Entra admin center that the on-premises users appear as synced users.

![Synced users](entra-keycloak-saml-lab/screenshots/02-synced-users.png)

### 3. Run Keycloak in Docker and create the realm
- Started Keycloak with the official image in `start-dev` mode.
- Created a dedicated realm named `Labcompany`.

```
docker run -d --name keycloak -p 8081:8080 \
  -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=<change-me> \
  quay.io/keycloak/keycloak:latest start-dev
```

### 4. Register the SAML application in Entra ID
- Entra admin center > Enterprise applications > New application > **Create your own application** (non-gallery).
- Single sign-on > SAML > Basic SAML Configuration:
  - **Identifier (Entity ID):** `http://localhost:8081/realms/Labcompany`
  - **Reply URL (ACS):** `http://localhost:8081/realms/Labcompany/broker/entra-saml/endpoint`
- Assigned the synced test user under **Users and groups**.

![Entra SAML configuration](entra-keycloak-saml-lab/screenshots/04-entra-saml-config.png)

### 5. Add Entra ID as a SAML identity provider in Keycloak
- Keycloak > Identity providers > **SAML v2.0**, with the alias `entra-saml`.
- Imported Entra's **App Federation Metadata URL** as the SAML entity descriptor, which filled in the sign-on URL and signing certificate.
- Set the NameID policy format to match the claims Entra sends.

### 6. Configure attribute mappers
The first sign-in showed an "Update Account Information" form with empty fields and a random username, because Keycloak didn't know which claims held the user's details. I added Attribute Importer mappers:

| Mapper | SAML attribute | Keycloak attribute |
|---|---|---|
| email | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress` | `email` |
| firstName | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname` | `firstName` |
| lastName | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname` | `lastName` |

A **Username Template Importer** mapper then replaced the random username with the user's principal name.

### 7. Test the first sign-in
- Opened `http://localhost:8081/realms/Labcompany/account/`, clicked **Sign in with entra-saml**, authenticated at Microsoft, and landed on the Keycloak account page with the correct email and name.

![my-microsoft-apps](entra-keycloak-saml-lab/screenshots/microsoftapps.png)
![Successful sign-in](entra-keycloak-saml-lab/screenshots/07-personal-info.png)

### 8. Enable HTTPS and align every URL
Entra rejected `http://` in the optional **Sign on URL**, which prevented the application tile and service-provider-initiated sign-in from working properly. To fix this:
- Generated a self-signed certificate with `keytool` and recreated the Keycloak container with HTTPS on port 8443.
- Backed up the container with `docker commit` first, and stored the data in a Docker volume.
- Updated every address to the HTTPS version:
  - Entra **Identifier:** `https://localhost:8443/realms/Labcompany`
  - Entra **Reply URL:** `https://localhost:8443/realms/Labcompany/broker/entra-saml/endpoint`
  - Entra **Sign on URL:** `https://localhost:8443/realms/Labcompany/account/`
  - Keycloak **Service provider entity ID:** `https://localhost:8443/realms/Labcompany`
- Exported the certificate and trusted it in the Windows certificate store to remove the browser warning.

### 9. Optional: skip the Keycloak login page
- Authentication > Flows > browser > **Identity Provider Redirector** (Alternative), with **Default Identity Provider** set to `entra-saml`.
- Users are then sent straight to Microsoft's sign-in page.

---

## Troubleshooting log

| Symptom | Cause | Fix |
|---|---|---|
| Entra rejected the Sign on URL on `http://localhost` | The Sign on URL field requires HTTPS | Enabled HTTPS on Keycloak and moved all URLs to `https://localhost:8443` |
| "Unexpected error when authenticating with identity provider" | Generic Keycloak message that hides the cause | Enabled login event logging in the admin console to read the underlying error |
| "Update Account Information" form with empty fields | No mappers for the SAML claims | Added Attribute Importer mappers and a username template |
| `AADSTS700016: Application with identifier ... was not found` | The Entity ID sent by Keycloak didn't match the Identifier in Entra after the move to HTTPS | Made the Keycloak **Service provider entity ID** match the Entra **Identifier** exactly |
| Entra **Test** button and app tile failed | They start sign-in at Entra (IdP-initiated), but this setup expects sign-in to start at the service provider | Started sign-in from Keycloak, or from the app tile with a valid Sign on URL |
| Sign-in loop after moving to HTTPS | Stale cookies from the old `localhost:8081` origin | Tested in a clean private window |
| Browser "Not secure" warning | Self-signed certificate | Exported the certificate and trusted it locally |

---

## Result

A user created in on-premises Active Directory, synced to Entra ID and assigned to the application can open Keycloak, be redirected to Entra ID, authenticate there, and be signed in to Keycloak with their name and email populated from the SAML assertion.

## Skills demonstrated

- SAML 2.0 federation: Entity IDs, ACS/Reply URLs, metadata, assertions, NameID and claims
- Hybrid identity with Active Directory and Entra Connect Sync
- Enterprise application setup and user assignment in Entra ID
- Identity brokering in Keycloak: identity providers, mappers, authentication flows
- TLS certificates, Docker container rebuilds and backups
- Systematic troubleshooting using Entra error codes, Keycloak events and logs

## Security notes

- No passwords, tenant IDs or certificates are stored in this repository.
- `.gitignore` excludes keystores and certificates. Use `.env.example` placeholders for secrets.
- This is a lab setup: self-signed certificate, `start-dev` mode and `localhost` addresses are not suitable for production.

## Author

Philip · IAM Analyst · [LinkedIn link]
