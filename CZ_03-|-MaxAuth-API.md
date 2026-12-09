# MaxAuth API — česká dokumentace

Veřejné MaxAuth API umožňuje dalším pluginům zjistit stav účtu a přihlášení, sledovat registraci/přihlášení/odhlášení, odmítnout autentizaci a provádět výslovně povolené autentizační operace. Podporuje Velocity, BungeeCord i Bukkit backendy.

**Verze SDK: `1.0.1` · Java 17 nebo novější**

[Stáhnout MaxAuth API 1.0.1](https://github.com/djnejk/MaxAuth_public/tree/main/API%20SDK) · [Stáhnout MaxAuth](https://www.spigotmc.org/resources/135024/) · [English documentation](https://github.com/djnejk/MaxAuth_public/wiki/03-%7C-MaxAuth-API)

**MaxAuth 1.2.0 obsahuje podporu API a je dodáván se SDK `MaxAuth-api-1.0.1.jar`.** Verze SDK je nezávislá na verzi pluginu; původní metody a konstruktory API 1.0.0 zůstávají dostupné. SDK použijte jako závislost při vývoji a na server nainstalujte plný MaxAuth plugin. Samotné SDK nedoplní podporu API do starších vydání, například 1.1.8.

## Jednoduché event hooky

Nativní eventy mají přímé `getPlayer()`, `getUniqueId()`, `getUsername()`, `isRegistered()`, `isLoggedIn()`, `getAccountType()` a `getAuthenticationSource()`. Pro běžný hook není nutné rozbalovat `getSession()`/`getChange()`; pro pokročilé použití zůstávají zachované. Pre-auth eventy mají stejné gettery identity/stavu a navrhovaný zdroj autentizace, ale skutečný připojený hráč ještě nemusí existovat.

```java
@com.velocitypowered.api.event.Subscribe
public void onLogin(com.djdevs.maxauth.api.event.velocity.MaxAuthLoginEvent event) {
    var player = event.getPlayer();
    var uuid = event.getUniqueId();
    boolean mojangSession = event.getAuthenticationSource() == com.djdevs.maxauth.api.AuthenticationSource.MOJANG_SESSION;
}
```

## Přidání SDK do pluginu

SDK slouží jako závislost pro kompilaci. **Nevkládejte ho do serverové složky `plugins`, nepřibalujte ho do svého pluginu a nerelokujte jeho třídy.** Implementaci i API třídy za běhu poskytuje plný MaxAuth plugin. Jeho interní implementace může zůstat obfuskovaná.

Gradle se staženým souborem:

```groovy
dependencies {
    compileOnly files('libs/MaxAuth-api-1.0.1.jar')
    // API své platformy přidejte rovněž jako compileOnly.
}
```

Pro Maven nejdříve nainstalujte stažené SDK do lokálního repozitáře svého vývojového počítače:

```text
mvn install:install-file -Dfile=MaxAuth-api-1.0.1.jar -DgroupId=com.djdevs.maxauth -DartifactId=maxauth-api -Dversion=1.0.1 -Dpackaging=jar
```

Potom ho přidejte jako `provided`; stejně tak přidejte API své platformy:

```xml
<dependency>
    <groupId>com.djdevs.maxauth</groupId>
    <artifactId>maxauth-api</artifactId>
    <version>1.0.1</version>
    <scope>provided</scope>
</dependency>
```

Tyto souřadnice popisují lokálně nainstalované SDK, nikoliv veřejný Maven repozitář. Také build/CI prostředí potřebuje SDK nainstalovat nebo použít stažený soubor.

Nastavte závislost na MaxAuth, aby se váš plugin načetl až po něm:

| Platforma | Deklarace závislosti |
| --- | --- |
| Bukkit `plugin.yml` | `depend: [MaxAuth]` |
| BungeeCord `bungee.yml` | `depends: [MaxAuth]` |
| Velocity `@Plugin` | `dependencies = {@Dependency(id = "maxauth")}` |

Pro volitelnou integraci použijte volitelnou závislost dané platformy a všechny odkazy na API oddělte do hook třídy, která se načte pouze za přítomnosti MaxAuth. Volání provideru nezabrání `NoClassDefFoundError`, pokud API třídy vůbec nejsou dostupné.

## Získání služby

Integraci inicializujte v Bukkit/Bungee `onEnable` nebo ve Velocity `ProxyInitializeEvent`, po inicializaci MaxAuth:

```java
import com.djdevs.maxauth.api.*;

MaxAuthApi api = MaxAuthProvider.get();
MaxAuthIntegration integration = api.registerIntegration(this);
```

Metodě `registerIntegration` předejte skutečnou nainstalovanou instanci vlastního pluginu, nikoliv string, třídu nebo pomocný objekt. Na Velocity jde o hlavní instanci `@Plugin`. `MaxAuthProvider.optional()` a `isAvailable()` využijete, pokud API třídy existují, ale MaxAuth ještě není inicializovaný nebo už byl vypnutý.

Bukkit registruje službu také přes `Bukkit.getServicesManager().load(MaxAuthApi.class)`.

Při vypnutí svého pluginu zavřete integrační handle metodou `close()`. Zavřete také nepotřebné `GuardRegistration`. Nová registrace stejného pluginu nahradí jeho předchozí handle i guardy. Integrace má při vypnutí ukončit také vlastní rozpracované úlohy.

## Možnosti a pravomoci

| Operace | Velocity / BungeeCord | Bukkit backend |
| --- | --- | --- |
| Neměnné snapshoty online hráčů | Ano, autoritativní stav proxy | Ano, lokální stav z podepsané zprávy proxy |
| Vyhledání offline účtu | Ano, asynchronní dotaz do DB | Nepodporováno |
| Nativní pre-auth/login/register/logout/state eventy | Ano | Ano, lokální události backendu |
| Asynchronní `AuthenticationGuard` | Ano | Nepodporováno; použijte Bukkit pre-auth event |
| `denyLogin` | Zruší autentizaci, uloženou address session a odpojí hráče | Zruší lokální stav a odpojí hráče pouze z tohoto backendu |
| `logout` | Zruší autentizaci, uloženou address session a odpojí hráče | Nepodporováno |
| `forceAuthenticate` | Jen s výslovným povolením; registrované cracked účty | Nepodporováno |

Používejte `api.capabilities()`, `api.platform()`, `api.apiVersion()` a `api.pluginVersion()`. Nepodporované operace vracejí `OperationStatus.UNSUPPORTED`; nepodporované vyhledání účtu na backendu dokončí future výjimkou. Backendové `registerGuard` vyhodí `UnsupportedOperationException`.

Backend nemůže přihlásit hráče do celé sítě ani upravovat databázi proxy. Bezpečnostní integraci instalujte na **proxy**, pokud má kontrolovat všechny způsoby síťové autentizace. Backendové odmítnutí brání přístupu na daný backend, ale nemaže address session uloženou na proxy.

## Stav hráče a vyhledávání účtů

```java
api.getSession(playerUuid).ifPresent(session -> {
    boolean registered = session.account().registered();
    boolean authenticated = session.loggedIn();
    AccountType type = session.account().type();
    AuthenticationSource source = session.source();
});

boolean loggedInHere = api.isLoggedIn(playerUuid);
boolean registeredHere = api.isRegistered(playerUuid);
boolean authenticatedHere = api.isAuthenticated(playerUuid); // alias isLoggedIn
boolean registeredOnline = api.isRegistered("ExamplePlayer"); // pouze tento uzel, nikoliv offline lookup

api.findAccountByNickname("ExamplePlayer").thenAccept(account -> {
    account.ifPresent(found -> {
        // Neměnná data účtu včetně backend UUID a ověřených provider UUID.
    });
});
```

`getSession(UUID)` používá **backend UUID** hráče, tedy stejné UUID, které vidí backendové pluginy. Další metody jsou `getSession(String nickname)`, `onlineSessions()`, `findAccountByBackendUuid`, `findAccountByMojangUuid` a `findAccountByBedrockUuid`. Hledání online snapshotu podle nicku nerozlišuje velikost písmen.

`isRegistered` a `isLoggedIn` kontrolují pouze online stav daného uzlu: `false` může znamenat také **neznámý nebo nepřítomný** účet. Hned po připojení na backend je hráč `UNKNOWN` a nepřihlášený, dokud nepřijde podepsaný stav proxy. Pro ověření registrace offline účtu použijte proxy lookup. Prázdný výsledek znamená nenalezený účet; výjimka znamená selhání dotazu a nesmí být vyhodnocena jako neregistrovaný účet.

Dotazy vracejí snapshoty, nikoliv živé měnitelné profily. Pro aktuální stav proveďte nový dotaz nebo sledujte eventy. Neblokujte serverové vlákno voláním `.join()`/`.get()`; použijte pokračování a před prací s objekty platformy její správný scheduler.

| Veřejný typ | Obsah |
| --- | --- |
| `AccountSnapshot` | `accountId`, `backendUuid`, `nickname`, `type`, `registered`, `mojangUuid`, `bedrockUuid` |
| `SessionSnapshot` | `reference`, `account`, `loggedIn`, `source`, `platform`, `authoritative`, `address` |
| `SessionReference` | Backend/hráčovo UUID a `sessionId` konkrétního připojení |
| `AuthenticationRequest` | Současný snapshot, navrhovaný způsob autentizace `source` a iniciátor `actor` |
| `StateChange` | Předchozí stav `previous` (může být null), současný `current` a `ChangeReason` |

ID účtu, provider UUID a adresa mohou být null, pokud nejsou dostupné. Backend připojený ke starší proxy může hlásit `AccountType.UNKNOWN`, zdroj `PROXY` a chybějící ID účtu/providerů. Doporučujeme stejné vydání MaxAuth s API na všech uzlech. Snapshoty neposkytují hesla, hashe hesel, e-mailové adresy, TOTP tajemství, recovery kódy ani access token. S adresami zacházejte jako se soukromými daty.

Typy účtů jsou `UNKNOWN`, `CRACKED`, `MIGRATED`, `JAVA_PREMIUM`, `FLOODGATE` a `LINKED`. Typ účtu není důkazem, že je aktuální spojení autentizované. Vždy kontrolujte `loggedIn()`.

Zdroje autentizace jsou `NONE`, `PASSWORD`, `REGISTRATION`, `ADDRESS_SESSION`, `MOJANG_SESSION`, `FLOODGATE_API`, `ADMIN`, `EXTERNAL_API` a fallback starší proxy `PROXY`.

## Odmítnutí autentizace asynchronním guardem

Jde o doporučený proxy hook pro pluginy chránící účty. Guard zaregistrujte při inicializaci pluginu, před příchodem hráčů:

```java
GuardRegistration registration = integration.registerGuard(request ->
    yourAccountProtection.check(request.session().account().accountId(), request.session().address())
        .thenApply(permitted -> permitted
            ? LoginDecision.allow()
            : LoginDecision.deny("Your account is protected. Please contact server staff."))
);
```

`yourAccountProtection.check` představuje vlastní asynchronní službu integrace vracející `CompletionStage<Boolean>`. Do zprávy pro odmítnutí nevkládejte přihlašovací údaje ani tajemství.

Guard běží po ověření příslušného důkazu/přihlašovacích údajů v MaxAuth a před povolením přístupu. Registrační guard běží po validaci vstupu/captchy, před uložením heslové registrace. Kontrola probíhá také u uložené address session, ověřeného Mojang/Floodgate přihlášení, administrátorského force-login i povolené externí autentizace. `allow()` pouze dovolí MaxAuth pokračovat, nenahradí neplatné přihlašovací údaje.

Guard dostává neměnný request. Vraťte stage rychle a uvnitř guardu neblokujte. Výjimka, null výsledek nebo timeout autentizaci odmítnou a vytvoří diagnostickou referenci v proxy `reference.log`. Odmítnutí nelze přepsat jiným guardem/listenerem; opožděné změny po dokončení se ignorují. Odmítnutí také brání opakování jinou přihlašovací cestou v rámci stejného spojení. Guardy a nativní pre-auth eventy mohou běžet souběžně; nespoléhejte na jejich pořadí.

Proxy nastavení `apiAuthenticationTimeoutMillis` určuje společný časový limit, výchozí `3000` ms, v rozsahu `100`–`10000` ms. Z guardu nečekejte na mutační API operace; pro odmítnutí použijte vlastní rozhodnutí guardu. Operace při probíhající bezpečnostní kontrole vracejí `BUSY`.

U Mojang/Floodgate může být ověřený provider účet a automatická registrace uložena ještě před následným odmítnutím integrací. Odmítnutí zabrání aktuálnímu přístupu, ale nevrací zpět platné ověření providera. Hráčský registrační event počká na přijatého připojeného hráče; odmítnutý provider handshake jej nevyvolá.

## Nativní eventy platforem

Eventy jsou v balíčcích `com.djdevs.maxauth.api.event.bukkit`, `.bungee` nebo `.velocity`. Importujte pouze eventy své platformy.

| Event | Význam |
| --- | --- |
| `MaxAuthPreAuthenticateEvent` | Navrhovaná autentizace; `deny("plain text reason")` ji odmítne |
| `MaxAuthRegisterEvent` | Uložená hráčská registrace včetně automatické provider registrace a registrace připojeného hráče administrátorem |
| `MaxAuthLoginEvent` | Úspěšná autentizace aktuálního spojení |
| `MaxAuthLogoutEvent` | Přihlášené spojení ztratilo autentizaci, odpojilo se nebo se vypíná |
| `MaxAuthFailedLoginEvent` | Skutečně chybné heslo nebo 2FA; `getReason()` a jedinečné `getFailureId()`, bez přihlašovacích údajů |
| `MaxAuthStateChangeEvent` | Změna/oznámení stavu s důvodem `ChangeReason` |

State/login/register/logout eventy mají stále `getSession()` a `getChange()` a nelze je zrušit. Failed login má místo změny stavu `getFailure()`. Proxy login/logout se neopakuje pro stejné připojení. Automatická provider registrace i login počkají na skutečného připojeného hráče, v pořadí registrace a potom login. Registrace offline administrátorem nemá hráče a nevyvolává hráčský registrační event. `getPlayer()` může být null pro offline změny stavu a eventy vytvořené původním/manuálním konstruktorem; připojený login/register/failed-login dostává nativního hráče. Logout zachovává hráče původního spojení, i když už stejné UUID používá nové spojení. Odhlášení může vzniknout i bez `/logout`. `/destroysession` ruší uloženou session, nikoliv autentizaci již přihlášeného aktuálního spojení.

`MaxAuthFailedLoginEvent.getReason()` je `WRONG_PASSWORD` nebo `WRONG_SECOND_FACTOR`. Chybné použití příkazu, přihlášený/neregistrovaný účet, omezení pokusů a bezpečnostní veto se nevydávají za špatné heslo. Eventy neobsahují zadané heslo, TOTP kód ani hash. Backend dostává neúspěšné pokusy uvnitř již podepisovaného stavu proxy a odstraňuje opakování podle ID pokusu. Pro síťový reporting použijte proxy; nesčítejte stejný event z každého uzlu bez deduplikace.

Bukkit eventy popisují lokální přítomnost na backendu: login nastává po přijetí podepsaného přihlášeného stavu, přechod na jiný backend vyvolá lokální logout s `BACKEND_LEAVE`. Registrační značka se v rámci jednoho připojení na backend neopakuje, ale nové připojení ji může zaznamenat znovu. Pro síťově jednorázovou evidenci registrací použijte proxy eventy. Opakované stavové zprávy mohou vyvolat state-change event bez dalšího login/register/logout eventu.

Bukkit příklad (listener zaregistrujte přes Bukkit plugin manager):

```java
import com.djdevs.maxauth.api.event.bukkit.*;
import org.bukkit.event.*;

public final class MaxAuthHook implements Listener {
    @EventHandler
    public void beforeAuthentication(MaxAuthPreAuthenticateEvent event) {
        // Jen rychlá lokální kontrola, bez blokujících DB/síťových dotazů.
        if (event.getUsername().equalsIgnoreCase("BlockedExample")) {
            event.deny("This account is protected. Please contact server staff.");
        }
    }

    @EventHandler
    public void onLogin(MaxAuthLoginEvent event) {
        var playerUuid = event.getUniqueId();
        // Tento backend zaznamenal autentizovaného hráče.
    }
}
```

Bungee listener (zaregistrujte přes proxy plugin manager):

```java
@net.md_5.bungee.event.EventHandler
public void beforeAuthentication(com.djdevs.maxauth.api.event.bungee.MaxAuthPreAuthenticateEvent event) {
    event.deny("This account is protected. Please contact server staff.");
}
```

Bungee pre-auth event dědí z `AsyncEvent`: asynchronní listener musí zavolat `registerIntent(yourPlugin)` **uvnitř handleru** a potom právě jednou `completeIntent(yourPlugin)` ve `finally`/completion handleru. MaxAuth čeká pouze do nastaveného limitu. Ostatní Bungee eventy jsou běžná oznámení.

Velocity příklad (zaregistrujte přes Velocity event manager):

```java
@com.velocitypowered.api.event.Subscribe
public void beforeAuthentication(com.djdevs.maxauth.api.event.velocity.MaxAuthPreAuthenticateEvent event) {
    event.deny("This account is protected. Please contact server staff.");
}
```

Velocity pre-auth listener může použít `EventTask`/continuation mechanismus platformy; MaxAuth čeká na dokončení do svého limitu. Následné eventy jsou oznámení a neslouží jako bezpečnostní bariéra. Pro přenositelné asynchronní proxy kontroly je vhodnější `AuthenticationGuard`.

Proxy callbacky/eventy nemusejí běžet na hlavním vlákně. Bukkit callback běží na vlákně aplikujícím backendový stav, obvykle serverovém; respektujte `event.isAsynchronous()` a scheduler platformy. Bukkit pre-auth listener musí rozhodnout před návratem z handleru. `setCancelled(false)` nemůže zrušit předchozí odmítnutí.

Uvnitř event callbacku nikdy neblokujte čekáním na mutační API operaci. Platforma může výjimku listeneru pouze zalogovat a pokračovat; bezpečnostní nativní listener musí vlastní chybu zachytit a zavolat `deny`. Pokud má MaxAuth automaticky převést výjimku asynchronní kontroly na odmítnutí, použijte `AuthenticationGuard`.

## Odmítnutí, odhlášení a externí přihlášení

Referenci vezměte z příslušného snapshotu a použijte ji pouze pro stejné spojení:

```java
api.getSession(playerUuid).ifPresent(session ->
    integration.denyLogin(session.reference(), "Your account has been locked. Please contact staff.")
        .thenAccept(result -> {
            if (!result.successful()) {
                // Zpracujte result.status() a result.message(); bezpečně zaznamenejte chybu.
            }
        })
);
```

`integration.logout(reference, reason)` je pouze pro proxy a ruší i uloženou address session. Proxy deny i logout zruší autentizaci a požádají o odpojení. Když selže zrušení session v DB, vracejí `ERROR` i při odpojení hráče. Než se budete spoléhat na zrušenou session při příštím připojení, vyřešte chybu úložiště.

`integration.forceAuthenticate(reference, reason)` je pouze pro proxy a pro integraci, která samostatně ověřila **registrovaný cracked účet** (`CRACKED` nebo `MIGRATED`). Nikdy nevytváří/registruje účet, nenahrazuje Mojang/Floodgate proof, nemění backend UUID a nevytváří opakovaně použitelnou address session. Nastaví běžný autentizovaný stav a použije nakonfigurované přesměrování po přihlášení. Guardy i nativní odmítnutí zůstávají účinné.

Externí autentizace nahrazuje požadavek hesla/2FA pro dané spojení. Správce musí výslovně povolit skutečné ID/jméno integračního pluginu v **proxy** `configuration.yml`:

```yaml
apiExternalAuthenticationPlugins: [your-proxy-plugin-id]
apiAuthenticationTimeoutMillis: 3000
```

Výchozí seznam je prázdný. Použijte Velocity ID nebo Bungee jméno pluginu (bez rozlišení velikosti písmen), shodné s `integration.pluginId()`. Po změně reloadněte konfiguraci proxy nebo ji restartujte. Guard ani odmítnutí toto povolení nepotřebují. Serverové pluginy jsou důvěryhodný JVM kód; seznam řídí zamýšlené použití API, není sandboxem proti škodlivému pluginu.

Operace vracejí `CompletionStage<OperationResult>`. Zpracujte stavy `SUCCESS`, `NOT_FOUND`, `STALE_SESSION`, `ALREADY_AUTHENTICATED`, `NOT_REGISTERED`, `NOT_ALLOWED`, `UNSUPPORTED`, `BUSY`, `DENIED` a `ERROR`. Pouze `SUCCESS` znamená `successful() == true`. Dokončení future po žádosti o odpojení nezaručuje, že klient již uzavřel spojení.

`SessionReference` přestává platit po odpojení/reconnectu, backendová reference také při změně serveru. Nevytvářejte ji jen z UUID, nepoužívejte ji pro další připojení a neopakujte `STALE_SESSION` s novou referencí bez nového bezpečnostního ověření. Opožděné rozhodnutí pro staré spojení nesmí přihlásit nové spojení.

## Rozsah a kompatibilita

API poskytuje stav a řízené operace, nikoliv přímou manipulaci s tabulkami, hashe hesel, validaci přihlašovacích údajů, opravy UUID nebo destruktivní úpravy účtů. Pro tyto úkony použijte administrátorské příkazy a popsané migrační/recovery nástroje. Integrace musí zpracovat nedostupný stav, výjimky ve futures, případné budoucí enum hodnoty při vlastní serializaci a vypnutí integrace.

**Vyvinuto [DjDevs.eu](https://djdevs.eu).**
