# Authentication Recovery

This guide explains account recovery, migration and safe updating for **MaxAuth 1.2.0**. Keep the network closed to players while migrating or repairing accounts, and test the result before reopening it.

## Updating from 1.1.8

Back up the MaxAuth files, database and player data, stop the network, replace MaxAuth on the proxy and every backend with version 1.2.0, then restart. No database conversion is required from 1.1.8. Existing configuration and messages remain in place; missing settings are added automatically.

Separate Java and Bedrock accounts are not automatically merged by updating. If a linked player receives an account-conflict message, use the reference-based procedure below to select the account to keep. If updating from MaxAuth BETA 0.9.x or JPremium, follow [Data Migration](https://github.com/djnejk/MaxAuth_public/wiki/02-%7C-Data-Migration) first.

**Related pages:** [MaxAuth Wiki](https://github.com/djnejk/MaxAuth_public/wiki/01-%7C-MaxAuth-Wiki) · [Authentication Flow](https://github.com/djnejk/MaxAuth_public/wiki/Authentication-Flow) · [Data Migration](https://github.com/djnejk/MaxAuth_public/wiki/02-%7C-Data-Migration)

## Support references and Floodgate recovery

Errors that may require support show a reference ID. This includes account conflicts, certain premium account problems, unsupported player UUIDs and recovery email failures. Ordinary incorrect-password or captcha messages do not need a support reference. Give the ID to your administrator so they can find the matching report in `reference.log` in the proxy's MaxAuth folder.

From the proxy console, use `/maxauth reference <reference-id>` or `/maxauth floodgate inspect <reference-id>` to see who was affected, why the problem happened and the suggested next steps. Reports remain available after a restart, but an expired recovery plan must be prepared again. Keep these reports private and remove personal information before sharing them.

To receive reference reports on Discord, configure the URL of the `reference-log` entry under `sendDiscordWebhooks` and set `enabled: true`. This entry has only the `referenceLog` category selected, so it can use a separate support channel. The local `reference.log` is also available when Discord delivery fails.

### Explicit console recovery procedure

1. Reproduce the denied connection with a valid Floodgate identity, then inspect its reference on the proxy that rejected it. A recoverable Floodgate case lasts 30 minutes; generic support references are not repair authorizations.
2. For every affected password-protected `CRACKED`/`MIGRATED` account, have the owner perform a fresh normal password login, including configured 2FA. Prepare while that password proof is still available in the online registry, within five minutes. IP sessions, forced admin logins, stale proofs and changed credentials do not qualify.
3. Run `/maxauth floodgate prepare <reference-id> <target-account-id>`. Select one of the listed internal account IDs. The preview shows all affected accounts and the retained account's **unchanged backend UUID**. It expires after ten minutes. The selected account's credentials, e-mail, 2FA and settings are retained; credentials from other accounts are not combined. The nickname becomes the verified linked Java nickname.
4. Close player traffic on **all** proxies, log out all affected accounts and back up all stores. Both platforms will use the retained account's UUID and existing player data. **Discarded accounts' inventories, ranks, homes, economy balances and progress do not transfer automatically.** If any of those data should be retained, migrate them deliberately using the relevant plugin's tools before reopening traffic. MaxAuth does not delete external playerdata, but that data becomes inaccessible through the discarded MaxAuth account. Local admission is excluded during the transaction; MaxAuth cannot certify maintenance on other proxies or verify external-data conversion.
5. Only after completing those steps, run `/maxauth floodgate apply <plan-id> confirm` from the proxy console. Confirmation certifies the operator's ownership/data-conversion review. Arbitrary targets and overwriting unrelated provider identities are forbidden. Unlinking an existing Mojang identity is not performed by this recovery path; it requires a separate reviewed split/data plan.
6. MaxAuth checks that the affected accounts are offline and have not changed since the preview, then saves a private backup to `recovery/<plan-id>.json`. The chosen account ID **and server UUID** stay the same. The other affected MaxAuth accounts are removed only after the backup is written. **These backup files contain account credentials and must never be published or sent to Discord.**
7. If an account changed, is online, does not belong to the case, or the backup cannot be saved, the repair is refused. Inspect the result and prepare a new plan rather than retrying the old one. Reloading or restarting the proxy clears pending cases and plans.
8. Run `/maxauth authaudit`, then test fresh linked Bedrock and Java logins before reopening traffic. Recovery clears stored sessions and grants no runtime authentication proof. Preserve the original reference, audit and private backup for a deliberate closed-network rollback if needed.

For global linking, either affected account can be deliberately selected as the retained account. A local Floodgate link can instead reference the Java account's server UUID. In that case retain that Java account, or deliberately recreate the local Floodgate link against the intended target before recovery; a plan that would invalidate the local link is refused. Recovery never replaces the stored Mojang provider with an offline/random server UUID. A local cracked-only link without a verified Mojang identity cannot be upgraded to a premium-linked account by these commands.

No new database columns or legacy importers are introduced by these commands. They operate only on explicitly reviewed current-schema accounts. The same restrictions apply on Velocity and BungeeCord.

### Existing purge command

`/maxauth purgeuserprofile <account>` already exists on both proxies. It permanently removes that MaxAuth account and its provider rows and disconnects its player; it does not create a recovery backup, attach identities to another account, or move external player data. Prefer the reference-based prepare/apply procedure when reconciling linked accounts.

If an administrator deliberately purges only an obsolete separate Bedrock account while retaining the verified Java owner, a **fresh** linked connection can then attach to that Java account and keep its existing backend UUID. The discarded account's former data does not become the Java account's data. Do not purge the retained account, remove a Floodgate prefix, or choose accounts by similar-looking nicknames alone. Without verified Floodgate linking, purging an account does not authorize either platform to use the other account.

## Before legacy migration

1. Stop every proxy and backend that can write authentication data.
2. Back up the complete MaxAuth data directory and the configured SQL database.
3. Preserve the legacy MaxAuth/jPremium source unchanged.
4. Restore that backup into staging and run the **MaxAuth Migration Tool** according to [Data Migration](https://github.com/djnejk/MaxAuth_public/wiki/02-%7C-Data-Migration) there first.
5. Record proxy, backend, Java, Floodgate/Geyser and database versions plus the account counts before and after migration.

## External migration boundary

MaxAuth does not move, rename, archive, import, or transform MaxAuth BETA/jPremium data. The production plugin deliberately contains no legacy row migration implementation. Existing configuration directories stay where they are and missing configuration keys are added in place.

Use `storageTablePrefix` for the new tables. The default `maxauth_` creates `maxauth_accounts`, `maxauth_identities`, and `maxauth_metadata`. `storageTableName` is deprecated, must remain empty, and exists only to recognize an old configuration. Do not point `storageTablePrefix` at a legacy table.

When `storageTableName` is non-empty, MaxAuth blocks startup and stops the proxy before opening the database connection or initializing the new authentication schema. The console prints the external migration URL and explains that `storageTableName: ''` clears the error after verified migration. With an empty value, no legacy-table search is performed. The plugin does not read account rows and never modifies the legacy source.

## Running the migration

Follow [Data Migration](https://github.com/djnejk/MaxAuth_public/wiki/02-%7C-Data-Migration) and the preview produced by the MaxAuth Migration Tool. Run it only against backups or a closed network, validate the result in staging, and keep the original source untouched until the result has been accepted.

The tool accepts the legacy jPremium `user_profiles` table and the MaxAuth BETA table (normally `maxauth_users`). It can read and write SQLite, MySQL, MariaDB, and PostgreSQL, or export a dialect-specific SQL script. Use the same prefix in the tool and in `storageTablePrefix`; the default `maxauth_` targets `maxauth_accounts`, `maxauth_identities`, and `maxauth_metadata`.

The server plugin has no `migrationpreview` or `migrationretry` command. A successful external conversion still does not authorize reopening the network: verify account counts, run `/maxauth authaudit`, and test cracked, premium, and Floodgate accounts first.

Never delete or rename the only source copy merely to hide an error. After the migration is accepted, keep an independently restorable pre-migration backup and set `storageTableName: ''` before the final restart. If a schema is incompatible, stop and retain both the database backup and full startup log.

Typical `/maxauth authaudit` output is either `Authentication storage v2 audit passed.` (the internal schema version) or one red line per invariant violation. Treat any violation as a closed-network incident; do not reopen the network until a repeated audit passes. A UUID repair preview prints the account ID, old and proposed UUID, warns that external data is not migrated, and gives the exact confirmation command.

## Integrity and pending claims

- Run `/maxauth authaudit` after migration and after every manual recovery. Startup runs the same audit and refuses corrupted current-schema data.
- Run `/maxauth pending list` to inspect legacy or user-requested Mojang claims.
- With the target account offline, run `/maxauth pending clear <account>` to remove a stale claim. Player administrators cannot inspect or mutate `protectedAccounts`; console retains the documented bypass.

## Backend UUID repair

1. Keep the target account offline.
2. Run `/maxauth repairuuid <account> generate` or supply an explicit UUID. This only prints a preview.
3. Back up or migrate UUID-keyed data owned by other plugins, including permissions, ranks, inventories, statistics and playerdata. MaxAuth cannot rewrite those external stores automatically.
4. Execute the exact previewed command ending in `confirm`.
5. Run `/maxauth authaudit`, reconnect the player, and verify permissions and playerdata.

The repair rejects all-zero/invalid UUIDs, UUIDs owned by another account, online targets and protected targets for non-console administrators. Every preview and mutation is sent to the configured admin audit channel; completed mutations are also written to the local proxy log.

`protectedAccounts` may contain an internal account ID, backend UUID, Mojang UUID or Floodgate UUID. Prefer the stable internal account ID so protection survives a backend UUID repair. Player administrators cannot view or mutate a matching profile; console access keeps the documented recovery bypass.

Every successful manual backend UUID repair is appended to `auth-uuid-repairs.csv`. The file contains timestamp, source, account ID, nickname, old backend UUID and new backend UUID. Preserve it and use it as the input mapping for coordinated LuckPerms, playerdata and other external-plugin migrations. MaxAuth deliberately does not modify those external stores itself.

## Migration conflicts

Do not resolve migration conflicts with ad-hoc production SQL or by weakening authentication checks. Preserve the original database and the external tool's report, correct the source or migration plan offline, restore a clean target backup, and repeat the external conversion in staging.

### Shared Java/Bedrock account UUIDs

Verified linked connections use the existing server account UUID in `REAL`, `OFFLINE` and `FIXED` modes. Switching between Java and Bedrock therefore uses the chosen account's server data. Linking does not automatically replace an existing server UUID with the premium Java UUID.

If a link identifies two existing accounts, reproduce the conflict and use the reference-based recovery procedure above to choose which account survives. Choosing either account deliberately preserves that selected account's UUID and data. A single verified Java owner with an offline backend UUID no longer needs a UUID repair just to join through Bedrock. A remaining UUID mismatch indicates inconsistent/missing handshake mapping or changed account data and must be inspected; it is not permission to change UUID mode or rewrite the account automatically.

Legacy linked `FLOODGATE` provider rows containing the Java UUID are normalized to the verified Bedrock UUID only after fresh connection proof. No table-schema conversion is needed. Unlinked Bedrock players keep their configured prefix and Bedrock UUID; identical Java/Xbox names can have different owners. Test both Java and Bedrock access to a linked account before reopening traffic.

## Rollback

If staging or production validation fails, stop all writers and restore the complete pre-upgrade database and plugin data-directory backup together. Do not combine restored legacy tables with partially retained current-schema tables. Re-deploy the previous proxy/backend JARs as one coordinated rollback, then verify a cracked, premium and (when enabled) Floodgate login before reopening traffic.

## Final validation before reopening

1. Confirm that the same MaxAuth version is installed on the proxy and every backend.
2. Confirm that startup has no legacy-data blocker, storage-audit failure, access-token error, or runtime-library verification error.
3. Run `/maxauth configcheck`, `/maxauth checkflow`, and `/maxauth authaudit`.
4. Test a new cracked account, an existing cracked account, a premium account, `/premium` reconnect proof, and `/cracked` conversion.
5. When Floodgate is enabled, test an unlinked Bedrock identity and a linked Bedrock/Java identity.
6. Test a launcher that previously advertised a low or all-zero UUID and a cracked launcher using a Mojang-owned nickname.
7. Verify login/register redirects, player last-server preference, backend fallback when targets are unavailable, and authentication restrictions on every backend type in the network.
8. Preserve the migration report, `auth-uuid-repairs.csv`, complete startup logs, and the independently restorable backup.

## Access-token rotation

1. Generate a new private random token of at least 32 UTF-8 bytes.
2. On every backend, set `accessToken` to the new token and temporarily set `previousAccessToken` to the old token; reload/restart backends.
3. Update every proxy `accessToken` to the new token and reload/restart proxies.
4. Verify signed state delivery and logins on every backend.
5. Clear `previousAccessToken` on every backend immediately after the rollout.

Both keys are validated for minimum strength and must differ. The previous key is accepted for handshake and signed plugin messages only while explicitly configured.

## Provider identity semantics change

If Mojang or Floodgate changes UUID/linking semantics, close the network before upgrading either provider. Back up the database and plugin directories, record the old provider versions and run `/maxauth authaudit`. Do not delete or rewrite rows in `*_identities` manually and do not convert the account to cracked merely to bypass a mismatch. Reproduce one Java and one Bedrock login in staging with the exact proposed versions. If verified provider UUIDs differ from stored identities, preserve both identifiers and wait for a MaxAuth migration/recovery implementation for that provider change; keep production on the last known compatible versions meanwhile.
