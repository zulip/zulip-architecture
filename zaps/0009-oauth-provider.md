- ZAP PR: [zulip/zulip-architecture#9](https://github.com/zulip/zulip-architecture/pull/9)

# Summary

This proposal makes each Zulip organization an OAuth 2.0 authorization
server, so that AI apps like Claude and ChatGPT can connect to the
organization's MCP server (`/mcp`) on a member's behalf, without the
member handing over an API key.

It covers how Zulip identifies an app that asks for access, how an
organization decides which apps its members may connect, what the
tokens can do, and how access ends. The core decisions are these.

- **Server-wide apps.** Apps live in one table for the whole server.
  An app is either a regular OAuth app, registered ahead of time with a
  generated client ID, or identified by the URL of its client ID
  metadata document (CIMD), if that exact URL is on a server allowlist.
- **Per-organization approval.** Each organization approves the apps
  its members may connect. Nothing connects until an administrator
  approves it.
- **Narrow tokens.** Tokens work only at the organization's `/mcp`
  endpoint, with a single read-only scope. The REST API and uploads
  refuse them for now.

# Motivation

Members want to point AI assistants at their Zulip organization, to
search, summarize and catch up on conversations. Today the only way to
do that is to give the assistant the member's API key. An API key has
full access to the account and never expires. It can't be limited to
reading, and it can't be revoked without breaking every other tool
that uses it. Organization administrators have no say over which
assistants their members connect, and no record of it.

Zulip's MCP server ([zulip/zulip#39648][pr-mcp]) exposes read-only
tools to MCP clients. The [MCP authorization spec][mcp-auth] expects
the server to accept OAuth access tokens, and the MCP clients people
use, Claude, Claude Code and ChatGPT among others, get credentials
that way. So shipping `/mcp` needs Zulip to be an OAuth
provider ([zulip/zulip#17042][issue-oauth]).

Several decisions here are hard to change once apps are connected.
Client IDs that organizations have approved, URLs that apps have
discovered and cached, the shape of the approvals table, and the
meaning of a scope all outlive the first release.

# Background

## How an MCP client connects

1. A member adds `https://example.zulipchat.com/mcp` to their AI app
   and clicks Connect.
2. The app calls `/mcp` without a token. Zulip answers `401`, with a
   `WWW-Authenticate` header pointing to the protected resource
   metadata ([RFC 9728][rfc9728]).
3. That metadata names the authorization server. The app fetches the
   authorization server's metadata ([RFC 8414][rfc8414]) to find the
   authorize and token endpoints, and which kinds of client identity
   Zulip accepts.
4. The app sends the member's browser to `/o/authorize/` with its
   client ID. The member logs in to Zulip if needed.
5. Zulip looks up the app by its client ID. If the client ID is the
   URL of a CIMD document on the server's allowlist (see
   [below](#client-identity-and-cimd)), Zulip fetches that document,
   or uses a cached copy, to learn the app's redirect URIs. It checks
   the request's redirect URI against them, then shows a consent page.
6. Zulip redirects back to the app with a code. The app exchanges it
   at `/o/token/` for an access token and a refresh token, then calls
   `/mcp` with the access token.

![Sequence diagram of Claude connecting to a Zulip organization through its CIMD document](0009-oauth-provider/cimd-flow.svg)

## Client identity and CIMD

When an app asks for access, the server needs to know which app it is,
so it can show the member a name and send the code only to that app's
redirect URIs. Once the app has a token, the token itself is tied to
the app, so later requests don't identify the app again. There are
three common ways for an app to get a client ID.

- **Pre-registration.** Someone registers the app with the server ahead
  of time, and configures the app with the client ID it gets back.
- **Dynamic client registration** ([RFC 7591][rfc7591]). The app
  registers itself by calling a registration endpoint, and gets a new
  client ID each time.
- **Client ID metadata documents** ([IETF draft][cimd-draft], adopted
  by the [MCP spec][mcp-cimd]). The app's client ID is an HTTPS URL.
  The server fetches the JSON document at that URL to learn the app's
  name and redirect URIs. The same client ID works with every server,
  with no registration step.

Claude, Claude Code and ChatGPT each publish a CIMD document.

| App                           | Client ID                                             | Redirect URIs                                            |
| ----------------------------- | ----------------------------------------------------- | -------------------------------------------------------- |
| Claude (web, desktop, mobile) | `https://claude.ai/oauth/mcp-oauth-client-metadata`   | `https://claude.ai/api/mcp/auth_callback`                |
| Claude Code                   | `https://claude.ai/oauth/claude-code-client-metadata` | `http://localhost/callback`, `http://127.0.0.1/callback` |
| ChatGPT                       | `https://chatgpt.com/oauth/client.json`               | `https://chatgpt.com/connector_platform_oauth_redirect`  |

## Hosted and local apps

Hosted apps like Claude and ChatGPT redirect to an HTTPS URL on the
vendor's domain. Their tokens live on the vendor's servers, which call
`/mcp` directly, so the Zulip server has to be reachable from the
internet.

Local apps like Claude Code, or an MCP client running a local model,
redirect to a loopback address on the member's computer
([RFC 8252][rfc8252]), listening on whatever port the operating system
gives them. They keep their tokens on that computer,
and can reach a Zulip server on a private network.

The difference matters for security. A hosted app's redirect URI shows
which app receives the code. A loopback redirect doesn't, since any
program on the member's computer can listen on a port. See
[Security implications](#security-implications).

# Detailed design

## Scope of the first version

- Tokens work only at the organization's `/mcp` endpoint. `/api/v1/`,
  `/json/` and uploads refuse them.
- There's one scope, `mcp_read`, which covers every read-only MCP tool.
  `offline_access` is also accepted and ignored. It's an
  [OpenID Connect scope][oidc-offline-access] an app uses to ask for a
  refresh token, so it can keep acting for the user while they're away.
  Some apps ask for it, and Zulip would otherwise refuse their requests
  with `invalid_scope`. It has no effect, since every app gets a
  refresh token anyway.
- Only public clients are supported. That means the authorization code
  grant with PKCE ([RFC 7636][rfc7636], S256 only), plus refresh. There
  are no client secrets and no other grants.

Keeping tokens to `/mcp` lets the MCP integration ship before we design
scopes for the whole REST API. The scope is named `mcp_read` rather
than `read`, so that names like `read`, `write` and `api` stay free for
that later design.

## Endpoints and discovery

Each organization is its own issuer. The issuer is the organization's
URL, like `https://example.zulipchat.com`.

| Path                                        | Purpose                                                   | Spec                |
| ------------------------------------------- | --------------------------------------------------------- | ------------------- |
| `/.well-known/oauth-authorization-server`   | Authorization server metadata                             | [RFC 8414][rfc8414] |
| `/.well-known/oauth-protected-resource/mcp` | Protected resource metadata for `/mcp` ([#39648][pr-mcp]) | [RFC 9728][rfc9728] |
| `/o/authorize/`                             | Login and consent                                         | [RFC 6749][rfc6749] |
| `/o/token/`                                 | Code exchange and refresh                                 | [RFC 6749][rfc6749] |
| `/o/revoke-token/`                          | Apps revoke their own tokens                              | [RFC 7009][rfc7009] |

The authorization server metadata advertises the code flow with the
`authorization_code` and `refresh_token` grants, S256 PKCE, the `none`
token endpoint auth method, CIMD support, the revocation endpoint, and
`iss` in authorization responses ([RFC 9207][rfc9207]). It doesn't
advertise a registration endpoint.

RFC 8414 puts the metadata under the issuer's root, so it lives at the
organization's root rather than under `/o/`. Zulip Cloud's nginx
currently serves all of `/.well-known/` from static files, so these two
paths need to be passed to Django there.

Apps find the `/o/` URLs through the metadata, but they may cache them,
so we should treat them as stable once released.

## Client identity

There are two kinds of apps. Regular OAuth apps are registered with
Zulip ahead of time, and get a generated client ID. CIMD apps use the
URL of their CIMD document as their client ID, and need no
registration step.

Both kinds live in one table for the whole server, instead of a
per-organization model. A CIMD client ID is a global URL, so it can't
belong to one organization. Treating regular OAuth apps the same way
keeps one model for both, and matches how platforms like
[GitHub][github-oauth-restrictions] handle OAuth apps, where an app
exists once and each organization decides whether to allow it.

In this document, server administrators are whoever runs the Zulip
server, with shell access to edit `/etc/zulip/settings.py` and run
management commands. It's not a role in the app. On Zulip Cloud, it
means Zulip staff.

### Regular OAuth apps

A regular OAuth app is registered with a name and a list of redirect
URIs, and gets a generated client ID.

- Organization administrators register apps for their own
  organization, as agreed for the [first version][czo-admin-only] and
  in the [design discussion][czo-org-registration]. Such an app records
  which organization registered it. Only that organization's members
  can connect it, and no other organization can approve it.
- Server administrators can register apps that any organization on the
  server may approve, each deciding for itself.
- Until the registration UI exists, both kinds are registered with a
  management command.

All regular OAuth apps follow the same rules.

- Apps are public clients, with PKCE and no secret.
- Redirect URIs must be HTTPS, or HTTP on a loopback address
  (`127.0.0.1`, `[::1]` or `localhost`). Loopback redirects match on
  any port, as RFC 8252 requires for native apps.
- Client IDs are generated and can't be edited. Otherwise someone could
  register an app whose client ID is a CIMD URL, and impersonate it.

![How regular OAuth apps are registered and approved](0009-oauth-provider/regular-apps.svg)

### CIMD apps

An app can use the URL of its CIMD document as its client ID, but only
if that exact URL is on the server's allowlist.

- The allowlist is a server setting, `OAUTH_CIMD_CLIENTS`, that maps
  each allowed client ID to the name Zulip shows for the app. Zulip
  will ship Claude, Claude Code and ChatGPT by default. Setting it in
  `/etc/zulip/settings.py` replaces the whole default list, so server
  administrators can add apps or drop any of the defaults.
- Zulip fetches the document the first time any organization on the
  server gets an `/o/authorize` request with that client ID. That can
  be an organization that hasn't approved the app, since the lookup
  runs before the approval check and the app's row is shared by the
  whole server. Fetches go through the server's
  [outgoing proxy][outgoing-proxy], like Zulip's other outgoing
  requests, so private addresses are refused by default. They don't
  follow redirects, must return JSON, and have a 16 KiB size cap and a
  5 second timeout.
- The fetched document's `client_id` must equal its URL, and its
  redirect URIs follow the same rules as regular OAuth apps.
- The document is cached in the app's row for between 5 minutes and a
  day, following its cache headers. A later request with that client
  ID, at `/o/authorize` or `/o/token`, fetches it again once the cache
  has expired. After a failed fetch, Zulip waits 60 seconds before
  trying that URL again. If a refetch fails, the last good document
  stays in use.
- The name shown to members and administrators always comes from the
  allowlist, instead of the document's `client_name`.

### No dynamic client registration

Zulip doesn't offer a registration endpoint. With dynamic registration,
any program can create an app with any name. The consent page would
show names nobody has checked, and administrators would face a growing
list of one-off client IDs to approve. Every app we need for the first
version supports CIMD, and other apps can be registered as regular
OAuth apps.

The cost is that an MCP client that supports neither CIMD nor a typed-in
client ID can't connect. See [Future directions](#future-directions)
for a shared "Local app" client that would cover local tools.

## Per-organization approval

An organization's members can connect an app only if the organization
has approved it, or registered it itself. Approval is separate from
registration, so the same app can be approved in some organizations
and not others. No apps are approved by default, so enabling OAuth on
a server changes nothing for an organization until an administrator
acts.

Approvals are only for the apps shared across organizations. Those are
CIMD apps and the regular OAuth apps that server administrators
register. An app an organization registered for itself needs no
approval, since registering it was already that organization's
decision. Deleting it takes the place of withdrawing approval.

### Data model

A new table in `zerver`.

```python
class OAuthAppApproval(models.Model):
    realm = models.ForeignKey(Realm, on_delete=models.CASCADE)
    client_id = models.CharField(max_length=255)
    approved_by = models.ForeignKey(UserProfile, null=True, on_delete=models.SET_NULL)
    date_approved = models.DateTimeField(default=timezone_now)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["realm", "client_id"], name="zerver_oauthappapproval_uniq"
            ),
        ]
```

An approval is keyed on the client ID string rather than a foreign key
to django-oauth-toolkit's `Application`, for two reasons.

- A CIMD app's `Application` row is created only on the first
  `/o/authorize` request with its client ID. Administrators need to
  approve Claude before any member can connect it, so approval can't
  depend on that row existing beforehand.
- `oauth2_provider` is only in `INSTALLED_APPS` when the server enables
  OAuth, so a `zerver` model can't have a foreign key to its tables
  unconditionally.

Approving a client ID is refused unless it's on the CIMD allowlist, or
belongs to a regular OAuth app a server administrator registered. So a
typo can't create an approval for an app that isn't registered or on
the allowlist, and one organization can't approve another's app.

### Approving and withdrawing

Organization administrators approve and withdraw apps on an
organization settings page. Until that page exists, a management
command does the same.

- Approving records an audit log entry.
- Withdrawing deletes the organization's authorization codes, access
  tokens and refresh tokens for the app, and records an audit log
  entry. Members who connected the app are disconnected right away,
  instead of when their access tokens expire.
- Approving the app again doesn't reconnect anyone. Members connect
  again themselves.

## Who can connect apps

A group permission setting decides which members can connect apps at
all. Connecting an app means authorizing it on the consent page, so
the app gets an access token and a refresh token, and uses them to
call `/mcp` on the member's behalf. The
[MCP discussion][czo-mcp-group-setting] named the setting
`can_change_mcp_read_access_group`, and it defaults to members, not
guests. It's one setting for all apps, so an organization can't limit
one app to one group. The setting is part of the MCP work in
[#39648][pr-mcp], and is listed here because authorization enforces it
too.

The group is checked when a member authorizes an app, and on every
`/mcp` call, but not on refresh. So a member removed from the group
loses access right away, and gets it back without reconnecting if
they're added again.

## Authorization and consent

`/o/authorize/` validates the request before showing any login page.
If the client ID isn't a regular OAuth app or on the allowlist, or the
redirect URI isn't one of the app's, Zulip shows an error page and
doesn't redirect. So a bad request can't bounce the browser to an
arbitrary URL.

A member who isn't logged in goes through Zulip's normal login,
including SSO, with a note saying which app they're connecting. Zulip
then checks that the organization approved the app and that the member
is in the group above. If not, the member sees a page explaining that
the app isn't approved and whom to ask.

The request's `resource` ([RFC 8707][rfc8707]) must be the
organization's `/mcp` URL.

The consent page is shown every time, even if the member connected the
app before, and the nonstandard `approval_prompt=auto` doesn't skip it.
It names the app, the organization and the account, and says that the
app will be able to read everything the member can see, including
direct messages and private channels. For apps whose only redirect URIs
are loopback addresses, it also says that Zulip can't tell that app
apart from other programs on the member's computer.

Authorization codes expire after 60 seconds.

## Tokens

- Access tokens last one hour.
- Refresh tokens rotate on every use. A refresh token that goes unused
  for 90 days expires.
- Reusing a refresh token that was already rotated is treated as theft,
  and revokes every token from that sign-in ([RFC 9700][rfc9700]).
- Tokens are bound to one user and one app. In the first version,
  they're also bound to the organization's `/mcp` URL as their
  resource, so a token from one organization doesn't work at another
  organization's `/mcp`.
- Tokens are stored hashed.
- A member can hold several sign-ins for the same app at once, for
  example Claude Code on two laptops. Each sign-in has its own tokens
  and its own rotation chain, and one never affects another.

## Checks on every use

Each step checks again that the grant still holds, so a change takes
effect on the app's next request rather than when a token expires.

| Check                                                | Authorize | Code exchange | Refresh | Each `/mcp` call |
| ---------------------------------------------------- | --------- | ------------- | ------- | ---------------- |
| App is a regular OAuth app, or on the CIMD allowlist | Yes       | Yes           | Yes     | Yes              |
| Organization has approved the app, or registered it  | Yes       | Yes           | Yes     | Yes              |
| Member and organization are active                   | Yes       | Yes           | Yes     | Yes              |
| Member is in the who-can-connect group               | Yes       | No            | No      | Yes              |
| Resource is this organization's `/mcp`               | Yes       | Yes           | Yes     | Yes              |

`/mcp` validates tokens through the same OAuth validator as the token
endpoint, rather than looking them up separately, so these checks can't
drift apart.

## Ending access

- **Withdrawing approval** disconnects every member of the organization
  who connected the app, as described above.
- **Disconnecting** removes one member's tokens and codes for one app,
  across all their sign-ins. Members disconnect their own apps on a
  Connected apps settings page, and administrators can disconnect any
  member's app. Both ask for confirmation and have no undo, and both
  record an audit log entry.
- **Apps can revoke their own tokens** through `/o/revoke-token/`, for
  example when a member removes the connector.
- **Account events.** Deactivating the member or the organization, and
  changing the organization's subdomain, revoke the affected tokens and
  codes.
- **Removing an app.** Taking a client ID off the CIMD allowlist, or
  deleting a regular OAuth app, stops it in every organization that
  approved it, thanks to the checks above. Organization administrators
  can delete the apps their organization registered, and server
  administrators can delete any app. Deleting an app deletes its
  tokens. For a client ID taken off the allowlist, a management command
  deletes its tokens everywhere, so nothing comes back to life if it's
  added again later.

## Audit log

New `RealmAuditLog` event types record an organization registering or
deleting a regular OAuth app, approving and withdrawing an app, a
member connecting an app, a member or administrator disconnecting one,
and bulk revocations. Each stores the client ID in
`extra_data`. Token refreshes aren't logged, since they happen every
hour.

## Notifications

When a member connects an app, Zulip emails them, like the new login
email. The email links to the Connected apps page, so they can
disconnect the app if they didn't connect it ([mockup][czo-mockups]).
Telling members when an administrator approves an app is
[left for later][czo-approval-notice], since an administrator can just
announce it.

## Settings and rollout

- `ENABLE_ZULIP_OAUTH`, off by default, turns the feature on for a
  server. When it's off, `oauth2_provider` isn't installed, and the
  `/o/` endpoints and the authorization server metadata don't exist.
- `OAUTH_CIMD_CLIENTS` replaces the default CIMD allowlist.
- On Zulip Cloud, the feature starts with a small set of organizations
  named in a server setting. Zulip staff register, approve and
  disconnect apps with management commands, so the first rollout
  doesn't wait on the admin UI.

Approvals aren't included in organization exports for now. Regular
OAuth apps and tokens aren't either, so after an organization moves
servers, its administrators register and approve apps again, and
members reconnect.

## Library

Zulip uses [django-oauth-toolkit][dot] 3.4.2. It already supports CIMD,
RFC 8707 resources, hashed token storage, refresh token reuse
protection and the RFC 9700 hardening settings.

Two of its bugs make it refuse Claude's and ChatGPT's documents
([#1855][dot-1855], [#1857][dot-1857]). Until a release includes the
fixes, Zulip's CIMD fetcher adjusts the documents the way those fixes
do. It drops grant types Zulip doesn't support, and uses the `none`
auth method when a document offers it alongside another. We drop this
once we upgrade.

# Alternatives

- **Per-organization app lists.** Doesn't work for CIMD, whose client
  IDs are global URLs, and an app every organization wants would need
  registering again in each one.
- **Accepting any CIMD URL, or whole hosts.** Anyone could publish a
  document named "Claude" with their own redirect URI. An exact
  allowlist means the server administrator vouches for each client ID
  and its name.
- **A separate blocklist.** The allowlist and server-wide registration
  already let server administrators block an app everywhere.
- **API keys.** [#39648][pr-mcp] first used the member's API key, which
  has full write access and is hard to revoke without breaking other
  tools. An MCP-only key would add
  [another kind of credential][czo-mcp-api-keys]. Improving API keys
  ([zulip/zulip#17939][issue-api-keys]) is still worth doing
  separately.
- **A wildcard scope with REST access.** [zulip/zulip#38610][pr-38610]
  did this. It gives AI apps more access than they need, and commits us
  to scope semantics for the whole API before we've designed them.

# Security implications

## Local apps can be impersonated

A loopback redirect doesn't identify the program listening on it.
Claude Code's client ID is public, so any program on a member's
computer can start a flow with it and receive the code. Approving
Claude Code really means letting members run local tools under that
name. RFC 8252 (section 8.6) describes this, and recommends showing the
consent page every time, which Zulip does. The consent page also warns
about it for loopback-only apps.

A remote attacker can't use this, since the code lands on the member's
own computer. And a member can already give any local tool their API
key, which has more access than `mcp_read`.

## Fetching CIMD documents

Zulip only fetches exact URLs on the allowlist, through the outgoing
proxy, without following redirects, with a size cap and a timeout.
Failures back off for 60 seconds, so a broken document can't make Zulip
fetch on every request.

## Names shown to members

The consent page, login page and settings show the name from the
allowlist or the registration, instead of a name from the document.

Names of regular OAuth apps are chosen by whoever registered them. An
app an organization registers is only shown to that organization, so
one organization can't name an app "Claude" to fool members of
another.

## Stolen credentials

Access tokens last an hour and work only at one organization's `/mcp`.
Reusing a rotated refresh token revokes the whole sign-in. Tokens are
hashed at rest, so a database leak doesn't expose usable tokens. PKCE
makes a stolen authorization code useless without the app's verifier.

## What apps can read

What an app can read depends on the tools `/mcp` offers. In
[#39648][pr-mcp] those read messages (including search), channels,
topics, users and linkifiers. The token doesn't work outside `/mcp`,
so an app can't download uploaded files. MCP tools read through the
same code as the REST API, so the member's permissions apply the same
way.

The consent page describes what `mcp_read` allows, not the current
tools. It says the app can read everything the member can see,
including direct messages and private channels. That way new read
tools can be added to `/mcp` without asking members again. Tools that
write need a new scope (see [Future directions](#future-directions)).

## Servers on private networks

Hosted apps call `/mcp` from the vendor's servers, so they only work
with Zulip servers reachable from the internet. Supporting private
servers for hosted apps is out of scope. Local apps work with them.

# Future directions

- **OAuth for the REST API.** Tokens for `/api/v1/` with scopes like
  `read` and `write`, on the same URLs as API key clients
  ([agreed earlier][czo-url-namespace]).
- **Write tools.** A scope for MCP tools that send messages.
- **A registration UI** for administrators to manage their
  organization's regular OAuth apps, replacing the management command.
- **A shared "Local app" client** with only loopback redirects, which
  administrators approve once so members can connect any local tool,
  like an MCP client running a local model.
- **Skipping consent on reconnect** when the member already has a valid
  token for the app.
- **Enterprise-managed authorization** (ID-JAG with the JWT bearer
  grant), so an identity provider can connect members without each one
  clicking through consent.
- **OpenID Connect**, with Zulip as an identity provider for other apps.

# Implementation

- [zulip/zulip#40903][pr-40903]. The authorization server, CIMD
  allowlist, approvals, and the approve and withdraw actions.
- [zulip/zulip#39648][pr-mcp]. `/mcp`, its protected resource metadata
  and the group settings.
- [zulip/zulip#38610][pr-38610]. An earlier version that also accepted
  tokens on the REST API. Its REST code is kept for the later REST
  work.
- Not built yet. The Connected apps page, the organization settings
  page for approvals, and the app connected email, all designed in
  [#design > OAuth consent and connected apps][czo-design].

# Previous discussion

- [#backend > oauth url namespace][czo-url-namespace], 2026-03-25
- [#backend > Zulip as an OAuth provider][czo-backend-oauth],
  2026-07-13
- [#api design > Zulip server native MCP implementation][czo-mcp],
  2026-06-18
- [#design > OAuth consent and connected apps][czo-design], 2026-11-30

[cimd-draft]: https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/
[czo-admin-only]: https://chat.zulip.org/#narrow/channel/3-backend/topic/Zulip.20as.20an.20OAuth.20provider/near/2506992
[czo-approval-notice]: https://chat.zulip.org/#narrow/channel/101-design/topic/OAuth.20consent.20and.20connected.20apps/near/2567502
[czo-backend-oauth]: https://chat.zulip.org/#narrow/channel/3-backend/topic/Zulip.20as.20an.20OAuth.20provider/near/2494556
[czo-design]: https://chat.zulip.org/#narrow/channel/101-design/topic/OAuth.20consent.20and.20connected.20apps/near/2562401
[czo-mcp]: https://chat.zulip.org/#narrow/channel/378-api-design/topic/Zulip.20server.20native.20MCP.20implementation/near/2481447
[czo-mcp-api-keys]: https://chat.zulip.org/#narrow/channel/378-api-design/topic/Zulip.20server.20native.20MCP.20implementation/near/2489824
[czo-mcp-group-setting]: https://chat.zulip.org/#narrow/channel/378-api-design/topic/Zulip.20server.20native.20MCP.20implementation/near/2564430
[czo-mockups]: https://chat.zulip.org/#narrow/channel/101-design/topic/OAuth.20consent.20and.20connected.20apps/near/2567501
[czo-org-registration]: https://chat.zulip.org/#narrow/channel/101-design/topic/OAuth.20consent.20and.20connected.20apps/near/2566338
[czo-url-namespace]: https://chat.zulip.org/#narrow/channel/3-backend/topic/oauth.20url.20namespace/near/2419706
[dot]: https://github.com/django-oauth/django-oauth-toolkit
[dot-1855]: https://github.com/django-oauth/django-oauth-toolkit/issues/1855
[dot-1857]: https://github.com/django-oauth/django-oauth-toolkit/issues/1857
[github-oauth-restrictions]: https://docs.github.com/en/organizations/managing-oauth-access-to-your-organizations-data/about-oauth-app-access-restrictions
[issue-api-keys]: https://github.com/zulip/zulip/issues/17939
[issue-oauth]: https://github.com/zulip/zulip/issues/17042
[mcp-auth]: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
[mcp-cimd]: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration#client-id-metadata-documents
[oidc-offline-access]: https://openid.net/specs/openid-connect-core-1_0.html#OfflineAccess
[outgoing-proxy]: https://zulip.readthedocs.io/en/latest/production/deployment.html#customizing-the-outgoing-http-proxy
[pr-38610]: https://github.com/zulip/zulip/pull/38610
[pr-40903]: https://github.com/zulip/zulip/pull/40903
[pr-mcp]: https://github.com/zulip/zulip/pull/39648
[rfc6749]: https://www.rfc-editor.org/rfc/rfc6749
[rfc7009]: https://www.rfc-editor.org/rfc/rfc7009
[rfc7591]: https://www.rfc-editor.org/rfc/rfc7591
[rfc7636]: https://www.rfc-editor.org/rfc/rfc7636
[rfc8252]: https://www.rfc-editor.org/rfc/rfc8252
[rfc8414]: https://www.rfc-editor.org/rfc/rfc8414
[rfc8707]: https://www.rfc-editor.org/rfc/rfc8707
[rfc9207]: https://www.rfc-editor.org/rfc/rfc9207
[rfc9700]: https://www.rfc-editor.org/rfc/rfc9700
[rfc9728]: https://www.rfc-editor.org/rfc/rfc9728
