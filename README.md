# Scarlet SMP Bot — configurable build

## Customize everything in `settings.json`
- `server.ip`, `server.port`, `server.version`
- `bot-account.username`
- `utils.auto-auth.registerPassword` and `loginPassword` (separate values)
- `utils.auto-auth.registerCommand` / `loginCommand`
- `playerPvp.targetMode` (`random_online_player`), `excludePlayers`, `tpaCommand`, wait/retry and ranges
- `utils.after-auth-commands` (`/spawn`, `/sm27`, `/rtp`)

Use `{registerPassword}`, `{confirmPassword}`, and `{loginPassword}` in command templates. Example defaults:
- register: `/register {registerPassword} {confirmPassword}`
- login: `/login {loginPassword}`

The auth fallback sends register first for a new account, then login if the server says the account is already registered. Auth plugin messages differ, so check logs and adjust command templates if your server uses different syntax.

## Kit command
Install Skript on the Paper server. Copy `scripts/ScarletBot_Loadout.sk` to `plugins/Skript/scripts/`, then run `/sk reload ScarletBot_Loadout`. Give permission if needed:
`/lp user ShadowMiner27 permission set scarlet.botkit true`

## Run
1. Install Node.js 20+.
2. Run `npm install`.
3. Run `npm start`.
4. Open the dashboard at `http://localhost:5000/` when running locally.

## Hosting / Dashboard URL
The dashboard is served at `/` on the same web port as the app. A hosting provider generates the public URL after you deploy and expose the app's HTTP port (use the provider's assigned `PORT`). The final panel address will be the provider's public URL, e.g. `https://YOUR-APP-DOMAIN/`; that exact URL cannot be known before deployment. The `/logs` and `/tutorial` pages are also available on the same domain.

## Important
- Keep `settings.json` private: it contains server and account credentials. Do not publish it in a public GitHub repository.
- The bot's PvP module selects a random eligible online player, skips names in `excludePlayers`, sends the configured TPA command, and attacks only after an acceptance message is detected.
- This project has passed a Node.js syntax check but has not been live-tested against your Minecraft server. Auth/TPA messages vary by server plugins.


## Hit-to-retaliate PvP mode
The bot runs the configured `/spawn`, `/sm27`, and `/rtp` post-auth commands. It checks for armor from the kit after the kit command has had time to run. Player PvP starts only when a nearby player hits the bot, and it stops when that target is lost or moves beyond the configured range. Set `playerPvp.retaliateRange`, `attackRange`, and `stopRange` in `settings.json` as needed.


## Combat and kit troubleshooting
- The bot must send `/sm27` as `ShadowMiner27`; running `/sm27` as your own player intentionally gives you nothing.
- During retaliation, the PvP module now suppresses circle-walk/random-jump/mob-combat movement so those modules do not pull the bot away from its target.
- Critical hits are Minecraft-timing dependent; the bot uses Mineflayer PvP movement/attack behavior but cannot guarantee every hit is a crit.


## Automatic kit after death
- The bot listens for its death and respawn events. After respawning it sends the configured `utils.respawnKitCommand` (default `/sm27`) and then checks/equips available armor.
- The Skript command must be installed and reload successfully on the server, and the bot account must be named `ShadowMiner27` for the bot-only kit guard to allow it.
- Configure `utils.respawnKitDelayMs` if your server needs more time after respawn before accepting commands.
- This was syntax-checked locally; it has not been live-tested on your server.


## 10-bot PvP team + new flow (latest)
**Team (`playerPvp.botTeam`)**: BlazeWarden, FrostViper, CrimsonHawk, IronSpecter, StormBreaker, NovaSlayer, GhostRaider, ThunderFang, VenomKnight, AbyssReaper. They never target each other or send /tpa to each other (`teamProtection`). Run one copy of this project per bot and only change `bot-account.username`.

**Flow**: join -> /register or /login -> /spawn -> `/sm27` ONLY if no full armor set (or empty inventory) -> /rtp -> `/tpa <random online player>` -> PvP starts when the player accepts (bot gets teleported) -> on death: respawn -> /spawn -> /sm27 -> /rtp -> /tpa again. If a full armor set is worn, `/sm27` is skipped (economy).

**Combo**: wind charge (with jump) -> mace smash while falling -> spear poke at 3-4.4 blocks -> sword; pearls to close gaps; totem in off-hand; golden apples at low health.

**Resupply**: when pearls / wind charges / totems / apples / food / weapons run low (or an armor piece breaks) the bot sends `/sm27supply <item> <amount>`.

**Skript**: copy both `scripts/ScarletBot_Loadout.sk` and `scripts/ScarletBot_Supply.sk` to `plugins/Skript/scripts/`, then `/sk reload ScarletBot_Loadout` and `/sk reload ScarletBot_Supply`.
No permission node is needed any more - the bots are recognised by name (keep AuthMe or another login plugin so nobody can fake those names).
`/lp creategroup scarletbots` then `/lp group scarletbots permission set scarlet.botkit true` and `/lp user <BotName> parent add scarletbots` for each of the 10 names.
Not live-tested: Skript item/enchant syntax depends on your Skript and Minecraft versions.

## Fight controller (latest)
- Own chase/attack loop (no mineflayer-pvp for players): pathfinder follow when far, direct sprint + strafe + jump when close, attacks with per-weapon cooldown every tick the target is in reach.
- Anti-stuck every ~1.2 s without progress: jump-sprint -> sideways jump -> allow digging -> pearl / wind-charge escape -> /spawn + /rtp re-roll.
- Mace smash: jump + wind charge under feet, switch to mace, hit while falling; Wind Burst enchant chains up to `combo.maceChain` hits. Cooldown `combo.windCooldownMs`.
- Idle movement (look-around, hotbar cycling, random jump, teabag) is paused while a fight is running. Permanent anti-afk sneak is turned off.
