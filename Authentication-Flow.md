# Authentication Flow

This guide describes what players and administrators can expect from **MaxAuth 1.2.0** on Velocity and BungeeCord networks.

**Related pages:** [MaxAuth Wiki](https://github.com/djnejk/MaxAuth_public/wiki/01-%7C-MaxAuth-Wiki) · [Account Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery) · [Data Migration](https://github.com/djnejk/MaxAuth_public/wiki/02-%7C-Data-Migration)

## What happens when a player joins?

1. MaxAuth checks whether the player already has an account.
2. Existing accounts follow their saved account settings. A purchased Java account does not silently replace an existing password account or its server UUID.
3. New Java players are checked to determine whether their nickname belongs to a premium account.
4. Premium Java access requires the player to prove ownership through the official Minecraft login process. A nickname or UUID sent by a launcher is not enough.
5. Bedrock players are recognized through verified Floodgate access. A prefix such as `.` alone does not make someone a Bedrock player.
6. Players who need to register or log in are sent to a configured login server. After successful authentication, they continue to a configured destination server.

If the login server is unavailable, the player is disconnected with an explanation rather than being sent to a protected server without logging in.

## Cracked Java players

A player whose nickname is not owned by a premium Java account can create a password account. They register using `/register` and subsequently use `/login`, unless a valid saved session applies.

Players remain protected during registration and login. Depending on the backend configuration, MaxAuth can keep them at the login spawn, restrict movement, hide players and TAB entries, display a captcha map, or temporarily hide their inventory. The original items and authentication-environment settings are restored after login.

Unusual or all-zero UUIDs reported by a launcher never make the player premium or Bedrock.

### A cracked player uses a premium-owned nickname

With the normal premium-name protection enabled, MaxAuth requires ownership of that premium account. When the client presents a different identity, it receives a MaxAuth explanation asking the player to use another nickname or contact support. No new account is created for that rejected attempt. Matching the premium UUID alone still does not bypass the official login check.

For an intentional exception, an administrator can use:

```text
/maxauth allowcrackedname <nickname>
/maxauth removecrackedname <nickname>
```

The first command allows one new cracked registration for the premium-owned nickname after checking for account conflicts. It does not turn the player into a premium account, and the player must register or log in normally. The second command removes an unused exception.

`registerPremiumUsers` and `premiumNamePolicy` control automatic premium-account handling. The available policies are `REQUIRE_ONLINE_PROOF`, `DENY` and `ALLOW_CRACKED`; see the proxy configuration guide before changing them. Already saved accounts continue to follow their existing settings.

## Premium Java players

Premium access is granted only after the current connection completes the official Minecraft account check. A profile lookup only helps select the right login process; it never signs someone in by itself.

An existing cracked player who buys Minecraft can keep their existing account and server UUID. They can still use their password account, then use `/premium` and complete the required reconnect verification to enable premium login. Follow the command prompts; simply buying Minecraft does not automatically convert an existing account.

`/cracked` returns an eligible account to password-based access. These account-setting changes do not automatically change the stored server UUID.

If Mojang services cannot be reached reliably, MaxAuth does not treat the failed lookup as proof that the nickname is available for a new cracked account.

## Bedrock players

Geyser lets Bedrock clients connect to the Java network. Floodgate verifies their Bedrock identity. Install **Floodgate 2 on the proxy** and enable MaxAuth support:

```yml
floodgateSupport:
  enabled: true
```

Keep Geyser, Floodgate and the proxy compatible with the Minecraft versions used by your players.

Floodgate on backends is optional for MaxAuth. If installed there, enable `send-floodgate-data` in the proxy Floodgate configuration and use the same Floodgate `key.pem` on those backends. Installing Floodgate only on backends is not sufficient.

### Linked Java and Bedrock accounts

Players who have linked their accounts through Floodgate can use the same MaxAuth account when switching platforms. The Xbox gamertag and Java nickname may differ.

- If a matching account already exists, it keeps its server UUID in `REAL`, `OFFLINE` and `FIXED` modes.
- If only the verified Bedrock account exists before linking, that account can be retained.
- If there is no account yet, the configured initial Java UUID mode applies to the new linked account. New unlinked Bedrock accounts use their Bedrock UUID.
- Java access still requires the official Java account check. Account linking does not permit an unrelated Java player to skip authentication.

Global linking and local linking to an existing verified Java account are supported. A purely local link to a cracked-only account without a verified Mojang identity is not supported by this linked-premium flow; contact support if your setup uses that arrangement.

### Two separate accounts already exist

MaxAuth displays an account-conflict message and a reference ID instead of automatically merging or deleting accounts. An administrator can inspect the case and select the account to keep using the [Account Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery) procedure.

Both platforms then use the selected account's server UUID and existing data. **Inventories, ranks, homes and progress belonging to a discarded account are not transferred automatically.** Back up and review those data before applying a repair.

Keep the configured Floodgate prefix for unlinked players. A Java nickname and Xbox gamertag with the same spelling can belong to different people. Removing the prefix or renaming database entries does not link accounts.

## UUID modes and existing progress

`uniqueIdsType` selects the initial server UUID for new Java accounts. Once an account exists or has been migrated, its server UUID remains stable. Changing this setting does not rewrite existing accounts.

Plugins commonly use UUIDs to identify inventories, permissions, homes and other progress. If a server UUID must be repaired, follow [Account Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery); changing an account UUID does not automatically move another plugin's data.

Imported `MIGRATED` accounts use the same password-login behavior as `CRACKED`. On their first connection through the normal cracked flow, the saved type becomes `CRACKED`.

## Server setup and updates

Install the same MaxAuth version on the proxy and every backend. Keep the same private `accessToken` in their MaxAuth configurations, configure the correct forwarding mode, and make backend ports accessible only to your proxy.

From **1.1.8**, updating to **1.2.0** does not require database conversion. Keep the existing configuration and messages; missing settings are added automatically.

From **MaxAuth BETA 0.9.x or JPremium**, use the separate [MaxAuth Migration Tool](https://github.com/djnejk/MaxAuth_public/wiki/02-%7C-Data-Migration). The plugin keeps the existing configuration folder. After completing and verifying migration, leave `storageTableName: ''` empty; a non-empty legacy value stops the proxy and displays migration instructions.

If a player sees a support reference, preserve the reference ID and inspect it on the proxy. Use [Account Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery) for the available diagnostics, repair commands and backup steps.
