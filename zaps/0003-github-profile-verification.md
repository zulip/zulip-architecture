
# Summary

Communities want to verify that a Zulip user's Github profile is their actual profile. This design proposes a way to add verification to profile fields, Github being the first (and possibly only).


# Motivation

The current system uses a user entered name, no verification is done, so a Zulip user can impersonate another user using their Github profile. This was requested by the Rust Foundation, but is likely useful to other public realms (including Zulip).

Github profiles can be used in @-mentions and other searches, so impersonation is a legitimate concern, especially in larger open source communities.


# Detailed Design


## Logical Design

Not all communities need to verify user profiles, so this will be a realm-level per-profile option (defaulting to false) (verification only available on specified profiles, Github is the only one for now).

Once verification is enabled, all unverified profiles are hidden from other users (user card, etc) and shouldn't be suggested by @-mentions, integration mentions or other searches. (ugh) This means removing them from:

-   the users and register API responses (`get_custom_profile_field_values`)
-   the live-update event sent when a profile changes
-   the integration lookup (`guess_zulip_user_from_external_account`)

-   *Question: should we show a "verified" badge?*

Users can always see their own Github profile on their profile page, verified or not. If unverified, a "`verify`" button is shown. Once verified a user can revoke their verification, which removes their Github profile information (username, id, verified\_at)

A user can verify their own profile via OAuth authentication to Github. Because username/user-ids are public information in Github, we can store the user id and later query Github to see if the username has changed.

If a user has an existing Github OAuth connection we can reuse it to verify their Github profile, no re-auth required.

-   *Question: Should users be able to request a username refresh?* - maybe just disconnect and reconnect


## Zulip/zerver Changes

We can start the building blocks for generic Profile Field verification in the event that we want to extend verification to other profile fields in the future.

Model it after `OAuthVideoCallProvider` where each profile defines:

-   authorize, token and user-info URLs
-   an OAuth scope
-   its credentials
-   a function that returns `external_id, username` from the user-info response.

Callback routes are modeled after the existing auth routes but with `verify` at the end (`/complete/<profile-name>/verify`). Ex. `/complete/github/verify/`.

-   *Note: this doesn't require Github login to be enabled on the realm.*

Add a flag to `realm_default_external_accounts` to mark which external accounts can support verification.

Reuse existing Github login app (`SOCIAL_AUTH_GITHUB_KEY`).

Add a new action function (`do_verify_external_account()`) that updates the custom profile field values.

-   *Note: this means a user can login to Zulip with a different account from their verified Github profile*


## Database Changes

Add a `requires_verification` boolean column on `zerver_customprofilefield`, this can be toggled on/off by a realm admin.

Add a `verified_external_id` (`text`) and `verified_at` (`timestamp`) columns to `zerver_customprofilefieldvalue`. The external id column is text so we can handle string UUIDs. These fields are not editable by the user. Add a unique index for `field, verified_external_id` so multiple user's can't have the same Github user-id in a given realm.


## Mobile App

-   *Question: If we show verified badges, should they be shown on mobile?*
-   *Question: Do we need to support profile verification from mobile app?*
    -   A: Yes if not difficult
-   *Question: If we hide unverified profiles, should we hide them on mobile?* - A: Yes, but should happen automatically via API calls


# Alternatives

Instead of building a generic profile verification, we could only build it for Github. It doesn't save us much work though.

We could only support manual verification and rely on the admins to set verified. This creates more work for admins, but is easier for us to implement.

We could auto-fill/auto-verify Github profiles (via `ExternalAuthID`) if user's log in with their Github account. Maybe only verify if the user has entered their profile?


# Previous Discussion

-   [Github Verification (CZO)](https://chat.zulip.org/#narrow/channel/101-design/topic/GitHub.20verification/with/2563467)

