# MaxAuth API

The public MaxAuth API lets other plugins inspect authentication state, observe registration/login/logout, veto authentication, and perform explicitly permitted authentication operations. It supports Velocity, BungeeCord, and Bukkit backends.

**SDK version: `1.0.1` · Java 17 or newer**

[Download MaxAuth API 1.0.1](https://github.com/djnejk/MaxAuth_public/tree/main/API%20SDK) · [MaxAuth download](https://www.spigotmc.org/resources/135024/) · [Česká dokumentace](https://github.com/djnejk/MaxAuth_public/wiki/CZ_03-%7C-MaxAuth-API)

**MaxAuth 1.2.0 includes API support and is supplied with SDK `MaxAuth-api-1.0.1.jar`.** The SDK version is independent of the plugin version; original API 1.0.0 methods and constructors remain available. Use the SDK as a development dependency, and install the full MaxAuth plugin on servers. The SDK alone does not add API support to older releases such as 1.1.8.

## Simple event hooks

Native events have direct `getPlayer()`, `getUniqueId()`, `getUsername()`, `isRegistered()`, `isLoggedIn()`, `getAccountType()` and `getAuthenticationSource()` accessors. `getSession()`/`getChange()` remain available for advanced consumers; there is no need to unwrap them for ordinary login hooks. Pre-auth events expose the same identity/state getters and the proposed authentication source, but do not require a connected player to exist yet.

```java
@com.velocitypowered.api.event.Subscribe
public void onLogin(com.djdevs.maxauth.api.event.velocity.MaxAuthLoginEvent event) {
    var player = event.getPlayer();
    var uuid = event.getUniqueId();
    boolean mojangSession = event.getAuthenticationSource() == com.djdevs.maxauth.api.AuthenticationSource.MOJANG_SESSION;
}
```

## Add the SDK to your plugin

The SDK is a compile-time dependency. **Do not install it in the server's `plugins` directory, shade it into your plugin, or relocate its classes.** The full MaxAuth plugin supplies the implementation and API classes at runtime. Its internal implementation can remain obfuscated.

Gradle, using the downloaded file:

```groovy
dependencies {
    compileOnly files('libs/MaxAuth-api-1.0.1.jar')
    // Also add your platform's API as compileOnly.
}
```

For Maven, first install the downloaded SDK into your development machine's local repository:

```text
mvn install:install-file -Dfile=MaxAuth-api-1.0.1.jar -DgroupId=com.djdevs.maxauth -DartifactId=maxauth-api -Dversion=1.0.1 -Dpackaging=jar
```

Then declare it as `provided`; the platform API must also be `provided`:

```xml
<dependency>
    <groupId>com.djdevs.maxauth</groupId>
    <artifactId>maxauth-api</artifactId>
    <version>1.0.1</version>
    <scope>provided</scope>
</dependency>
```

These coordinates describe the local SDK installation; they do not imply a public Maven repository. Your build/CI machine also needs that SDK installation or the downloaded file dependency.

Declare the runtime dependency so your plugin loads after MaxAuth:

| Platform | Dependency declaration |
| --- | --- |
| Bukkit `plugin.yml` | `depend: [MaxAuth]` |
| BungeeCord `bungee.yml` | `depends: [MaxAuth]` |
| Velocity `@Plugin` | `dependencies = {@Dependency(id = "maxauth")}` |

For an optional hook, use the platform's optional dependency mechanism and isolate all API references in a hook class loaded only when MaxAuth is installed. Calling a provider method cannot prevent `NoClassDefFoundError` when MaxAuth's API classes are absent.

## Obtain the service

Initialize the hook from Bukkit/Bungee `onEnable`, or Velocity `ProxyInitializeEvent`, after the MaxAuth dependency has initialized:

```java
import com.djdevs.maxauth.api.*;

MaxAuthApi api = MaxAuthProvider.get();
MaxAuthIntegration integration = api.registerIntegration(this);
```

Pass your actual installed plugin instance to `registerIntegration`, not a string, class, or helper object. On Velocity this is the main `@Plugin` instance. `MaxAuthProvider.optional()` and `isAvailable()` are useful when the API classes exist but MaxAuth has not initialized, or has stopped.

Bukkit also registers the service with `Bukkit.getServicesManager().load(MaxAuthApi.class)`.

Close your integration handle in your plugin's disable/shutdown handler. Close any `GuardRegistration` you no longer need. Re-registering the same plugin replaces its previous integration handle and guards. An integration should stop its own pending work during shutdown.

## Capabilities and authority

| Operation | Velocity / BungeeCord | Bukkit backend |
| --- | --- | --- |
| Online immutable snapshots | Yes, proxy-authoritative | Yes, local signed-state mirror |
| Offline account lookup | Yes, asynchronous database query | Unsupported |
| Native pre-auth/login/register/logout/state events | Yes | Yes, local backend observations |
| Asynchronous `AuthenticationGuard` | Yes | Unsupported; use the Bukkit pre-auth event |
| `denyLogin` | Revokes authentication, clears address session, disconnects | Revokes local mirror and disconnects from this backend only |
| `logout` | Revokes authentication, clears address session, disconnects | Unsupported |
| `forceAuthenticate` | Explicit opt-in; registered cracked-like accounts only | Unsupported |

Check `api.capabilities()`, `api.platform()`, `api.apiVersion()` and `api.pluginVersion()`. Unsupported mutation methods return `OperationStatus.UNSUPPORTED`; unsupported backend account lookups complete exceptionally. Backend `registerGuard` throws `UnsupportedOperationException`.

A backend cannot authorize a network login or edit the proxy database. Install a security integration on the **proxy** when it must reject every network authentication path. A backend veto prevents access to that backend; it does not remove an address session stored on the proxy.

## Query state and accounts

```java
api.getSession(playerUuid).ifPresent(session -> {
    boolean registered = session.account().registered();
    boolean authenticated = session.loggedIn();
    AccountType type = session.account().type();
    AuthenticationSource source = session.source();
});

boolean loggedInHere = api.isLoggedIn(playerUuid);
boolean registeredHere = api.isRegistered(playerUuid);
boolean authenticatedHere = api.isAuthenticated(playerUuid); // alias for isLoggedIn
boolean registeredOnline = api.isRegistered("ExamplePlayer"); // node-local; not an offline database lookup

api.findAccountByNickname("ExamplePlayer").thenAccept(account -> {
    account.ifPresent(found -> {
        // Immutable account data, including backend UUID and verified provider IDs.
    });
});
```

`getSession(UUID)` uses the player's **backend UUID**, the same UUID visible to backend plugins. Other methods are `getSession(String nickname)`, `onlineSessions()`, `findAccountByBackendUuid`, `findAccountByMojangUuid`, and `findAccountByBedrockUuid`. Nickname matching for online snapshots is case-insensitive.

`isRegistered` and `isLoggedIn` are online/node-local convenience checks: `false` can mean **unknown or absent**, not necessarily an unregistered account. Immediately after backend join, a player is `UNKNOWN` and unauthenticated until signed proxy state arrives. Use proxy account lookup for offline registration checks. An empty lookup means no matching account; an exceptional completion means lookup failed and must not be interpreted as an unregistered account.

Queries return snapshots, not live mutable profiles. Re-read the service or observe events for later changes. Do not block the server thread with `.join()`/`.get()`; use continuations and return to the appropriate platform scheduler before accessing platform objects.

| Public value | Contents |
| --- | --- |
| `AccountSnapshot` | `accountId`, `backendUuid`, `nickname`, `type`, `registered`, `mojangUuid`, `bedrockUuid` |
| `SessionSnapshot` | `reference`, `account`, `loggedIn`, `source`, `platform`, `authoritative`, `address` |
| `SessionReference` | Backend/player UUID plus a connection-specific `sessionId` |
| `AuthenticationRequest` | Current session snapshot, proposed authentication `source`, and initiating `actor` |
| `StateChange` | Nullable `previous`, `current`, and `ChangeReason` |

Account/provider IDs and addresses can be null where unavailable. A backend paired with an older proxy can report `AccountType.UNKNOWN`, source `PROXY`, and missing account/provider IDs. Prefer the same API-enabled MaxAuth release on every node. Snapshots never expose passwords, password hashes, email addresses, TOTP secrets, recovery codes, or access tokens. Treat addresses as private data.

Account types are `UNKNOWN`, `CRACKED`, `MIGRATED`, `JAVA_PREMIUM`, `FLOODGATE`, and `LINKED`. They describe an account, not proof that the current connection has authenticated. Always check `loggedIn()`.

Authentication sources are `NONE`, `PASSWORD`, `REGISTRATION`, `ADDRESS_SESSION`, `MOJANG_SESSION`, `FLOODGATE_API`, `ADMIN`, `EXTERNAL_API`, and the older-proxy fallback `PROXY`.

## Veto authentication with an asynchronous guard

This is the recommended proxy hook for account-protection integrations. Register a guard during plugin initialization, before accepting players:

```java
GuardRegistration registration = integration.registerGuard(request ->
    yourAccountProtection.check(request.session().account().accountId(), request.session().address())
        .thenApply(permitted -> permitted
            ? LoginDecision.allow()
            : LoginDecision.deny("Your account is protected. Please contact server staff."))
);
```

`yourAccountProtection.check` above represents the integration's own asynchronous service returning `CompletionStage<Boolean>`. Do not send credentials or secrets to the denial message.

Guards run after MaxAuth has validated the relevant proof/credentials and before granting connection access. Registration guards run after input/captcha validation but before saving a password registration. Guards also run for saved address sessions, verified Mojang/Floodgate logins, administrator force-login, and allowlisted external authentication. A guard's `allow()` permits MaxAuth to continue; it never makes invalid credentials valid.

Each guard receives an immutable request. Return a stage promptly; do not block inside the guard. Exceptions, null results and timeouts deny authentication and create a support reference in the proxy's `reference.log`. Denials are sticky: another guard or native listener cannot override them, and late decisions after completion are ignored. A denial also prevents retrying a different login route on the same connection. Guards and native pre-auth events may run concurrently; do not depend on their ordering.

The proxy setting `apiAuthenticationTimeoutMillis` is the total deadline, default `3000` ms, clamped to `100`–`10000` ms. Do not await API mutations from a guard: use its decision to veto. Mutations during a security check return `BUSY`.

For Mojang/Floodgate, successfully verified identity metadata and automatic account creation can be committed before a later integration veto. The veto prevents live access; it does not undo genuine provider verification. The player registration notification waits for an accepted, connected player; a denied provider handshake does not produce a connected-player registration notification.

## Native platform events

Events are under `com.djdevs.maxauth.api.event.bukkit`, `.bungee`, or `.velocity`. Import the package for your platform only.

| Event | Meaning |
| --- | --- |
| `MaxAuthPreAuthenticateEvent` | Proposed authentication; call `deny("plain text reason")` to veto |
| `MaxAuthRegisterEvent` | Committed player registration, including automatic provider registration and administrator registration of a connected player |
| `MaxAuthLoginEvent` | Successful current connection authentication |
| `MaxAuthLogoutEvent` | Previously authenticated connection lost authentication, disconnected, or stopped |
| `MaxAuthFailedLoginEvent` | Actual wrong password or second-factor rejection; `getReason()` and a unique `getFailureId()`, without credentials |
| `MaxAuthStateChangeEvent` | State notification with a `ChangeReason` |

State/login/register/logout events retain `getSession()` and `getChange()` and cannot be cancelled. Failed login exposes `getFailure()` instead of a state transition. Proxy login/logout notifications are deduplicated per connection. Automatic provider registration and login notifications wait until the actual proxy player is connected, in registration-then-login order. Offline administrator registration has no player and does not emit a player registration event. `getPlayer()` can be null for offline state notifications or events constructed through a legacy/manual constructor; connected-player login/register/failed-login callbacks receive the native player. Logout retains the original connection's player, even if a replacement connection has the same UUID. Disconnect/logout events can occur without an explicit `/logout` command. `/destroysession` removes the reusable session; it does not by itself log out the already authenticated current connection.

`MaxAuthFailedLoginEvent.getReason()` is `WRONG_PASSWORD` or `WRONG_SECOND_FACTOR`. Usage errors, already logged-in/unregistered users, address throttling, and security-policy vetoes do not pretend to be wrong credentials. These notifications never contain the password, TOTP code or stored hash. Backend failure notifications are transported inside the existing signed proxy state and deduplicated by failure ID; use the proxy for network-wide reporting and do not aggregate the same event from every node without deduplication.

Bukkit events describe local backend presence: login is observed when signed authenticated state arrives; leaving for another backend causes a local logout with `BACKEND_LEAVE`. Registration stamps are deduplicated within a backend attachment, but a new attachment can observe the same registration stamp again. Use proxy events for network-wide registration/accounting. Repeated signed-state packets can produce state-change notifications without another login/register/logout.

Bukkit example (register this listener through the Bukkit plugin manager):

```java
import com.djdevs.maxauth.api.event.bukkit.*;
import org.bukkit.event.*;

public final class MaxAuthHook implements Listener {
    @EventHandler
    public void beforeAuthentication(MaxAuthPreAuthenticateEvent event) {
        // Perform a quick local check. No database/network blocking here.
        if (event.getUsername().equalsIgnoreCase("BlockedExample")) {
            event.deny("This account is protected. Please contact server staff.");
        }
    }

    @EventHandler
    public void onLogin(MaxAuthLoginEvent event) {
        var playerUuid = event.getUniqueId();
        // Authentication was observed on this backend.
    }
}
```

Bungee listener example (register through the proxy plugin manager):

```java
@net.md_5.bungee.event.EventHandler
public void beforeAuthentication(com.djdevs.maxauth.api.event.bungee.MaxAuthPreAuthenticateEvent event) {
    event.deny("This account is protected. Please contact server staff.");
}
```

Bungee pre-auth events extend `AsyncEvent`: asynchronous listeners must call `registerIntent(yourPlugin)` **inside the handler**, then `completeIntent(yourPlugin)` exactly once in a `finally`/completion handler. MaxAuth waits only up to its configured deadline. Other Bungee notifications are ordinary events.

Velocity example (register through Velocity's event manager):

```java
@com.velocitypowered.api.event.Subscribe
public void beforeAuthentication(com.djdevs.maxauth.api.event.velocity.MaxAuthPreAuthenticateEvent event) {
    event.deny("This account is protected. Please contact server staff.");
}
```

Velocity pre-auth listeners may use the platform's `EventTask`/continuation mechanism; MaxAuth awaits event completion up to its deadline. Post-event listeners are notifications and must not be used as authentication barriers. Prefer `AuthenticationGuard` for portable asynchronous proxy checks.

Proxy callbacks/events are not guaranteed to use a main thread. Bukkit callbacks run on the thread applying backend state, normally the server thread; inspect `event.isAsynchronous()` and follow your platform's scheduler rules. Bukkit pre-auth listeners must complete their local decision before returning. `setCancelled(false)` cannot undo any pre-auth denial.

Never block inside an event callback waiting for an API mutation. Native platforms may log a listener exception and continue dispatching; native security listeners must catch their own failures and call `deny`. Use an `AuthenticationGuard` when you need MaxAuth to turn an exceptional asynchronous result into a denial automatically.

## Deny, log out, or externally authenticate

Obtain the reference from the relevant snapshot and use it for the same connection only:

```java
api.getSession(playerUuid).ifPresent(session ->
    integration.denyLogin(session.reference(), "Your account has been locked. Please contact staff.")
        .thenAccept(result -> {
            if (!result.successful()) {
                // Inspect result.status() and result.message(); log failures safely.
            }
        })
);
```

`integration.logout(reference, reason)` is proxy-only and also invalidates the reusable address session. Both proxy denial and logout revoke access and request disconnection. They return `ERROR` if storage invalidation fails, even if the player was disconnected; investigate storage before assuming a future address-session login was prevented.

`integration.forceAuthenticate(reference, reason)` is proxy-only, for an integration that has independently verified a **registered cracked-like account**. It never registers an account, replaces premium/Floodgate identity proof, changes a backend UUID, or creates a reusable address session. It applies MaxAuth's normal authentication state and configured post-authentication routing. Existing guards and native vetoes still apply.

External authentication bypasses the account's normal password/2FA requirement for that connection. The operator must explicitly allow the actual integration plugin ID/name in the **proxy** `configuration.yml`:

```yaml
apiExternalAuthenticationPlugins: [your-proxy-plugin-id]
apiAuthenticationTimeoutMillis: 3000
```

The default allowlist is empty. Use the Velocity plugin ID or the Bungee plugin name (case-insensitive), matching `integration.pluginId()`. Reload the proxy configuration or restart after changing it. Guard registration and denial do not need this allowlist. All installed plugins are trusted JVM code; this setting controls intended API use, not a sandbox against malicious plugins.

All mutations return `CompletionStage<OperationResult>`. Handle `SUCCESS`, `NOT_FOUND`, `STALE_SESSION`, `ALREADY_AUTHENTICATED`, `NOT_REGISTERED`, `NOT_ALLOWED`, `UNSUPPORTED`, `BUSY`, `DENIED`, and `ERROR`. Only `SUCCESS` makes `successful()` true. A disconnect request does not guarantee that a client has already closed its connection when the future completes.

A `SessionReference` expires on disconnect/reconnect; backend references also expire on server changes. Never reconstruct a reference from a UUID alone, retain it across connections, or retry `STALE_SESSION` using a fresh reference without redoing your security check. An integration's asynchronous decision for an old connection must never authorize a new one.

## Scope and compatibility

The API exposes state and controlled operations, not direct table access, password hashes, credential validation, UUID repair, or destructive account editing. Use administrator commands and the documented migration/recovery tools for those tasks. API consumers must handle unavailable state, exceptional futures, unknown future enum values in their own serialization, and integration shutdown.

**Developed by [DjDevs.eu](https://djdevs.eu).**
