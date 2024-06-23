- **Authentication and Identity in Open Diffusion systems**
- Current Decision: **Google Authentication and Identity would be used**
- Decision On: 23/JUN/2024
- [Discussion Thread](https://discord.com/channels/1251884204816597093/1254310798151647262)

## Considerations

### Option 1 - Use a Identity Provider Component

An internal Identity Provider for Open Diffusion Project should be used. (Not evaluated, but self-hosted OSS options are available: [Keycloak](
https://github.com/keycloak/keycloak), [Authentik](https://github.com/goauthentik/authentik), [Ory Kratos](https://github.com/ory/kratos)).

This will allow Open Diffusion to consolidate identities into its internal identity and allow for it to be decoupled from which every (supported) authentication mechanisms the user may use.  It would also insulate us from changes that Google or Discord or others may make in their policies. It would also serve as a common reference across the different services provided by Open Diffusion Systems.

### Option 2 - Google Authentication and Identity would be used

- We do not need Yet Another Authentication System
- We should use one of the two - Google, Discord, or GitHub. Google covers 90% of the users.
- We should go with a simple approach as this is a volunteer project. As setting up the non-profit may take 
- We should reconsider when there are more than two websites and/or services offered by Open Diffusion Project.

## Decision

The `#infra` team with majority consensus has chosen to go for Option 2 - **Google Authentication and Identity would be used**.

We would reconsider and evaluate when there is a need for common user Identity across multiple services.

## Terminologies and Concepts

> [!NOTE]
>
> `TODO` - replace below with link-outs to other resources which explain the terms

Just putting some terminology here. (I will copy into the Wiki were we will put this in a `#infra` design register).

With respect to this topic, there are two concepts that generally are taken together.

- An 'Identity' which a person/party has.
- An 'Authentication' which is a process that proves the person/party has that identity.

[Google](https://developers.google.com/identity/sign-in/web/sign-in), [Discord](https://discord.com/developers/docs/topics/oauth2), [GitHub](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps), [HuggingFace](https://huggingface.co/docs/hub/oauth) - the accounts that people have here are their identities stored on those respective services. Most of then provide Authentication process via the OAuth protocols. Other organizations can use the Authentication process.

Generally however, for any non-trivial use case, there is an additional concept that the Identity gets used with.

- An 'Authorization' is what the person/party who has been identified can do on a particular service.

Regardless of what Identity and Authentication process is used in an organization's service/system/website, it will have to have some solution for the Authorization to allow/disallow the user with a particular Identity to perform an action/activity.

A person/party can have more than one Identity external to the organization (Google, Discord, etc), but what matters is what that Identity is tied to in an organization's Authorization.

Thus, in an ideal world, we would want the Organization's service to "consolidate" external Identities of a single person, to a single internal Identity. This will allow authorization rules to be defined against that reference of internal Identity, and provide the freedom for the user to use any of the other allowed Authentication mechanisms.