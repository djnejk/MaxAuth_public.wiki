# MaxAuth Wiki

MaxAuth protects player accounts on Minecraft networks using Velocity or BungeeCord. Cracked players register and log in with a password, premium Java players can log in automatically, and Bedrock players are supported through Geyser and Floodgate.

This guide covers **MaxAuth 1.2.0**. Players remain protected during registration and login, then continue to your configured server. Existing MaxAuth BETA and JPremium users should follow the separate migration guide before updating.

**Public links:** [Download on SpigotMC](https://www.spigotmc.org/resources/135024/) · [Authentication Flow](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Flow) · [Authentication Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery) · [Data Migration](https://github.com/djnejk/MaxAuth_public/wiki/02-%7C-Data-Migration) · [Issues](https://github.com/djnejk/MaxAuth_public/issues)

MaxAuth has two parts:

- **Proxy plugin** for Velocity or BungeeCord.
- **Backend plugin** for Paper, Purpur, or Spigot servers behind the proxy.

The proxy plugin is the main authority. It decides whether a player is premium, cracked, or Bedrock, which UUID they should use, whether they are authenticated, where they should be redirected, and which profile is stored in the database.

The backend plugin protects players during authorization. It can restrict movement, interactions, chat, commands, inventory, show a captcha map, lock player time/weather, move players to an auth spawn, and verify that state updates really came from the trusted proxy.

## Table of Contents

- [What's New in 1.2.0](#whats-new-in-120)
- [Updating to 1.2.0](#updating-to-120)
- [Supported Platforms](#supported-platforms)
- [Core Concept](#core-concept)
- [Installation](#installation)
- [Proxy Configuration](#proxy-configuration)
- [Backend Configuration](#backend-configuration)
- [Player Commands](#player-commands)
- [Admin Commands](#admin-commands)
- [Permissions](#permissions)
- [Authentication Flow](#authentication-flow)
- [PlaceholderAPI and LuckPerms](#placeholderapi-and-luckperms)
- [Two-Factor Authentication](#two-factor-authentication)
- [Captcha](#captcha)
- [Limbo and Main Servers](#limbo-and-main-servers)
- [Messages](#messages)
- [Automatic File Updates](#automatic-file-updates)
- [Runtime Libraries](#runtime-libraries)
- [Database](#database)
- [Data Migration](#data-migration)
- [Backend Security](#backend-security)
- [Troubleshooting](#troubleshooting)
- [Recommended Minimal Setup](#recommended-minimal-setup)
- [Public API for developers](https://github.com/djnejk/MaxAuth_public/wiki/03-%7C-MaxAuth-API)

## What's New in 1.2.0

Compared with the public 1.1.8 release:

- Reworked Bedrock/Floodgate login and improved support for linked Java/Bedrock accounts, including different Xbox and Java names.
- Linked players can keep their existing account and server UUID in REAL, OFFLINE and FIXED modes. Administrators can review and resolve old duplicate-account conflicts.
- Built-in PlaceholderAPI placeholders and LuckPerms contexts for account type and login status.
- A public API and separate API SDK 1.0.1 for other plugin developers.
- Reference IDs, clearer account errors and optional Discord reference reports to help with support.
- Original backend ban/kick messages are preserved, with improved fallback handling.
- Paper 26.4 compatibility, including build 53-alpha.

## Updating to 1.2.0

1. Back up your MaxAuth files, database and player data.
2. Stop the network and replace MaxAuth on the proxy and every backend with the same **1.2.0 JAR**.
3. Keep your existing configuration and messages. Missing settings and message keys are added automatically.
4. Restart and check Java, Bedrock and linked-account logins before opening the network to players.

**From 1.1.8:** no database conversion is required. Existing account UUIDs are kept.

**From MaxAuth BETA 0.9.x or JPremium:** use the separate [MaxAuth Migration Tool](https://github.com/djnejk/MaxAuth_public/wiki/02-%7C-Data-Migration) first. After completing and verifying migration, leave `storageTableName: ''` empty.

**Existing separate Java/Bedrock accounts:** updating does not automatically merge or delete them. Use [Authentication Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery) to review the conflict and choose the account to keep. Inventories, ranks, homes and progress belonging to a discarded account are not transferred automatically.

## Supported Platforms

Proxy:

- Velocity
- BungeeCord

Backend:

- Paper
- Purpur
- Spigot

Paper 26.4 build 53-alpha is included in this release's compatibility checks. For Minecraft 26.4, use a proxy build that supports that Minecraft version. Waterfall and Folia have not been validated for this release.

Databases:

- SQLite
- MySQL
- MariaDB
- PostgreSQL

Java:

- Java 17+ for MaxAuth. Your server or proxy may require a newer Java version.

Optional backend plugins:

- ProtocolLib
- BungeeGuard 1.4.0 or newer (older releases have known security issues)
- PlaceholderAPI
- LuckPerms 5.4+ (optional on the backend and/or proxy)

On Paper 26.4, use a compatible PlaceholderAPI release; testing used **2.12.3**.

## Core Concept

MaxAuth works as a proxy-first authentication system.

A player connects to the proxy. The proxy detects the account type, loads or creates the player profile, and decides whether the player can go straight to a main server or must first go to a limbo server to register or log in.

Unauthenticated cracked players are sent to a limbo server. The backend plugin keeps them restricted until they authenticate. After a successful login or registration, the proxy sends the new auth state to the backend and optionally redirects the player to a main server.

For a new nickname, the Mojang resolver decides which verification path must be attempted; the lookup itself never authenticates a player. Premium access is granted only after matching online-mode proof from the current connection. Bedrock access similarly requires connection-specific Floodgate API proof. Client-provided UUIDs, UUID shapes, and nickname prefixes are never accepted as identity proof.

## Installation

### Proxy

Put the MaxAuth jar into the proxy plugins folder:

```text
velocity/plugins/
```

or:

```text
bungee/plugins/
```

On first startup, MaxAuth generates the proxy configuration. If the plugin detects that required configuration is still missing, it prints a large warning in the console and shuts the proxy down. This prevents players from joining without auth and UUID protection.

### BungeeCord setup

BungeeCord `config.yml` must contain:

```yml
online_mode: false
ip_forward: true
```

MaxAuth selects online or offline mode separately for each connection. It therefore refuses to start when Bungee is globally online or UUID forwarding is disabled. Each backend must use `online-mode=false`, enable Bungee forwarding, and accept connections only from the proxy. Use an official BungeeCord build that supports the Minecraft version of your backends. Waterfall has not been validated for this release.

Without BungeeGuard, configure the same MaxAuth `accessToken` on Bungee and every backend. MaxAuth writes the token into the backend handshake before Bungee appends the forwarded IP, stable UUID, and profile properties. With BungeeGuard 1.4.0 or newer installed on both proxy and backend, BungeeGuard owns handshake admission and MaxAuth keeps its separately signed state channel. Older BungeeGuard releases have known security issues. Startup logs which mode is active.

`log_commands: true` is supported. MaxAuth filters Bungee's own command log and removes arguments from player authentication commands and sensitive `/maxauth`/`/mauth` subcommands. Custom login aliases are included and update on `/maxauth reload`.

### Backend

Put the same jar into every backend server:

```text
plugins/
```

On first install, the backend prints a warning that the config should be configured.

### Access Token

Proxy and backend must use the same token:

```yml
accessToken: 'long-random-token'
```

The token verifies plugin-message communication between proxy and backend. Use a long, random, private value.

## Proxy Configuration

The proxy config contains the main MaxAuth settings.

Storage type:

```yml
storageType: SQLITE
```

Supported values:

- `SQLITE`
- `MYSQL`
- `MARIADB`
- `POSTGRESQL`

Database table settings:

```yml
storageTablePrefix: 'maxauth_'
storageTableName: '' # legacy detector only; leave empty
```

MySQL/MariaDB/PostgreSQL settings:

```yml
storageHost: ''
storagePort: 3306
storageDatabase: ''
storageUser: ''
storagePassword: ''
```

Connection pool:

```yml
connectionPoolSize: 10
connectionPoolIdle: 10
connectionPoolTimeout: 5000
connectionPoolLifetime: 1800000
connectionKeepAliveTime: 0
```

If the database reports `Too many connections`, lower mainly:

```yml
connectionPoolSize: 3
connectionPoolIdle: 1
```

Limbo and main servers:

```yml
limboServerNames: [limbo]
mainServerNames: [main]
```

Redirects after authorization:

```yml
afterRegisterRedirect: true
afterLoginRedirect: true
lastServerRedirection: false
allowPlayerLastServerRedirection: false
```

When redirects are enabled, login/register success messages are shown after the player reaches a main server. When disabled, the success message is shown immediately on the current server.
`lastServerRedirection` is the global switch and redirects every authenticated player to their available last server.
When the global switch is off, `allowPlayerLastServerRedirection` lets individual authenticated players opt in with `/maxauth lastserver`.

Premium account handling:

```yml
registerPremiumUsers: true
premiumNamePolicy: REQUIRE_ONLINE_PROOF
```

Java premium access is granted only after online-mode verification for the current connection. Client handshake UUIDs and failed-verification reconnects are never accepted as proof. Bedrock detection requires Floodgate API verification.

UUID mode:

```yml
uniqueIdsType: REAL
```

Supported values:

- `REAL`
- `OFFLINE`
- `FIXED`

Do not change UUID mode after players are registered unless you are intentionally migrating data.

Captcha:

```yml
verifyCaptchaCode: false
```

Captcha is enabled or disabled only on the proxy. The backend config only controls the captcha map slot.

Passwords:

```yml
confirmPassword: true
passwordHashingAlgorithm: ARGON2ID
safePasswordPattern: '[\S]{6,25}'
```

Configurable algorithms for new passwords:

- `ARGON2ID` - recommended for new installations.
- `BCRYPT` - recommended when you want a widely compatible modern hash.
- `PBKDF2_SHA256`
- `PBKDF2_SHA512`
- `SALTEDSHA512`
- `SHA256` - MaxAuth salted SHA-256, kept for compatibility with existing configs.
- `SHA512` - MaxAuth salted SHA-512, kept for compatibility with existing configs.

`SHA256` and `SHA512` are salted MaxAuth hashes. Classic unsalted SHA hashes are accepted only for migration as `CSHA256` and `CSHA512`.

Stored password hashes include the algorithm prefix, so MaxAuth can still verify older hashes after changing `passwordHashingAlgorithm`.

```yml
rehashPasswordWhenUsingDifferentAlgorithm: true
```

When enabled, MaxAuth re-hashes the player's password after a successful login if the stored hash uses a different algorithm than the current configuration. This is useful when migrating existing accounts to `ARGON2ID` or `BCRYPT`.

Migration-only algorithms accepted from the database:

- `SALTEDSHA256`
- `DOUBLE_SHA512`
- `AUTHME_SHA256`
- `AUTHME_SHA`
- `PBKDF2`
- `CSHA256`
- `CSHA512`
- `MD5VB`
- `IPB3`
- `IPB4`
- `JOOMLA`
- `MYBB`
- `PHPBB`
- `PHPFUSION`
- `SMF`
- `WBB3`
- `WBB4`
- `XFBCRYPT`
- `ROYALAUTH`
- `MD5`
- `SHA1`
- `DOUBLE_MD5`
- `DOUBLE_SHA1`
- `BCRYPT2Y`

These migration-only algorithms are accepted for verification only. They should not be used for new registrations.

Sessions:

```yml
manuallySessionTime: 720
automaticSessionTime: 10
```

Login protection:

```yml
maximumLoginTriesBeforeDisconnection: 5
addressBanDuration: 10
maximumAuthorisationTime: 90
```

Email recovery:

```yml
emailEnabled: true
mailHost: ''
mailPort: 25
mailUser: ''
mailPassword: ''
mailName: Your server name
mailEncryption: STARTTLS
mailUseTLS: true
passwordRecoverySubject: The password recovery
```

When `emailEnabled: false`, email reminder messages are not sent, and `/changeemailaddress`, `/requestpasswordrecovery`, `/confirmpasswordrecovery`, and the matching `/maxauth` admin subcommands are disabled.

`mailEncryption` controls how MaxAuth connects to the SMTP server:

- `NONE` for plain SMTP.
- `STARTTLS` for SMTP servers that upgrade the connection, commonly port `587`.
- `SSL` for implicit TLS SMTP servers, commonly port `465`.

`mailUseTLS` is kept only as a compatibility fallback for older configs. New setups should use `mailEncryption`.

Two-factor authentication:

```yml
secondFactorEnabled: true
```

When `secondFactorEnabled: false`, 2FA reminder messages are not sent, existing 2FA tokens are ignored during login, and `/requestsecondfactor`, `/activatesecondfactor`, `/deactivatesecondfactor`, and the matching `/maxauth` admin subcommands are disabled.

Discord audit webhooks:

```yml
sendDiscordWebhooks:
  - name: admin-audit
    enabled: false
    url: ''
    adminDiagnostics: true
    adminProfileViews: true
    adminProfileMutations: true
    adminAuthActions: true
    adminRecoveryActions: true
    adminSecondFactorActions: true
    adminSpawnSet: true
    adminReload: true
    successfulActions: true
    failedActions: true
```

You can define multiple webhooks and route different audit categories to different Discord channels.

## Backend Configuration

The backend config controls player restrictions and backend protection.

Access token:

```yml
accessToken: 'same-token-as-proxy'
previousAccessToken: '' # temporary old token only during a coordinated rotation
accessTokenDisabled: false
```

Only set `accessTokenDisabled: true` when the backend is protected in another way, for example by a firewall, BungeeGuard, or Velocity modern forwarding.

On BungeeCord without BungeeGuard, MaxAuth injects this token into the backend handshake before Bungee appends the forwarded address, UUID, and profile properties. If that handshake rewrite is unavailable, the login is rejected instead of allowing an unprotected backend connection.

Trusted proxy IPs:

```yml
trustedProxyIps: []
```

An empty list means the backend only checks the MaxAuth token. Exact IPs and CIDR ranges are supported, for example `['127.0.0.1', '10.0.0.0/8']`.

Captcha map:

```yml
captchaMapSlot: 5
captchaMessage: 'Your captcha is %captcha_code%'
```

`captchaMapSlot` is slot 1-9.

The default is slot `5`. The default `restrictHeadRotation: true` locks both position and view; set it to `false` to allow smooth looking around while movement remains restricted.

While registration requires a captcha, this slot is selected and locked to keep the map in the main hand. Switching slots, swapping hands, dropping the map, and inventory transfers are blocked until the captcha is no longer required, even with `restrictedInteractions: false`.

Unauthenticated-player protection:

```yml
restrictedMovement: true
restrictHeadRotation: true
restrictedInteractions: true
hideOtherPlayersFromAuthenticatingPlayers: true
hideAuthenticatingPlayersFromOtherPlayers: true
hideOtherPlayersFromAuthenticatingPlayersTabList: true
hideAuthenticatingPlayersFromOtherPlayersTabList: true
suppressJoinLeaveMessages: true
blindnessEffect: true
```

The movement lock continuously holds an unauthorized player at the configured authentication spawn, or at their backend join position when no spawn is configured. Entity and TAB visibility can be controlled independently in both directions: what authenticating players can see and how other players see them. Standard backend join and leave messages can be suppressed for every player.

Players are always protected from damage and hunger loss until authentication succeeds, including during registration and while waiting for the proxy state. This protection has no configuration switch and remains active with interaction restrictions or inventory hiding disabled. Normal damage and hunger mechanics resume after authentication.

Player time, weather, game mode, and health during authorization:

```yml
setPlayerTime: day
setPlayerWeather: clear
setPlayerGamemode: adventure
setAuthHeartLevel: 1
hidePlayerInventory: true
```

Supported time examples:

- `day`
- `noon`
- `night`
- `midnight`
- `18:15`
- `1000`

Supported weather values:

- `clear`
- `rain`
- `thunder`

Game mode values are `adventure` (default), `survival`, `creative`, and `spectator`, case-insensitive. The original game mode is restored after authentication, on disconnect, and on plugin shutdown.

`setAuthHeartLevel: 1` temporarily sets **maximum health and the displayed heart bar** to one full heart during login and registration, rather than one filled heart in a ten-heart bar. Supported values are `0.5–512` hearts (1–1024 health points); positive values outside that range are clamped, and a lower server-side attribute limit still applies. Original maximum health, current health, modifiers, HUD scaling, and absorption are restored after authentication, on disconnect, and on plugin shutdown. Healing is paused while temporary health is active. Set `0` to leave health unchanged; damage and hunger protection remain enabled.

`hidePlayerInventory: true` temporarily empties the inventory, armor slots, offhand, and cursor during authentication. A required captcha map remains available. The original items and selected hotbar slot are restored after authentication, on disconnect, or on plugin shutdown. Recovery journals also protect the original inventory across a server crash; do not delete `inventory-backups` while inventories are hidden or awaiting recovery. Set this option to `false` to keep the inventory visible.

Empty values disable the feature:

```yml
setPlayerTime: ''
setPlayerWeather: ''
setPlayerGamemode: ''
```

Spawn location:

```yml
spawnLocation: ''
```

When configured, every player is teleported there after joining that backend, whether they are registering, logging in, or already authenticated. When left empty, unauthenticated players are held at the position where they joined until authentication completes.

Set it in game with:

```text
/maxauth spawnset
```

The command is executed on the proxy, but the player must be connected to a backend server running the MaxAuth backend plugin. The backend stores the current player location including yaw and pitch.

## Player Commands

### Login and Registration

```text
/login <password>
/login <password> <code>
/register <password>
/register <password> <password>
/register <password> <captcha>
/register <password> <password> <captcha>
```

`/login <password> <code>` is used when 2FA is enabled for the account.

The `/register` format depends on:

- `confirmPassword`
- `verifyCaptchaCode`

### Sessions

```text
/startsession
/destroysession
```

`/startsession` creates a manual session. The player can then be logged in automatically on the next join from the same address.

`/destroysession` removes the session.

### Last Server Preference

```text
/maxauth lastserver
```

This authenticated-player command toggles and persists the player's own last-server redirect preference. It is available only when `allowPlayerLastServerRedirection` is enabled. A globally enabled `lastServerRedirection` remains authoritative and redirects all authenticated players regardless of their personal preference.

### Passwords

```text
/changepassword <current-password> <new-password>
/changepassword <current-password> <new-password> <new-password>
/createpassword <password>
/createpassword <password> <password>
```

The repeated-password variant depends on `confirmPassword`.

### Account

```text
/unregister <password>
/premium <password>
/cracked <password>
/confirm
```

When `riskyCommandsConfirmation` is enabled, risky actions require `/confirm`.

### Email Recovery

```text
/changeemailaddress <password> <email>
/requestpasswordrecovery <email>
/confirmpasswordrecovery <recovery-code> <password> [password]
```

Recovery works only with correctly configured SMTP settings in the proxy config. Player recovery commands are available only during the login phase, before the player logs in. This prevents already authenticated players from starting or confirming recovery from an active session.

If `confirmPassword` is enabled, `/confirmpasswordrecovery` requires the repeated password:

```text
/confirmpasswordrecovery <recovery-code> <password> <password>
```

### Two-Factor Authentication

```text
/requestsecondfactor
/activatesecondfactor <password> <code>
/deactivatesecondfactor <password> <code>
```

Flow:

1. The player logs in normally.
2. The player runs `/requestsecondfactor`.
3. MaxAuth sends a clickable QR link.
4. The player scans the QR code in a TOTP app.
5. The player activates 2FA with `/activatesecondfactor <password> <code>`.
6. Future logins use `/login <password> <code>`.

## Admin Commands

Admin commands are available under:

```text
/maxauth
/mauth
```

Basic commands:

```text
/maxauth
/maxauth help
/maxauth reload
/maxauth configcheck
/maxauth checkflow
/maxauth authaudit
/maxauth pending <list|clear <account>>
/maxauth repairuuid <account> <uuid|generate> [confirm]
/maxauth allowcrackedname <nickname>
/maxauth removecrackedname <nickname>
/maxauth testmail <email>
/maxauth spawnset
```

`/maxauth testmail <email>` sends a diagnostic recovery email using the executor's current nickname placeholder and recovery code `123456`. It reports the SMTP host, port, encryption mode, elapsed send time, and success or failure status in chat.

`authaudit` reruns the fail-closed current-schema storage integrity audit. `pending` lists or clears stale Mojang claims. `repairuuid` requires an offline account, displays a preview, checks collisions/protected accounts, and changes the stable backend UUID only with the explicit `confirm` argument. Legacy MaxAuth BETA/JPremium account conversion is performed outside the plugin with the **MaxAuth Migration Tool**; follow [Data Migration](https://github.com/djnejk/MaxAuth_public/wiki/02-%7C-Data-Migration). External permissions and playerdata must be migrated separately; follow [Authentication Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery).

`allowcrackedname` is an explicit, one-time exception for a cracked player using a nickname owned by an official Minecraft account. MaxAuth verifies the Mojang name and collision state before storing the authorization. The next first join creates a normal `CRACKED` account, consumes the authorization after saving it, and still requires registration/login. It never creates or authenticates a premium identity. `removecrackedname` removes an unused authorization.

Profile lookup and management:

```text
/maxauth viewuserprofile <nickname|uuid>
/maxauth viewuserprofiles <address>
/maxauth purgeuserprofile <nickname|uuid>
/maxauth mergepremiumuserprofile <premium-nickname|premium-uuid> <target-nickname|target-uuid>
```

Account actions:

```text
/maxauth login <nickname|uuid>
/maxauth register <nickname|uuid> <password>
/maxauth createpassword <nickname|uuid> <password>
/maxauth changepassword <nickname|uuid> <password>
/maxauth startsession <nickname|uuid>
/maxauth destroysession <nickname|uuid>
/maxauth unregister <nickname|uuid>
/maxauth premium <nickname|uuid>
/maxauth cracked <nickname|uuid>
/maxauth changeemailaddress <nickname|uuid> <email>
```

Recovery and 2FA:

```text
/maxauth requestpasswordrecovery <nickname|uuid>
/maxauth confirmpasswordrecovery <nickname|uuid> <recovery-code>
/maxauth requestsecondfactor <nickname|uuid>
/maxauth activatesecondfactor <nickname|uuid>
/maxauth deactivatesecondfactor <nickname|uuid>
```

Admin commands resolve profiles by nickname or UUID. Some commands tab-complete online player names.

## Permissions

```text
maxauth.admin
```

Allows using admin commands under `/maxauth` and `/mauth`.

```text
maxauth.command.reload
```

Allows reload through `/maxauth reload` or the reload command.

The backend plugin also uses:

```text
maxauth.admin
```

This permission defaults to OP.

## Authentication Flow

### New Cracked Player

1. The player connects to the proxy.
2. The proxy creates a cracked profile.
3. The player is sent to a limbo server.
4. The backend restricts the player according to the backend config.
5. The player uses `/register`.
6. The proxy stores the password and marks the player as logged in.
7. The backend receives the new player state.
8. The player is redirected to a main server according to config.

### Registered Cracked Player

1. The player connects.
2. The proxy loads the profile from the database.
3. If the player has a valid session, MaxAuth logs them in automatically.
4. If there is no valid session, the player is sent to limbo.
5. The player uses `/login`.
6. After success, the player is redirected to a main server.

### Premium Player

1. Mojang profile lookup discovers the expected identity but does not authenticate the client.
2. The proxy requires online-mode proof for this connection and checks the verified UUID.
3. Depending on config, the profile is created automatically only after that proof succeeds.
4. Failed or missing proof is denied; it never falls back to premium access.

### Bedrock Player

Floodgate conflicts now receive distinct messages for password-account ownership, multiple matching accounts, mismatched providers and backend UUID conflicts. Support incidents display a reference ID and are recorded in proxy `reference.log`. Staff can use console `/maxauth reference <id>` and `/maxauth floodgate inspect <id>`. Reviewed repairs use `floodgate prepare <reference-id> <target-account-id>` and `floodgate apply <plan-id> confirm`; they require ownership checks, offline accounts, private backups and deliberate external player-data conversion. Read [Authentication Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery) before using them. They are not automatic account merges during login.

Bedrock behavior depends on:

```yml
floodgateSupport:
  enabled: true
```

Install Floodgate 2 on the proxy. Geyser lets Bedrock clients connect to the Java network, and Floodgate verifies their Bedrock account. A nickname prefix alone never allows a player to skip authentication. Linked Xbox and Java names may differ.

On Velocity and BungeeCord, a verified Floodgate link uses the existing MaxAuth account and keeps its server UUID in `REAL`, `OFFLINE` and `FIXED` modes. Switching between Java and Bedrock therefore uses the same server data. If only a Bedrock account exists before linking, that account can be retained. For a new linked account, the configured initial Java UUID mode applies. New unlinked Bedrock accounts use their Bedrock UUID. Logging in through Java still requires the official Java account check.

If the link matches two existing accounts, login is blocked with a support reference until an administrator explicitly chooses the retained account using console `/maxauth floodgate prepare <reference-id> <retained-account-id>` and `/maxauth floodgate apply <plan-id> confirm`. The selected account keeps its UUID, credentials and settings; the other affected MaxAuth accounts are removed after a private backup. Their inventories, ranks, homes and progress are not merged or transferred automatically: future Java and linked Bedrock logins use the retained account's data. Read the recovery guide before applying a plan.

Keep the configured Floodgate prefix for unlinked players. A Java nickname and Xbox gamertag with the same spelling can belong to different people. Removing `.` from database nicknames does not prove ownership or link accounts. Linked players use the Java nickname supplied by verified Floodgate linking, even if the original gamertag differs.

Global linking and local linking to an existing verified Java account are supported. A purely local link to a cracked-only account without a verified Mojang identity is not supported by this linked-premium flow; contact support if your setup uses that arrangement.

Floodgate on backends is optional. If installed there, enable `send-floodgate-data` in the proxy Floodgate configuration and copy the same Floodgate `key.pem` to those backends. Installing Floodgate only on backends is not sufficient.

## PlaceholderAPI and LuckPerms

MaxAuth includes its own PlaceholderAPI expansion on Bukkit/Paper backends. Install PlaceholderAPI alongside MaxAuth and restart the backend; no eCloud expansion download is required. The expansion survives `/papi reload`. PlaceholderAPI is not installed on Velocity or BungeeCord.

| Placeholder | Result |
|---|---|
| `%maxauth_account_type%` | `UNKNOWN`, `CRACKED`, `MIGRATED`, `JAVA_PREMIUM`, `FLOODGATE` or `LINKED` |
| `%maxauth_auth_source%` | Current authentication source, such as `MOJANG_SESSION`, `FLOODGATE_API`, `PASSWORD` or `NONE` |
| `%maxauth_is_premium%` | `true` when the account has a verified Mojang identity, including linked accounts |
| `%maxauth_is_mojang%` | `true` only for a currently authenticated Java connection verified by Mojang |
| `%maxauth_is_bedrock%` | `true` only for a currently authenticated Floodgate connection |
| `%maxauth_is_cracked%` | `true` for the local `CRACKED`/`MIGRATED` account flow; this does not prove whether the person owns Minecraft |
| `%maxauth_is_linked%` | `true` for a `LINKED` account |
| `%maxauth_is_registered%` | Whether the account is registered |
| `%maxauth_is_authenticated%` | Whether the current connection is authenticated |
| `%maxauth_account_id%` | Internal account UUID |
| `%maxauth_backend_uuid%` | Stable UUID used for server player data |
| `%maxauth_mojang_uuid%` | Stored Mojang UUID, or an empty string |
| `%maxauth_bedrock_uuid%` | Stored Bedrock UUID, or an empty string |

A linked player joining through Bedrock has `is_premium=true`, `is_linked=true`, `is_bedrock=true` and `is_mojang=false`. The same account joining through Java with Mojang verification has `is_mojang=true` and `is_bedrock=false`. Admin login and address sessions do not become Mojang session proof.

Before account state is available, values are `UNKNOWN`/`NONE`, `false` or empty UUID strings. Offline accounts are not loaded by these placeholders. A third-party chat, TAB or scoreboard plugin must support PlaceholderAPI to display them; LuckPerms metadata is not itself a PlaceholderAPI rendering engine.

Test on a backend:

```text
/papi parse me %maxauth_account_type%
/papi parse me %maxauth_is_premium%
/papi parse me %maxauth_is_mojang%
```

LuckPerms integration is optional and available on Bukkit, Velocity and BungeeCord. It supplies dynamic contexts without creating groups, saving permission nodes or assigning permanent ranks. Install LuckPerms on each node where its contexts should apply, then restart. Contexts update when the MaxAuth session changes.

| LuckPerms context | Values |
|---|---|
| `maxauth:account-type` | Lowercase account type, such as `java_premium`, `cracked`, `linked`, `unknown` |
| `maxauth:auth-source` | Lowercase authentication source, such as `mojang_session`, `floodgate_api`, `password`, `none` |
| `maxauth:premium` | Same meaning as `is_premium` |
| `maxauth:mojang` | Same meaning as `is_mojang` |
| `maxauth:bedrock` | Same meaning as `is_bedrock` |
| `maxauth:cracked` | Same meaning as `is_cracked` |
| `maxauth:linked` | Same meaning as `is_linked` |
| `maxauth:registered` | `true` / `false` |
| `maxauth:authenticated` | `true` / `false` |

For example, this backend LuckPerms command makes an example permission available to authenticated Mojang Java sessions in the default group:

```text
/lp group default permission set example.premium true maxauth:authenticated=true maxauth:mojang=true
```

Use `maxauth:premium=true` instead of `maxauth:mojang=true` if linked Bedrock accounts should qualify too. When using account-type/identity contexts to grant access, also require `maxauth:authenticated=true`: stored account identity and an authenticated connection are different things. Neither placeholders nor permission contexts replace MaxAuth authentication.

## Two-Factor Authentication

2FA uses TOTP codes from apps such as Google Authenticator, Authy, or Aegis.

Enable:

```text
/requestsecondfactor
/activatesecondfactor <password> <code>
```

Disable:

```text
/deactivatesecondfactor <password> <code>
```

Login with enabled 2FA:

```text
/login <password> <code>
```

Wrong 2FA codes behave similarly to wrong passwords and count as failed login attempts.

2FA is intended for cracked/password accounts. Premium and Bedrock accounts currently do not use it.

The entire 2FA feature can be disabled with:

```yml
secondFactorEnabled: false
```

## Captcha

Captcha is enabled on the proxy:

```yml
verifyCaptchaCode: true
```

The backend config controls the map slot:

```yml
captchaMapSlot: 5
```

When captcha is enabled, a new unregistered player receives a captcha map and must use the correct register command based on the config, for example:

```text
/register <password> <captcha>
```

or:

```text
/register <password> <password> <captcha>
```

## Limbo and Main Servers

`limboServerNames` are servers for unauthenticated players:

```yml
limboServerNames: [limbo]
```

`mainServerNames` are servers for authenticated players:

```yml
mainServerNames: [main]
```

Multiple servers can be configured:

```yml
mainServerNames: [lobby, survival, skyblock]
```

Multiple entries work as fallbacks. MaxAuth tries each registered fallback at most once per connection chain. If no target can be reached and no backend supplied a rejection reason, the player is disconnected with the configurable `serverUnavailable` message instead of entering a redirect loop. If a backend supplied a ban/kick message, that original message takes priority, including when later fallbacks are unreachable. Backend messages keep their formatting; Velocity redirect notifications also include the supplied reason. This applies to ban plugins such as MaxBans without a plugin-specific hook or keyword matching.

On BungeeCord, unauthenticated players may use Bungee's automatic lobby fallback only when the target is another configured limbo server. A fallback to a main server is denied. Both initial (`CONNECTING`) and in-game (`CONNECTED`) backend kicks are handled. When no safe target remains, the player is disconnected with the original backend rejection, or `serverUnavailable` if none was supplied. A per-player ban/kick does not mark the entire backend unavailable for other players. Kick redirection still follows `disconnectRedirection`; a supplied ban message is not interpreted as permission to enter another server.

## Messages

Proxy messages are stored in:

```text
plugins/maxauth/messages.yml
```

Supported message types:

- chat
- title
- subtitle
- actionbar
- bossbar
- kickscreen

Every message key has a type comment:

```yml
loginSuccessLoggedChat: '{prefix}&8» &aYou have successfully logged in.' #type: chat
```

Prefix:

```yml
prefix: '{#55ff55}M{#55ff8e}a{#55ffc6}x{#55ffff}A{#71e3e3}u{#8ec6c6}t{#aaaaaa}h '
```

Colors:

```text
&aGreen text
{#55ff55}Hex text
```

Gradient:

```text
{#55ff55>}Text{<#55ffff}
{#55ff55>}%nickname%{<#55ffff}
```

Multi-line messages:

```yml
loginErrorTimeElapsed: #type: kickscreen
  - '{prefix}'
  - ' '
  - '&cAn authorization time elapsed!'
```

Register variants:

```yml
joinRequireRegisterTitle_1
joinRequireRegisterTitle_2
joinRequireRegisterTitle_3
joinRequireRegisterTitle_4
joinRequireRegisterSubTitle_1
joinRequireRegisterSubTitle_2
joinRequireRegisterSubTitle_3
joinRequireRegisterSubTitle_4
joinRequireRegisterChat_1
joinRequireRegisterChat_2
joinRequireRegisterChat_3
joinRequireRegisterChat_4
registerErrorUsage_1
registerErrorUsage_2
registerErrorUsage_3
registerErrorUsage_4
```

Variant order:

1. `confirmPassword=false`, `verifyCaptchaCode=false`
2. `confirmPassword=true`, `verifyCaptchaCode=false`
3. `confirmPassword=false`, `verifyCaptchaCode=true`
4. `confirmPassword=true`, `verifyCaptchaCode=true`

## Automatic File Updates

MaxAuth can automatically prepend new settings into existing files.

This applies to:

- proxy `configuration.yml`
- backend `configuration.yml`
- proxy `messages.yml`

When a new setting is added in an update, MaxAuth adds it to the top of the existing file together with comments from the default resource.

## Runtime Libraries

MaxAuth is distributed as a thin JAR. BungeeCord resolves common proxy libraries from the Maven coordinates in its plugin descriptor, while Velocity stores its common runtime set in the MaxAuth library cache. Both proxies load only the JDBC driver selected by `storageType`.

MaxAuth-managed downloads use HTTPS, pinned SHA-256 checksums, temporary `.part` files, and atomic replacement where available. Cached MaxAuth-managed artifacts are verified at startup. Changing `storageType` requires a full proxy restart; the newly selected driver is then verified or downloaded. If a required artifact cannot be downloaded, verified, or loaded, proxy startup fails closed.

The console prints a colored `[MaxAuth Libraries]` report with `CACHED`, `DOWNLOAD`, `VERIFIED`, and `LOADED` states. The first configured start needs outbound HTTPS access. See [Runtime Libraries](https://github.com/djnejk/MaxAuth_public/wiki/Runtime-Libraries) for repository details, offline preparation, and troubleshooting.

## Database

SQLite is the simplest option for testing or small servers.

For larger networks, use:

- MySQL
- MariaDB
- PostgreSQL

MySQL example:

```yml
storageType: MYSQL
storageHost: '127.0.0.1'
storagePort: 3306
storageDatabase: 'maxauth'
storageUser: 'maxauth'
storagePassword: '<database-password>'
```

On hosts with low connection limits, use a smaller pool:

```yml
connectionPoolSize: 3
connectionPoolIdle: 1
```

## Data Migration

Current MaxAuth releases do not contain an in-plugin importer for MaxAuth BETA or jPremium. Use the separate **MaxAuth Migration Tool** by following [Data Migration](https://github.com/djnejk/MaxAuth_public/wiki/02-%7C-Data-Migration) while the network is closed, first against a restored backup in staging.

The tool recognizes the standard jPremium `user_profiles` table and the MaxAuth BETA table, normally `maxauth_users`. It supports SQLite, MySQL, MariaDB, and PostgreSQL sources and destinations, and it can export a standalone SQL script. Its preview reports migrated and skipped rows, repaired invalid UUIDs, collisions, and legacy premium identities that need fresh verification.

The plugin directory is not moved or renamed. Existing configuration files remain in place and newly introduced settings are added automatically. Active storage uses `storageTablePrefix`; the default `maxauth_` creates `maxauth_accounts`, `maxauth_identities`, and `maxauth_metadata`.

The deprecated `storageTableName` setting is retained only to detect an old configuration and must be empty after migration. Any non-empty value blocks startup and stops the proxy before the database connection or new authentication schema is initialized. The console links to [Data Migration](https://github.com/djnejk/MaxAuth_public/wiki/02-%7C-Data-Migration) and tells already-migrated installations to set `storageTableName: ''`. An empty value disables legacy detection completely; MaxAuth does not search for legacy tables and never reads, imports, or modifies legacy account rows.

Accounts marked `MIGRATED` by the external tool are treated exactly as `CRACKED` for login and authorization and never grant premium or Bedrock access by themselves. The first cracked connection persists `CRACKED`; a successful provider proof persists the verified account type. Always preserve the source and a complete database backup until staging validation succeeds.

Before a production conversion, read [Authentication Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery). It contains the staging, validation, rollback, pending-claim, access-token rotation, and backend UUID repair procedures.

## Backend Security

Backend servers should not be directly reachable from the public internet.

Recommended setup:

- Allow backend access only from proxy IPs.
- Use a firewall.
- Use Velocity modern forwarding or BungeeGuard.
- Use a long random `accessToken`.
- Keep `accessTokenDisabled: false` unless you are completely sure the backend is protected another way.

If the MaxAuth proxy part fails to start correctly, the plugin shuts down the proxy. This protects the network from players entering with wrong UUIDs or unprotected auth state.

## Troubleshooting

### BungeeCord Stops During Startup

Check `online_mode: false` and `ip_forward: true` in Bungee `config.yml`. If startup reports an unsupported handshake or UUID structure, use the tested official BungeeCord build instead of continuing with unprotected UUID forwarding. A storage or access-token error is also fail-closed and must be fixed before reopening the proxy.

### BungeeCord Login Event Is Slow

MaxAuth performs database, Mojang, password-hash, e-mail, and admin-command work asynchronously. Other plugins can still make Bungee print a slow `PreLoginEvent`, `LoginEvent`, or `PostLoginEvent` warning; inspect the complete plugin list before attributing it to MaxAuth.

### Floodgate on BungeeCord

Install Floodgate on the Bungee proxy, enable Floodgate support in MaxAuth, and keep Floodgate loaded before players connect. MaxAuth runs its pre-login proof after Floodgate has supplied the correct username and UUID. Missing or inconsistent Floodgate API data is rejected; nickname prefixes and UUID shapes are never accepted as proof.

### Player Does Not See Success Message After Login/Register

Check:

```yml
afterLoginRedirect: true
afterRegisterRedirect: true
```

If redirect is enabled, the success message is shown after the player reaches a main server. If redirect is disabled, it is shown immediately on the limbo/current server.

### Captcha Appears Even Though It Should Be Disabled

Captcha is disabled on the proxy:

```yml
verifyCaptchaCode: false
```

Backend `captchaMapSlot` controls only the slot.

### Database Reports Too Many Connections

Lower the connection pool:

```yml
connectionPoolSize: 3
connectionPoolIdle: 1
```

If phpMyAdmin cannot connect either, the issue is in the database/hosting, not only in MaxAuth.

### `/maxauth spawnset` Does Not Work

The command must be executed by a player connected to a backend server running the MaxAuth backend plugin. The proxy sends the backend a request to save the current player position.

## Recommended Minimal Setup

Proxy:

```yml
storageType: MYSQL
limboServerNames: [limbo]
mainServerNames: [lobby]
afterRegisterRedirect: true
afterLoginRedirect: true
verifyCaptchaCode: false
confirmPassword: true
registerPremiumUsers: true
premiumNamePolicy: REQUIRE_ONLINE_PROOF
```

Backend:

```yml
accessToken: 'same-token-as-proxy'
previousAccessToken: '' # temporary old token only during a coordinated rotation
accessTokenDisabled: false
restrictedMovement: true
restrictHeadRotation: true
restrictedInteractions: true
hideOtherPlayersFromAuthenticatingPlayers: true
hideAuthenticatingPlayersFromOtherPlayers: true
hideOtherPlayersFromAuthenticatingPlayersTabList: true
hideAuthenticatingPlayersFromOtherPlayersTabList: true
suppressJoinLeaveMessages: true
blindnessEffect: true
setPlayerTime: day
setPlayerWeather: clear
setPlayerGamemode: adventure
setAuthHeartLevel: 1
hidePlayerInventory: true
```


## Author

MaxAuth by DjDevs.eu.
