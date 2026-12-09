# MaxAuth Wiki

MaxAuth chrání hráčské účty na Minecraft sítích používajících Velocity nebo BungeeCord. Cracked hráči se registrují a přihlašují heslem, premium Java hráči se mohou přihlašovat automaticky a Bedrock hráči se připojují přes Geyser a Floodgate.

Tento průvodce popisuje **MaxAuth 1.2.0**. Během registrace a přihlášení zůstává hráč chráněný a po přihlášení pokračuje na nastavený server. Pro přechod ze starého MaxAuth BETA nebo JPremium použij samostatný migrační nástroj podle průvodce migrací.

**Veřejné odkazy:** [Stažení na SpigotMC](https://www.spigotmc.org/resources/135024/) · [Authentication Flow](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Flow) · [Authentication Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery) · [Migrace dat](https://github.com/djnejk/MaxAuth_public/wiki/CZ_02-%7C-Migrace-dat) · [Issues](https://github.com/djnejk/MaxAuth_public/issues)

Plugin se skládá ze dvou částí:

- **Proxy plugin** pro Velocity nebo BungeeCord.
- **Backend plugin** pro Paper, Purpur nebo Spigot servery za proxy.

Proxy část je hlavní. Rozhoduje, jestli je hráč premium, cracked nebo Bedrock, jaké má UUID, jestli je přihlášený, kam se má přesměrovat a jaký profil se uloží do databáze.

Backend část chrání hráče během autorizace. Umí blokovat pohyb, interakce, chat, příkazy, inventory, zobrazovat captcha mapu, držet hráči čas/počasí a ověřovat, že hráč přišel přes správnou proxy.

## Obsah

- [Novinky v 1.2.0](#novinky-v-120)
- [Aktualizace na 1.2.0](#aktualizace-na-120)
- [Podporované platformy](#podporované-platformy)
- [Základní princip](#základní-princip)
- [Instalace](#instalace)
- [Proxy konfigurace](#proxy-konfigurace)
- [Backend konfigurace](#backend-konfigurace)
- [Příkazy pro hráče](#příkazy-pro-hráče)
- [Admin příkazy](#admin-příkazy)
- [Permise](#permise)
- [Autentizační flow](#autentizační-flow)
- [PlaceholderAPI a LuckPerms](#placeholderapi-a-luckperms)
- [Dvoufázové ověření](#dvoufázové-ověření)
- [Captcha](#captcha)
- [Limbo a main servery](#limbo-a-main-servery)
- [Messages](#messages)
- [Runtime knihovny](#runtime-knihovny)
- [Databáze](#databáze)
- [Migrace dat](#migrace-dat)
- [Bezpečnost backendu](#bezpečnost-backendu)
- [Časté problémy](#časté-problémy)
- [Veřejné API pro vývojáře](https://github.com/djnejk/MaxAuth_public/wiki/CZ_03-%7C-MaxAuth-API)

## Novinky v 1.2.0

Změny oproti veřejně vydané 1.1.8:

- Přepracované připojování Bedrock/Floodgate hráčů a lepší podpora propojených Java/Bedrock účtů, i když se Xbox gamertag liší od Java nicku.
- Propojení hráči mohou používat stávající účet a zachovat jeho serverové UUID v režimech REAL, OFFLINE a FIXED. Staré konflikty dvou účtů může správce zkontrolovat a vyřešit.
- Vestavěné PlaceholderAPI placeholdery a LuckPerms kontexty pro typ účtu a stav přihlášení.
- Veřejné API a samostatné API SDK 1.0.1 pro vývojáře dalších pluginů.
- Referenční ID, srozumitelnější chyby účtů a volitelné odesílání referenčních hlášení na Discord pro snazší podporu.
- Zachování původních ban/kick zpráv backendu a lepší přesměrování na náhradní servery.
- Kompatibilita s Paper 26.4, včetně buildu 53-alpha.

## Aktualizace na 1.2.0

1. Zálohuj soubory MaxAuth, databázi a hráčská data.
2. Vypni síť a nahraď MaxAuth na proxy i všech backendech stejným **JARem 1.2.0**.
3. Stávající konfiguraci a zprávy ponech. Chybějící nastavení a klíče zpráv se doplní automaticky.
4. Restartuj síť a před otevřením pro hráče ověř Java, Bedrock i propojené účty.

**Z verze 1.1.8:** databázi není potřeba převádět. Existující UUID účtů zůstávají zachovaná.

**Z MaxAuth BETA 0.9.x nebo JPremium:** nejprve použij samostatný [MaxAuth Migration Tool](https://github.com/djnejk/MaxAuth_public/wiki/CZ_02-%7C-Migrace-dat). Po dokončení a ověření migrace ponech `storageTableName: ''` prázdné.

**Existující oddělené Java/Bedrock účty:** aktualizace je automaticky nesloučí ani nesmaže. Podle [Authentication Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery) zkontroluj konflikt a vyber účet, který má zůstat. Inventáře, ranky, homes ani postup druhého účtu se automaticky nepřevádějí.

## Podporované platformy

Proxy:

- Velocity
- BungeeCord

Backend:

- Paper
- Purpur
- Spigot

Součástí kontrol tohoto vydání je Paper 26.4 build 53-alpha. Pro Minecraft 26.4 použij proxy build, který tuto verzi Minecraftu podporuje. Waterfall a Folia zatím nejsou pro toto vydání ověřené.

Databáze:

- SQLite
- MySQL
- MariaDB
- PostgreSQL

Java:

- Java 17+ pro MaxAuth. Samotný server nebo proxy mohou vyžadovat novější Javu.

Volitelné backend pluginy:

- ProtocolLib
- BungeeGuard 1.4.0 nebo novější (starší vydání mají známé bezpečnostní chyby)
- PlaceholderAPI
- LuckPerms 5.4+ (volitelně na backendu i proxy)

Na Paperu 26.4 použij kompatibilní vydání PlaceholderAPI; ověřování proběhlo s verzí **2.12.3**.

## Základní princip

MaxAuth funguje jako proxy-first autentizační systém.

Hráč se připojí na proxy. Proxy zjistí typ účtu, načte nebo vytvoří profil a rozhodne, jestli má hráč jít rovnou na main server, nebo nejdřív do limbo serveru na registraci/přihlášení.

Nepřihlášený cracked hráč je poslaný na limbo server. Tam backend plugin drží hráče pod kontrolou, dokud se nepřihlásí nebo nezaregistruje. Po úspěšné autorizaci proxy pošle backendu nový stav hráče a podle konfigurace ho přesměruje na main server.

U nového nickname Mojang resolver pouze určí, jakou ověřovací cestu má MaxAuth použít; samotný lookup hráče nikdy neautentizuje. Premium přístup vznikne až po odpovídajícím online-mode proof z aktuálního připojení. Bedrock přístup stejně tak vyžaduje connection-specific Floodgate API proof. UUID oznámené klientem, jeho tvar ani prefix nickname nejsou nikdy důkazem identity.

## Instalace

### Proxy

Vlož MaxAuth jar do složky pluginů proxy:

```text
velocity/plugins/
```

nebo:

```text
bungee/plugins/
```

Po prvním spuštění se vygeneruje proxy konfigurace. Pokud plugin zjistí, že je potřeba konfiguraci nastavit, vypíše výraznou zprávu do konzole a proxy vypne, aby se hráči nedostali na server bez ochrany.

### Nastavení BungeeCord

V BungeeCord `config.yml` musí být:

```yml
online_mode: false
ip_forward: true
```

MaxAuth vybírá online nebo offline režim zvlášť pro každé spojení. Proto odmítne start, když je Bungee globálně online nebo je vypnuté předávání UUID. Každý backend musí používat `online-mode=false`, mít zapnutý Bungee forwarding a přijímat spojení pouze z proxy. Použij oficiální BungeeCord build podporující Minecraft verzi tvých backendů. Waterfall zatím není pro toto vydání ověřený.

Bez BungeeGuardu nastav stejný MaxAuth `accessToken` na Bungee i na všech backendech. MaxAuth vloží token do backend handshake předtím, než Bungee přidá IP adresu, stabilní UUID a vlastnosti profilu. Pokud je BungeeGuard 1.4.0 nebo novější na proxy i backendu, ochranu handshake přebírá BungeeGuard a MaxAuth dál používá svůj samostatně podepsaný state channel. Starší vydání BungeeGuardu mají známé bezpečnostní chyby. Aktivní režim se vypíše při startu.

`log_commands: true` je podporované. MaxAuth ve vlastním command log filtru odstraní argumenty hráčských autentizačních příkazů i citlivých `/maxauth`/`/mauth` subcommandů. Zahrnuté jsou i vlastní login aliasy a filtr se aktualizuje po `/maxauth reload`.

### Backend

Stejný jar vlož do každého backend serveru:

```text
plugins/
```

Backend část při první instalaci vypíše varování, že config by měl být nakonfigurovaný.

### Access token

Proxy i backend musí mít stejný token:

```yml
accessToken: 'dlouhy-nahodny-token'
```

Token slouží k ověření komunikace mezi proxy a backendem. Měl by být dlouhý, náhodný a soukromý.

## Proxy konfigurace

Proxy config obsahuje hlavní nastavení pluginu.

Typ storage:

```yml
storageType: SQLITE
```

Podporované hodnoty:

- `SQLITE`
- `MYSQL`
- `MARIADB`
- `POSTGRESQL`

Nastavení databázových tabulek:

```yml
storageTablePrefix: 'maxauth_'
storageTableName: '' # pouze legacy detektor; nech prázdné
```

MySQL/MariaDB/PostgreSQL nastavení:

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

Pokud databáze hlásí `Too many connections`, sniž hlavně:

```yml
connectionPoolSize: 3
connectionPoolIdle: 1
```

Limbo a main servery:

```yml
limboServerNames: [limbo]
mainServerNames: [main]
```

Redirecty po autorizaci:

```yml
afterRegisterRedirect: true
afterLoginRedirect: true
lastServerRedirection: false
allowPlayerLastServerRedirection: false
```

Když je redirect zapnutý, success title/chat po loginu nebo registraci se zobrazí až po připojení hráče na main server. Když je vypnutý, zpráva se zobrazí hned na aktuálním serveru.
`lastServerRedirection` je globální přepínač a posílá všechny autentizované hráče na jejich dostupný poslední server.
Když je globální přepínač vypnutý, `allowPlayerLastServerRedirection` dovolí jednotlivým autentizovaným hráčům zapnout vlastní volbu přes `/maxauth lastserver`.

Registrace premium hráčů:

```yml
registerPremiumUsers: true
premiumNamePolicy: REQUIRE_ONLINE_PROOF
```

Captcha:

```yml
verifyCaptchaCode: false
```

Zapnutí/vypnutí captchy se řeší pouze na proxy. Backend config řeší jen slot mapy.

Hesla:

```yml
confirmPassword: true
passwordHashingAlgorithm: ARGON2ID
safePasswordPattern: '[\S]{6,25}'
```

Algoritmy nastavitelné pro nová hesla:

- `ARGON2ID` - doporučeno pro nové instalace.
- `BCRYPT` - doporučeno, pokud chceš široce kompatibilní moderní hash.
- `PBKDF2_SHA256`
- `PBKDF2_SHA512`
- `SALTEDSHA512`
- `SHA256` - MaxAuth salted SHA-256, ponecháno kvůli kompatibilitě existujících configů.
- `SHA512` - MaxAuth salted SHA-512, ponecháno kvůli kompatibilitě existujících configů.

`SHA256` a `SHA512` jsou salted MaxAuth hashe. Klasické nesolené SHA hashe se akceptují jen pro migraci jako `CSHA256` a `CSHA512`.

Uložené hashe hesel obsahují prefix algoritmu, takže MaxAuth umí ověřit i starší hashe po změně `passwordHashingAlgorithm`.

```yml
rehashPasswordWhenUsingDifferentAlgorithm: true
```

Při zapnutí MaxAuth po úspěšném loginu znovu zahashuje heslo hráče, pokud uložený hash používá jiný algoritmus než aktuální konfigurace. Hodí se to při migraci existujících účtů na `ARGON2ID` nebo `BCRYPT`.

Migrační algoritmy akceptované z databáze:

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

Tyto migrační algoritmy se akceptují pouze pro ověření starých hesel. Pro nové registrace by se používat neměly.

Sessions:

```yml
manuallySessionTime: 720
automaticSessionTime: 10
```

Bezpečnost loginu:

```yml
maximumLoginTriesBeforeDisconnection: 5
addressBanDuration: 10
maximumAuthorisationTime: 90
```

E-mail recovery:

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

Při `emailEnabled: false` se neposílají email reminder zprávy a vypnou se `/changeemailaddress`, `/requestpasswordrecovery`, `/confirmpasswordrecovery` i odpovídající `/maxauth` admin subcommandy.

`mailEncryption` určuje, jak se MaxAuth připojí na SMTP server:

- `NONE` pro obyčejné SMTP.
- `STARTTLS` pro SMTP servery, které spojení po navázání povýší na šifrované, typicky port `587`.
- `SSL` pro implicitní TLS SMTP servery, typicky port `465`.

`mailUseTLS` zůstává jen jako kompatibilní fallback pro starší configy. Nové nastavení by mělo používat `mailEncryption`.

2FA:

```yml
secondFactorEnabled: true
```

Při `secondFactorEnabled: false` se neposílají 2FA reminder zprávy, existující 2FA tokeny se při loginu ignorují a vypnou se `/requestsecondfactor`, `/activatesecondfactor`, `/deactivatesecondfactor` i odpovídající `/maxauth` admin subcommandy.

## Backend konfigurace

Backend config řeší ochranu hráče na serveru.

Access token:

```yml
accessToken: 'stejny-token-jako-na-proxy'
previousAccessToken: '' # dočasný starý token pouze během řízené rotace
accessTokenDisabled: false
```

`accessTokenDisabled` zapínej jen tehdy, když je backend chráněný jinak, například firewallem, BungeeGuardem nebo Velocity modern forwardingem.

Na BungeeCord bez BungeeGuardu MaxAuth vloží tento token do backendového handshake ještě předtím, než Bungee připojí předávanou adresu, UUID a vlastnosti profilu. Pokud přepis handshake není dostupný, login se bezpečně odmítne místo povolení nechráněného backendového spojení.

Trusted proxy IPs:

```yml
trustedProxyIps: []
```

Prázdný list znamená, že backend kontroluje jen MaxAuth token. Podporuje přesné IP i CIDR rozsahy, například `['127.0.0.1', '10.0.0.0/8']`.

Captcha mapa:

```yml
captchaMapSlot: 5
captchaMessage: 'Your captcha is %captcha_code%'
```

`captchaMapSlot` je slot 1-9.

Výchozí slot je `5`. Výchozí `restrictHeadRotation: true` zamyká pozici i pohled; hodnota `false` umožní plynulé rozhlížení při zachování omezení pohybu.

Dokud je při registraci vyžadována captcha, tento slot se automaticky vybere a zamkne, aby mapa zůstala v hlavní ruce. Přepínání slotů, přehození do druhé ruky, zahazování a přesouvání v inventáři jsou blokovány. Zámek se uvolní po úspěšné registraci nebo jakmile captcha přestane být vyžadována. Platí to i při `restrictedInteractions: false`.

Ochrana nepřihlášených hráčů:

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

Zámek pohybu nepřihlášeného hráče průběžně drží na nastaveném autentizačním spawnu, nebo na místě připojení k backendu, pokud spawn nastavený není. Viditelnost entit a TABu lze nezávisle nastavit v obou směrech: co vidí autentizující se hráč a jak jej vidí ostatní. Standardní backendové zprávy o připojení a odpojení lze potlačit pro všechny hráče.

Až do úspěšné autentizace je hráč vždy chráněný před zraněním a poklesem hladu, včetně registrace a čekání na stav z proxy. Tato ochrana nemá přepínač v configu a platí i při vypnutém omezení interakcí nebo skrývání inventáře. Po autentizaci se zranění a hlad opět chovají normálně.

Čas, počasí, herní režim a zdraví během autorizace:

```yml
setPlayerTime: day
setPlayerWeather: clear
setPlayerGamemode: adventure
setAuthHeartLevel: 1
hidePlayerInventory: true
```

Podporované příklady času:

- `day`
- `noon`
- `night`
- `midnight`
- `18:15`
- `1000`

Podporované počasí:

- `clear`
- `rain`
- `thunder`

Herní režim podporuje `adventure` (výchozí), `survival`, `creative` a `spectator` bez ohledu na velikost písmen. Původní režim se obnoví po autentizaci, při odpojení a při vypnutí pluginu.

`setAuthHeartLevel: 1` během přihlašování a registrace dočasně nastaví **maximum zdraví a zobrazený počet srdíček** na jedno plné srdíčko, nikoliv jedno naplněné srdíčko z deseti. Podporovaný rozsah je `0.5–512` srdíček (1–1024 bodů zdraví); kladné hodnoty mimo rozsah se omezí na jeho hranice a případný nižší serverový limit atributu stále platí. Původní maximum zdraví, aktuální zdraví, modifikátory, nastavení zobrazení a absorpční srdíčka se obnoví po autentizaci, při odpojení a při vypnutí pluginu. Během dočasného nastavení zdraví je léčení pozastavené. Hodnota `0` nechá zdraví beze změny; ochrana před zraněním a poklesem hladu zůstává aktivní.

`hidePlayerInventory: true` během autentizace dočasně vyprázdní inventář, sloty brnění, druhou ruku i kurzor. Případná captcha mapa zůstane dostupná. Původní předměty a vybraný hotbar slot se obnoví po autentizaci, při odpojení nebo při vypnutí pluginu. Dočasné zálohy chrání inventář i při pádu serveru; nemažte složku `inventory-backups`, dokud jsou inventáře skryté nebo čekají na obnovení. Hodnota `false` ponechá inventář viditelný.

Prázdná hodnota funkci vypne:

```yml
setPlayerTime: ''
setPlayerWeather: ''
setPlayerGamemode: ''
```

Spawn lokace:

```yml
spawnLocation: ''
```

Pokud je nastavena, každý hráč je po připojení na daný backend teleportován na tuto lokaci bez ohledu na to, zda se registruje, přihlašuje, nebo už je autentizovaný. Pokud zůstane prázdná, neautentizovaný hráč je až do dokončení autentizace držen na místě, kde se připojil.

Nastavení přes hru:

```text
/maxauth spawnset
```

Příkaz se spouští na proxy, ale hráč musí být připojený na backend server s MaxAuth backend pluginem. Backend uloží aktuální lokaci hráče včetně yaw a pitch.

## Příkazy pro hráče

### Přihlášení a registrace

```text
/login <password>
/login <password> <code>
/register <password>
/register <password> <password>
/register <password> <captcha>
/register <password> <password> <captcha>
```

`/login <password> <code>` se používá při zapnutém dvoufázovém ověření.

Tvar `/register` závisí na:

- `confirmPassword`
- `verifyCaptchaCode`

### Sessions

```text
/startsession
/destroysession
```

`/startsession` vytvoří manuální session. Hráč se pak při dalším připojení ze stejné adresy může přihlásit automaticky.

`/destroysession` session zruší.

### Heslo

```text
/changepassword <current-password> <new-password>
/changepassword <current-password> <new-password> <new-password>
/createpassword <password>
/createpassword <password> <password>
```

Varianta s opakováním hesla závisí na `confirmPassword`.

### Volba posledního serveru

```text
/maxauth lastserver
```

Příkaz autentizovanému hráči přepne a trvale uloží jeho vlastní volbu přesměrování na poslední server. Je dostupný pouze při zapnutém `allowPlayerLastServerRedirection`. Globální `lastServerRedirection` má nadále přednost a při zapnutí přesměrovává všechny autentizované hráče bez ohledu na jejich osobní volbu.

### Účet

```text
/unregister <password>
/premium <password>
/cracked <password>
/confirm
```

Pokud je zapnuté `riskyCommandsConfirmation`, rizikové akce vyžadují potvrzení přes `/confirm`.

### E-mail recovery

```text
/changeemailaddress <password> <email>
/requestpasswordrecovery <email>
/confirmpasswordrecovery <recovery-code> <password> [password]
```

Recovery funguje jen se správně nastaveným SMTP v proxy configu. Hráčské recovery příkazy fungují pouze během login fáze, tedy před tím, než se hráč přihlásí. Díky tomu nejde spouštět ani potvrzovat obnovu hesla z už přihlášené session.

Pokud je zapnuté `confirmPassword`, `/confirmpasswordrecovery` vyžaduje zopakované heslo:

```text
/confirmpasswordrecovery <recovery-code> <password> <password>
```

Discord audit webhooky:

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

Můžeš mít více webhooků a každý může posílat jiné kategorie audit logů.

### Dvoufázové ověření

```text
/requestsecondfactor
/activatesecondfactor <password> <code>
/deactivatesecondfactor <password> <code>
```

Postup:

1. Hráč se přihlásí.
2. Spustí `/requestsecondfactor`.
3. Dostane klikací QR odkaz.
4. QR naskenuje v TOTP aplikaci.
5. Aktivuje 2FA přes `/activatesecondfactor <password> <code>`.
6. Další login používá `/login <password> <code>`.

## Admin příkazy

Admin příkazy jsou dostupné pod:

```text
/maxauth
/mauth
```

Základ:

```text
/maxauth
/maxauth help
/maxauth reload
/maxauth configcheck
/maxauth checkflow
/maxauth authaudit
/maxauth pending <list|clear <účet>>
/maxauth repairuuid <účet> <uuid|generate> [confirm]
/maxauth allowcrackedname <nickname>
/maxauth removecrackedname <nickname>
/maxauth testmail <email>
/maxauth spawnset
```

`/maxauth testmail <email>` pošle diagnostický recovery e-mail s nickem vykonavatele příkazu a recovery kódem `123456`. Do chatu vypíše SMTP host, port, režim šifrování, dobu odeslání a stav úspěchu nebo chyby.

`authaudit` znovu spustí fail-closed kontrolu integrity aktuálního databázového schématu. `pending` vypíše nebo odstraní stale Mojang claim. `repairuuid` vyžaduje offline účet, ukáže preview, kontroluje kolize/protected účty a stabilní backend UUID změní pouze s explicitním argumentem `confirm`. Převod účtů z MaxAuth BETA a JPremium probíhá mimo plugin pomocí nástroje **MaxAuth Migration Tool**; postup je na stránce [Migrace dat](https://github.com/djnejk/MaxAuth_public/wiki/CZ_02-%7C-Migrace-dat). Externí permissions a playerdata je nutné převést samostatně podle [Authentication Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery).

`allowcrackedname` je explicitní jednorázová výjimka pro cracked hráče, který používá nickname vlastněný oficiálním Minecraft účtem. MaxAuth před uložením ověří Mojang nickname i kolize identit. Při následujícím prvním připojení vytvoří běžný `CRACKED` účet, po jeho uložení výjimku spotřebuje a hráč se stále musí registrovat nebo přihlásit. Příkaz nikdy nevytvoří ani neověří premium identitu. `removecrackedname` odstraní dosud nepoužitou výjimku.

Správa profilů:

```text
/maxauth viewuserprofile <nickname|uuid>
/maxauth viewuserprofiles <address>
/maxauth purgeuserprofile <nickname|uuid>
/maxauth mergepremiumuserprofile <premium-nickname|premium-uuid> <target-nickname|target-uuid>
```

Zásahy do účtu:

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

Recovery a 2FA:

```text
/maxauth requestpasswordrecovery <nickname|uuid>
/maxauth confirmpasswordrecovery <nickname|uuid> <recovery-code>
/maxauth requestsecondfactor <nickname|uuid>
/maxauth activatesecondfactor <nickname|uuid>
/maxauth deactivatesecondfactor <nickname|uuid>
```

Admin příkazy používají profily podle nickname nebo UUID. U vybraných příkazů plugin doplňuje online hráče v tab-complete.

## Permise

```text
maxauth.admin
```

Umožňuje používat admin příkazy pod `/maxauth` a `/mauth`.

```text
maxauth.command.reload
```

Umožňuje reload přes `/maxauth reload` nebo reload command.

Backend plugin používá také:

```text
maxauth.admin
```

Permission je defaultně pro OP.

## Autentizační flow

### Nový cracked hráč

1. Hráč se připojí na proxy.
2. Proxy vytvoří cracked profil.
3. Hráč je poslán na limbo server.
4. Backend ho omezí podle configu.
5. Hráč použije `/register`.
6. Proxy uloží heslo a nastaví hráče jako přihlášeného.
7. Backend dostane nový stav hráče.
8. Hráč je podle configu přesměrován na main server.

### Registrovaný cracked hráč

1. Hráč se připojí.
2. Proxy načte profil z databáze.
3. Pokud má platnou session, přihlásí ho automaticky.
4. Pokud session nemá, pošle ho na limbo server.
5. Hráč použije `/login`.
6. Po úspěchu je přesměrován na main server.

### Premium hráč

1. Mojang lookup pouze zjistí očekávanou identitu; sám klienta neautentizuje.
2. Proxy vyžaduje online-mode důkaz pro aktuální spojení a porovná ověřené UUID.
3. Profil se podle konfigurace automaticky vytvoří až po úspěšném důkazu.
4. Chybějící nebo neúspěšný důkaz se zamítne a nikdy nedá premium přístup.

### Bedrock hráč

Konflikty Floodgate mají samostatné zprávy pro účet chráněný heslem, více nalezených účtů, rozdílné provider identity a konflikt backend UUID. Chyby určené pro podporu zobrazují reference ID a ukládají se do `reference.log` na proxy. Z konzole lze použít `/maxauth reference <id>` a `/maxauth floodgate inspect <id>`. Řízená oprava má kroky `floodgate prepare <reference-id> <target-account-id>` a `floodgate apply <plan-id> confirm`. Vyžaduje ověření vlastnictví, offline účty, privátní zálohu a vědomý převod dat dalších pluginů. U heslového cracked/migrovaného účtu musí vlastník před přípravou plánu provést čerstvý login heslem a případně 2FA; session ani admin login nestačí. Úplný postup a omezení jsou v [Authentication Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery). Nejde o automatické slučování při připojení.

Výchozí Discord webhook `reference-log` má vybranou pouze kategorii `referenceLog`; pro odesílání je potřeba doplnit URL a zapnout `enabled`. `reference.log` neobsahuje hesla ani hashe. Naproti tomu zálohy `recovery/<plan-id>.json` obsahují úplné původní řádky včetně citlivých údajů: nezveřejňuj je ani je neposílej na Discord.

Bedrock chování závisí na:

```yml
floodgateSupport:
  enabled: true
```

Na proxy nainstaluj Floodgate 2. Geyser umožňuje Bedrock klientům připojit se na Java síť a Floodgate ověřuje jejich Bedrock účet. Samotný prefix nicku nikdy hráči nedovolí přeskočit přihlášení. Propojený Xbox a Java nick se mohou lišit.

Na Velocity i BungeeCord ověřené propojení přes Floodgate použije existující MaxAuth účet a zachová jeho serverové UUID v režimech `REAL`, `OFFLINE` i `FIXED`. Java i Bedrock pak používají stejná serverová data. Pokud před propojením existoval pouze Bedrock účet, lze zachovat tento účet. U nového propojeného účtu se použije nastavený výchozí Java UUID režim. Nové nepropojené Bedrock účty používají své Bedrock UUID. Připojení přes Javu stále vyžaduje ověření oficiálního Java účtu.

Pokud propojení odpovídá dvěma existujícím účtům, připojení se odmítne s referencí. Administrátor z konzole zvolí zachovaný účet pomocí `/maxauth floodgate prepare <reference-id> <retained-account-id>` a po kontrole plánu `/maxauth floodgate apply <plan-id> confirm`. Vybraný účet si ponechá UUID, heslo a nastavení; ostatní dotčené MaxAuth účty se odstraní až po privátní záloze. Jejich inventáře, ranky, domovy a postup se automaticky neslučují ani nepřenášejí: další Java i propojený Bedrock login použije data zachovaného účtu. Před potvrzením si přečti postup obnovy.

Nepropojeným hráčům ponech nastavený Floodgate prefix. Stejný Java nick a Xbox gamertag mohou patřit různým lidem. Odstranění tečky z nicků v databázi není důkaz vlastnictví ani propojení účtů. Propojený hráč používá Java nick z ověřeného Floodgate propojení, i když se jeho původní gamertag liší.

Podporované je globální propojení i lokální propojení s existujícím ověřeným Java účtem. Čistě lokální propojení s cracked účtem bez ověřené Mojang identity tento režim propojených premium účtů nepodporuje. Pokud takové nastavení používáš, kontaktuj podporu.

Floodgate na backendech je volitelný. Pokud jej tam používáš, zapni `send-floodgate-data` ve Floodgate configu proxy a na backendy zkopíruj stejný Floodgate `key.pem`. Floodgate pouze na backendech nestačí.

## PlaceholderAPI a LuckPerms

MaxAuth obsahuje vlastní PlaceholderAPI expanzi pro Bukkit/Paper backendy. Nainstaluj PlaceholderAPI vedle MaxAuth a restartuj backend; žádná expanze z eCloudu se nestahuje. Integrace zůstává registrovaná po `/papi reload`. PlaceholderAPI se neinstaluje na Velocity ani BungeeCord.

| Placeholder | Výsledek |
|---|---|
| `%maxauth_account_type%` | `UNKNOWN`, `CRACKED`, `MIGRATED`, `JAVA_PREMIUM`, `FLOODGATE` nebo `LINKED` |
| `%maxauth_auth_source%` | Způsob ověření aktuálního připojení, například `MOJANG_SESSION`, `FLOODGATE_API`, `PASSWORD` nebo `NONE` |
| `%maxauth_is_premium%` | `true`, pokud má účet ověřenou Mojang identitu, včetně propojených účtů |
| `%maxauth_is_mojang%` | `true` pouze pro aktuálně přihlášené Java připojení ověřené Mojangem |
| `%maxauth_is_bedrock%` | `true` pouze pro aktuálně přihlášené Floodgate připojení |
| `%maxauth_is_cracked%` | `true` pro lokální `CRACKED`/`MIGRATED` flow; neprokazuje, zda si člověk koupil Minecraft |
| `%maxauth_is_linked%` | `true` pro účet `LINKED` |
| `%maxauth_is_registered%` | Zda je účet registrovaný |
| `%maxauth_is_authenticated%` | Zda je aktuální připojení přihlášené |
| `%maxauth_account_id%` | Interní UUID účtu |
| `%maxauth_backend_uuid%` | Stabilní UUID používané pro serverová hráčská data |
| `%maxauth_mojang_uuid%` | Uložené Mojang UUID, případně prázdný string |
| `%maxauth_bedrock_uuid%` | Uložené Bedrock UUID, případně prázdný string |

Propojený hráč připojený přes Bedrock má `is_premium=true`, `is_linked=true`, `is_bedrock=true` a `is_mojang=false`. Stejný účet připojený přes Javu a ověřený Mojangem má `is_mojang=true` a `is_bedrock=false`. Admin login ani session podle IP nejsou Mojang session proof.

Dokud stav účtu není dostupný, vrací se `UNKNOWN`/`NONE`, `false` nebo prázdná UUID. Offline účty se přes placeholdery nenačítají. Chat, TAB či scoreboard plugin musí podporovat PlaceholderAPI; samotná LuckPerms metadata placeholdery nevykreslují.

Ověření na backendu:

```text
/papi parse me %maxauth_account_type%
/papi parse me %maxauth_is_premium%
/papi parse me %maxauth_is_mojang%
```

LuckPerms integrace je volitelná a funguje na Bukkit, Velocity i BungeeCord. Přidává dynamické kontexty, nevytváří skupiny, neukládá permission nodes ani trvale nepřiřazuje ranky. Nainstaluj LuckPerms na uzly, kde chceš kontexty používat, a restartuj je. Hodnoty se aktualizují při změně MaxAuth session.

| LuckPerms kontext | Hodnoty |
|---|---|
| `maxauth:account-type` | Typ účtu malými písmeny, například `java_premium`, `cracked`, `linked`, `unknown` |
| `maxauth:auth-source` | Způsob ověření malými písmeny, například `mojang_session`, `floodgate_api`, `password`, `none` |
| `maxauth:premium` | Stejný význam jako `is_premium` |
| `maxauth:mojang` | Stejný význam jako `is_mojang` |
| `maxauth:bedrock` | Stejný význam jako `is_bedrock` |
| `maxauth:cracked` | Stejný význam jako `is_cracked` |
| `maxauth:linked` | Stejný význam jako `is_linked` |
| `maxauth:registered` | `true` / `false` |
| `maxauth:authenticated` | `true` / `false` |

Příklad backend LuckPerms příkazu pro permission dostupnou přihlášeným Java hráčům ověřeným Mojangem ve skupině default:

```text
/lp group default permission set example.premium true maxauth:authenticated=true maxauth:mojang=true
```

Pokud mají podmínku splnit i propojené Bedrock účty, použij místo `maxauth:mojang=true` kontext `maxauth:premium=true`. Pro oprávnění podle typu či identity účtu přidej také `maxauth:authenticated=true`: uložená identita účtu a přihlášené připojení jsou dvě různé věci. Placeholdery ani permission kontexty nenahrazují MaxAuth autentizaci.

## Dvoufázové ověření

2FA používá TOTP kódy z aplikací jako Google Authenticator, Authy nebo Aegis.

Zapnutí:

```text
/requestsecondfactor
/activatesecondfactor <password> <code>
```

Vypnutí:

```text
/deactivatesecondfactor <password> <code>
```

Login se zapnutým 2FA:

```text
/login <password> <code>
```

Špatný 2FA kód se chová podobně jako špatné heslo a počítá se do login failů.

2FA je určené pro cracked/password účty. Premium a Bedrock účty ho aktuálně nepoužívají.
Celou 2FA část lze vypnout přes `secondFactorEnabled: false`.

## Captcha

Captcha se zapíná na proxy:

```yml
verifyCaptchaCode: true
```

Backend nastavuje slot mapy:

```yml
captchaMapSlot: 5
```

Pokud je captcha zapnutá, nový neregistrovaný hráč dostane captcha mapu a musí použít správný register příkaz podle configu, například:

```text
/register <password> <captcha>
```

nebo:

```text
/register <password> <password> <captcha>
```

## Limbo a main servery

`limboServerNames` jsou servery pro nepřihlášené hráče:

```yml
limboServerNames: [limbo]
```

`mainServerNames` jsou servery pro přihlášené hráče:

```yml
mainServerNames: [main]
```

Lze nastavit více serverů:

```yml
mainServerNames: [lobby, survival, skyblock]
```

Více serverů slouží jako fallback. MaxAuth zkusí každý registrovaný fallback nejvýše jednou v rámci jednoho řetězce připojení. Pokud není dosažitelný žádný cíl a backend neposlal důvod odmítnutí, hráče odpojí konfigurovatelnou zprávou `serverUnavailable` místo nekonečné redirect smyčky. Pokud backend poslal ban/kick zprávu, přednost má původní zpráva, i když další fallbacky nejsou dostupné. Zpráva si zachová formátování; na Velocity obsahuje důvod i oznámení o přesměrování. Funguje to také s MaxBans, bez zvláštního hooku nebo hledání slova „ban“ v textu.

Na BungeeCord smí nepřihlášený hráč použít automatický lobby fallback pouze tehdy, když cílí na jiný nakonfigurovaný limbo server. Fallback na main server se odmítne. Obsloužené jsou počáteční (`CONNECTING`) i herní (`CONNECTED`) backend kicky. Pokud nezbývá bezpečný cíl, hráče odpojí původní backend zprávou, případně `serverUnavailable`, když žádný důvod nepřišel. Ban/kick jednoho hráče neoznačí celý backend jako nedostupný pro ostatní. Přesměrování se stále řídí `disconnectRedirection`; zpráva o banu sama o sobě nepovoluje přístup na jiný server.

## Messages

Messages jsou na proxy:

```text
plugins/maxauth/messages.yml
```

Podporované typy zpráv:

- chat
- title
- subtitle
- actionbar
- bossbar
- kickscreen

Každý message key má komentář s typem:

```yml
loginSuccessLoggedChat: '{prefix}&8» &aYou have successfully logged in.' #type: chat
```

Prefix:

```yml
prefix: '{#55ff55}M{#55ff8e}a{#55ffc6}x{#55ffff}A{#71e3e3}u{#8ec6c6}t{#aaaaaa}h '
```

Barvy:

```text
&aGreen text
{#55ff55}Hex text
```

Gradient:

```text
{#55ff55>}Text{<#55ffff}
{#55ff55>}%nickname%{<#55ffff}
```

Víceřádkové zprávy:

```yml
loginErrorTimeElapsed: #type: kickscreen
  - '{prefix}'
  - ' '
  - '&cAn authorisation time elapsed!'
```

Register varianty:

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

Pořadí variant:

1. `confirmPassword=false`, `verifyCaptchaCode=false`
2. `confirmPassword=true`, `verifyCaptchaCode=false`
3. `confirmPassword=false`, `verifyCaptchaCode=true`
4. `confirmPassword=true`, `verifyCaptchaCode=true`

## Automatické doplňování souborů

MaxAuth umí automaticky doplnit nové položky do existujících souborů.

Platí pro:

- proxy `configuration.yml`
- backend `configuration.yml`
- proxy `messages.yml`

Když v nové verzi přibude nová položka, plugin ji přidá nahoru do souboru i s komentářem z defaultní konfigurace.

## Runtime knihovny

MaxAuth je distribuovaný jako malý JAR. BungeeCord řeší společné proxy knihovny z Maven souřadnic ve svém plugin descriptoru, zatímco Velocity ukládá společnou runtime sadu do MaxAuth library cache. Obě proxy načítají pouze JDBC driver vybraný pomocí `storageType`.

Stahování řízené přímo MaxAuth používá HTTPS, pevně zadané SHA-256 kontrolní součty, dočasné `.part` soubory a atomické nahrazení, pokud ho systém podporuje. MaxAuth-managed soubory v cache se při startu znovu ověřují. Změna `storageType` vyžaduje úplný restart proxy; nový driver se potom ověří nebo stáhne. Pokud povinnou knihovnu nelze stáhnout, ověřit nebo načíst, start proxy se bezpečně odmítne.

Konzole zobrazuje barevný report `[MaxAuth Libraries]` se stavy `CACHED`, `DOWNLOAD`, `VERIFIED` a `LOADED`. První nakonfigurovaný start potřebuje odchozí HTTPS. Podrobnosti, offline přípravu a troubleshooting popisuje stránka [Runtime Libraries](https://github.com/djnejk/MaxAuth_public/wiki/Runtime-Libraries).

## Databáze

SQLite je nejjednodušší varianta pro test nebo malý server.

Pro větší network je lepší:

- MySQL
- MariaDB
- PostgreSQL

Příklad MySQL:

```yml
storageType: MYSQL
storageHost: '127.0.0.1'
storagePort: 3306
storageDatabase: 'maxauth'
storageUser: 'maxauth'
storagePassword: '<database-password>'
```

U hostingů s nízkým limitem connectionů nastav menší pool:

```yml
connectionPoolSize: 3
connectionPoolIdle: 1
```

## Migrace dat

Aktuální MaxAuth neobsahuje interní importér pro MaxAuth BETA ani jPremium. Použij samostatný **MaxAuth Migration Tool** podle stránky [Migrace dat](https://github.com/djnejk/MaxAuth_public/wiki/CZ_02-%7C-Migrace-dat), se zavřenou sítí a nejdříve proti obnovené záloze ve stagingu.

Nástroj rozpozná standardní jPremium tabulku `user_profiles` a tabulku MaxAuth BETA, běžně `maxauth_users`. Podporuje SQLite, MySQL, MariaDB a PostgreSQL jako zdroj i cíl a umí také exportovat samostatný SQL skript. Preview ukáže migrované a přeskočené řádky, opravená neplatná UUID, kolize a staré premium identity čekající na nové ověření.

Plugin svou datovou složku nepřesouvá ani nepřejmenovává. Stávající konfigurace zůstane na místě a chybějící nové volby se do ní běžně doplní. Aktivní tabulky určuje `storageTablePrefix`; výchozí `maxauth_` vytvoří `maxauth_accounts`, `maxauth_identities` a `maxauth_metadata`.

Zastaralé `storageTableName` slouží pouze k rozpoznání starého configu a po migraci musí zůstat prázdné. Jakákoli neprázdná hodnota zablokuje start a vypne proxy ještě před otevřením databázového spojení a inicializací nového autentizačního schématu. Konzole odkáže na [Migrace dat](https://github.com/djnejk/MaxAuth_public/wiki/CZ_02-%7C-Migrace-dat) a u již převedených dat vyzve k nastavení `storageTableName: ''`. Prázdná hodnota legacy detekci úplně vypne; MaxAuth nehledá staré tabulky a staré řádky nečte, neimportuje ani neupravuje.

Účet označený externím nástrojem jako `MIGRATED` se při přihlášení i autorizaci chová přesně jako `CRACKED` a sám nikdy neudělí premium ani Bedrock přístup. Při prvním cracked připojení se uloží `CRACKED`; úspěšný provider proof uloží odpovídající ověřený typ. Zdrojová data i úplnou zálohu zachovej až do úspěšného staging ověření.

Před produkčním převodem si přečti [Authentication Recovery](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Recovery). Obsahuje staging, validaci, rollback, pending claims, rotaci access tokenu a postup opravy backend UUID.

## Bezpečnost backendu

Backend servery by neměly být přístupné přímo z internetu.

Doporučené nastavení:

- Povolit přístup na backend jen z proxy IP.
- Použít firewall.
- Použít Velocity modern forwarding nebo BungeeGuard.
- Použít dlouhý náhodný `accessToken`.
- Nechat `accessTokenDisabled: false`, pokud si nejsi jistý.

Když proxy část MaxAuth nenaběhne správně, plugin má proxy vypnout. To chrání network před tím, aby hráči vešli na server bez správného UUID a auth stavu.

## Časté problémy

### BungeeCord se při startu vypne

Zkontroluj `online_mode: false` a `ip_forward: true` v Bungee `config.yml`. Pokud start hlásí nepodporovanou handshake nebo UUID strukturu, použij otestovaný oficiální BungeeCord build a nepokračuj s nechráněným forwardingem. Chyba storage nebo access tokenu je také fail-closed a musí se opravit před znovuotevřením proxy.

### BungeeCord hlásí pomalý login event

MaxAuth provádí databázové, Mojang, password-hash, e-mailové a admin operace asynchronně. Jiný plugin ale stále může vyvolat varování o pomalém `PreLoginEvent`, `LoginEvent` nebo `PostLoginEvent`; proto je potřeba projít celý seznam listenerů.

### Floodgate na BungeeCord

Nainstaluj Floodgate na Bungee proxy, zapni jeho podporu v MaxAuth a nech Floodgate načíst před připojením hráčů. MaxAuth provede pre-login proof až po tom, co Floodgate dodá správné jméno a UUID. Chybějící nebo nekonzistentní data z Floodgate API odmítne; prefix nicku ani tvar UUID nikdy nejsou důkaz identity.

### Hráč nevidí success zprávu po loginu/registeru

Zkontroluj:

```yml
afterLoginRedirect: true
afterRegisterRedirect: true
```

Pokud je redirect zapnutý, success zpráva se zobrazí až po připojení na main server. Pokud je redirect vypnutý, zobrazí se hned na limbo serveru.

### Captcha se zobrazuje, i když ji nechci

Captcha se vypíná na proxy:

```yml
verifyCaptchaCode: false
```

Backend `captchaMapSlot` řeší jen slot.

### Databáze hlásí Too many connections

Sniž connection pool:

```yml
connectionPoolSize: 3
connectionPoolIdle: 1
```

Pokud nejde ani phpMyAdmin, problém je přímo v databázi nebo hostingu, ne jen v MaxAuth.

### `/maxauth spawnset` nefunguje

Příkaz musí spustit hráč, který je připojený na backend server s MaxAuth backend pluginem. Proxy pak pošle backendu požadavek na uložení aktuální pozice.


## Doporučený minimální setup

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
accessToken: 'stejny-token-jako-na-proxy'
previousAccessToken: '' # dočasný starý token pouze během řízené rotace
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


## Autor

MaxAuth by DjDevs.eu.
