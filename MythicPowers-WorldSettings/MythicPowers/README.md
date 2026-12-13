# MythicPowers (Paper 1.21.11)

On their first join, every player goes through **the Awakening**: a ritual in front of them that rolls 1 of 20 powers
(see below). Then they **choose their abilities** (1.29.0): every power has 5 abilities and 3 ultimates to choose from
(Erebus 7 and 3), 162 in all, and every player uses 3 of them (2 abilities and 1 ultimate) plus the power's passive.
The rarest rarity is **???**: it holds only Erebus, and 1 roll in 100 lands on it.

## The Awakening (how a power is rolled)
It plays in the world in front of the player, in four acts:

1. **The ladder.** The rarities light up rung by rung, from Common at the bottom to ??? at the top, each with its
   real chance (`★★★★★★ ??? 1.0%`). The player's soul streams out of their chest and gathers into an orb of light
   on the bottom rung.
2. **The climb.** The soul charges up (shaking, pulling in light, a rising tone, the next rarity's name flickering) and
   breaks through to the next rarity, again and again, up to the one that was rolled. Every charge looks the same, so
   nobody can tell when it will stop, and sometimes it charges one more time and fizzles: "…so close". From Epic up a
   heartbeat joins in, from Legendary up lightning crackles down onto it, and the player's own sky turns to dusk, then
   night, then a storm. Players nearby see how high it got ("Steve's power is awakening: MYTHIC").
3. **The choosing.** Every power of that rarity bursts out of the soul and circles it like a roulette, the one under
   the ▼ glowing with its name below. One by one they are knocked out ("✖ Glacier") until only one is left. Erebus
   swallows the others in a black hole (??? has only Erebus, so seven other powers circle it to be swallowed),
   Starfall smashes them with meteors, Umbra burns them away under a black sun.
4. **The bond.** The power's three slots appear around it ("? ? ?", since the player hasn't chosen them yet) and sink
   into it one by one, then it flies into the player's chest: the title, the chat card and (for rare rolls) the server
   announcement. A few seconds later the "Choose an ability" menu opens (see below).

A boss bar follows the whole roll: the rarity reached (one notch per rarity), then the powers left, then the power.
Sneaking skips straight to the bond (the power is decided before anything is shown, so skipping or quitting can't
change it). The scene moves closer in tight spaces and shrinks under low ceilings. Settings under `roll:` in
config.yml: `style` (`awakening`, or `wheel` for the classic spinning wheel), `skippable`, `dramatic-sky`, and
`erebus-intro`, `starfall-intro`, `umbra-intro` for those three endings. Reverse Cards and admin rerolls (also rigged
ones) use the same roll; a reroll opens with "FATE REWRITTEN" instead of "THE AWAKENING".
All visuals are custom, with no Minecraft blocks or particles as the main effects. They are drawn with coloured light panels in
each power's exact colours: laser beams, light pillars, spark rings, flashes, ghost silhouettes and glowing floor sigils.
Projectiles, black holes, meteors and orbiting crystals use the power's own custom-textured orb.
The HUD and menus show each player's own keybinds (swap-offhand and sneak), so a player who rebinds F to G sees G.

Every power and ability type has its own custom-textured icon: a black hole, a blood moon, a chronosphere and so on.
These are textured heads, so no resource pack is needed. They show in the Awakening, in the menus, on the hotbar bar
and inline in chat (`/power list`).

Extra effects:
- A sigil under your feet, a crown of round orbs, a pulse of light and the ability name floating above you on every cast.
- Ultimates fire a pillar of light into the sky, and nearby players see what you cast.
- An X-shaped flash of light shards and a ring of light on every hit, and rings bursting out of every explosion.
- A "soul shatter" with your power's icon rising where you kill a player.
- Glowing orbs of your power (its custom icon) that always circle you: 3 by default (Erebus twice as many),
  `vfx.aura-orbs` sets how many.
- Sparks of your power's colour drifting up around you (and a glowing ring at your feet from an intensity of 1.8).

`vfx.intensity` (1.0 by default since 1.20.0) sets how many effects every power makes. From 1.8 up, every power also
gets extra layers: twin beams, double implosions and a halo on every cast. Above 2.0, more intensity adds effects more
slowly (Erebus's 10 makes about 4.5× the sparks of a normal power). `vfx.max-sparks-per-tick` (50 by default) caps how many
flying sparks the whole server makes per tick, and `vfx.max-live-effects` (800 by default) caps how many effects can be
on screen at once (sparks and glows, and since 1.16.0 also beams, pillars, flashes and Erebus's black holes), so the
biggest ultimates (like Starfall's finale) don't lag the server or the players. With `vfx.auto-reduce` (on by default)
the plugin also watches the server: while a tick takes 40 ms or more on average every effect limit is halved, from 50 ms
it is quartered and the light around players pauses, until the server catches up. Only the looks are skipped, never
what an ability does. Still laggy? Lower `vfx.intensity` or `vfx.aura-orbs`, or try `vfx.style: vanilla`.
Orbs and sparks are hidden for players who are invisible or vanished (vanish plugins).

You can turn each effect off under `vfx:` in `config.yml`.

## Choosing your abilities (1.29.0)
Every power has a pool of abilities: **5 abilities and 3 ultimates** (Erebus: 7 and 3), 162 in all, 100 of them new in
1.29.0. Every player uses **3** at a time, in 3 slots: ability 1, ability 2 and the ultimate.

1. Right after the roll, the **Choose an ability** menu opens with 3 of the power's abilities. The player picks one for
   ability 1.
2. When a kill unlocks ability 2 (5 kills by default), the menu opens again with 3 more of the abilities they don't
   have yet.
3. When the ultimate unlocks (20 kills), they pick 1 of the power's 3 ultimates.

The menu is three dark cards side by side, each with a coloured top edge (orange, teal, pink). A card shows the
ability's type in small letters (like `ᴍᴇᴛᴇᴏʀ`), its name, a **NEW** badge for the 100 new abilities, the number key that
picks it, what it does, the effect it puts on enemies, a line, and its numbers (`ᴅᴀᴍᴀɢᴇ  none → 4.5❤ on impact`,
cooldown, size, duration), with a row of three bars that shows which slot it is for. The header says
`ᴀʙɪʟɪᴛʏ 2 ᴜɴʟᴏᴄᴋᴇᴅ` and lists what the player has so far; the footer says **Press 1–3 to pick** (with the player's own
hotbar keys). Click a card, or point the mouse at the menu and press 1, 2 or 3.

- **Closed it without picking?** That's fine: the slot stays empty, and the 3 cards stay the same until one is
  picked. `/power choose`, pressing the empty ability's key, clicking it in `/power`, or the `[Choose now]` button in
  chat opens it again. It also opens a few seconds after joining, so players who had a power before 1.29.0 choose too.
- Picks stay until the player gets a new power (a reroll or a Reverse Card starts over with fresh choices).
- An ability the server turned off (`powers.<power>.abilities.<number>.enabled: false`) is never offered.
- `/power` shows your 3 slots (an empty one says "click to choose") and a **📖 Every ability** button; the Codex shows
  every power's abilities and ultimates; `/power info` and the HUD show what you picked.
- Admins: Server Settings → Players → a player → **✦ Ability picks** shows their 3 picks, and shift+click resets them
  (they choose again). The same: `/power resetpicks <player>`.
- Settings (`choices:` in config.yml, or Choices in `/power config`): `choices.enabled: false` turns choosing off, so
  every power has its first two abilities and its first ultimate (the ones it had before 1.29.0);
  `choices.open-automatically: false` sends a chat message with a click instead of opening the menu by itself.

Every power still has exactly 3 abilities in use, Erebus included (it had 5 slots until 1.29.0). No two abilities of
one power share a type, so every choice plays differently (powers can share types with each other since 1.29.0: with 8
abilities each there are too many for every power of a rarity to have its own).

## Turning MythicPowers on and off (1.30.0)
Admins can switch the whole plugin off and on again without removing the jar from the plugins folder:

- `/power plugin off`: nobody can use powers anywhere. No rolls (also no Reverse Cards), no abilities, no passives, no
  HUD, orbs or effects, kills don't count, and every key does its normal Minecraft job again. Rolls that are playing stop
  (the rolled power stays theirs), and abilities that were already cast fade out without hurting anyone. Players who
  type `/power` are told MythicPowers is turned off.
- `/power plugin on`: everything comes back at once: passives and orbs, rolls for players without a power, and the
  choice menu for anyone with an ability to choose.
- `/power plugin` (or `status`): shows whether it is on, with a [Turn on] / [Turn off] button. `toggle` flips it.

Nobody loses anything: powers, kills, ability picks, keybinds and trusted players all stay. The switch is also the first
button in `/power config` (shift+click turns it off, so it can't happen by accident) and `plugin.enabled` at the top of
config.yml (change it by hand, then `/power reload`). It stays the way you set it after a restart, and admins who join
while it is off get a reminder with a [Turn it on] button. Only `mythicpowers.admin` can switch it.

## Per-world settings (works with Multiverse-Core)
Admins can turn the whole plugin on or off for each world with `/power settings`:

- `/power settings` lists every world (vanilla and Multiverse) with a clickable **[Turn on] / [Turn off]** button.
- `/power settings disable [world]` turns powers off. With no world name, it uses the world you are standing in.
- `/power settings enable [world]` turns them back on, and `/power settings toggle [world]` switches them.

In a **disabled** world:
- nobody rolls: the first-join spin, `/power`, `/power roll` and `/power reroll` all wait
  until the player is in an enabled world;
- abilities can't be cast, and the F key just swaps hands like normal;
- passives (potion effects, no fall damage, rebirth, poison immunity, heal on kill) are off;
- the cooldown HUD, orbiting orbs and ambient effects don't show;
- kills there don't count toward unlocks, and abilities can't hit anyone standing in it.

Players keep their power. It comes back the moment they walk, portal or `/mv tp` into an enabled world.
The setting is saved by world name in `config.yml` under `disabled-worlds`, so it also works for Multiverse
worlds that aren't loaded yet. MythicPowers loads after Multiverse-Core (`softdepend`) but doesn't need it.

## Settings menu (one menu for everything)
Admins see a **⚙ Server Settings** button in the `/power` menu (also in the Codex). It opens one menu with
**everything**, so nothing needs a command or editing config.yml by hand, and there's no restart:

- **Every setting** in `config.yml`: rolls, rarity chances, unlock kills, damage, protection, ultimates,
  effects, passives, controls, HUD, visual effects, Reverse Card, and a folder for every power. For each power:
  on/off, roll chance (the folder shows the real chance, like "1.0%, about 1 in 100"), visual intensity, unlock
  kills, its passive, and for every ability: on/off, name, damage (in hearts), finale damage (for big final blasts),
  cooldown (in seconds), radius, range, duration and the effect it puts on enemies.
- **🌍 Worlds**: click a world to turn powers on or off there (Multiverse worlds too, even ones that aren't loaded).
- **👥 Players**: click an online player to give them a power, reroll it, do a rigged reroll (you pick what the
  wheel lands on), remove it, set their kills, reset their cooldowns or give them Reverse Cards.
- **⟳ Reload config.yml**: after you edited the file by hand.

Admins in a world where powers are off get the settings menu when they type `/power`. `/power config` and
`/power settings` still work and open the same menus.

Settings added in 1.8.0:

| Setting | What it does |
|---|---|
| `powers.<name>.abilities.<slot>.enabled` | Turn a single ability off. Casting it just says it's turned off |
| `powers.<name>.abilities.<slot>.effect` | What the ability does to whoever it hits: NONE, SLOW, ROOT, BLIND, DARKNESS, WITHER, POISON, BURN, FREEZE, LEVITATE, WEAKNESS, NAUSEA, KNOCKUP, PULL, LIFESTEAL, GLOW, SILENCE or RANDOM |
| `powers.<name>.passive.enabled` | Turn a power's passive off (potion effects and specials like no fall damage) |
| `powers.<name>.passive.effects` | The passive's permanent potion effects, like `[SPEED 2, STRENGTH 1]` (2 = level II), `[]` for none |
| `effects.<effect>-seconds` / `-level` | How long each effect lasts and how strong it is (slow, root, blind, darkness, wither, poison, burn, freeze, levitate, weakness, nausea, glow) |
| `effects.knockup-strength` / `pull-strength` | How hard Knock-up launches and Pull drags enemies |
| `vfx.hit-rings` / `cast-crown` / `ambient-sparks` | Turn the rings on hits, the crown of orbs on casts, and the drifting sparks on or off |
| `vfx.aura-orb-size` / `aura-orb-distance` | How big the orbs circling each player are and how far out they fly |
| `roll.starfall-intro` | Turn Starfall's meteor intro on the wheel on or off (`roll.strikedown-intro` before 1.26.0) |

| Item | How to change it |
|---|---|
| 📁 Folder | Click to open |
| On/off | Click to switch |
| Number | Left click +, right click -. Shift+left click opens a number pad: ±0.01 to ±100, reset, or type an exact number |
| Choice (like an ability's effect) | Left click: next option, right click: previous, shift+left click: type it |
| A passive's potion effects | Its own menu: left click a potion effect for +1 level, right click for -1 (0 = off) |
| Unlock kills | Its own menu: the kills each ability needs, +1/-1 per click (shift: ±5) |
| Announced rarities | Its own menu: click a rarity to switch it |
| Text (ability names, the card's item) | Click, then type the new value in chat |
| Anything | Shift+right click resets it to the default |

Every setting says what it does: its comment from your `config.yml`, the plugin's own comment if your file is older
than the setting, or a built-in explanation. Every power and ability setting is explained, including what radius,
range and duration mean for that ability's type (a wall's radius is half its width, a decoy's range is how far it
walks, and so on). Damage also shows hearts, and durations show seconds.
Changes are saved and applied immediately, like `/power reload`.
You can also jump straight to a section with `/power config damage`, or to a power with `/power config power erebus`.

Since 1.22.0 every page of the menu also has:

| Button | What it does |
|---|---|
| 🔍 Search | Type a word (like `cooldown`, `erebus`, `burn` or `lag`) and see every setting that matches, wherever it is. Also `/power config search <words>` |
| ✎ Changed settings | Every setting that isn't at its default, with the folder it's in. Shift+right click one to reset it. Also `/power config changes` |
| ↶ Undo | Takes back your last change (up to 30), including a whole folder reset |
| ⚠ Problems | Mistakes in config.yml: typos, wrong values, settings that don't exist. Click one to go to it; shift+right click a setting that doesn't exist to delete it. Also `/power config problems` |
| ↺ Reset this folder | (top right, in a folder with changes) Puts everything in the folder back to its default. Shift+click |

Changed settings are gold with a ✎, and every folder says how many settings changed inside it. A power's folder lists
its abilities with their damage and cooldown, and an ability's folder shows its damage, final blast, cooldown, radius,
range, duration and effect at a glance. Numbers can't be set outside what they allow (like 0 to 1 for armor bypass).

## Editing config.yml by hand
`config.yml` explains itself: a header with the units (hearts, seconds, ticks, blocks) and a table of contents, then 14
numbered sections where every setting says what it does and its default. At the bottom, every power has a block that
says its rarity, roll chance and passive, and every ability a block with its name, type and description; each ability
line ends with what that number means for it (`radius: 4.0  # Half the wall's width in blocks`), and timed durations
show their seconds. The plugin rewrites those comments each time it loads, so they always match your numbers (it
never changes a number).

After `/power reload` (and in the console at startup) the plugin lists any mistakes it finds: a setting that doesn't
exist (with "did you mean ...?"), text where a number belongs, an effect or option that doesn't exist, a number out of
range, an unlock list that's too short. Each one uses its default until it's fixed, and admins see a clickable notice
when they join. A file that can't be read at all is never overwritten. The first time 1.22.0 starts it keeps a copy of
your old file as `config-before-1.22.yml` and gives your file the new explanations (your values stay the same).

## Reverse Card (craftable reroll)
A red **⟲ REVERSE CARD ⟳** lets a player reroll their own power. Craft it with 8 netherite ingots around a
nether star (the star the Wither drops):

```
N N N
N ★ N      N = netherite ingot, ★ = nether star
N N N
```

Right-click the card to use it up. A red "REVERSE!" flash plays, then the power wheel spins again. You always get a
different power from the one you had, and your player kills are kept. The card won't work while you're rolling or in
a world where powers are disabled (`/power settings`). If you walk into one during the flash, you get the card back.
It can't be used as paper in other recipes.
Admins can give cards with `/power givecard [player] [amount]`. Settings are under `reroll-card:` in config.yml.
Without a resource pack the card is a glowing piece of paper with a red name. If you add a pack with a real
reverse-card texture, put its number in `reroll-card.custom-model-data`.

## ??? : Erebus, the rarest power
**???** is the rarity above Mythic (★★★★★★), and **Erebus** is the only power in it. Unlike the other rarities it has
a straight chance: **1 roll in 100** (1%) lands on ???, whatever the other weights are; they share the other 99%.
Change it with `rarity-weights.SECRET` in config.yml or Rarity Weights › ??? in `/power config` (a percent from 0 to
100). Rerolls use the same chance, but never land on the power you already have.

**Erebus is the strongest power of all**: the most abilities to choose from (7 abilities and 3 ultimates), and they hit
the hardest (5 hearts a hit, half a heart more than any other power, and Devourer of Stars' two final blasts do 3 hearts
each), 10× the effect intensity of a normal power (its own
cap is 20) and effects only it has: a small black hole over your head, twice as many orbs, a black hole with void
lightning on every cast and every hit, and its own roll intro (`roll.erebus-intro`). `vfx.erebus-extra-sparks-per-tick`
gives Erebus extra sparks once the server-wide `vfx.max-sparks-per-tick` is used up. When someone rolls it, the whole
server sees "??? HAS AWAKENED".

Since 1.29.0 Erebus has 3 slots like every power (it had 5): the same keys (Shift + F once, twice, three times) and the
same unlock kills (ability 2 at 5, the ultimate at 20; `powers.erebus.unlock-kills` can set its own). Its 5 old
abilities are all still there to choose from. The first start turns Erebus's old default unlock list `[0, 5, 10, 15, 25]`
into `default` (your own list keeps its first, second and last number), and an Erebus player's own keys for ability 1,
ability 2 and the ultimate are kept. `power-guide.html` lists every ability with its numbers.

## Umbra and Starfall
Umbra and Starfall were in the top rarity with Erebus until 1.26.0; now they are **Mythic**, so they roll like every
Mythic power (weight 4, about 1.1% each) and hit like one (4.2 hearts a hit). Since 1.28.0 they also have 3 abilities
like every Mythic power (2 abilities and the ultimate; they had 5). They kept their ultimates and their effects: Umbra
has 3× the effect intensity of a normal power and Starfall 6×.

| Power | Passive | Abilities | Ultimate |
|---|---|---|---|
| ◉ **Umbra** | Solar Fury: Strength I | **Burning Gaze** (a ray of corona fire that burns), **Moon's Maw** (a small eclipse that drags enemies in and blinds them) | **Dying Star**: a burning black sun whose flares sweep the ground and whose pulses throw everyone back, then it explodes like a dying star |
| ⚡ **Starfall** | Skyborn: Speed II, Fire Resistance, Strength I and no fall damage | **Skybrand** (brands up to 5 enemies, then lightning strikes each one), **Meteor Mace** (a cone of lightning that silences) | **Heavenfall**: a black hole and a black sun circle each other in the sky, lightning strikes down every enemy nearby, meteors fall on every enemy player within 100 blocks, then the two collide in one colossal blast |

Rolling Starfall on the wheel plays its own intro instead of the normal one: two meteors fall out of the sky and
smash the wheel, it explodes, and a huge "⚡ STARFALL ⚡" appears where it was. Starfall players also crackle
with lightning all the time, and lightning slams down onto every hit they land.

Starfall's meteors reach as far as its ultimate's range (`powers.starfall.abilities.3.range`, 100 blocks by
default). Every enemy player in that range (the 40 closest) gets meteors dropped around them. The meteors follow the
same rules as every ability: no damage where PvP is off, in worlds where powers are disabled, or to creative players.

## Every power plays differently
No two abilities of one power share a type, so every choice in the menu plays differently. (Until 1.29.0 the rule was
that no two powers of the same rarity share a type; with 8 abilities per power that isn't possible anymore, so the 3
abilities each power had before still follow it, and the new ones follow the per-power rule.) Besides beams,
projectiles, shockwaves, dashes, teleports, vortexes, barrages, chains, prisons, eruptions, auras, marks, cataclysms
and waves, 1.6.0 added nine new types:

| Type | What it does | Used by |
|---|---|---|
| Boomerang | Thrown where you look, flies back to you and hits everything both ways | Zephyr, Nightfall, Odinson |
| Trap | Hides where you look and springs when an enemy steps close, dragging everyone nearby in | Graviton |
| Wall | A wall of light in front of you: enemies who touch it are thrown back, arrows bounce off it | Tremor, Geode, Seraph |
| Tether | Links you to the enemy you look at, hurts them every half second and drags them back if they run | Nightfall |
| Totem | Summons an orb on a stem of light that shoots the closest enemies every half second | Tremor, Nightfall, Tengu |
| Leap | Jump up and slam down where you look, with no fall damage | Tremor, Graviton, Ashborn, Odinson |
| Ray | A beam you keep pouring out for a few seconds; it follows your aim | Ember, Umbra |
| Decoy | You turn invisible and leave a glowing double that explodes | Wraith |
| Black Sun | Umbra's ultimate (Dying Star): sweeping corona flares, pulses that throw everyone back, then a supernova | Umbra |

1.16.0 added two more:

| Type | What it does | Used by |
|---|---|---|
| Cone | A blast that hits everyone in a cone in front of you at once (walls block it) | Tengu, Starfall |
| Tornado | A whirlwind that travels along the ground the way you look, drags enemies in and hits everyone inside every half second | Tengu |

1.29.0 added eight more, for the 100 new abilities:

| Type | What it does | Used by |
|---|---|---|
| Meteor | A circle of light marks the spot you look at and closes in, then one huge impact hits everyone inside and throws them back (`duration` = ticks before it lands) | Starfall, and ultimates of Erebus, Umbra, Ember, Tremor, Graviton, Geode, Ashborn |
| Field | A zone on the ground that hits everyone standing in it every half second; they can walk out. With `range: 0` it is around you and follows you | Nightfall, Ember, and ultimates of Erebus, Seraph, Wraith, Glacier, Vampire, Tengu |
| Barrier | A shell of light around you: you get Resistance (`effects.barrier-resistance-level`, II by default), enemies who touch it are hit and thrown back, arrows bounce off | Cipher, Tremor, Geode |
| Hook | Throws a hook at the enemy you look at and yanks them to your feet | Nightfall, Vampire, Graviton, Odinson |
| Swap | You and the enemy you look at trade places; they are hit, and so is everyone near where you land | Erebus, Cipher, Wraith, Pandora |
| Volley | A fan of bolts (`duration` = how many); each hits the first enemy it reaches. One bolt does 2× a hit shared by the bolts | Seraph, Wraith, Zephyr, Aeon, Geode, Ashborn, and Pandora's ultimate |
| Hex | Curses the enemy you look at (an ultimate: up to 5 in front of you); it hits them, and everyone within `radius` of them, every second | Erebus, Nightfall, Aeon, and ultimates of Cipher, Wraith, Pandora |
| Frenzy | A burst around you, then for a while you have Speed, Strength and Resistance (`effects.frenzy-*-level`: III, I and I by default) | ultimates of Starfall, Ember, Vampire, Zephyr, Ashborn |

Updating to 1.6.0: the 35 abilities that changed type got new names and numbers. Their old settings in `config.yml`
(`powers.<power>.abilities.<slot>`) are reset to the new defaults automatically the first time 1.6.0 starts.
Every other setting stays as you had it.

## Config
Every power has its own section under `powers:` in config.yml, filled in automatically. Each section has:
on/off, roll chance, visual-effect intensity, unlock kills, and the name, damage, cooldown, radius, range and
duration of every ability. An ability's `damage` is in hearts and is exactly what one hit does (`finale-damage` is
exactly what its final blast does, for abilities that have one); its `cooldown` is exactly how many seconds it takes
to recharge. Nothing is multiplied on top; the only limit is `damage.max-per-cast` (7❤ by default): one cast never takes
more than that from one player, so nothing one-shots (0 turns it off). Global options include `vfx.intensity`, effect durations,
passive settings and worlds where powers are disabled. Apply changes with `/power reload`.
If config.yml has a mistake (like a missing space after `:`), the plugin says so in the console and never saves over
the file. `/power reload` keeps the current settings until the file is fixed. If the server starts with a broken
config.yml, the default settings are used until you fix it and run `/power reload`.

## Controls
**F** (Swap Item With Offhand) swaps items between your hands like normal Minecraft: weapons, shields, totems,
anything. Abilities are cast by holding **Shift** while tapping F:

| Key | Action |
|---|---|
| **F** | Swaps hands, like normal |
| **Shift + F** | Ability 1 |
| **Shift + double-tap F** | Ability 2 (unlocks at 5 player kills) |
| **Shift + triple-tap F** | Ultimate (unlocks at 20 player kills) |
| `/power cast 1/2/3` | Same, for keybind mods |

Every power uses these 3 keys, Erebus too (since 1.29.0). Ability 1 fires about a third of a second after the tap,
because the plugin waits to see if more taps follow. Pressing the key of a slot you haven't chosen yet opens the
choice menu.

`controls.layout: classic` brings back the controls from before 1.17.1, where F alone casts ability 1 (so F can't swap
hands): F = ability 1, Shift + F = ability 2, Shift + double-tap F = ultimate. Kill requirements, the double-tap speed
and kill-farm protection are set in `config.yml` (`unlock:` and `controls:`).

`unlock.reset-kills-on-death` (1.28.0, off by default; also in `/power config` → Unlock): when it's on, a player who
dies loses all their kills, so their abilities lock again until they get the kills back. Only deaths in worlds where
powers are on count. They get a message telling them how many kills they lost.

### Your own keybinds
Those are the keys everybody starts with. Each player can give every ability their own key with `/power keybinds`
(or Controls in the `/power` menu): it shows every ability with its key. Clicking one opens a list of keys and a
**Press a key** button: click it, press the key (or Shift combo, or 2-3 taps) you want, and it is saved. Picking a key
another ability already has swaps the two. The list has 52 choices (counting "no key"), on two pages:

| Keys | Notes |
|---|---|
| F (1-3 taps), Shift + F (1-3 taps) | F on its own still swaps hands unless 1 tap of F casts something |
| Shift + 1 to 9 | While sneaking that hotbar key casts instead of picking the slot |
| Shift + mouse wheel up / down (1.24.0) | The hotbar slot doesn't move. While sneaking, the number key next to your slot counts as a scroll too |
| Shift + Q, Shift + left click at the air | Q needs an item in your hand; hitting a mob doesn't count as a click |
| Shift + right click at the air (1.24.0) | Needs an item in your hand, and the item isn't used; clicks on blocks still build |
| Shift + Jump, Shift + Sprint | |
| 2 or 3 taps of Shift (3 taps: 1.24.0) | With both in use, a double-tap waits a moment to see if a third tap comes |
| Shift + double-tap W, A, S or D (1.24.0) | You only shuffle a little, so it rarely goes off by accident |
| Double-tap A, S or D (1.24.0) | A dash, like in other games. Not W: double-tapping W is how you sprint |
| Double-tap Jump or Sprint (1.24.0) | Holding Jump down doesn't count |
| Sprint (Ctrl) + F, Q, left click, right click, 1 to 9, mouse wheel up / down (1.25.0) | The sprint key works like a second Shift: these count while it is held and Shift isn't. Sprint + Q casts instead of dropping the whole stack. With toggle sprint on, it counts as held while sprinting is toggled on |
| Shift + double left click / double right click at the air (1.25.0) | With both a single and a double click in use, one click waits a moment for a second. Holding the right button down counts as a double click |
| Hold Shift for 1 second, standing still (1.25.0) | Pressing Shift again, letting go or walking cancels it. Standing still while sneaking (at a ledge) casts it too |
| No key | Only `/power cast` works |

How fast the taps must be is `controls.double-tap-ticks`. A player's keys are saved on them and stay when they log out; "Back to the server's keys"
undoes them. Players see that whole list with their own key names in the "Keys you can choose" book of
`/power keybinds`, on the "Press a key" button, in chat while "Press a key" waits (a countdown shows above the hotbar),
and when they hover `/power keybinds` in `/power help` or in the message after rolling a power.

Any key works, but Minecraft only sends a server the keys that have a Minecraft control on them (swap hands, drop,
attack, use, sneak, jump, sprint, walk forwards/left/backwards/right, hotbar 1-9, and the mouse wheel). For a key like R, a player first puts one of those controls on R in
Options → Controls → Key Binds (for example "Swap Item With Offhand"), then presses R in "Press a key". When nothing
arrives, the plugin explains this in chat. Every menu and the HUD show each player's own keys.
`controls.custom-keybinds: false` turns picking off, so everyone uses `controls.layout` and `/power keybinds` only
shows the keys.

## Trust
`/power trust <name>` (or the Trusted Players button in `/power`) keeps your abilities off a player: no damage, no
effects, no pulls or knockback, and their pets are safe too. Offline players can be trusted as well. It works one way,
so the trusted player gets a message with a [Trust them back] button. Each player's list is saved on them.
`trust.enabled: false` turns it off for everyone; `trust.max-trusted` limits how many players one player can trust
(0 = no limit).

## Commands
Players need `mythicpowers.use` (everyone has it by default) to cast abilities, roll, open the menu and use Reverse Cards.
Take it away with a permissions plugin to keep someone from using powers.

- `/power` (aliases `/powers`, `/mp`): opens your power menu (abilities, live cooldowns, lock status, passive), or spins if you have no power yet
- `/power list`: every power in chat with every ability it has to choose from, only you see it. Hover a power for its
  full details, or an ability for what it does.
- `/power choose`: the "Choose an ability" menu for your next empty slot (1.29.0)
- `/power keybinds` (or `/power keys`): see the key for each of your abilities and change it
- `/power trust <player>`: your abilities never hurt that player (or their pets) anymore; `/power untrust <player>`
  undoes it, `/power trusted` lists who you trust, and `/power trust` alone opens the Trusted Players menu
- `/power info`, `/power hud`, `/power roll`
- `/power recipe`: opens a menu showing how to craft the Reverse Card (you can't take anything out of it)
- Admin (`mythicpowers.admin`): `/power plugin <on|off|toggle|status>` (all of MythicPowers on or off, see above),
  `/power reroll [player]`,
  `/power reroll set <player> <power>` (the roll plays as usual but ends on the power you pick), `/power set <player> <power>`, `/power reset <player>`,
  `/power resetcd [player]`, `/power resetpicks <player>` (forget their ability picks so they choose again),
  `/power kills <player> [amount]`, `/power reload`,
  `/power settings [enable|disable|toggle] [world]`, `/power givecard [player] [amount]`, `/power config [section]`

## Damage vs armor
Abilities go through the normal damage event (so claim/region plugins still work). Any damage that armor,
Protection IV or Resistance removed is then put back. With `damage.armor-bypass: 1.0` (the default), full Prot IV netherite
takes the same ability damage as no armor. Lower the value in `config.yml` (for example `0.6`) if that is too strong.

Every ability's damage is set in its power's folder, in hearts: `powers.<power>.abilities.<slot>.damage: 4` means every
hit does exactly 4❤, to players and mobs alike. Nothing is multiplied on top and nothing caps it. Abilities that end in a
big final blast (vortexes, cataclysms, tethers and the ultimates of Erebus, Umbra and Starfall) also have `finale-damage`:
exactly what that last blast does. Rarer powers start with harder hits. Cooldowns are exactly their seconds, counted from
the cast, and a change counts straight away, even for a cooldown that is already running (only Grimoire's passive makes its own
cooldowns shorter). An ability's `duration` (in ticks, 20 = 1 second) is exactly how long it lasts, and Aeon's Backtrack takes
you exactly that far back (before 1.16.0 timed abilities were at least 1 second long, ultimates 2, and a rewind stopped
at 6 seconds).

The default numbers (1.20.0 balance) give every power real damage, and nothing one-shots a player: one cast never
takes more than 7❤ from a player (`damage.max-per-cast`), even an ultimate they stand in the whole time, so it takes two
abilities to kill someone at full health. The rarities are close together, so a Common power still hurts:

| | Common | Rare | Epic | Legendary | Mythic | ??? (Erebus) |
|---|---|---|---|---|---|---|
| One hit | 3❤ | 3.3❤ | 3.6❤ | 3.9❤ | 4.2❤ | 5❤ |
| An ultimate's hit | 4❤ | 4.3❤ | 4.6❤ | 4.9❤ | 5.2❤ | 6❤ |

Erebus and Starfall have Strength I since 1.20.0 (it was III and II, which made a sword crit almost a one-shot); Erebus
got Resistance I instead.

A boomerang does 60% of a hit each way and a wall or barrier 60% per touch. Several missiles or waves share 130% of a
hit, and the bolts of a volley (they fan out, so only some reach one enemy) share 200%. An ability that keeps hitting
(vortexes, auras, rays, barrages, fields, hexes...) spreads 120% of a hit over its whole duration (an ultimate 160%),
never under half a heart per hit, and a final blast does half a hit. The 100 new abilities of 1.29.0 follow the same
rules. Cooldowns are 12 to 36 seconds for
abilities and 2 to 3 minutes for ultimates. Updating moves every damage, final blast, cooldown, passive and effect limit
that is still at its old default to these numbers; numbers you changed yourself stay.

The protection against fast kills (`damage.protection`) is off by default, because it makes some hits smaller than
their number. With `enabled: true`, ability damage beyond 10❤ in 4 seconds is reduced by 50% (`burst-cap: 10`,
`burst-reduction: 0.5`), but never below half a heart per hit (`min-per-hit: 0.5`), and a player above half health
can't die to a single hit. All of these are in hearts.

Updating to 1.15.0: each power's `max-damage-per-hit` is gone, and so are the hidden 1.5x-6x bonus hits inside some
abilities. The first time 1.15.0 starts it writes a `finale-damage` for every ability with a final blast, worked out from
your old settings, so those blasts hit players exactly as hard as before. It also turns the protection off; turn it back
on in `/power config` if you want it.

Updating to 1.13.0: older versions multiplied every ability's damage by `damage.multiplier`, the rarity and the power's
`damage-multiplier`, and cooldowns by `cooldowns.multiplier` and the power's `cooldown-multiplier`. Those settings are
gone. The first time 1.13.0 starts, it works out the real damage (in hearts) and cooldown of every ability from your
old settings and writes them in, so abilities hit players and recharge exactly as before.

## The 20 powers
| Rarity | Chance | Powers |
|---|---|---|
| ??? | 1% | Erebus |
| Mythic | 5.5% | Pandora, Aeon, Odinson, Umbra, Starfall |
| Legendary | 7.4% | Cipher, Ashborn, Tengu |
| Epic | 19.6% | Seraph, Nightfall, Graviton, Grimoire |
| Rare | 22.9% | Wraith, Vampire, Geode |
| Common | 43.6% | Ember, Glacier, Tremor, Zephyr |

1.26.0 gave every power a new name:

| Now | Before | | Now | Before |
|---|---|---|---|---|
| Erebus | Void | | Seraph | Light |
| Starfall | StrikeDown | | Nightfall | Dark |
| Umbra | Eclipse | | Graviton | Gravity |
| Pandora | Chaos | | Grimoire | Arcane |
| Aeon | Chrono | | Wraith | Shadow |
| Odinson | Thor | | Vampire | Blood |
| Cipher | Null | | Geode | Crystal |
| Ashborn | Phoenix | | Ember | Inferno |
| Tengu | Susanoo | | Glacier | Frost |
| Tremor | Terra | | Zephyr | Gale |

Players keep their power (a player who had Void has Erebus, and is told so once when they join), and commands still
accept the old names (`/power set Steve void`). The first time 1.26.0 starts it keeps a copy of your file as
`config-before-1.26.yml`, then moves every power's folder in config.yml to its new name (`powers.void` →
`powers.erebus`) with every number in it, and renames `roll.void-intro`, `roll.strikedown-intro`,
`roll.eclipse-intro` and `vfx.void-extra-sparks-per-tick` the same way. The old Voidborn weight becomes the 1% ???
chance, Umbra's and Starfall's damage that was still at the old default moves to the Mythic one, and Starfall's first
three abilities start with their new numbers. Anything else you changed stays.

1.27.0 gave every ability and every passive a new name too (bold = the ultimate):

| Power | Passive | Abilities |
|---|---|---|
| Erebus | Primordial | Spear of Nothing · Starless Step · Hungering Shards · Unbeing · **Devourer of Stars** |
| Starfall | Skyborn | Skybrand · Meteor Mace · **Heavenfall** |
| Umbra | Solar Fury | Burning Gaze · Moon's Maw · **Dying Star** |
| Pandora | Mischief | Jinx Chain · Wild Tide · **The Box Opens** |
| Aeon | Borrowed Time | Time Needle · Backtrack · **Frozen Hour** |
| Odinson | Odin's Blood | Thunder Throw · Bifrost Leap · **Ragnarök** |
| Cipher | Encrypted | Redact · White Noise · **Zero Field** |
| Ashborn | From the Ashes | Cinder Flight · Pyre Dive · **Ashen Sky** |
| Tengu | Mountain Spirit | Wing Slash · Feather Fan · **Storm Torii** |
| Seraph | Halo | Dawnbreak · Sanctuary · **Choir of Spears** |
| Nightfall | Dusk Stalker | Crimson Sickle · Night Leash · **Scarlet Moon** |
| Graviton | Weightless | Crater Drop · Gravity Snare · **Collapsar** |
| Grimoire | Quickcast | Rune Darts · Binding Glyph · **Final Chapter** |
| Wraith | Unseen | Hollow Twin · Veil Strike · **Ghost Waltz** |
| Vampire | Lifedrinker | Bloodletting · Bite Mark · **Bloodfeast** |
| Geode | Crystalline | Shard Trail · Prism Wall · **Amethyst Tomb** |
| Ember | Kindled | Scorch Beam · Firebreath · **Magma Rain** |
| Glacier | Frozen Hide | Hailstone · Cold Snap · **Deep Freeze** |
| Tremor | Stoneskin | Stone Bulwark · Groundbreaker · **Titan Pillar** |
| Zephyr | Windrunner | Slipstream · Air Razor · **Hurricane** |

What they do didn't change. The first time 1.27.0 starts, every ability name in config.yml that is still the old
default gets its new name (a name you typed yourself stays), and `passives.spellweaver-cooldown-reduction` becomes
`passives.cooldown-reduction`.

1.28.0 cut Umbra and Starfall to 3 abilities like every Mythic power. Umbra lost Penumbra and Ring of Fire, Starfall
lost Bolt Rush and Cloudburst. The first time 1.28.0 starts, the abilities they kept move to their new slot in
config.yml with every number you set (Umbra: Moon's Maw 4 → 2, Dying Star 5 → 3; Starfall: Meteor Mace 3 → 2,
Heavenfall 5 → 3), and their 5-number unlock-kills becomes `default` (ability 2 at 5 kills, the ultimate at 20), or
keeps your own numbers for the abilities that are left.

1.21.0 took twenty powers out: Astral, Tempest, Verdant, Tidal, Fate, Gorgon, Soul, Venom, Nebula, Abyss, Quantum,
Nightmare, Prism, Anansi, Hydra, Quetzalcoatl, Anubis, Ouroboros, Banshee and Kitsune. Their settings are cleared from
`config.yml` the first time 1.21.0 starts, and a player who had one of them gets a new spin the next time they join.

## Every ability to choose from (1.29.0)
Players pick 2 abilities and 1 ultimate. The number is the ability's folder in config.yml
(`powers.<power>.abilities.<number>`): the abilities each power had before 1.29.0 keep their numbers (1, 2 and the
ultimate 3; Erebus 1 to 5), so nothing in your config.yml moves. **NEW** marks the 100 new ones.

| Power | Abilities | Ultimates |
|---|---|---|
| ◈ Erebus | 1 Spear of Nothing (beam) · 2 Starless Step (teleport) · 3 Hungering Shards (projectiles) · 4 Unbeing (mark) · 6 Null Exchange (swap, **NEW**) · 7 Hollow Star (vortex, **NEW**) · 8 Entropy (hex, **NEW**) | 5 Devourer of Stars (oblivion) · 9 Dead Star (meteor, **NEW**) · 10 Starless Night (field, **NEW**) |
| ⚡ Starfall | 1 Skybrand (mark) · 2 Meteor Mace (cone) · 4 Falling Star (meteor, **NEW**) · 5 Thunderstep (dash, **NEW**) · 6 Lightning Rod (totem, **NEW**) | 3 Heavenfall (judgement) · 7 Starstorm (barrage, **NEW**) · 8 Storm Avatar (frenzy, **NEW**) |
| ◉ Umbra | 1 Burning Gaze (ray) · 2 Moon's Maw (vortex) · 4 Solar Flare (shockwave, **NEW**) · 5 Umbral Step (teleport, **NEW**) · 6 Crescent Flame (wave, **NEW**) | 3 Dying Star (corona) · 7 Fallen Sun (meteor, **NEW**) · 8 Firestorm (tornado, **NEW**) |
| ✺ Pandora | 1 Jinx Chain (chain) · 2 Wild Tide (wave) · 4 Bad Omens (projectiles, **NEW**) · 5 Mix-Up (swap, **NEW**) · 6 Jack-in-the-Box (trap, **NEW**) | 3 The Box Opens (cataclysm) · 7 Curse of the Box (hex, **NEW**) · 8 A Hundred Evils (volley, **NEW**) |
| ⌛ Aeon | 1 Time Needle (beam) · 2 Backtrack (time warp) · 4 Countdown (hex, **NEW**) · 5 Stasis Trap (trap, **NEW**) · 6 Hands of the Clock (volley, **NEW**) | 3 Frozen Hour (prison) · 7 The Last Second (vortex, **NEW**) · 8 Domino Effect (chain, **NEW**) |
| ᚦ Odinson | 1 Thunder Throw (boomerang) · 2 Bifrost Leap (leap) · 4 Lightning Arc (chain, **NEW**) · 5 Mjölnir's Call (hook, **NEW**) · 6 Thunderclap (shockwave, **NEW**) | 3 Ragnarök (barrage) · 7 Thunderstorm (tornado, **NEW**) · 8 Wrath of Odin (waves, **NEW**) |
| ∅ Cipher | 1 Redact (mark) · 2 White Noise (wave) · 4 Null Line (beam, **NEW**) · 5 Transpose (swap, **NEW**) · 6 Firewall (barrier, **NEW**) | 3 Zero Field (prison) · 7 Divide by Zero (vortex, **NEW**) · 8 System Purge (hex, **NEW**) |
| ❂ Ashborn | 1 Cinder Flight (dash) · 2 Pyre Dive (leap) · 4 Flame Feathers (volley, **NEW**) · 5 Ember Wreath (aura, **NEW**) · 6 Phoenix Cry (cone, **NEW**) | 3 Ashen Sky (cataclysm) · 7 Phoenix Fall (meteor, **NEW**) · 8 Firebird Form (frenzy, **NEW**) |
| ⚔ Tengu | 1 Wing Slash (cone) · 2 Feather Fan (tornado) · 4 Flash Cut (dash, **NEW**) · 5 Spinning Fan (boomerang, **NEW**) · 6 Mountain Descent (leap, **NEW**) | 3 Storm Torii (totem) · 7 Blade Dance (aura, **NEW**) · 8 Storm Domain (field, **NEW**) |
| ✦ Seraph | 1 Dawnbreak (beam) · 2 Sanctuary (wall) · 4 Radiance (shockwave, **NEW**) · 5 Wings of Dawn (leap, **NEW**) · 6 Feather Storm (volley, **NEW**) | 3 Choir of Spears (barrage) · 7 Sacred Ground (field, **NEW**) · 8 Eye of Heaven (ray, **NEW**) |
| ☽ Nightfall | 1 Crimson Sickle (boomerang) · 2 Night Leash (tether) · 4 Night Hook (hook, **NEW**) · 5 Crimson Mire (field, **NEW**) · 6 Night Terror (hex, **NEW**) | 3 Scarlet Moon (totem) · 7 Red Night (cataclysm, **NEW**) · 8 Bat Swarm (aura, **NEW**) |
| ⊗ Graviton | 1 Crater Drop (leap) · 2 Gravity Snare (trap) · 4 Attraction (hook, **NEW**) · 5 Implosion (shockwave, **NEW**) · 6 Dark Matter (projectile, **NEW**) | 3 Collapsar (vortex) · 7 Falling Moon (meteor, **NEW**) · 8 Gravity Prison (prison, **NEW**) |
| ᚨ Grimoire | 1 Rune Darts (projectiles) · 2 Binding Glyph (mark) · 4 Chain Lightning (chain, **NEW**) · 5 Rune Trap (trap, **NEW**) · 6 Blink Spell (teleport, **NEW**) | 3 Final Chapter (cataclysm) · 7 Arcane Torrent (ray, **NEW**) · 8 Living Tome (totem, **NEW**) |
| ◐ Wraith | 1 Hollow Twin (decoy) · 2 Veil Strike (teleport) · 4 Shadow Rush (dash, **NEW**) · 5 Switch (swap, **NEW**) · 6 Shadow Knives (volley, **NEW**) | 3 Ghost Waltz (aura) · 7 Gloom (field, **NEW**) · 8 Haunting (hex, **NEW**) |
| ✚ Vampire | 1 Bloodletting (wave) · 2 Bite Mark (mark) · 4 Blood Bond (tether, **NEW**) · 5 Blood Hook (hook, **NEW**) · 6 Bat Form (teleport, **NEW**) | 3 Bloodfeast (vortex) · 7 Crimson Tide (field, **NEW**) · 8 Bloodlust (frenzy, **NEW**) |
| ❖ Geode | 1 Shard Trail (eruption) · 2 Prism Wall (wall) · 4 Crystal Shards (volley, **NEW**) · 5 Crystal Shell (barrier, **NEW**) · 6 Crystal Bloom (trap, **NEW**) | 3 Amethyst Tomb (prison) · 7 Crystal Comet (meteor, **NEW**) · 8 Amethyst Spire (totem, **NEW**) |
| ♨ Ember | 1 Scorch Beam (beam) · 2 Firebreath (ray) · 4 Fireball (projectile, **NEW**) · 5 Burning Ground (field, **NEW**) · 6 Combustion (shockwave, **NEW**) | 3 Magma Rain (barrage) · 7 Meteor Strike (meteor, **NEW**) · 8 Wildfire (frenzy, **NEW**) |
| ❄ Glacier | 1 Hailstone (projectile) · 2 Cold Snap (shockwave) · 4 Ice Wall (wall, **NEW**) · 5 Frost Spikes (eruption, **NEW**) · 6 Ice Slide (dash, **NEW**) | 3 Deep Freeze (prison) · 7 Permafrost (field, **NEW**) · 8 Blizzard (tornado, **NEW**) |
| ▲ Tremor | 1 Stone Bulwark (wall) · 2 Groundbreaker (leap) · 4 Fault Line (eruption, **NEW**) · 5 Quake Stomp (shockwave, **NEW**) · 6 Rock Armor (barrier, **NEW**) | 3 Titan Pillar (totem) · 7 Mountain Fall (meteor, **NEW**) · 8 Sinkhole (vortex, **NEW**) |
| ༄ Zephyr | 1 Slipstream (dash) · 2 Air Razor (boomerang) · 4 Gust (wave, **NEW**) · 5 Wind Step (teleport, **NEW**) · 6 Feather Darts (volley, **NEW**) | 3 Hurricane (aura) · 7 Twister (tornado, **NEW**) · 8 Gale Force (frenzy, **NEW**) |

Updating to 1.29.0: nothing you set in config.yml changes. The new abilities get their own folders with the default
numbers, Erebus's old default unlock list `[0, 5, 10, 15, 25]` becomes `default` (a list you set yourself keeps its
first, second and last number), and the explanations that talked about 5 abilities are rewritten. Players who already
have a power keep it and choose their abilities the next time they join (the menu opens a few seconds after joining).
