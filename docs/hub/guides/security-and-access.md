---
title: Security and Access
description: Manage local users, roles, API tokens, service principals, joined-instance access, and OIDC sign-in for Certify Management Hub.
---

# Security and Access

:::danger

**Do not expose the Hub to the public internet.** Keep it on an internal network, behind a VPN, or restricted by firewall rules.

If you are currently using a version lower than 7.2.1 you **must upgrade immediately** or risk the default admin credentials being recreated if you delete it.

:::

## Security Areas

Under **Settings > Security**, the Hub UI exposes:

- **Users**
- **Roles**
- **API Access**
- **OpenID Connect (OIDC)**

## Security Principals

The Hub security model includes different kinds of principals, such as:

- users
- applications or services
- groups
- managed instances

These principal types separate access for people, joined instances, managed challenge clients, and ACME consumers.

## Users and Roles

Use **Users** and **Roles** for human administrators and operators.

Typical flow:

1. Create or locate the user account.
2. Assign one or more roles.
3. Confirm the user signs in and sees only the expected features.

Use narrower roles wherever possible.

### Disabling an account

In releases after v7.5.0 an administrator can disable a user or other security principal without deleting it. Edit it under **Settings > Security > Users** and turn on **Disabled**.

A disabled account can't sign in with a password or with single sign on, its API tokens are refused, and anyone already signed in with it is refused on their next action. Its roles and tokens are kept, and apply again when the account is enabled.

You can't disable the account you are signed in with, or the built-in account the Hub uses for its own instance.

### The default admin account

The default admin is created the first time the Hub starts with an empty data store. See [Installation](../installation/index.md) for its sign in and password.

- It can't be deleted (from v7.2.1). In releases after v7.5.0 you can disable it, once another administrator can sign in.
- In releases after v7.5.0 nobody can sign in with the default password. The sign in page asks for a new password first, and the default password can't be set as a new password.
- In v7.5.0 and earlier the default admin is given the Administrator role again each time the service starts. Later releases leave its roles as you set them.
- In releases after v7.5.0 the Hub only creates it when the data store was read and holds no accounts. A data store which can't be read at startup is reported in **System Status** instead.

## API Access

Use **API Access** whenever a non-interactive client needs access to the Hub.

This includes:

- joined CCM instances
- joined Agents
- managed challenge consumers
- managed ACME consumers
- scripts or automations using the API directly, including the [Hub CLI](hub-cli.md)

Recommended pattern:

- create a distinct security principal for each real consumer or consumer group
- create a token for that principal
- scope that token only to the roles it actually needs

This makes review and revocation easier.

### Viewing a token's secret

A new token's Client Secret is shown when you add it. After that the API Access list shows only the Client ID, and the secret is not included when tokens are listed through the API. To see a secret again, select **Unlock** against the token. Unlocking requires the *View Access Token Secret* permission, which administrators have, and each unlock is recorded in the Hub log.

### Changing the role scope of an existing token

Use **Edit** on an API Access entry to change its title, description and scoped roles. The issued Client ID and Client Secret are not changed, so anything already using the token keeps working and does not need to be reconfigured.

The security principal a token belongs to cannot be changed. To move API access to a different principal, remove the token and assign a new one.

A token is scoped to *role assignments*, not to roles. Removing a role from a principal and assigning it again creates a new role assignment, which leaves any token scoped to the old one granting no access.

Removing a role warns you when API tokens are scoped to it, and the Assigned Roles editor lists the tokens scoped to each assignment. Where a scope has already been lost, the API Access page says so against the token, and requests using it are denied. Use **Edit** to scope the token to the current role assignment.

## Joining Keys

By default, the Hub creates a joining API key during installation.

Use that key to join:

- *Certify Certificate Manager* instances
- *Certify Management Agent* instances

If you manage different organizations, environments, or trust zones, use a separate joining key for each.

### Adding a joining key for an environment

**Add Joining Key** is off by default. To turn it on, enable **Show Add Joining Key** under **Settings > Hub > General > Instance Connections**. The setting controls whether the option is shown on the Instances page. Keys already added keep working if you turn it off.

From **Hub Management > Instances**, select **Add Joining Key** and enter the name of the environment the key is for, such as a customer site. The Hub creates a security principal for that environment, which holds only the *Hub Managed Instance* role, and issues a key scoped to that role. The key can join the Hub and do nothing else.

The Hub URL, Client ID and Client Secret are shown when you add the key. Use them to join each instance in that environment.

Administrators can add joining keys. To let others add them without giving them administrator access, assign the **Instance Onboarding** role. That role can view managed instances and add joining keys. It cannot view, change or remove API access, so the secret is shown to them only when they add the key. An administrator can view it later under **API Access**.

Keep these points in mind:

- An instance keeps using its joining key to reconnect to the Hub, so a key cannot be used once and discarded, and should not be given an expiry shorter than the life of the instances using it.
- To disconnect an environment, remove its key under **API Access**. Its instances lose their connection the next time they need to renew it. They do not move to another key.
- **Rejoin Hub** sends an instance a new copy of the key it joined with. If that key has been removed, the rejoin is refused. An instance joined before this was recorded, and which has not connected since, is sent the Hub's default joining key.
- A separate key makes each environment easy to review and revoke, but does not on its own stop one environment's key connecting as another environment's instance. Enable **Enforce Signed Joining Checks** in Hub settings for that, which requires instances on version 7.3.0 or later.

## Managed Instance Roles

Managed instances can also receive roles beyond the basic join permission.

One important example is **Cert Consumer**, which allows a managed instance to consume certificates sourced from the Hub through an external certificate subscription.

Use managed instance roles when the instance needs access to a specific service, not just general Hub connectivity.

## Tag-Scoped Managed Instance Access

For certificate subscriptions, assign **Cert Consumer** to the managed instance and filter that role by tag.

This limits the source certificates visible to that instance.

Typical pattern:

1. Tag the Hub-managed certificates.
2. Assign **Cert Consumer** to the managed instance.
3. Scope or filter that role by the relevant tags.

This is the recommended way to expose only the intended certificates to a given subscriber.

## Domain-Scoped Role Assignments

Any assigned role can additionally be restricted to specific domains. Where tag scopes limit *which resources* a role can see, domain restrictions limit *which identifiers* it may act on.

Typical pattern:

1. Open **Users**, select the user or application, then edit their assigned roles.
2. On the role you want to restrict, choose **Edit domain restrictions**.
3. Add one or more domains, then Save.

Each entry is a **Domain Match rule**, the same rule format used by challenge configurations and Managed Challenges:

- `example.com` matches that domain exactly.
- `*.example.com` matches `example.com` and its direct subdomains (`www.example.com`), but not deeper subdomains (`a.b.example.com`).
- `**.example.com` matches `example.com` and its subdomains at any depth (`www.example.com`, `a.b.example.com`).
- Rules are case insensitive, and a single entry may hold several rules separated by `;` or `,`.

A wildcard identifier such as `*.example.com` can only be requested when a matching wildcard rule, or an any depth rule covering it (`**.example.com`), is present. Being scoped to `example.com` alone does not grant authority over all of its subdomains.

A role assignment with no domain restrictions applies to all domains. Restrictions from every role authorizing an operation are pooled, so adding a restriction to one assignment restricts the principal for that operation.

Domain restrictions are enforced for:

- managed ACME orders, and again at order finalization against the identifiers in the CSR
- managed DNS challenge requests
- certificate downloads
- the list of certificates a managed instance can subscribe to

A certificate is only offered for subscription, and only downloadable, when **every** identifier on it is permitted. A certificate carrying one out-of-scope SAN is not accessible.

An ACME client cannot widen its scope at finalization: the CSR must not request any identifier absent from the order, and the identifiers are re-checked against the account's restrictions at that point, so access narrowed after an order was placed still takes effect.

**Preview Access** shows the rules in force for any security principal - user, application, group or managed instance - and can evaluate them as the principal itself or as one of its assigned API tokens, which is narrower whenever a token is scoped to only some of the principal's role assignments. A managed instance is not shown the certificates from its own instance, since it already holds those. Managed challenges are still listed in full there, since a challenge scoped to a wider rule (`*.example.com`) remains usable for the narrower set of identifiers the principal is allowed to request.

## Managed Challenge Consumers

For managed DNS challenges, create a specific application or service principal and scope its API token to the managed challenge consumer role.

This keeps DNS challenge access separate from instance administration.

## Managed ACME Consumers

For the managed ACME service, create a dedicated principal and API token for each ACME client or service group. Where supported, expose the token as EAB credentials to the client.

This separates:

- instance joining
- managed DNS challenge usage
- ACME proxy service usage

## OIDC Sign-In

The Hub can also authenticate users through external OIDC providers.

The practical flow is:

1. Configure the provider under **OIDC**.
2. Let the user sign in once.
3. Assign Hub roles to the created account.
4. Have the user sign in again with the provider.

OIDC changes authentication, not authorization. Users still need Hub roles.

See [OIDC configuration](oidc.md) for the provider setup details.

## Security Practices

- Change default admin credentials immediately after installation. Once you have your own administrator, consider [disabling the default admin](#disabling-an-account).
- Use separate service principals for different integration purposes.
- Scope API tokens narrowly.
- Prefer named principals over shared anonymous secrets.
- Review unused tokens and old join keys regularly.
- Do not join a Hub you do not control or trust.

## Access Problems

### Nobody can sign in as an administrator

On the Hub machine, use the [Hub CLI](hub-cli.md#break-glass-administration) as a local administrator to reset a password, give a user the Administrator role, create a new administrator, or turn password sign in back on when single sign on is unavailable. The CLI does not enable a disabled account: if every administrator is disabled, create a new administrator with it, then enable the others in the UI.

### A user can sign in but sees almost nothing

They probably authenticated successfully but do not yet have the required Hub roles.

### A joined instance does not appear or cannot act correctly

Check the join token scope, instance version compatibility, and whether the instance identity was cloned from another machine.

### A managed challenge or ACME client cannot access the service

Check that:

- the principal exists
- the token is active
- the token includes the intended scoped role
- the token's scoped roles do not show **Missing role assignment** on the API Access page, which means the role was re-assigned after the token was scoped to it. Use **Edit** to re-scope the token.
- the client is using the correct Hub API URL

### A managed instance cannot see any subscribable Hub certificates

Check that:

- the managed instance has the **Cert Consumer** role
- the role scope or tag filter matches the source certificates
- the source certificates are tagged as expected

## Read Next

- [Certify Certificate Manager instances](ccm.md)
- [Certify Management Agent](agent.md)
- [Certificate subscriptions](certificate-subscriptions.md)
- [Managed Challenges](managedchallenges.md)
- [Managed ACME Service](acme-server.md)
- [OIDC configuration](oidc.md)
