# Klaverjas: web pages

**Published 9 Dec 2026** at https://tobiaskummer.de/klaverjas/ (owner's request). Earlier: **draft, not published** (owner, decisions log Q46: the free Play parts prepared now; the upload key,
the Play account and its fee wait for the owner, Q4 and Q20). Meant for
`https://tobiaskummer.de/klaverjas/`, the way Asterism's pages are published
(docs/toolchain_and_publishing.md section 3; the folder per app is that section's open question).

- `privacy.html`: the English privacy policy, the URL for the Google Play listing and the Data
  safety form (reachable on its own, no sign-in).
- `privacybeleid.html`: the Dutch twin, for the players the app is written for (owner, Q51: English
  and Dutch, no German page; "je"). Keep both saying the same.
- The Play Data safety answers that go with this policy: `store/klaverjas/play_data_safety.md`.

Play takes the English URL. **Rewritten 9 Dec 2026 for the one purchase (Q149):** the earlier text said the app never goes online, held no internet permission and had no purchases.

## What each statement rests on (checked 28 Oct 2026 against the code and a release-built bundle)

| Statement | Where it is true |
|---|---|
| No connection of its own; the internet permission only for Google Play Billing (rewritten 9 Dec 2026 for Q149) | No HTTP, socket or WebSocket use in `client/` outside `client/net/table_client.gd`, which nothing in the client calls (only `tools/gate3`, `tools/gate4`, excluded from the release); `verify_bundle.sh` fails a bundle whose permissions are not exactly `ACCESS_NETWORK_STATE INTERNET VIBRATE com.android.vending.BILLING` (the last three from the Play Billing Library) |
| The billing library asks Google Play for the price and ownership at start, ownership again back in front and on "Aankoop herstellen"; Play goes online to answer | `Store.start()` / `Store.refresh()` / `Store.restore()` (`client/store/store.gd`), `PlayBackend` (`client/store/play_backend.gd`) |
| Plays without a connection: the free partijen, or the full game once seen bought | `Store.may_start_partij()`: `owned or partijen_used < FREE_PARTIJEN`; `owned` withdrawn only after Play has answered "not bought" for `WITHDRAW_AFTER_S`, never on a failed check |
| Whether bought and the free partijen used, on the phone, not in the backup | `user://unlock.cfg` (`Store.file`); the backup rules are include lists without it |
| Order details reach the developer through Google Play, never payment details | Google Play's order management (the Play Console); the app receives only the purchase state and token |
| No server, no online play in this version | As above: the online client is not used by the release |
| No analytics, ads or crash reporting | `addons/` holds only GUT (excluded from the release); no such library in the Gradle template overlay (`release/android`) |
| The game in progress | `user://match.json` (`OfflineMatch.save_file`, `client/game/offline_match.gd`) |
| Statistics | `user://statistics.json` (`PlayerStats.FILE`, `client/game/player_stats.gd`) |
| Settings | `user://settings.cfg` (`Settings.PATH`, `client/settings.gd`, the keys in `Settings.save()`) |
| Score pad, team names typed | `user://score_pad.json` (`ScorePad.FILE`, `client/game/score_pad.gd`, `names`) |
| Technical log, last three sessions, stays on the phone | `project.godot` `[debug] file_logging/enable_file_logging=true`, `max_log_files=3`, written to `user://logs/`; the only way to copy it out ("Foutlog kopiëren") is a tester tool, shown only when `SettingsPage.is_tester_build()` (the release preset has no `tester` feature, which `verify_bundle.sh` checks in the exported project) |
| Each saved file has a last good copy beside it | `client/game/safe_file.gd` (`.bak`) |
| What backup and transfer take along | `release/android/res/xml/data_extraction_rules.xml` (Android 12+, cloud backup and device transfer) and `backup_rules.xml` (Android 9 to 11): include lists naming only statistics, settings and the score pad with their `.bak`; `allowBackup` from preset `user_data_backup/allow=true`; `tests/unit/test_android_platform.gd` keeps the lists equal to the file names in the code, `verify_bundle.sh` checks the merged manifest |
| No device ID | Nothing in the release writes one: `Store.device_id` (`client/store/store.gd`) is never set and the class is not used; a future ID file would stay on the phone, as the backup rules are include lists |
| Read aloud through the phone's TTS, offline voice first, off by default | `client/a11y/speech.gd` (Godot's `DisplayServer.tts_*`, Android TextToSpeech; `pick_voice` takes a voice whose name does not say "network" first); `Settings.speech := false` |
| Vibration only for touch feedback, follows the phone until chosen | `Settings.buzz()` (the only `vibrate_handheld` call), `Settings.follow_os()` (`haptic_feedback_enabled`) |

## Keep the policy true

The policy describes the release build as it is. Update it **before** a release that changes any
of these: permissions (now `VIBRATE` and the Play Billing Library's `INTERNET`, `ACCESS_NETWORK_STATE` and `BILLING`), what is stored (the five items above),
the backup rules (the two XML files), read aloud or any other system service the app hands text to,
purchases (one: `full_game`), online play (none now), sharing (none now), ads, or any third-party library
that processes data. Update `store/klaverjas/play_data_safety.md` in the same commit.
