# Next-Gen Identity Security - Salesforce Login Flow

[![Latest release](https://img.shields.io/github/v/release/CrowdStrike/ngis-sgnl-sfdc-login-flow-apex?sort=semver)](https://github.com/CrowdStrike/ngis-sgnl-sfdc-login-flow-apex/releases/latest)
[![CI](https://github.com/CrowdStrike/ngis-sgnl-sfdc-login-flow-apex/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/CrowdStrike/ngis-sgnl-sfdc-login-flow-apex/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Salesforce API](https://img.shields.io/badge/Salesforce%20API-v67.0-00A1E0?logo=salesforce&logoColor=white)](sfdx-project.json)

A Salesforce Login Flow, implemented in Apex and Visualforce, that asks NGIS which session-based permission sets a user may activate, lets the user pick from them at login, re-validates the selection with NGIS, and activates the approved permission sets for that session only.

The Falcon Platform is reached through the CrowdStrike Access API using OAuth2 client credentials.

---

## Overview

Salesforce Screen Flows are the out-of-the-box tool for Login Flows, but they get painful once you need callouts and conditional logic. This plug-in uses an Apex controller and a Visualforce page instead, while still plugging into Salesforce's native Login Flow mechanism.

### What it does

1. **Optional pre-login check.** If enabled, evaluates a configured policy action (default `login`). If access is not granted, the user sees a denial message and is signed out.
2. **Fetches available permission sets.** Searches NGIS with `action: activate` and no asset, and the platform returns the Salesforce Permission Set Ids the user is authorized to assume.
3. **Filters to what can actually be activated.** Keeps only session-based permission sets (Session Activation Required) that are already assigned to the user, and shows them as a checkbox list, 10 per page.
4. **Validates the selection.** On submit, calls NGIS again with one `action: activate` query per selected Id, in batches of 20. Activation proceeds only if the Permission Set is allowed.
5. **Activates session permissions.** Inserts `SessionPermSetActivation` records against the user's session. They apply to that session only. Salesforce deletes the records after the session ends.
6. **Completes the login.** Returns the `PageReference` from `Auth.SessionManagement.finishLoginFlow()` so Salesforce routes the user to their destination.

---

## Key components

| File | Purpose |
|------|---------|
| `classes/LoginFlowController.cls` | Login flow logic: pre-login check, list, filter, validate, activate |
| `classes/SgnlClient.cls` | Typed client for `POST /v1/providers`; decision matching |
| `classes/LoginFlowConfig.cls` | Reads optional overrides from `LoginFlow_Config__mdt.Default`; every value has a default |
| `classes/LoginFlowAdminController.cls` | Backs the read-only admin page and Test Connection |
| `classes/*Test.cls` | Unit tests with `HttpCalloutMock` |
| `pages/LoginFlowPermSets.page` | SLDS checkbox UI and denial state |
| `lwc/loginFlowAdmin/` | Admin page: effective config, Test Connection, link to Setup |
| `permissionsets/NGIS_SGNL_Login_Flow_Admin` | Admin app/tab and Test Connection |
| `objects/LoginFlow_Config__mdt/` | Custom Metadata Type for optional settings |
| `sgnl-credentials/` | Named Credential `NGIS_SGNL_Access` and External Credential `NGIS_SGNL_Falcon_OAuth` (separate package directory, see [Deployment](#deployment)) |
| `scripts/bootstrap.sh` | One-shot tenant setup |

---

## Prerequisites

**Tools**

- Salesforce CLI: 
  - From NPM: `npm install --global @salesforce/cli`
  - From salesforce.com: https://developer.salesforce.com/tools/salesforcecli
- `jq`
- A target org (sandbox, scratch org, or Developer Edition), authenticated: `sf org login web --alias <name>`

**Falcon Platform**

- A Falcon API client (client id and secret) with the `sgnl-access:read` scope.
- That API client mapped to your Enforcement Point.
- An Enforcement Point whose application Id path is `{$.context.routingKey}`, with two integration assignments for this org's Protected System:
  - application Id `<orgid>_search`, routed to asset search;
  - application Id `<orgid>_evaluate`, routed to access evaluation.

  `<orgid>` is the 15-character Salesforce Org Id. The flow derives both routing keys from the running org, and the admin page and the bootstrap script print them, so there's nothing to type in Salesforce.
- Policies for the `activate` action and, if used, the pre-login action. The same `activate` policy decides both which sets the picker offers and whether the selection is approved.

**Salesforce**

- The permission sets you want users to activate must have **Session Activation Required** checked and must be **assigned** to those users. The flow only activates assigned session-based sets.
- The profile the Login Flow is attached to needs access to the `LoginFlowPermSets` page, the `LoginFlowConfig`, `LoginFlowController` and `SgnlClient` Apex classes, and the `NGIS_SGNL_Falcon_OAuth - NGIS_SGNL_Principal` External Credential principal. The bootstrap script grants all of these on the profile, so users added to it later are covered. Without page access, users get **Insufficient Privileges** right after authenticating and can't log in.

---

## Deployment

The Named Credential and External Credential live in a separate package directory, `sgnl-credentials/`, with US-1 hosts (`access.crowdstrike.com`, `api.crowdstrike.com`) as defaults. Routine deploys of `force-app` therefore never reset a non-US-1 org's hosts. Deploy `sgnl-credentials` on first install or when you change cloud.

| Falcon cloud | Named Credential URL | External Credential token URL |
|--------------|----------------------|-------------------------------|
| US-1 | `https://access.crowdstrike.com` | `https://api.crowdstrike.com/oauth2/token` |
| US-2 | `https://access.us-2.crowdstrike.com` | `https://api.us-2.crowdstrike.com/oauth2/token` |
| EU-1 | `https://access.eu-1.crowdstrike.com` | `https://api.eu-1.crowdstrike.com/oauth2/token` |

### Bootstrap script (recommended)

```bash
./scripts/bootstrap.sh
```

It prompts for:

1. **Org alias**: the `sf` alias you authenticated
2. **Falcon cloud**: US-1, US-2 or EU-1, or another `access.<cloud>.crowdstrike.com` host. The token host `api.<cloud>.crowdstrike.com` is derived from it. One cloud per org.
3. **Falcon client id and secret**: optional; leave blank to set them in Setup later. The script first lists what the API client needs: the `sgnl-access:read` scope, one client per org, and a mapping to your Enforcement Point.
4. **Profiles**: one or more, by number or name, separated by commas (for example `4,5`), from a list of profiles with active users. Choose the profiles whose users should see the permission set picker, not the one your admin account uses.
5. **Pre-login check**: optional

Then it deploys `force-app` and `sgnl-credentials`, creates the `LoginFlow_Config.Default` record with every setting filled in (see [Configuration](#configuration)), sets the client id and secret on the `NGIS_SGNL_Principal` principal, assigns `NGIS_SGNL_Login_Flow_Admin` to you, grants each chosen profile access to the flow's page, Apex classes and credential principal, and prints the Ids for this org. It then offers to run Test Connection, using the credentials saved in the org if you didn't enter any, and shows the result. Next it asks, profile by profile, whether to attach the Login Flow.

The script is safe to re-run. Existing grants and assignments are left alone; credentials are updated in place; an existing config record is kept unless you choose to overwrite its pre-login fields. To add the flow to more profiles later, run it again and choose them.

### Manual deployment

```bash
# First install (or after changing cloud): edit the two URLs in sgnl-credentials/ first if not on US-1
sf project deploy start --source-dir force-app --source-dir sgnl-credentials --target-org <org> --wait 30

# Later code-only deploys
sf project deploy start --source-dir force-app --target-org <org> --wait 30
```

Then, in Setup:

1. **Named Credentials → External Credentials → NGIS SGNL Falcon OAuth → Principals → NGIS_SGNL_Principal → Edit**: enter the Falcon client id and secret.
2. **Permission Sets**: assign `NGIS SGNL Login Flow Admin` to admins.
3. **Profiles → the flow's profile**: under **Enabled Visualforce Page Access** add `LoginFlowPermSets`; under **Enabled Apex Class Access** add `LoginFlowConfig`, `LoginFlowController` and `SgnlClient`; under **Enabled External Credential Principal Access** add `NGIS_SGNL_Falcon_OAuth - NGIS_SGNL_Principal`.
4. **Identity → Login Flows → New**: Flow Type **Visualforce Page**, page `LoginFlowPermSets`, then assign it to the profile. Do this last, after Test Connection succeeds.

---

## Configuration

Settings live on the `LoginFlow_Config.Default` record, which the bootstrap script creates with every value filled in. A blank field, or no record at all, uses the default below. The admin page shows those values as "Not set" with the default, and each field's help text in Setup gives its default.

To change a value: **Setup → Custom Metadata Types → Login Flow Config → Manage Records**, then create or edit the record named `Default`. Editing needs the **Customize Application** permission. On the admin page, **Edit in Setup** opens the record's edit page, or **Create in Setup** opens a new record when there isn't one yet.

| Field | Default | What it does |
|-------|---------|--------------|
| **Pre-Login Check Enabled** | off | Evaluate the pre-login action before showing the picker |
| **Pre-Login Action** | `login` | policy snippet action for the pre-login check |
| **Denial Message** | generic message | Shown when the pre-login check denies |
| **Denial Auto Logout Seconds** | 10 (1 to 600) | How long the denial message shows before sign-out |

The routing keys aren't configurable. They're always the running org's 15-character Id plus `_search` or `_evaluate`, so a refreshed sandbox sends its own values and can't reach production's Protected System.

### Admin page

Open **Continuous Identity Admin** from the App Launcher (requires `NGIS SGNL Login Flow Admin`). It shows the saved configuration, and the application Id path and two application Ids to enter on the NGIS Enforcement Point for this org. Its **Test Connection** button runs the login's permission set search as you and shows the raw response and a hint on failure. A **Setup Checklist** below shows whether the client credentials are set, what to enter on the NGIS Enforcement Point, the Test Connection result, and how to attach the Login Flow, with links to the Setup pages.

---

## Pre-login check

When enabled, the flow evaluates the pre-login action before the picker renders. The query's asset is the running org's 15-character Org Id, so policies can scope `login` to the org.

- **Allow**: continue to the permission set picker.
- **Deny**: fail closed. The page shows the denial message and signs the user out after the configured delay.

The check fails closed when no decision can be reached.

---

## Rollout

- Never attach the Login Flow to the profile of your only administrator until you've tested it with other users.
- Users added to the profile later need nothing extra: the flow's access is on the profile.
- Test with a non-admin user on the profile: log out, log back in, and confirm the picker appears and activation works.

---

## Running tests

```bash
sf apex run test \
  --class-names SgnlClientTest \
  --class-names LoginFlowControllerTest \
  --class-names LoginFlowConfigTest \
  --class-names LoginFlowAdminControllerTest \
  --code-coverage --result-format human --wait 10 \
  --target-org <org>
```

Or validate a deploy with tests, without committing it:

```bash
sf project deploy validate --source-dir force-app --source-dir sgnl-credentials --target-org <org> \
  --test-level RunSpecifiedTests \
  --tests SgnlClientTest --tests LoginFlowControllerTest --tests LoginFlowConfigTest --tests LoginFlowAdminControllerTest
```

---

## Troubleshooting

**The Login Flow screen never appears**
- Confirm the Login Flow is assigned to the user's profile, and the VF page is `LoginFlowPermSets`.
- Make sure the user isn't going through another Login Flow.

**Insufficient Privileges right after login**
- The user's profile doesn't have access to the `LoginFlowPermSets` page or the flow's Apex classes. This happens if the Login Flow was attached to a profile the bootstrap script didn't set up. Rerun the script for that profile, or grant the access in Setup (see [Manual deployment](#manual-deployment)), then have the user log in again.

**"Unable to load permission sets right now" on the login page, or Test Connection fails with HTTP 0**
- The callout failed before reaching the Falcon Platform. Check the client id and secret on `NGIS_SGNL_Principal`, that the token URL (`api.<cloud>`) and Named Credential URL (`access.<cloud>`) match your Falcon cloud, and that the user's profile has the `NGIS_SGNL_Principal` credential principal access (or, for Test Connection, that you have `NGIS SGNL Login Flow Admin`).

**Test Connection returns HTTP 401 or 403**
- The authorizer rejected the token. Check the Falcon API client has `sgnl-access:read` and is mapped to your SGNL provider.

**The user logs straight in with no permission set picker**
- NGIS allowed no permission set the user can activate. Check that SGNL recognizes the user (the Salesforce username must match the principal SGNL expects), that a policy allows `activate` on the sets, that the sets are session-based and assigned to the user, and that the provider hook's application Ids match the ones on the admin page. The debug log line `SGNL login flow: SGNL allowed N permission sets; M are offered.` shows which step dropped them.

**The picker is skipped even though SGNL returns permission sets**
- The flow only offers session-based permission sets assigned to the user. Check **Session Activation Required** and the user's assignments.

**Every user on the profile is denied**
- With the pre-login check on, any SGNL or credential failure denies. Turn the check off in the config record, then fix connectivity using Test Connection.

**"Your permitted access has changed" after submitting**
- NGIS denied at least one selected permission set at submit time, or an assignment was removed while the page was open. Nothing was activated. The search and the submit use the same `activate` policy, so a set that was offered and then denied means the user's access changed between page load and submit.

**"Your selection was approved but could not be activated"**
- The `SessionPermSetActivation` insert failed. Check the debug log for `SGNL login flow activate failed`. Make sure the Login Flow is on the primary login policy.

**Continuous Identity Admin is missing from App Launcher**
- Assign `NGIS SGNL Login Flow Admin`. It grants the app and tab visibility.

---

## License

MIT. See [LICENSE](LICENSE).
