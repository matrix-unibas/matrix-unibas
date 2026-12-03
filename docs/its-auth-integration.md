# ITS Auth Integration (OIDC via internal CAM)

Checklist for connecting MARVIN to the University of Basel identity provider, based on the ITS onboarding form "Marvin Messanger PROD OIDC" (intranet page: https://intranet.unibas.ch/spaces/PIDM/pages/525183247/Applikationsonboarding+-+marvin+prod, status: OFFEN, initial setup 31.08.2026).

- **Section A:** technical changes in this repository.
- **Section B:** the onboarding form, in its order and numbering, with the values as entered.

---

## A. Technical changes in this project

### A.1 Decide how Synapse talks to the IdP

| | Option 1: Synapse built-in `oidc_providers` | Option 2: Matrix Authentication Service (MAS) |
|---|---|---|
| What | Synapse itself is the OIDC client of the internal CAM | MAS is the OIDC client of the internal CAM, and Synapse delegates all auth to MAS |
| Changes | `oidc_providers` block in `server/homeserver.yaml.template` | New MAS container in `server/docker-compose.yml`, own config + DB, nginx routes for MAS, Synapse configured to delegate to MAS |
| Docs | https://element-hq.github.io/synapse/latest/openid.html (the link given in the form) | MAS documentation |

- [ ] Choose option 1 or 2

### A.2 Synapse / MAS configuration

- [ ] Add OIDC client config pointing at the CAM discovery URL:
  - QA: `https://idp-q.unibas.ch/auth/oauth2/realms/root/realms/unibasel/.well-known/openid-configuration`
  - PROD: `https://idp.unibas.ch/auth/oauth2/realms/root/realms/unibasel/.well-known/openid-configuration`
- [ ] Add client ID and client secret (from ITS) as secrets: `.env.example`, `create_env.sh`, template rendering in `setup.sh`
- [ ] Give ITS the redirect/callback URI of the chosen option
- [ ] Define how the Matrix localpart and display name are derived from the claims. No user reference attribute is selected in the form (B.4.1), so the claim to use must be agreed with ITS.
- [ ] Users are created on first login (JIT, B.2). In option 1 this is Synapse's default behaviour for OIDC users. `enable_registration: false` stays.
- [ ] Decide whether to keep password login (`password_config`) for existing local accounts and bot accounts, or turn it off for humans
- [ ] Single Logout: not in use (B.4.5), so no SLO config
- [ ] Post-logout redirect URIs: not required (B.4.5)

### A.3 Clients and reverse proxy

- [ ] `server/element/config.json`: check that Element Web shows the SSO login
- [ ] `server/nginx/matrix.conf`: add the routes the chosen option needs (option 1: `/_synapse/client/oidc/callback`, option 2: MAS endpoints)

### A.4 Existing accounts

- [ ] Decide how existing local accounts (created via registration tokens / admin) are linked to IdP identities or migrated
- [ ] Bot accounts (maubot, admin bot, userbots) keep local login. Check they are not affected.

### A.5 Groups and roles

- [ ] The form requests AD groups `admin` and `moderator` with prefix `matrix` (B.1.3). Roles in claims are "not needed at the moment, to be worked out later" (B.4), so for now the roles cannot come from the token. Decide how these groups will later map to Synapse admins / admin bot roles.

### A.6 Deprovisioning

- [ ] The form leaves "Measures for deprovisioning" empty (B.2). Define what happens to a Matrix account when the user leaves the university (e.g. deactivate via admin API).

### A.7 Testing and rollout

- [ ] Test against the QA IdP (`idp-q.unibas.ch`) first, then switch to PROD
- [ ] Provide a test URL for ITS (B.4.6, still the placeholder in the form)
- [ ] Update the docs (`server/docs/startup.md`, README) and the Journal

---

## B. ITS onboarding form

Process: fill in the form (with SAS/PRS), then open an Ivanti ticket for the ITS Cloud Team that references the form (ITS Service Portal or support@unibas.ch). Make sure the ticket is assigned to the Cloud Team.

### 1 Implementation Hints

#### 1.1 Schuban
- [ ] ITS assumes a protection-needs analysis (Schutzbedarfsanalyse) was done and any consequences are reflected in the service configuration by the service owner

#### 1.2 Application Inventory

**1.2.1 Business Application**: not applicable (continue with business-application form)

**1.2.2 non-Business Application**

| Field | Value |
|---|---|
| Link to documentation | https://element-hq.github.io/synapse/latest/openid.html |
| Display name | Marvin - Matrix Academic Real-time Versatile Instant-messaging Network |
| Description | This project designs, implements, and deploys a production-ready, self-hosted Matrix communication server for the DMI at the University of Basel — replacing Discord with a privacy-focused, institutionally controlled alternative. Built on the open Matrix protocol and authenticated via Switch edu-ID, the system will run on a university-managed VM provided by ITS. The project concludes with a full handoff documentation package, enabling IT Services or subsequent groups to independently operate and extend the platform. |
| Service Owner (Finance) | (tbd) |
| Contact Application Specialist (Technik) | (tbd) |
| Deputy Application Specialist (Technik) | (tbd) |
| Contact external service provider | (tbd) |

#### 1.3 Berechtigungs-Management (permissions)

| Field | Value |
|---|---|
| AD group prefix (group display name) | `matrix` |
| Group description | Plattform-Administratoren können Kommunikationsräume aufsetzen |
| Additional groups (application roles, optional) | `admin`, `moderator` |
| Who can fill the AD groups | (tbd) |
| Group 1: name / managers | (empty) |
| Group 2: name / managers | (empty) |

Form notes:
- At least 1 group is required. It restricts access to the application on the IdP side, so not all UniBas users get access.
- Group description should contain a short purpose text in the target audience's language (de/en) and ideally a link to documentation.

#### 1.4 DNS
- [ ] UniBas DNS entry for the application, requested via service request "RO-038 Request DNS Record" in the ITS Service Portal (no value entered in the form)

### 2 User Provisioning

| Field | Value |
|---|---|
| Method | Just in time (JIT) |
| Measures for deprovisioning | (empty) |

### 3 Decision matrix for IdP integration

| Field | Value |
|---|---|
| IdP | internal CAM (ForgeRock AM), no customization |

### 4 Questionnaire - IdP integration

Note in the form: roles in claims & Single Logout are not needed at the moment and must be worked out later.

#### 4.1 Common

| Field | Value |
|---|---|
| AppID | `4bxq` |
| Attribute for user reference | none selected (options: unibas public ID, AAI, user-id → preferred_username, email address (non persistent)) |
| Coarse authorization (Grobautorisierung) | nicht erforderlich (not required) |
| Application alarm channel | email (addresses are added to the distribution lists in section 5) |
| Federation protocol | OIDC (ITS approach: OIDC-first) |

#### 4.2 SAML specific
Not applicable (OIDC). Metadata URLs for reference:
- QA: `https://idp-q.unibas.ch/auth/saml2/jsp/exportmetadata.jsp?entityid=idp-q.unibas.ch&realm=/unibasel`
- PROD: `https://idp.unibas.ch/auth/saml2/jsp/exportmetadata.jsp?entityid=idp.unibas.ch&realm=/unibasel`

#### 4.3 OIDC specific
- QA: `https://idp-q.unibas.ch/auth/oauth2/realms/root/realms/unibasel/.well-known/openid-configuration`
- PROD: `https://idp.unibas.ch/auth/oauth2/realms/root/realms/unibasel/.well-known/openid-configuration`

(The expanded section of the form was not included in the copied text.)

#### 4.4 CORS Configuration (optional)
Optional. If disabled, no CORS headers are added to responses. (The expanded section of the form was not included in the copied text.)

#### 4.5 Additional questions

| Field | Value |
|---|---|
| Single Logout (SLO) | erforderlich (required), currently not in use |
| Post Logout Redirect URIs | nicht erforderlich (not required) |
| MFA requirements | erforderlich (required) |
| Federation requirements | selection not specified (options: Switch edu-ID, Azure, Azure-Test, ADFS, ADFS_FU) |
| Stages for deployment | selection not specified (options: IdP QA, no guaranteed operation, user base AD (FU) / SAP-IDM (DEV); IdP PROD, user base AD / SAP-IDM (PROD)) |

#### 4.6 Testing

| Field | Value |
|---|---|
| URL | `https://mylogin.irgendwo` (placeholder from the template) |

### 5 Notification list

ITS keeps a mailing list of the application specialists to announce IdP changes that may affect existing integrations. After such a notice, the integration must be tested by us (ITS has no accounts/permissions to do it).

- QA: group `ITS-internal-idp-dependent-service-responsibles-qa`, `its-internal-idp-dependent-service-responsibles-qa@unibas.ch`
- PROD: group `ITS-internal-idp-dependent-service-responsibles`, `its-internal-idp-dependent-service-responsibles@unibas.ch`

### 6 Files
- `forgerock-app.ldif`

### 7 History of changes
- 31.08.2026: initial setup
