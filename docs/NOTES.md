> Project log. Moved here from the `workspace` branch on 2026-10-30 with every entry up to then (older entries keep the branch names and paths of their day). Append new entries at the end: `## YYYY-MM-DD: <what changed>`.

# Linggango Relic Wiki: overhaul notes (17 Oct 2026)

Output: `dist/Linggango_Relic_Wiki.html` (single file, works offline, 3.67 MB; the original was 3.27 MB).
The task prompt is in `PROMPT.md`; every path or rarity change is listed in `build/changes.csv`.

## Rebuild

See `build/README.md`. In short: `bash build/patches/apply_all.sh` (patches, then `build.py`), then `bash build/check.sh`.
`original/` keeps the uploaded file untouched; `build/transform.py` was the one-off that made the first `data.js` from it.

## What changed

### 1. Paths
- "Act" is now **"Path"** in the UI. Hash links (`#act/…`) and saved filters still work.
- Path `-1` is now **L2 Artifacts**. All 29 items in it are L2 Artifacts sets; they drop by L2 Hostility mob level, and the wiki still says so.
- Three vanilla-boss paths now sit between Path VI and VII: **Path VI (after Zoranth the Forgotten) → Warden → Wither → Ender Dragon → Path VII (after the Elvenite Paladin)**.
  Why this order: in the pack's own stats Zoranth hits for 20, the Wither for 32 with 20 armor, and the Paladin for 30 with 100 armor. The Ender Dragon is required before the Paladin, and the pack's Hardmode ×2.1 turns on after the Dragon and skips the Warden.
- Paths are rebuilt from dependencies. A relic moves up when it, or a relic it is crafted from, needs a Warden, Wither or Ender Dragon drop. That covers Warden Sclerite, Warden Soul, Warden Bone Shard, Nether Star, Pure Nether Star, Wither Force Field, the Dragon treasure bag, Shulker items, End City loot and "End material".
  Dragon's Breath and Echo Shard are **not** treated as gates: Dragon's Breath also drops from the L2 Gravity trait, and Echo Shards come from Ancient City chests.
- **116 relics changed path:** 55 → Ender Dragon, 27 → Wither, 24 → Warden, 10 → Path 0.

### 2. Rarity
- The embedded data has **no in-game rarity field**. The old `r` was a quantile of a score: ≈ 0.21 × Act + 0.41 × Power + gate bonus. The new rarity keeps that model, recomputed on the new paths, and adds:
  - **★ Must-Have** (new top tier, bright gold with a star) for the 7 Celestial Artifacts Etchings and the 4 L2 Hostility Looting Charms. They sort first in every path, list and mod page, and they pass every role filter ("every build"). Each one still shows its *base* power rarity.
  - **Terramity scarce rule:** relics made only from Daemonium Chunk / Daemonium / Iridium plus Path 0 materials move to Path 0 and rank one rarity above that path's usual level, never below their old rarity. That covers 10 moved relics (Crowbar, Dumbbell, Scope Goggles, Pincushion…) and 19 relics in total.
  - **Upgrade rule:** a relic is never rarer than any relic it is crafted from. Example: the old data had Empty Anklet as Rare while Emerald Anklet, which is made from it, was Common.
- **124 relics changed rarity, every change upward.** Distribution: Common 468, Uncommon 408, Rare 341, Epic 223, Legendary 147, Mythic 78, Must-Have 11.

### 3. Plain-English text, icons, visuals
- How-to-get, why-this-path and stat lines are rewritten as sentences. Config keys (`loot.chances.x = 0.03`), attribute modifiers (`DODGE_CHANCE ×base0.05`), loot-table ids (`ancient_city(_ice_box)?`), unresolved format codes (`%.1f%%`) and Minecraft colour codes (`§6`) no longer show. The numbers are unchanged. The original line is kept on each item page under **Raw pack data** (collapsed) and in the hover title of each stat's source badge.
- Vanilla 1.20.1 attribute/effect icons appear inline next to stats: Strength, Haste, Speed, Resistance, the heart, the armor icon, Luck, Fire Resistance, Poison, Wither…
- Path frames show a boss emblem. The vanilla bosses get **CSS 3D heads cut from the 1.20.1 entity textures** (the Wither has all three heads). The modded Keepers use their signature drop from the pack's icons. Each path frame also gets a block-texture backdrop (Sculk, Soul Sand, End Stone, Netherrack…).
- Relics and vanilla weapons float behind the page at three depths, with vanilla particle sprites (enchanting glyphs, glint, sparks). The hero has its own drifting layer, and the item page has orbiting particles.
- The tooltip now follows Legendary Tooltips (gradient border in the rarity colour, notched pixel corners, ornaments from Epic up) and Obscure Tooltips (rising particles from Epic up, shimmer for Mythic and Must-Have).
- The hub has two new sections, **★ Must-Have** and **Vanilla bosses on the Path**, and every path card shows its emblem.
- `prefers-reduced-motion` turns off all decorative motion. Phones have no horizontal scroll (checked at 390 px).

## Sources
- Vanilla boss numbers: [Minecraft Wiki: Warden](https://minecraft.wiki/w/Warden), [Wither](https://minecraft.wiki/w/Wither), [Ender Dragon](https://minecraft.wiki/w/Ender_Dragon). Warden 500 HP, melee 16/30/45; Wither 300 HP (Java), always drops a Nether Star; Ender Dragon 200 HP, 12,000 XP on the first kill.
- Textures: `InventivetalentDev/minecraft-assets` @ 1.20.1 (Mojang assets, used here for a fan wiki).
- Etching drop conditions, boss stats, Hardmode and gates: the pack data already embedded in the wiki.

## Labelled as inference, or not done
- 🔍 The Warden / Wither / Ender Dragon order is this wiki's recommendation; the pack does not gate those bosses. "End material" is treated as needing the Dragon, because the outer islands open only after it dies.
- 🔍 Life Etching drops from *any* mob with ≥ 500 max health. It is placed on the Warden path because the Warden is the first sure target.
- ❌ Linggango and Cisco's modpack assets (boss models, weapon textures, the pack's own tooltip resource packs) were not available: the session had no pack files, and CurseForge, Modrinth and Fandom were blocked. Only icons already in the wiki plus vanilla textures were used.
- ❌ The old "Mid & end game guide" (`#guide`) was already switched off in the original. Its text still says "Act" and has not been rewritten.
- The wiki text stays in English to match the in-game item names.

## v3 (pack files available)
- Data now comes from the real Linggango V6.6.5b4 files plus the 7 curio mods the user added (downloaded from CurseForge/Modrinth). A headless Forge 1.20.1 server with the pack dumped every item's **in-game rarity** (26,652 items) and every entity's base attributes (2,716).
- **In-game rarity** is shown next to the wiki tier, in the exact colour the game uses (vanilla, Brutality, Confluence, Celestial Core, Enigmatic Legacy, Lethality rarities read from the jars). 1,589 of 1,676 relics are verified; the rest say "Unverified" (MAR Relics, Ars Extensions, Fallen Traits, L2 Artifacts jars could not be loaded on the server).
- **Fix:** Chaotic and Truth Etching do not need the Catastrophe Scroll (their loot modifiers in celestial_artifacts-1.6.5.jar have no curio condition).
- **Boss stats** on each path page are the effective values the player faces: base attributes + the pack's HP bonus (armageddon_mod_config.toml) + Hardmode ×2.1 after the Ender Dragon (Warden excluded). Confirmed true from config: Hardmode follows the Ender Dragon and skips the Warden; the Dragon is needed before the Elvenite Paladin (Titan's Insigna needs Khyros's Tears from the Dragon bag); the Nether opens after Eldorath.
- **3D bosses:** the 14 Keepers' own GeckoLib models (Armageddon jar) and Bedrock models of the Warden, Wither and Ender Dragon, rendered with three.js. One shared WebGL renderer draws every on-screen stage through scissor viewports; tier headers use portraits rendered once in idle time.
- **Tooltip** reproduces Tooltip Overhaul as configured by Linggango: compact layout, palette by in-game rarity, notch corners, glint gradient, mod-name and rating footer, emerge animation.
- Hub uses Linggango's own title background and logo from its FancyMenu config. Animated item textures (.mcmeta) play on item pages and tooltips.
- Performance work (effects kept): icons are shared Blob URLs instead of inline base64 per tile, hover is handled once per animation frame without DOM sweeps, tile pop-ins only run for tiers entering the viewport, 3D stops when nothing is on screen. Long tasks after load fell from 10.2 s to about 2.7–5 s in this GPU-less container (software raster); real GPU frame times will be far lower but were not measurable here.

## v5 placement rules (path = when you can realistically get it; "earliest" = with luck)
1. Random loot (structure chests, Suspicious Bags, archaeology, ordinary mob drops) sits on Path 0 however low the chance; recipes held back only by such loot follow it down.
2. Dimension locks: Nether-only loot and recipes with a Nether-only material start at Path V (the pack locks the Nether until Eldorath); End loot needs the Ender Dragon.
3. Boss drops are never random loot; a side boss's drops share one path, placed by that boss's strength.
4. Evolution chains ("upgraded from", "evolves from", "fed a Nether Star") count as ingredients, and a recipe is never earlier than any curio it is made from.
5. L2 Hostility Looting Charms (trait drops read from the jar and the pack's kubejs overrides): with the Unpolished charm (Path III), trait mobs drop Ghast Tear, Blaze Rod, Wither Skeleton Skull, Netherite Scrap, Shulker Shell and more. Trait-level-1 drops move the path itself; level 3+ drops (rare early) move only the earliest path.
6. More Relics stats are rebuilt from the mod's classes (the old data was ×100).

## v5 (desktop/laptop polish and fixes)
- Sidebar filters and header search now apply on Path, Slot and Mod pages, in place, with a "Filters on" notice and an empty state. Before, the list ignored them and the first click jumped to the tier list.
- 3D boss framing fits the model's height (Iron Colossus' head and the Wither were clipped).
- Paths with no 3D boss (Path 0, L2) no longer show a 360 px empty box; the emblem sits in the title.
- Item page: art moved into the right column (no dead space under the title); ID no longer wraps; Copy works on file:// via a fallback.
- Boss note hides raw ids like `(armageddon_mod:iron_remote)`; path ledes start with a capital; item breadcrumb says Home like every other page; Must-Have text no longer repeats itself.
- Hub hero copy no longer runs under the 3D Keeper at ≥1101 px.
- `<title>` moved into `<head>`, `color-scheme: dark`, meta description; one visible focus ring.
- `build/out/` is now committed, so `python3 build/build.py` reproduces `dist/` without the pack files.

## v6 (game UI redesign, desktop and laptop)
- One new stylesheet, `build/style.game.css`, replaces style.css, style.extra.css, style.v4.css and style.v5.css. `build/style.keep.css` keeps the tooltip, recipe window, CSS boss heads, mod-family patterns and keyframes from the old files.
- The look comes from Minecraft's own GUI: grey bevelled containers, inset item slots, stone buttons with the blue hover, black text fields, vanilla rarity colours (white, yellow, aqua, magenta, gold, red; gold ★ for Must-Have).
- The home page is a title screen: panning panorama, logo, yellow splash text, stacked buttons, and version text in the corners.
- The Path is an advancement tree that snakes across two rows; the Warden, Wither and Ender Dragon get challenge (spiked) frames.
- Path pages show the boss with a boss bar above its stats. Curio cards are dark tooltip-style entries with the name in its rarity colour.
- 3D now runs only on Path pages: the Keeper on the home hero and the WebGL portrait snapshots are gone (emblems use the Keeper's signature drop icon). The floating relic background is off.
- Desktop and laptop only (1280–1920 px). Below 900 px the layout stacks so it stays usable, but it is not designed for phones.

## v7 (merge: v5 wiki + gear + game UI)
- Base is now the newest wiki: the v5 the user uploaded plus the weapon and armor tier lists from branch `claude/laughing-mccarthy-82nfi5` (commit 6a05c82). v6's game UI and the v5 fixes were ported onto it. Earlier work on this branch had started from the older 17 Oct wiki by mistake.
- Sources: `build/src/` (template.html, v5.css, data.js, gear_data.js, fx3d.js, app.js, gear.js) split out of that branch's built HTML, plus `build/style.game.css`. `python3 build/build.py` writes `index.html` and `dist/`; `--raw` builds the v5 look without the skin. Gear data is regenerated with `build/gear/build.sh` (needs the pack zip and jars).
- Naming: the progression as a whole is **The Path**; each stage is an **Act** (Act 0–I, Act II … Warden Act, Ender Dragon Act).
- Game skin now also covers Gear (tier rows of inventory slots, stone-button filters), Builder (slots as item slots), Bosses (boss bar, GUI cards) and Mechanics (GUI tables).
- Fixes: opening a `#gear…`, `#g…` or `#gs…` link directly showed the tier list (gear.js loaded after the first render; the first render now runs after it). Boss list showed "⚔ null" damage for the Ender Dragon. Raw ids in boss notes, lowercase ledes, copy fallback, 3D framing, title in head, dark color-scheme, as in v5/v6.

## v8 (design direction: one dark scale; first data pass)
- UI and background now share one dark value range. The light-grey vanilla containers (#c6c6c6) on a dark deepslate world were the "one light, one dark" clash; containers, slots, buttons and fields now use the dark GUI scale of dark-mode resource packs (Default Dark Mode, Fresh UI), with a thinner 2 px bevel, a soft top light and deep drop shadow. Tooltip slot is dark too. Token names stay the same, so pages pick it up from `:root` in `build/style.game.css`; the "dark-mode coherence layer" at the end of that file holds the overrides.
- Data: 37 More Artifacts effects that said "+Armor", "+Movement speed", "chance to…" now carry the numbers from the mod's own config defaults (moreartifacts 1.5.5, CommonConfig.class via javap), and 10 mob drops got their chances (Bezoar 5%, Vitamins 40%, Fast Clock 2%, Desert Charm 2%, Wither Shard 25%, Shulker Heart 15%, Enderian Scarf 1%, Shackle 1%, Ender Dragon Claw 25%, Magic Quiver 1%/4%). Script: `build/patches/moreartifacts.py` (idempotent). The pack may override these in its config; recheck with the pack files.
- Still vague (no numbers yet): about 135 effects, mostly Summonity (31), Terra Curio (34), Enigmatic Addons/Legacy (15), Terramity (9), Ars Nouveau (5). Terra Curio on Modrinth is 0.2.0 with renamed ids, so it may not match the pack's `confluence:` items; use the pack's own jar.
- Known bugs left for the fix session: item page "How to get it" step text wraps one word per line; some gear tiles show two-letter placeholders instead of icons (Old GPU, The Rift Piercer, Axe of Lightning, Dinosaur Bone Club).

## v9 (content pass: logic and accuracy)
- Branch rule: `main` is the only working branch from now on.
- Found that `#guide` and `#unobtainable` redirect to Home; the guide text lives on only through Pack mechanics (`mechPage` calls `guide()`), so that is where the fixes below show.
- Looting Charms were placed by hand-written notes that contradicted their recipes. Now from the recipes: Unpolished = Act III (Goblin Lord's Gilded Plate + Emerald Totem, Arion's summon item; Arion no longer "unlocks" it), Magical = Act V (Celestial Netherite, Nether), Chaotic = Ender Dragon Act (Wanderer's Fallen Shard, End; was "after Vaedric"), Miraculous = Act XI (Helionite from Zoranth Newborn; was "Act X"). Act table, L2 table, boss-route notes and trait-hunting text agree now.
- Act table notes moved to the right rows: Phantom Finger is Act 0–I (was under Arion), Infinity Glove is Act IX (was under Vaedric), Demon Heart sits with the Wither/Dragon row (was under Iron Colossus). Removed the raw config key `is_nether_blocked`; "Khyros's Tears for Titan Insigna" → "Khyros's Goldened Tears for Titan's Insigna"; the Sanghor "ladder 69 → 102" note now says what it means (rung 8's value instead of rung 7's).
- Nyxaris: its bag gives the materials (Shadow Fragment, Shadowed Ingot), not the three Act XII curios as the old text said.
- Footer no longer says the pack doesn't gate the Ender Dragon (it does, through the Paladin's summon item).
- Data wording (`build/patches/text.py`, idempotent): "+2 slot Head" → "+2 Head slots", "+slot minion" → "+N minion slot(s)", "Spellbook 12 slot" → "12-slot spellbook", full stops on every source line, "The Calamities's" → "The Calamities'", "the Ender Dragon's". 18 "Hardest ingredient: X — from <boss> bag" lines named a crafted curio as if it dropped from the bag (Blindfold, Guardian's Crystal, Colossal Shield…); they now say X is crafted with the bag item.
- Numbers (`build/patches/fx_numbers.py`): 92 effects that said "+Armor", "+Attack speed", "+minion damage" now carry the values from the wiki's own stat lines (Summonity, Terra Curio, Terramity, Unique Accessories, Enigmatic). Heart of the Automaton's effect was cut off ("+2.5 tim"); fixed.
- Still vague: about 45 effects whose stat lines are missing or ambiguous (Artifacts game-rule values, Goety robe "Resistance: 85", Ars bangles with two speed lines, Ball n' Chain "+4 knockback resistance").

## v10 (read the modpack itself: Linggango-V6.6.5b4.zip + its 476 jars)
- Downloaded the pack zip (CurseForge file 9071626) and every jar of its manifest, then read configs, KubeJS scripts, tags, recipes, loot tables and lang files directly. Tools: `build/pack_audit/` (see its README); all data edits are patches in `build/patches/`, re-run with `build/patches/apply_all.sh`.
- Verified, no change needed: every curio name matches the game's lang (incl. the pack's renames in `kubejs/client_scripts/lang.js`); every curio slot matches the `curios:*` tags; all 1327 Keeper locks match `linggango_tweaks:gated/<tier>`; More Artifacts config in the pack equals the mod defaults (138/138 keys), so the v8 numbers stand; Goety robes 85%; Hardmode ×2.1 from `armageddon_mod_config.toml` (mod defaults 2.5/2.0).
- Pack mechanics table rewritten from the comments in `linggango_tweaks-common.toml`: damage floor, per-hit cap, boss intake (30 s, 3 s burst = 10%), boss health reset (Wither, Dragon, Warden, Elder Guardian back to 50% if everyone who hurt it dies), mob stages (after Arion / after the Dragon), Keeper Ladder (what the 200 × (rung/10)³ levels are: +1% mob health and damage each; the 10 rungs; The Discord is not one), damage types ×1.25/×1.5 and ×0.75/×0.5, Perfect Hit 5% ×1.5, invasions 8% per night / 3-day cooldown, Terramity stacking 50%/25%.
- Recipes: the wiki's recipe reader missed the pack's `e.remove({id})` lines (134 of them). Focus Scarf, Spring, Chthonic Curse Bracelets and Die of Revival now say their recipe is removed; Ring of the Seven Virtues / Seven Curses, Necronomicon and Rose of Temptation gained the pack's own KubeJS recipes; Darkest Scroll's duplication recipe added.
- Tag slots in recipe grids showed odd members (Glacian Fur for wool, Vexing Archwood Log for logs, Framed Glass, Treated Stick, Flying Fish Boots…); they show a vanilla member and the text says "any Wool / any Log…" (23 items).
- Mob drops recomputed from loot tables: Brain of Confusion 15% (was 5%), Hand Drill 100% (34%), Frog Leg 100% (10%), Ultra Sniffer drops 44% each (50%), Bat: Radar 41%, Compass and Depth Meter 14% (were 1% / 0.67%). The pack runs TerraCurio 0.1.13, not the 0.2.0 on Modrinth.
- Pack tooltips added: Lost Engine (lightning destroys inventory items), Ring of Redemption (don't wear with the Seven Curses ring), the nine Brutality math charms (need the Scientific Calculator). Artifacts values filled from the pack's gamerules (Vampiric Glove heals at most 3 per hit, pack changed it from 6; Snorkel 15 s).
- Not done yet: 148 loot-only curios whose source (structure mods, code drops) has no loot table to check; chest chances; Act placement was not re-derived.

## v11 (pack pass 2: chests, difficulty modifiers, icons, item-page layout)
- Terra Curio puts its curios into vanilla chests through loot modifiers keyed on the vanilla table id; the wiki only listed modded structures. 34 curios now start with "Vanilla chests (Terra Curio adds it): …" (Jungle Temple 100% for Eye of the Golem and Feral Paws, Shipwreck 30% for Aglet/Flipper/Sailfish Boots/Tsunami in a Bottle, Igloo 100% Flurry Boots, Stronghold library 100% Trifold Map…). `build/patches/tc_chests.py` (+ `tc_chests.json` cache).
- Lean Drops, No Cheese and Horrible Scavenger are optional Difficulty Enhancement modifiers (Medium / Expert / Master), off unless the player picks them; the wiki had them as always-on rules. Pack mechanics, the Tech & Magic table and the footer say so now; chances on the wiki are without them.
- Gear: 119 of the 180 weapons/armor with a two-letter placeholder now have their real icon (their item model uses `forge:separate_transforms`, whose GUI texture the first icon pass did not read; `build/pack_audit/gui_icons.py`, `build/patches/gear_icons.py`). The other 61 (Travel Optics, Hazenn's Stuff, Mekanism gear) only have GeckoLib 3D models; they show a weapon/armor glyph with a tooltip saying so.
- Item page "How to get it" no longer wraps one word per line (the step was a grid, so every inline piece became a cell); step numbers use the body font (the pixel font drew 2 like 8). `ol.how` selectors because v5.css's `ol.how li` outranked the skin.
- Footer notes the re-check against the pack (20 Oct 2026).
- Left: chest chances for Artifacts / Iron's Spells sub-tables (they are rolled through parent tables, so a flat read overstates them; `build/pack_audit/chests.py` shows the raw values only); 148 loot-only curios whose source is code (Suspicious Bag, MCreator bag procedures, Enigmatic Die) are unchecked; 3D icons for the 61 GeckoLib items could be rendered with `build/geo2three.js` later.

## v12 (tiles: cleaner and faster)
- Removed the bottom-left "used to craft another curio" mark from tiles (and its legend entry); the item page still lists what each curio is used in.
- Tile icons 48 → 40 px so they sit inside the slot with a margin (animated sprites keep their frame crop).
- Removed the gold pulse on rare tiles: it animated a `drop-shadow` filter on every Legendary/Mythic/Must-Have icon, a full repaint each frame. The static glow stays. The hover shine sweep (`.sh`) is gone too.
- Speed with the same look: tile icons only animate while on screen (one IntersectionObserver, plus a MutationObserver so tiles added later are watched); off-screen tiers skip layout and paint (`content-visibility:auto`). Home page in this GPU-less container: 13 fps → about 45–53 fps.

## v13 (logic and layout sweep)
- Boss stats now apply the pack's `kubejs/data/linggango/attributesetter/entity/entitybalance.json` overrides (BASE replaces, ADDITION adds), then the Armageddon HP bonus, then Hardmode ×2.1 for bosses after the Dragon (`build/patches/boss_stats.py`, file copied to `build/patches/entitybalance.json`). Before, the boss cards showed the mod's own values: Warden 500 HP / 0 armor (pack: 700 / 20 / 35 dmg), Wither 300 / 4 / 2 (pack: 500 / 20 / 32), Zoranth 16 armor / 28 dmg (pack: 50 / 20), Sanghor 70 dmg (pack 42 → 88.2 in Hardmode). The boss-route notes already had the pack values, so the two now agree.
- Small text and numbers use the body face: the pixel face drew 9 like 3, 5 like 8 and 2 like 8 (readers saw "Sanghor 387 HP", "Warden 800 HP"). The pixel face stays on headings.
- Pack mechanics tables: zebra rows were light grey with light text; now dark.
- Bosses, boss pages and Pack mechanics drop the curio filter sidebar (`body.noside`), which did nothing there.
- Curio list cards rebuilt: icon | name, slot · mod, then rarity and Act chips. Before, v5 and the skin both pinned the Act numeral and the rarity badge over the name, and Mythic showed an empty red box (badge text in the badge colour).
- Builder: a filled slot is one chip (icon + name | ×) instead of two overlapping 54 px squares; stat totals label percentage lines "(%)" so "Armor +4" and "Armor (%) −50%" read as two different bonuses; the note points to the Effects tab (there is no Effects page).
- Boss page: "Side bosses to farm before it" no longer lists the Wither and Ender Dragon under the Warden; the Hardmode assumption note is gone where Hardmode does not apply.
- Item page: the art is centred (a leftover `inset:18%` pushed it down-right); the first chip names the mod instead of the frame-style family ("ARCANE", "Relic").
- Mods page and mod pages: the family label ("Relic" on Terra Curio, Artifacts…, "Goety" on Covenant of the Seven) is gone.
- Gear "How to get": recipe types read as ingredients ("A Armor Upgrade a_ A Armor Upgrade") are filtered out, stations have real names (Armor upgrade (Adam's Ars Plus), Goety ritual, Enchanting Apparatus…), ingredient counts are shown (4× Frost Soul) and tags read "any hood".

## v14: Unofficial wiki, boss guides, mechanics, gear logic, Path tree
- Renamed to "Linggango Wiki (Unofficial)" with a fan-wiki disclaimer; Curio browser and Mod pages removed (old links redirect to the search).
- Bosses: HP/damage dropped; each page has a summoning guide (item, where to use it, recipe grid, ingredient sources, Infinite version). Data: `build/patches/summons.json`.
- Mechanics now covers only Goety rituals (all 479, filterable) and AE2 storage, from the Black Book and AE2 bytecode (`goety.json`, `ae2.json`, written to `build/src/wiki_data.js` by `wiki_data.py`).
- Gear: new `gear_gate.py`. It moves 49 items to the Act where their modded material opens (e.g. Old GPU needs Conductite, so Act VII). Tiers are now set by how close an item is to the best one at that Act (S ≥85%, A ≥70%, B ≥55%, C ≥40%). The Tier by Act strip ends with "Outclassed from …".
- Home: "Advancements" wording is gone. The Path is drawn as a main line with each Act's side bosses and elites (from BOSSR) as branches.

## v15: Gear icons, verdicts, home cleanup
- 114 of the 115 gear items without an icon now have one:
  - 53 use flat textures from the jars (`*_inventory`, `*_gui`, `*_icon`, or a resolved `layer0`).
  - 54 are 3D renders: GeckoLib geo, plus 3 Java block-element models, rendered with three.js in headless Chromium (`build/pack_audit/icon2.py`, `icon3.py`, `geo_icon_render.html/.js`).
  - 7 come from the official mod wikis: the Mekanism Jetpack, Free Runners and Scuba gear (wiki.aidancbrady.com) and the Alex's Caves Raygun (alexscaves.wiki.gg). These items use code-built models.
  - Ars Nouveau Spell Bow still has none.
- Gear pages show a verdict line under the title: best tier, the Acts where it holds that tier, and when to replace the item.
- Travel Optics level variants are named "(Lv 1/2/3)". Gear tiles show larger icons.
- Home: removed "Vanilla bosses on the Path"; panels and headings are tinted.

## v16
- Ars Nouveau Spell Bow icon rendered from its GeckoLib model, so all 180 gear items now have an icon.
- Footer credits the mod authors for item art, and the Mekanism and Alex's Caves wikis (CC BY-SA 4.0) for the icons taken from them.
- Curio tile float animation: GPU translate, softer easing, and a rarity-coloured glow on hover.

## v17: Boss attacks and drops, armor renders, pack art, curio tiles
- **Boss pages:**
  - Attacks and drops now come from the decompiled Armageddon procedures (`*OnEntityTickUpdate`, `*EntityDies`, `*TreasureBagRightclicked`). The tables are in `build/patches/boss_info.json`, made by `build/pack_audit/boss_prep.py`.
  - Drop chances are taken from the code; the JEI treasurebag configs are only what JEI displays.
  - Attacks have projectile renders or an icon for the attack type.
- **Armor sets:** 126 sets are rendered worn on a Steve model with three.js, from vanilla-style armor layer textures or GeckoLib armor geo (`armor_prep.py`, `armor_render.html/.js`). 40 broken renders were dropped.
- **Pack art on The Path:** the pack's own Act title strips, plus side-boss screenshots for 30 side bosses (`build/patches/pack_imgs.json`). The quest text itself is encrypted (LGQ1) and was not decrypted.
- **Curio tiles:** 64px, 42px icon on a rarity-tinted radial backdrop. The idle float animation is gone; there is a single hover transform.
- **Other changes:**
  - Gear is renamed Equipment.
  - Warden, Wither, Dragon and Act XII emblems now use Armageddon items.
  - The footer is a 4-column credits block on every page.
  - Removed: Raw pack data, "Why it sits on", the boss curio lists, and the HP on vanilla Act headers.

## v18: Split site build, filters, curio page, Mechanics flow
- **Site build:** `build.py` now writes a 20 kB `index.html` that loads content-hashed `static/*.js|css` files, so browsers cache them and a rebuild always loads fresh. `dist/` stays one self-contained file. `CLAUDE.md` is updated to match.
- **Sidebar:** Index and Source/Mod/Slot are hidden (the Path search bar covers them). The groups are now:
  - **Spell element:** spell schools only (Fire Spell Power and the like; not fire immunity).
  - **Mechanic:** secondary stats read from the effect text (Lifesteal, Armor pierce, Crit, Dodge, Cooldown, Mana, Minions, Reach, Thorns, Damage reduction, Bleed, Rage, Luck/loot, Mining), with the Brutality seasoning tag folded in.
- **Curio pages:**
  - Stats are a clean bullet list, with the source shown in the hover title.
  - Removed "Same mod, same Act" (duplicate of the slot list) and "Wearing two" (already in the side box).
  - The breadcrumb reads Home / The Path / Act.
- **Curio tiles:** 32px art with a black outline. A gentle bob runs only while a tile is on screen (`.vis`). The tile grid uses `content-visibility`.
- **Mechanics:** Goety and AE2 "getting started" are now icon flows with short captions. Block icons are rendered from Java block models (`build/pack_audit/mkicons.py`).
- Guide books: 339 practical tips from the mods' own Patchouli books are shown as "From the guide book" on curio and gear pages, from books such as the Simply Swords Runic Grimoire, the Goety Black Book, the Ars Nouveau Worn Notebook, Enigmatic Legacy and Blood Magic. The extractor is `build/pack_audit/guides.py`. Lore-only entries are filtered out; the data is in `build/patches/guides.json`.

## v19: Side boss pages
- 61 side bosses each have a page at `#side/<name>`, linked from the cards on The Path. Each page has:
  - where to find or summon the boss, including recipes from the jars;
  - 2–5 attacks, taken from the official mod wikis or the jar's lang file;
  - drops from the jar or pack loot tables, with chances estimated from the rolls;
  - sources;
  - a 3D render (37 bosses: 25 GeckoLib renders, 12 from official wikis), next to the pack's arena screenshot where one exists.
- Data is in `build/patches/side_bosses.json`; the scripts are in `build/pack_audit/side_bosses/`.
- Still missing: images for 24 Java-model bosses, and attacks for the Shadow Wizards.
- 57 drop-item icons were added with `mkicons.py`.

## v20: Warden and Wither as side bosses, icons for Goety/AE2, PC pixel sizing
- **Warden and Wither:** now optional side bosses in Act VI. At load, their curios and gear (Acts 6.1/6.2) fold into Act VI, and ORDER skips those Acts. Both stay on the Bosses page, marked "Side boss", and appear as cards in the Act VI branch of The Path.
- **Goety and AE2 text → icons:** ritual ingredients, activation items, ritual-type block requirements and the AE2 unlock lists now show icon chips. Names map to item ids through every jar's lang file (`build/patches/name_ids.json`); 244 icons were added, most of them rendered from block models.
- **Invisible items:** Invisibility Ring and Anklen't get a black-outline "glass" icon, so you can see them.
- **PC sizing and debugging:**
  - Tile and gear icons snap to whole device pixels (`--ip`/`--ip2`, set from `devicePixelRatio`), so 16px art stays crisp at Windows 125%/150% scaling.
  - Script errors show in a red box at the bottom left (`#jserr`), so a screenshot shows what broke.
- **Home Equipment bar:** consecutive Acts that share the same best weapon merge into one slot (e.g. "VII+").
- v20.1 fixes:
  - Equipment search crashed on armor sets, which have no `id` field (gear.js `gSearch`). This was the PC error `reading 'includes'`.
  - The Act page hero no longer repeats the boss page. It now shows the pack's Act title strip, plus links to the boss that opens the Act and to the next boss.
  - Animated curio strips show one frame at a time and are no longer squashed.
- v20.2: The Equipment search no longer restores a saved query (browser autofill had put a URL into it, which hid every item), and the box is now `autocomplete=off`. Side bosses with no render on The Path show a biome-block background (mud, sand, ice, netherrack, prismarine…) plus their drop item.
- v21: Added 49 bosses that were not listed, found by scanning the jars for boss tags and boss bars (`build/patches/boss_extra.json`, scripts in `build/pack_audit/boss_audit/`). All 124 bosses now have a landscape background on The Path (Modrinth galleries, Cataclysm/BOMD structure shots, minecraft.wiki biomes; stored in pack_imgs.scene). Draugr moved to Act III because its sword is tagged netherite tier.
- v21.1: Equipment audit (`build/pack_audit/eqa`). `gear_fix.py` raises 35 Acts to the `linggango_tweaks:gated/*` tier or the recipe gate. 197 items get a source note: Simply Swords/More loot injection, Too Many Bows loot, treasure bags, JEI-hidden, or "no source found". 322 missing weapons and armor are listed in `eqa/equip_missing.json` and not added yet; whole mods were never scanned, including vanilla, Soulslike Weaponry and Cataclysm.

## v22: Full gear re-extraction
- **Wide scan:** every weapon and armor in all 476 jars, found by class hierarchy, tags and attributesetter (`build/gear/wide/`; Forge 47.4.20 server jar for mjvm), plus vanilla gear. 2556 items scanned, 2524 with stats, 49 failures listed in the report.
- **Table:** 2070 entries and 327 sets, in `build/patches/gear_table.json`, applied by `gear_rebuild.py` before the other gear patches. New entries include all vanilla gear, ~60 Soulslike Weaponry weapons, Goety staffs, L2 Complements, Mystical Agriculture, Nature's Aura, Ad Astra suits and Celestial Core. About 300 armor pieces that only had estimates now have real armor values.
- **Level and form variants** are one entry using the strongest version (field `lv` lists the others): Travel Optics levels, Sword of the Elements forms, Mimi-cry forms.
- **Summon role:** Summonity staffs and whips and Goety Revelation summon whips are now kind `summon` and listed under Summon, no longer under Mage.
- **Acts** read the pack's `linggango_tweaks:gated/*` tags as well as progression_lock.
- **Set scoring:** a role set scores (1 + offence) × defence. Melee offence is the expected damage multiplier: damage% × speed% × crit, where the two crit systems' chance is capped at 100% and a crit adds +50% plus crit damage. Knockback resistance is capped at 100%. Topaz goes from far above everything at Act IV to top at Act IV–V only, and is outclassed later.
- **Gear pages** fold flat armor and damage modifiers into the base line, matching the in-game tooltip (Topaz Leggings: 5 armor, 1 toughness). Brutality's critical_strike values show raw, as in game.
- 179 new gear icons, from jar textures and three.js renders.

## v22.1: Fixes from the independent stat check
I stopped the check partway and applied what it had found (`build/pack_audit/verify2.json`: about 170 checks, most of them matching the table).
- **Runtime tweaks.** The pack's own linggango_tweaks mod changes damage while the game runs, and the wiki now models it. Per-mod flat buffs: Terramity +3/4/5/10, Soulslike per-weapon (+3 default), Lethality, EEEAB +6, Macabre and Legendary. Then BrutalityWeaponTweaks raises every forge:<tier>_tools weapon to a floor of min(floor, (floor+1)·1.8/speed − 1), with floors 6/8/11/14/18/24/31/40/50 and overrides for Royal Guardian Sword, Amaterasu and Tsukuyomi. Annihilator armor gets +3 armor and +2 toughness; Chaos Robes get +1/+1. Examples: Netherite Sword 19, Royal Guardian Sword 70, Unholy Lance 24.
- **Iron's Spellbooks swords** read 1 + tier damage; they were double-counted before (Boreal Blade 31 → 16).
- **Travel Optics magic weapons** no longer show the wrong 4.0/1.6 they had before (Cursed Wraithblade Lv 3 shows 18/1.3).
- **Athame** speed is 2.2.
- **Mystical Agriculture gear** is removed: KubeJS deletes every recipe for it. Jar recipes the pack removes are also dropped from Chungus Staff, Forlorn Scythe, Kraken Slayer and Royal Guardian Sword.
- **Goety Necro and Nameless staves** are now Summon.
- **Acts:** Rift Piercer and Woe Splitter 9; Eclipsium Edge, Tesseract and Enderitium 6.3; Old GPU 7.
- **Not fixed yet:** Summonity armor values from its config, Hazenn's Stuff armor spell attributes, Soulslike trick-weapon pairs, Mowzie's per-item tool config.

## v22.2 — boss list follows the quest book
- Side bosses now = The Path main line + the quest book "Bosses" chapter (decrypted LGQ1 quests). Dropped: Yeti, Naga, Vizier, Super/Ultra Sniffer, Forgotten Guardian, Infernal Dragon, Gob, Nameless Guardian, Virtue, and 39 extra bosses not in the book.
- Added Chorusling, Bone Chimera; Endersent fixed to Legendary Monsters; Mutant Enderman to the End act.
- Apollyon (Goety Revelation) is the end-game boss: Act XII, with the Black Book sabbath ritual.

## v22.3 — three-page audit (curio, equipment, boss)
- Bosses: End-only bosses moved after the Dragon (6.3), Skeletosaurus to Act V, drops from loot tables, Cumulonimbus name/entity.
- Curios: new patch `curio_gate.py` — keeper-gated curios can no longer sit at Act 0 via the random-loot rule (8 items); Oddeyes Glasses Act VIII; Void Crown/Robe after the Dragon.
- Equipment: fixed 5 weapons whose unknown speed read as 4.0; set Act = latest piece; "!"-hidden items left out of tier lists.
- Still open (needs the gear generator re-run): Cataclysm and other plain-Item weapons dropped, Iron's staffs missing, mage armor without spell stats, split armor sets, unscored weapons.

## v22.4 — image audit
- Crawled all 3831 routes (hub, Acts, bosses, side bosses, curios, gear items/sets, tier lists, hover tips): no broken <img>, no script errors.
- Added ~60 missing icons (jar item/block textures, tag aliases, composited Terramity fluid buckets, enchanted book for enchantments). `forge:nbt` and texture-path ingredients no longer render as letter tiles.
- Left as letters (3D-only or no texture): force_field, tartaric_foundry, nightmare_stalker_skull, laser_amplifier, antimatter, Mystical Agriculture mob chunks.

## v23 — linked ordering: quest book → bosses → drops → gear
- `boss_graph.json`: the quest book's Bosses chapter as a dependency graph (who each quest needs, dimension).
- `boss_order.py` (new patch): boss Act = consistent with that graph (never before its parents or its dimension: Nether V, End 6.3; chain depth spreads II–X; pulled down to its earliest dependant first). Wither/Warden/Apollyon fixed. Writes `boss_acts.json` → `BACT` in the app.
  - e.g. Ferrous Wroughtnaut VIII → III (2nd quest in the chain), Scylla VIII → V, Lord Pumpkinhead IX → V, Possessed Paladin VI → IV, Ignis VII → IX, Apostle VII → X.
- Drops follow their boss: gear with a loot table `entities/<boss>` (Gob's Gilded Hat 0 → VII, Geomancer set 0 → V, Sol Visage 0 → IV, Gundalf's Hat 0 → 6.3); gear crafted from boss-only items (`boss_only_items.json`, built from the pack's recipes + loot tables) follows them; set Act = latest piece; pure side-boss curio drops sit at the boss's Act.

## v22.5 — the four "not fixed yet" gear items from v22.1
New patch `gear_stats.py` (data in `gear_stats.json`, runs after `gear_fix`); scores and set totals use the same formulas as `gear_data.py`.
- **Summonity armor** now reads `summonity-common.toml [armor.*]` (the item classes replace the material values with it): Sniffer 8/14/11/8 armor, toughness 4–5; Spider 4/9/7/4; Obsidian 3/7/5/3; Virentium 6/11/9/6. Pieces with a minion slot get `minion_slots` (counts as Summon offence).
- **Hazen 'N Stuff armor:** all 70 pieces carry their `HnSArmorMaterial` attributes (read from the jar's static init; `HnSArmorItem` applies them to every piece): Max Mana +150–400, school and base spell power, cast time / cooldown, summon damage. Item → material follows the item classes.
- **Mowzie's tools** use their own `tool_config`: Spear 5/1.6, Naga Fang Dagger 3/2.0, Earthrend Gauntlet 6/1.2, Sculptor Staff 3/1.0 (Wrought Axe 9/0.9 was right).
- **Soulslike trick weapons** (from `trickweapons/item_mappings.json`): Kirkhammer ↔ Silver Sword, Holy Moonlight Sword ↔ Greatsword, Simon's Bowblade ↔ Blade are one weapon each. One entry (the stronger form), the other in "Other levels and forms", recipe kept. Holy Greatsword is not a pair (it maps one way to the Silver Sword).
- **Armor sets with two pieces for one slot** (Fireblossom Crown/Helmet, Wizard hats, Chaos hats) now count only the better piece.
- **Caveat:** Hazen mage sets now score far above Iron's Spellbooks sets of the same Act because Iron's own armor still has no mana/spell-power attributes in the table (same cause as the open "mage armor without spell stats" item). Fixing that needs the Iron's material attributes read the same way.
- Crawled all 2019 gear pages and 321 sets: no empty pages, broken images or script errors.

## v22.6 — boss backgrounds
- Audit of The Path: 63 of 65 side-boss cards had a landscape background. Chorusling (Legendary Monsters gallery shot of the End) and Bone Chimera (Dodo's Mobs dungeon shot) were the two added in v22.2 without one; both now have a 229×200 webp in `pack_imgs.json` (`build/pack_audit/boss_bg_extra.py`).
- Near-black scenes (Warden, Forsaken, Masticator, Stalker, Dead King) are real dark biomes or dungeons and were left as is.
- Hazard fixed: `boss_audit/enum.py` shadowed the stdlib `enum` when a script ran from that folder (it broke `import json`); renamed to `enum_jars.py`.

## v22.7 — build architecture
- `build/README.md`: data flow, source vs generated files, patch rules, weak spots. The old "Rebuild" section here pointed at `transform.py` and was stale.
- `build/check.sh` + `build/check.js` (new): patches idempotent and output reproducible (the committed tree is a fixed point of `apply_all.sh`), no script errors, 2019 gear pages and 321 sets render, all 65 Path boss cards have a background. Replaces the throwaway crawl scripts.
- Not done: `src/fx3d.js` is a bundle (three.js r169 + `fx3d.src.js`) whose build command is not recorded and whose bundler is not installed here, so it cannot be rebuilt from source yet; `gear.js` still monkey-patches `app.js` globals.

## v22.8 — weapon icons and a new ranking logic
- **Icons:** ~160 Ranged/Mage/Melee weapons (Elite Rifle, Ancient Sage Bow, Frost Staff, Boreal Blade …) showed their raw texture sheet, because their model is Blockbench cubes or GeckoLib. They are now rendered with the three.js icon renderer (`pack_audit/weapon_icons/`); Boreal Blade uses its GUI texture; 10 with no usable art (Brutality phasesabers, Ars spell bow …) fall back to a letter tile. Terramity guns lose their player-arm placeholder.
- **Armor, all roles:** a set no longer needs a role bonus to be listed. Every set is scored per role as defense × fit × (1 + bonus); Ranged armor used to stop at 8 sets (none after Act V), now it runs through Act XII. Bonuses saturate (`v/(1+v)`) so 800 mana on a Hazen set no longer beats everything 5×. Sets with unreadable armor (Goety robes) use the median of their Act.
- **Iron's Spellbooks armor:** the code attributes (125–150 mana, spell power, school power per piece, read from `ExtendedArmorMaterials`) were missing, so Pyromancer/Electromancer/Priest … had no mage stats. Added (53 pieces).
- **Ranged / Mage / Summon weapons:** `+13%` per Act of unlock, `+≤10%` for how hard to get, times readable bonuses, instead of a flat 1.0 for 206 of 226 items. Items under 25% of the Act's best are hidden (search still finds them). `oiA` now maps Act 6.1/6.2 to Act VI: Doombolt Battleaxe (6.1) had index −1 and showed at Act 0.
- **Early mage:** +12 weapons the extraction skipped (Graybeard Staff, Artificer's Cane, Ice Staff, Blood Staff, Ars Novice/Mage's/Archmage Spell Book, Pumpkin Staff, Sonorous Staff, two pistols, Railgun). Act 0 Mage went from 1 to 5 options. Lord Pumpkinhead's loot table (`entities/pumpkinhead`) now maps to the boss.
- **Not done:** Iron's spell books are curios, not weapons, so they are not ranked; the Ars books and Railgun have no icon; ranged/mage damage is still not read from code, so within one Act most weapons share a tier.

## v22.9 — anti-"organic architecture" refactor
- **One place for scoring:** DPS, defense and tiers are computed only in `src/gear.js`. The Python side produces facts (`patches/gearlib.py`: `off_of`, `set_facts`, shared by `gear_stats.py` and `gear/gear_data.py`); the old `sc` scores in the table, `gear_fix` and `gear_stats` are gone. Tier lists before/after are identical except float-tie order inside a tier.
- **Gear is a pure pipeline:** `patches/gear_pipeline.py` builds `gear_data.js` in memory from `gear_table.json` + overlays and writes it once (stages are functions: extra → gate → fix → stats → boss_order.gear). Icons and mod names, which only lived inside the generated file, are source JSON now (`gear_icons.json`, `gear_names.json`). Acts are snapped onto `ORDER` at the end. The `sx` re-run markers are not needed.
- **Invariants in `check.js`:** Acts and gates in `ORDER`, finite scores, melee DPS > 0, ≥3 weapons per playstyle and ≥5 armor sets at every Act (SU ≥2 from Act II), nothing listed before its Act.
- **No monkey-patching:** `gear.js` registers `EXT.route` / `EXT.tip` handlers in `app.js`; the initial render is in `app.js` (`DOMContentLoaded`). Found and removed dead hooks: the Act, mod and slot pages redirect to #home, so the home-page equipment strip and the per-Act "Best gear" block had not shown for a while (CSS `.gbest`, `.gstrip` is still there).
- **fx3d.js is reproducible:** `bash build/fx3d_build.sh [--check]` (esbuild 0.25.5 + three 0.169.0 pinned in `build/package.json`) gives the committed bundle byte for byte.
- **Docs and CI:** `build/ARCHITECTURE.md`, README rewritten, `.github/workflows/check.yml` runs `check.sh`, then fails if committed outputs differ from what the build produces.
- **Left:** curio `data.js` is still patched in place by ten scripts (no source table); `app.js` is one big file of globals.

## v22.10 — curio data.js: decided, not refactored into a pipeline
- Tried to rebuild `data.js` from `transform.py` + the patch chain: the result is 1 MB smaller and different (boss tables and other edits were made to `data.js` directly), so it is **source**, not output. The nine one-time edits (`moreartifacts`, `text`, `fx_numbers`, `pack_facts`, `curio_gate`, `tag_reps`, `recipe_notes`, `drops`, `tc_chests`) moved to `build/migrations/` as a record (all no-ops on today's file) and no longer run in `apply_all.sh`. Build output is byte-identical.
- Still in place: `boss_stats`, `boss_order` (curio Acts), which derive from changing inputs.


## v22.11 — equipment ranking: four playstyles, scores from the game's own rules
- **Tank removed.** The tier list has Melee, Ranged, Mage, Summon; defense is now inside every score. Old `#gear/…/TA/…` links and saved state fall back to Melee.
- **Rules read from the jars, not guessed:** Apothic Attributes 1.3.7 (`ALCombatRules`): damage × a/(a+armor), a = 10 under 20 damage, 10+(dmg−20)/2 above; toughness only weakens armor shred/pierce (2%/point, max 60%). Better Combat 1.9.0: `allow_fast_attacks` defaults to true and zeroes the target's hurt cooldown, so melee DPS = hit × speed has no 2-hits/s cap.
- **Armor sets:** score = role output multiplier × effective health^k (Melee 1, Ranged .7, Mage .6, Summon .6), EHP against the attack damage of the Keeper that ends the Act (`entitybalance.json`: 10 at Act 0 → 50 at XII) on top of 20 + 4 HP per Act. Scores now depend on the Act. Output multipliers per stat (spell power + best school, ÷ cooldown, mana saturating; crit capped at 100%; flat attack damage against the Act's typical weapon hit; +25% per minion slot) replace the old fixed role fit (1/.9/.8/.65) and the +100% saturation of every bonus.
- **Ranged / Mage / Summon weapons:** the per-Act step is fitted on the top-10 melee DPS of every Act (log-linear least squares): ≈ +20% per Act, not the hand-set +13%. Their role bonus is the same multiplier as armor.
- **Melee list:** staves, spears, whips and gunblades with readable melee damage are ranked at their real DPS (their Mage/Ranged score stays an estimate; the tile is only faded where the score is estimated). "Sight of the Void (Creative Only)" is hidden.
- Set facts now carry their summed attributes (`at`, from `gearlib.set_facts`, recomputed for every set in `gear_stats`); all other facts unchanged.
- `check.js`: no Tank role, every set score finite and positive for every role and Act, fitted step within 1.05–1.3.
- **Assumptions to revisit:** pack config could override Apothic's formula or Better Combat's fast attacks (not in the repo); Arion's hit (12) and Act VIII (50, the Discord's forms) are interpolated; 10% shred, 20+4 HP/Act and the k weights are judgement.

## v24 — interaction layer (desktop): quick search, page transitions, loading screen
- **Quick search** (`build/src/ux.js`, new): the header and title-screen search boxes now list results as you type, across curios, weapons, armor pieces, armor sets, Keepers, side bosses and the five sections. Results are grouped, the matched part is underlined, curio names keep their rarity colour, and hovering a row shows the usual tooltip. ↑/↓ move, Enter opens, Esc closes, Ctrl/⌘ K or / focuses the box. The last row still filters The Path by the text (old behaviour). On The Path itself the header box keeps filtering the grid live. Focusing the empty box lists the last 8 pages opened (stored in this browser only).
- Before, the header box only searched curios and jumped to The Path on the first keystroke, so gear and bosses could not be found from it.
- **Page transitions:** moving between sections cross-fades with the View Transitions API (header stays put); switches inside a page (Equipment Act or playstyle, Path filters) redraw in place, and Equipment tiles deal in row by row. Off under `prefers-reduced-motion` and in browsers without the API.
- **Loading screen:** the page used to stay blank while ~16 MB of data loaded on the first visit. It now shows a loading bar that counts the data files as they arrive (indeterminate in the offline file).
- **Header:** the section you are in is marked in the nav (green pressed button, as for other selected buttons); the bar turns to frosted glass once the page scrolls.
- **Title screen:** one entrance (logo, then search and menu buttons).
- All new surfaces use the vanilla item-tooltip look (near-black violet, violet gradient border). Mobile is not redesigned (desktop/laptop target, as since v6).

## v25 — Vercel agent skills, guideline audit, shared-element transitions
- Installed `vercel-labs/agent-skills` (`npx skills add`, 9 skills in `.claude/skills/`, `skills-lock.json`). Used: **web-design-guidelines** (audit below) and **vercel-react-view-transitions** (its patterns, applied with plain `startViewTransition` since the wiki has no React). The React, React Native and Vercel deploy skills do not apply to this site.
- **Bug fixed:** on Mechanics the ritual cards' ingredient icons were stretched to ~120 px over their own text (`.rtype img`, meant for the scene picture, also caught the 22 px chip icons).
- **Audit fixes:** skip link to the content; search fields get `name`, `autocomplete="off"`, `spellcheck="false"` and placeholders ending in “…”; the curio count announces changes (`aria-live`); headings balance their lines, numbers use tabular figures; `touch-action: manipulation`; the brand name is `translate="no"`. Not done: explicit `width`/`height` on every icon `<img>` (they are sized by CSS in hundreds of contexts and decode from in-memory blobs, so there is no layout shift to fix). Kept sentence case for headings and buttons (the wiki's own style) over the guideline's Title Case.
- **Shared element:** the icon you click (a Path tile, an Equipment tile, a quick-search row) grows into the item page's big art, and flies back to its tile when you go back. **Previous/Next** on curio pages (buttons or ←/→) slide the page the way you are going.
- **Boss pages:** the boss bar fills as the page opens. **Build planner:** each slot row shows the game's curio slot icon; empty rows are dimmed so filled ones read first; slot labels no longer wrap.

## v26 — The Path as an interactive map (home page)
- The home page's long Act list (≈3000 px) is now a map: 13 advancement frames on an XP bar, and one panel for the selected Act. Click an Act or use ←/→/Home/End; the panel slides the way you move.
- Each panel: Act title strip, what opens it, curio / Must-Have / side-boss counts, the Keeper to beat next (links to its boss page), the best melee weapon at that Act (from the Equipment ranking), the side-boss cards (unchanged), and “See N curios”, “See gear”.
- **“I'm here”** marks your run (this browser only, `localStorage` key `lgw-here`): the XP bar fills to that Act, reached Acts get the gold obtained-advancement frame, later Acts fade, and the map opens on your Act next time.
- All 13 panels are in the page (others `hidden`), so `check.js` still finds all 65 side-boss cards; their background pictures load lazily when a panel opens.
- The map's numbers use the body face: the pixel face misreads digits (156 looked like 186), as found in v13.

## v27 — gear base stats read in game
- `patches/gear_runtime.json` is the pack's own dump (`kubejs/server_scripts/dump_gear.js`, run in game with `/kubejs custom_command dump_gear` on 6.6.5b4, 2026-10-22): `ItemStack.getAttributeModifiers` per slot, i.e. what the game applies after attributesetter and the linggango_tweaks attribute events. Stage `gear_runtime` (after `gear_stats`) lays it over the jar reading for 1760 items. All-zero dumps (stats in NBT: Blood Magic sentient tools) and weapons with no damage/speed line (Just Dire Things) keep the jar values.
- Checked against the pack's 65 attributesetter files: 4955 of 5048 modifiers present with the same value; the other 93 are all `forge:entity_reach`, which the game sets to 0 on those items. The dump shipped inside the serverpack zip was older (only 48 of 1471 `gear_authored_profiles_*` modifiers) and was not used.
- 165 items change base stats. Examples: Iron's Spellbooks chestplates 10 armor / 5 toughness (was 8/0), Travel Optics armor toughness 4 (was 0.2), Gomoria Leggings 31 armor (was 0), Poseidite Sword 15 (was 22.5: its +50% is not a held-item modifier), Curse Crystal Knife 8.2 (was 19), Doombolt Battleaxe 21 (was 23). 413 items change bonus attributes (mana, cooldown, spell power…).
- Visible results: Travel Optics mage sets lead Mage armor from Act VII; HF Meowrasama (speed 4.48: no base speed modifier) and Flames of Eldritch Lv 3 (+64 attack damage) are the top Melee DPS at Acts IX–XII. These are the game's numbers, not estimates.
- Mage armor now takes the better of two spell systems (Iron's multipliers, or Ars Nouveau flat spell damage against the Act's typical hit) instead of adding Ars damage /5, which made Adam's Ars Plus sets +320%.
- Iron's Gold Crown (+10000 mana, creative/supporter item) is hidden from the lists.

## v28 — tools to measure Ranged / Mage / Summon weapons in game
- `build/pack_audit/kubejs/`: `dump_gear_all.js` (attribute modifiers of every item, for the ~190 staves, bows, guns and summon weapons the pack's dump skips), a damage logger (`dmg_logger.js` startup + `dmg_logger_commands.js`) that records final damage on target dummies per held item, split into direct / projectile / minion / dot, and `dmg_queue.json` (71 weapons: 40 Ranged, 13 Mage, 18 Summon). See `build/pack_audit/README.md`.
- Not run yet: written for KubeJS 2001.6.5 (the pack's version) and syntax-checked, but no game runs in this environment. Next: the user runs them; their JSON goes into the gear pipeline (attributes via gear_runtime, measured damage as a new fact for gEstScore).


## v29 — plan: every wiki number from the game
- `build/RUNTIME_PLAN.md`: source ranking (game export > pack files > jar reading > external sites, never shown as numbers), a gap table per area (175 of 1328 curios still have "?"/"…" stat lines; boss special attacks, loot with global loot modifiers, recipes after KubeJS are not runtime yet), one `lgw_export` KubeJS bundle (meta, gear, curios, client tooltips and names, recipes, tags, bosses, loot) plus the v28 damage logger, import stages with freshness checks and diff reports, phases P1–P6.
- minecraft-guides.com checked: 55 of the pack's 446 mods, mod defaults not pack values (Cocktail Cutlass 7 there, 12 in game), reconstructed tooltips. Reference only.

## v30 — calmer UI (Discord feedback from Misa) and a site-only `main`
- Feedback: fewer shadows, simpler buttons, no redundant animation (each Act floating), The Path drew everything at once. Kept the game identity (pixel face, vanilla tooltip palette, rarity frames, item slots) and cut the decoration on top of it.
- **Motion:** every infinite animation removed (tile float/bob, hover bob, rotating rare frames, tooltip particles and prism names, emblem float, boss-head sway, title panorama, splash pulse) and the per-tile pop-in / deal-in. Kept: page transitions, the item's own animated textures (`.aimg.anim`), the loading bar, one-shot title entrance.
- **Flat:** buttons and panels have one border and change colour for state; no bevel insets, drop shadows, glows or hover lift/zoom. Path tile icons lost their 4-way outline filter (also a paint cost on ~1300 images). Item slots keep their inset (that is the slot, not decoration). Text shadow only on text over a picture.
- **The Path:** opens the reader's "I'm here" Act, else Act 0–I; the others are collapsed and their tiles are built only when opened (`st.op` in `lgw2`; first view 615 tiles instead of 1327). With any filter on, every Act with matches opens; closing one then is session-only (`st.cl`).
- **Repo:** `main` keeps the site, the build and the pack-extraction scripts; notes, plans, prompts, the transform/migration history, screenshots and the agent skills moved to this orphan `workspace` branch, same paths. `CLAUDE.md` rewritten for that split; CI runs on `main` only.

## v31 — the flat UI is reverted; The Path change stays
- The user found the v30 flat pass plain rather than clean, and that it lost the Minecraft feel. `v5.css` and `style.game.css` are back to v29 byte for byte (same `static/style.b34d63b07f.css` hash): bevels, shadows, glows and all animations return.
- Kept from v30: The Path opens one Act (“I'm here”, else Act 0–I) and builds collapsed Acts on open; the repo split (`main` = site and build, `workspace` = notes).
- `CLAUDE.md`: the GUI look is deliberate; do not flatten it; changes to the overall look need the user's approval.
- Misa's points on looping animation and shadows are therefore not addressed; if they come back, ask the user before changing anything.

## v32 — design direction agreed with the user, then built (Minecraft GUI kept)
- **Direction (agreed in a question round):** Minecraft pixel style, ideas learnt (not sprites copied) from Faithless, Shrimp's Immersive Interfaces, Smooth GUI and the pack's own resource packs. Three visual languages by job: *quest book* for progression (The Path map, Bosses, boss pages), *inventory* for things (curios, Equipment, Builder, Mechanics), *ornate metal/gold* for rarity only; one language per block, never mixed inside one.
- **Pack resource packs read (scratch only, nothing embedded):** Linggango Textures (Iron's Spellbooks GUI: slate-metal frames, segmented bars, gem sliders, silver/gold ornate frames; `LICENSE.txt` says All Rights Reserved although the CurseForge page says "feel free to use it"; part is from Coquet by jekaloic) and Linggango - FTB Quests Theme (near-black, per-chapter tints, white hollow outlines, quest shapes, white/grey dependency lines, blue in progress, green ticks; no license stated, so all rights reserved).
- **Kept inside the GUI look (CLAUDE.md):** the quest-book ideas are drawn on the bevelled containers, not flat. A first draft with flat hollow outlines was dropped before commit for that reason.
- **Built:** footer Mojang/Microsoft disclaimer, takedown contact (GitHub issues) and per-source art credits; hexagon Act and boss shapes, white/grey quest line, green done ticks, blue current Act, per-Act tints, numbered boss chain, orange "sure drop" reward rings; rarity frames on item art (Epic iron, Legendary silver + crest, Mythic gold + gem crest, Must-Have gold + star crest); four section scenes with captions (Bosses: pack screenshot; Mechanics: Goety Black Book picture; Equipment and Builder: composed from vanilla 1.20.1 textures by `build/pack_audit/scenes.py` into `build/src/scenes.js`).
- **Bug found:** the body class `qb` collided with the existing `.qb` heading class and turned body text into the pixel face; renamed `qbook`.
- **Open:** a permission message to Misanthropy was drafted for the user to send (logo, title screen, Act strips, screenshots, GUI ideas). The user chose to go ahead before a reply. The 126 boss landscape pictures have no recorded per-picture source (only side-boss pages link theirs). linggango.wiki.gg exists; positioning against it was not discussed yet.

## v33 — Linggango 6.6.6hf (Goety Update)
- **Source:** CurseForge 6.6.6hf (file 9304214) + the slim server pack (383 jars, has every content mod). Diffed against 6.6.5b4. The quest book was read locally in plain SNBT for facts only (the decoding step is not committed).
- **Gear:** full wide re-extraction. No Forge installer run: `build/migrations/srg_remap.py` remaps Mojang's 1.20.1 server jar (server.txt + MCPConfig joined.tsrg) into the srg jar mjvm needs; vanilla stats check out (wooden sword 4/1.6). mjvm now models WeakHashMap/IdentityHashMap/TreeMap and `java/util/Collections` wrappers (Simply Swords 1.70 keeps per-weapon damage/speed in a synchronized WeakHashMap; without it every unique read 3/-2.4). 2140 items / 333 sets (+123: Opposing Force 58, Goety Awaken 22, Composite Material 14, Simply Swords 12…). Extraction failures carried over from the old table (Soulslike bows, Matter Cannon, Dark Wand).
- **Runtime dump:** the gear_dump.json inside the 6.6.6 server pack is stale again (~70% match with its own attributesetter). The 6.6.5b4 in-game dump stays, minus `stale_666` (125 items whose jar stats, tool tier tag or attributesetter entry changed). Re-dump in game when possible.
- **Gates:** 6.6.6 loosened `linggango_tweaks:gated/*` (iron 269→6, gold 463→200, emerald 388→89, diamond 383→135); the old list is `gated_classic` (Classic Locks option). Quest chapters: none locked (`chapters = []`). CHAP now lists the mods with the most items per gate.
- **Bosses:** `pack_audit/quests/boss_graph.py` (reproduces the 6.6.5b4 graph exactly, then 6.6.6): Bone Chimera, Doppelgänger gone; Ignis after the Nightwarden; Goety's Bosses group (Vizier back, Minister, Crone, Heresiarch, Skull Lord, Wither Necromancer, Brood Mother, Wight, Ender Keeper) + Ice Hermit (Frostyard). Boss Souls: 30 side bosses → Keeper summon item, shown on side-boss pages. Keeper summon pages show the soul slot and 4–5 machine routes (`38_summon_routes`).
- **Curios:** `build/migrations/v666_curios.py`: Powah/Dark Doppelganger removed, 33 deduped accessories → U (kept copy inherits loot, `linggango_integration:curio_dedupe` loot modifier), 54 gate changes, 31 new curios (`nw:1`, filter chip "New in 6.6.6"). Rarity of new curios is judgement.
- **Other:** goety.json 710 rituals; AE2 gates; entitybalance; texts (invasions, hardmode +30 levels, accessory soft cap/lifesteal cap, Sabbath Engine). Fixed unhandled "Transition was skipped" rejections (check.js went from 2350 script errors to 0).
- **Open:** Keeper attacks (boss_info) not re-read from Armageddon code; guides.json not regenerated; the Guide page (`guide()`) has no route; brutality/goety bag curio-tagged items and Goety Awaken grimoires not added; merged to main (fast-forward, 9db6b08).

## v34 — visual pass from `PROMPT_VISUAL.md` (taste-skill + ui-ux-pro-max), Minecraft GUI kept
- **Prompt:** `PROMPT_VISUAL.md` (this branch). Uses Leonxlnx/taste-skill (app-screen run, critique rubric) and nextlevelbuilder/ui-ux-pro-max (priority order, Pixel Art reference) as measuring tools only: both skills' house styles (no gradients/shadows; Swiss/flat for wikis) would repeat the reverted v30 pass, so the identity rules are allowed explicitly. Neither skill is installed in the repo.
- **Tools did not run:** the auto-mode classifier blocked running both skills' scripts (external code). A Playwright stand-in measured overflow, title time, text under 12px, contrast and cut-off text at 1440/1024/390.
- **Group 1 (bugs):** title screen said V6.6.5b4; boss fight-order number sat on long names; NEW badge on every item at Act 0–I (NEW = unlocks at this Act); phone: `#fold` was hidden at every width so filters could not be opened, top nav cut "Mechanics"; overflow in the hub slot list (phone) and Mechanics ingredient chips (1024/390); filter-chip counts 11px at 75% opacity (~3.3:1); Previous/Next labels lost their colour to a v5 rule.
- **Groups 2–3 (user approved all):** The Path legend is one short line (tooltips keep the wording); curio card has one "Rarity" row ("power Epic" for Must-Have) and a quiet "Name colour" row; Equipment tier rows with few items share a line; title screen buttons are "Continue: Act N" / "Gear at Act N" from `lgw-here` (else Start The Path / Equipment) + Build planner; labels ≥12px; curio pages use `noside`; relic-level note wraps.
- **Checked, not a bug:** "curio title late" — the title paints within ~0.1 s on navigation and ~1.3–1.8 s on a cold load (5 MB data); blank title areas in full-page Playwright screenshots are a capture artefact (clipped screenshots show it).
- **Self-scored critique, round 0:** Bosses 7.7, hub 7.3, The Path 7.2, curio 7.1, Equipment 6.9; weak spots were hierarchy, not style. Not re-scored after the changes.
- **Merged:** main a685cd5 (after the PR #1 merge and b229145 on main). Still open: hub Path-map labels 11px at ≤1024; NEW is still on 67/105 items at Act II.

## v35 — one article layout for every detail page (layout only; the GUI look unchanged)
- **Asked:** a layout fit for a modpack/game wiki that stays easy to edit and extend, after many wikis, without changing the look.
- **References read:** Minecraft Wiki style guide (Features layout: Obtaining → Usage → … → History/Trivia/Gallery → See also → Navigation; infobox templates), Terraria wiki.gg (accessory page: infobox, Crafting/Used in, Notes, Tips, History, navbox), Calamity wiki.gg (boss page: Spawn, Behavior/Attacks, Aftermath, drops in the infobox, version banner on guides, boss navbox), Hypixel SkyBlock wiki (Navigation section at the foot).
- **Built:** `article()` in app.js (breadcrumb, h1, lead, meta, sections, infobox = picture + rows + id/Copy, "On this page", navbox, "Checked against Linggango V6.6.6hf" from `PACKV`), `wireArticle()`, `navbox()`, `wikiNav()` (Keepers, The Path, Equipment at this Act, tools), `secsOf()` (ready-made section html → article sections), `KEEPERS()`. Curio pages moved onto it unchanged; gear and set pages (were ~60% wide), Keeper pages (were one column, no infobox), side-boss pages (big empty hero) rebuilt on it.
- **New content from existing data:** Keeper "What it opens" (curios first available at the Act, Must-Haves, Keeper-gated count, links); Keeper infobox damage/armor only where the pack note matches "Keeper; N dmg / M armor" (BOSSR Keeper rows by order; the name match was wrong for Zoranth Newborn and the Ender Dragon); navbox groups: same mod at the Act (curios), set pieces + best of the playstyle at the Act (gear), side bosses of the Act.
- **Narrow widths:** below 1180px the infobox follows the lead (it used to come after every section) and the contents list hides; v5's 220px cap on `.ip-stage` removed (left a band in the square frame); `.ip-main` is `minmax(0,1fr)` so a recipe grid no longer widens the phone page.
- **Checks:** check.js renders all 3,878 detail pages and fails one without the article, a title, an infobox, a navbox or a heading on every section. README "Adding or changing a page" documents the contract. Bundle growth: app.js +3.6%, CSS +1.5%.
- **Not changed:** list and tool pages (The Path, Equipment tier list, Bosses, Build planner, Mechanics) keep their layouts; Bosses and Mechanics got the wiki navbox. Dead CSS of the old gear header (`.gph`, `.gcols`, `.gpage`) and side hero (`.sbhero`) is still in v5/style.game.css.
- **Merged:** main a8df946.

## v36 — rooms: the forge/armory scene woven through the wiki (taste-skill run)
- **Asked:** use taste-skill to improve the whole look, taking the armory scene (v32, `scenes.py`) as the reference, but woven into the wiki rather than one more picture.
- **taste-skill, as a method:** inventory (Keepers, Acts, curio slots, item frames, the player's base), idea sentence: *"On this wiki, the player's own base — a wall of blocks, a floor, lanterns, item frames — becomes the room every section page is built in."* Competitor test passes only because the frames hold this pack's items (other Minecraft wikis are flat articles). "One live thing": the planner's wall is your build; Equipment's wall changes with the Act and playstyle chips. House rules on gradients/shadows still not applied (Minecraft GUI identity; the lantern glow is a gradient). Its scripts are still blocked here (external code); own Playwright audit + check.sh instead.
- **Built:** `room(kind, items, {head, min, cols, label})` in app.js; rooms in CSS (`.room[data-room=forge|armory|crypt|ritual|library|vault]`: wall, pillars, floor, three pieces of furniture, lantern/soul lantern, glow colour); `scenes.py` now writes 34 vanilla 1.20.1 textures as `ROOMT` (20 KB, was two PNGs of 53 KB), exposed as `--rt-*`. The Path (library, Must-Haves by Act), Equipment (forge, best gear with tier letters), Build planner (armory, your build, 8 empty frames until filled), Bosses (crypt, summon items in fight order), Mechanics (ritual room, curios made by rituals), home Equipment and Must-Have blocks (were hotbars). Infobox on detail pages: item in an item frame (glow frame for Must-Have) on the Act's wall with a lantern light; footer has a plank floor edge. The old `.scene`/`.phead` picture-beside-the-title code and CSS are gone.
- **Fixed on the way:** frames were 52 px (global padding), furniture sat inside the floor, the "Dragon" label ran into the next frame (10 px for labels over 3 chars), the phone infobox squashed animated item strips (no image override; only the frame shrinks), the Act emblem floated into the phone title.
- **Checks:** audit at 1440/1024/390 clean (no overflow, no small or low-contrast text flagged beyond the known gradient false positive); check.sh green (3,878 detail pages on the shared layout, 0 script errors).
- **Self-scored critique (not re-measured by taste-skill's inspector):** section headers went from a title plus a captioned picture to one composed header that is also a menu. Weak spots left: the crypt has no furniture; Build planner's empty frames read as decoration until filled; rooms are not on list pages without a header (Mods, slot lists).
- **Merged:** main 3b15cf0.

## v37 — room textures from licensed mods and a resource pack
- **Asked:** not only the textures of the reference scene: also the base game, mods and good resource packs.
- **Licences checked first (Modrinth API + the repos' LICENSE/README):** Goety MIT (whole repo); Blood Magic CC BY 4.0; AE2 code LGPL, textures CC BY-NC-SA 3.0 (Ridanisaurus Rid, AlgorithmX2 et al.); Alex's Caves, BoMD LGPL-3.0; L2Hostility LGPL-2.1; Xali's Enhanced Vanilla CC BY-NC 4.0 (src/LICENSE); Faithful: own licence, use and change allowed with credit, a link and the licence link; Cataclysm CC BY-NC-ND 4.0; ARR: Iron's Spellbooks, Terramity, Ars Nouveau, Relics, Meet Your Fight, Legendary Monsters, Bare Bones; Mowzie's, Create, Supplementaries, Ad Astra have their own licences (not read). Modrinth's licence field often covers code only; AE2 is the example where textures differ.
- **Used:** Xali (brick variants → forge wall sheet with vanilla cracked/mossy bricks; bookshelf_1/7/12, lectern_front_2), Goety @02adbe7491 (crypt_bricks, crypt_tiles, haunted_planks, stripped_haunted_log, haunted_bookshelf, cursed_cage, shade_stone_bricks; pixels identical, re-encoded to drop ~25 KB of editor metadata each), AE2 @1c2f96e70c forge/1.20.1 (sky_stone_brick, smooth_sky_stone_block, controller, drive_front, fluix_block, item_storage_cell_1k…256k; byte for byte because of ShareAlike). New room `storage` in the Mechanics AE2 section (cells with the Act each opens). Goety's 64×64 model sheets (dark altar, pedestal, gravestone, braziers) are UV maps, not block faces: not used.
- **Not used:** Faithful 32x (32 px next to 16 px icons breaks the pixel grid), Linggango resource packs (LICENSE.txt ARR; permission message to Misanthropy still unsent/unanswered), ARR/ND mods.
- **Credits:** footer Art column with licence links; `scenes.py` header lists sources, commits and the rules; README "Rooms" has the licence rules for adding textures. CSS keeps a vanilla fallback for every third-party texture. Per-room `--dim`/`--pb` so Goety's dark blocks stay legible. ROOMT 56 KB.
- **Checks:** audit 1440/1024/390 clean; check.sh green. **Merged:** main 83d08e7.

## v38 — GUI skin from Misanthropy's packs and vanilla; richer rooms
- **Permission:** the user reports that Misanthropy agreed; use all of Linggango Textures (asked not to record the date). Credited in the footer with "used with permission"; Linggango Textures' LICENSE.txt says it includes textures from Coquet by jekaloic, so jekaloic is credited too (Misanthropy's consent cannot cover jekaloic's part; the user chose to use all of it).
- **Sources found:** the modpack zip (CurseForge 1343057, 6.6.6hf) holds no texture packs except NoBushyLeaves; its manifest lists 24 resource packs. Linggango Textures = CurseForge 1381088 / file 8994067; Linggango – FTB Quests Theme = 1583288 / 8520681 (both Misanthropy), downloaded from edge.forgecdn.net. Licences of the others via Modrinth: Dark/Modded Coffee GUI, Vanilla Experience+, Lanterns with Candles, Brush & Juice, Fresh Waystones are All Rights Reserved → not used; Terra GUI, Stay True not found on Modrinth → not used.
- **Linggango Textures content:** small (ISS GUI sheet `irons_spellbooks/textures/gui/icons.png` + vanilla checkmark/separators + birch leaves + hit sounds). Cut from the ISS sheet: slate-metal panel frame, slider track and cyan fill (knob columns spliced out), gem knob (cyan pixels removed), slot frames, lock, silver and gold ornate frames. FTB theme: background_squares tile, alert/chest/info icons, gear shape.
- **Applied:** vanilla button (widgets.png 9-slice) on .mcb/.pnx/.gseg/.gacts/tabs/Copy, green kept for the selected one; slate-metal frame on search fields, infobox, navbox; relic sliders (track, `--rv` fill via `setRv`, gem knob); silver ornate (Legendary) and gold ornate (Mythic, Must-Have) on infobox art (×10) and Path tiles (×2); vanilla boss bar (bars.png pink, purple for the Wither via `data-boss-kind`); `body.qbg` quest-book background on The Path, Bosses, boss and side pages; header separator under the top bar; emoji → sprites (Keeper/ring locks, ritual notes); beaten-Act check; section markers (info / chest / alert); planner empty slots (black, tan for bonus).
- **Rooms:** per-room lights (wall torches in forge, soul torches in crypt, lantern + candle in armory/library, soul lantern + purple candle in ritual, amethyst in vault, animated sea lantern in AE2 storage), chains for hanging lights, a vanilla painting beside the frames (Fighters, Skull and Roses, Burning Skull, Graham, Wanderer), particles (sparks+flames, souls, enchanting glyphs, glow, glitter twinkle) on the right half when the wall has a title; hidden under reduced motion.
- **Fixed on the way:** border-image `fill` painted over backgrounds (brown search fields, lost green state, invisible slider fill); badge under the gold frame; room text squeezed on phones by the new `.rwall` column.
- **Size:** ROOMT 89 textures, 105 KB (pruned from 152). Audit 1440/1024/390 clean; check.sh green. **Merged:** main badb31c.

## v39 — rooms of objects, not lamps; the game's effects; each Act's air
- **Ask:** keep the direction, keep collecting assets, improve everything (backgrounds, buttons, borders, every page) and stop overusing lamps: use more varied, more relevant things, effects and particles.
- **Rooms:** the lantern pair (`.rlamp`) is gone. Each room shows objects on its furniture (`--o1..3`, glow `--g1..3`): trophy heads (skeleton, wither skeleton, built from the mob skins' faces), beacon, gold block, spawner, grindstone, cartography table, armor stand, compass, spyglass, map paper, soul fire (animated), AE2's lit controller, Goety's soul candlestick. Forge, crypt and ritual throw their particles from the object that makes them (`rptHop`), so nothing drifts over the title.
- **Effects:** enchantment glint over Mythic/Must-Have items (masked to the item, `glint(d)`); vanilla sweep attack (8 frames, ×3) once on hover over weapons (gear tiles, gear infobox, forge frames); Act particles `envFx(a,k)` from the Act's block (`PENV`): petals (dirt), drips (stone/deepslate), lava+ash (Nether), souls (soul sand/soil), sculk souls (sculk, reinforced deepslate), portal motes (End/obsidian/purpur), glitter (gilded blackstone). Bosses override (`BENV`/`BTEX`: Warden sculk, Wither soul sand, Dragon end stone). Portal and ash are the vanilla generic sprite tinted the way the game tints them.
- **Pages:** Bosses cards stand on their arena block, particles run only on hover; The Path panel's side-boss column is a window on the Act (block + particles), empty-state note centred; The Path's Act labels are cut from the Act's block.
- **Bug fixed:** collapsed Acts reserved 420 px (content-visibility placeholder) and shrank to 55 px when scrolled into view: the page jumped and full-page captures showed empty boxes. Now `.tier.closed{contain-intrinsic-size:auto 56px}`.
- **Size:** ROOMT 109 textures, 169 KB base64 (18 unused pruned from scenes.py; regenerated, diff = only those 18 removed).
- **Checks:** audit 1440/1024/390 no overflow, no script errors; check.sh green (3,878 detail pages on the shared layout). **Merged:** main 8ed56df.
- **Next ideas:** per-boss arena textures for Keepers too (needs each arena's real block from the mods); hit/crit particles on the tier-list S row; check the Wither Relic drop that has no icon.

## v40 — prompt for an asset / effect / particle library (`PROMPT_ASSETS.md`, no site change)
- **Asked:** a prompt to build a library of high-quality assets, effects and particles for later use; Linggango's own mods, resource packs and shaders first, then well-known sources, then lesser-known ones, then other methods (combining, pixel-art repos).
- **Checked for the prompt (6.6.6hf, CurseForge 1343057 / 9304214):** manifest 455 entries, Forge 47.4.20; `options.txt` enables 34 resource packs (list in the prompt); shaders are Complementary Reimagined r5.5.1 + Euphoria Patches 1.6.8 and Mellow v3.3 (settings only). Complementary License 1.5 allows content creation (screenshots), not code redistribution/modification outside §1.2/§1.3; Euphoria License 1.1 forbids direct redistribution; Mellow is MIT. Modrinth licences of ~50 related projects recorded in the prompt (code licence; assets to be checked per repo). Modrinth search accepts SPDX `license:` facets (case-sensitive).
- **Library design in the prompt:** lives on `workspace` under `assets/` (catalog.csv, sources.csv, LICENSES/, fetch.py, lib/, gen/, gallery.html, shortlist.md, permissions/). Tiers: A usable, A-SA byte for byte, B reference only (coordinates + sha256, never committed: the repo is public, so `workspace` is publication too), X excluded (Terraria GUI, Confluence: Re-Logic assets). Quality rubric on 6 axes; shortlist of ≤60 mapped to wiki uses. Stops for approval after the licence inventory.
- **Open:** whether Misanthropy's permission covers the `linggango_*` mods' assets; AI-generated art yes/no; size budget for `assets/`.
- **Phase A run (same session):** all 455 manifest files downloaded to scratch and read (nothing executed, nothing committed). `assets/sources.csv`: 459 rows → A 222, A-SA 8, A-perm 2, B 225, X 2 (A: 20 read by hand, 199 declared by jar/Modrinth only). Richest A for effects: Goety, Brutality*, Alex's Caves, Macabre*, BoMD, EEEAB's Mobs, Blood Magic, Alex's Mobs, Hexerei, Immersive Weathering, Dungeon Now Loading, Soulslike Weaponry (CC0) (*low confidence). Richest B: Saint's Dragons, Terramity, Born in Chaos, Legendary Monsters, Subtle Effects, Iron's Spellbooks, JNE, Cataclysm, Opposing Force, Linggango Tweaks, Armageddon.
- **Prompt corrected:** manifest shaders are Solas (ARR) and Mellow (MIT/Apache); the full Complementary + Euphoria build (457 files) is in `overrides/`; Celestisynth relicensed MIT → ARR on 2026-08-31 (pack has MIT 1.3.4); Create, Saint's Dragons, Starcatcher, Opposing Force, Ribbits keep their art ARR under an open code licence; Terra Curio is Terraria accessories (X).
- **Waiting for the owner** before phase B (collection).

## v41 — asset library built (phases B–E of `PROMPT_ASSETS.md`), on `workspace` only
- **Asked:** allow everything (all tier A, AI art, no size limit), also look outside the pack, reputable pixel repos.
- **Licences, second pass:** 138 tier A repos read automatically at HEAD (`repocheck.py`): MEGA Cells and Applied Mekanistics assets are CC BY-NC-SA → A-SA; the rest without exceptions → high confidence. sources.csv: A 220, A-SA 10, A-perm 2, B 225, X 2.
- **Library (`assets/`):** 72,720 files, ~280 MB, `catalog.csv` one row each (4,288 exact duplicates marked). Pack tier A 21,550 (own namespaces + minecraft only); Modrinth outside the pack 36,957 from 107 projects (2,550 open-licence candidates → 340 ranked → 310 downloaded → kept by effect content; 23 skipped as third-party IP, E.G.O. Weapons excluded, 5 kept as coordinates because their art is ARR); vanilla Java 26.3 (misode/mcmeta tag 26.3-assets; files not in 1.20.1 flagged); Bedrock particles/UI (Mojang/bedrock-samples); Faithful 32x effect subset (licence v4: "only use what you need"); Kenney particle and smoke packs (CC0); OpenGameArt CC0 effects (190 entries from huggingface nyuuzyou/OpenGameArt-CC0); own generator.
- **Tools:** `fxgen.py` (12 theme ramps × slash, magic circle, shockwave, sparkle, burst, beam, orb, embers, runes; deterministic), `pixelfix.py` (grid period from edge energy, dominant-colour downscale, ramp/palette, hard alpha; recovers an 8×8 vanilla flame blown up ×12 and blurred exactly). TOOLS.md lists 12 reputable pixel tools with licences (proper-pixel-art, unfake, spritegrid, PixelOE, pyxelate, Pixelorama…).
- **AI art:** allowed; pipeline written (TOOLS.md). Figma `generate_image` was available but spends the owner's Figma AI credits, so it was not run.
- **Review:** 235 contact sheets, `gallery.html` (opens from disk), `shortlist.md`/`.png`: 32 effect families (243 files) each tied to a place (Act air, rooms, Keeper cards, weapon hover by damage type, tooltip rarity, stat icons).
- **Letters:** 10 drafts in `assets/permissions/` (Misanthropy's other mods, Armageddon, Terramity, Iron's, Subtle Effects, Cataclysm, Legendary Monsters, Born in Chaos, Saint's Dragons, Celestisynth); site link left as `[wiki link]`.
- **Not done:** nothing added to the site; itch.io CC0 packs need a manual download (LEADS.md); light/readability/relevance scores are only filled for the shortlist by eye, the rest has automatic grid/animation/licence scores.
- **Note:** the repo's every branch is public and is cloned by default with `main`; `workspace` now carries ~280 MB of art.
- **Tier B fetched for private reference (same session):** 43,471 files / 163 MB from 145 tier B sources (pack mods and packs, the pack's quest images, 5 Modrinth projects) extracted to the session's scratch folder only. Committed: `assets/catalog_b.csv` (coordinates, no pixels) and `tools/phase_b/extract_b.py` (rebuilds them locally from the pack download). The scratch copy disappears with the session.

## v42 — overhaul design (direction D), waiting for approval
- **Asked:** a full overhaul of the wiki (layout, standard wiki structure, one pixel-Minecraft-mod style, UI/UX), written and run with superpowers (brainstorming → writing-plans) and taste-skill, using the asset library.
- **Done:** read superpowers (MIT, obra/superpowers @2ce8aa1) and taste-skill; measured the site (`docs/superpowers/specs/2026-10-27-wiki-overhaul/audit/before.json`: non-integer pixel scales on every page, 22–50 colours with up to 46 near-duplicate pairs, 3 fonts, 2,780 lines of layered CSS with 567 colour literals); found the curio page without its title, `#mods` = `#home`, Pixelify Sans drawing 2 as 8.
- **Spec:** `docs/superpowers/specs/2026-10-27-wiki-overhaul-design.md`: one texel = 2 px, showcase ×6, colour tokens only, Monocraft (OFL) + Be Vietnam Pro, three-column detail pages, filter bar above lists, stacked tiers, six stages on `claude/determined-dirac-u2c3ca`, measurable acceptance. Prototype `proto.html` + screenshots.
- **Owner said tier B "is permitted":** not recorded as permission (no author or scope given); tier B stays out of the site until an author's answer is in `assets/permissions/`.
- **Chirpy (jekyll-theme-chirpy):** pattern reference only (three columns, sticky contents with scrollspy); not adopted (Jekyll blog theme, different stack and look).

## v43 — direction R (restore the current look), pass 1 — on branch `claude/determined-dirac-u2c3ca`, not merged yet
- **Asked:** v2 prototype "looks like a dump, too busy; use the old wiki"; then: Equipment weapons too big for their slots and uneven, broken-looking images; rename the curio tab "The Path" → "Curios" (clashes with the hub's The Path); curio tiles with inserted, coarse borders, off-centre and uneven.
- **Corrections to v42:** detail titles are not missing (they paint at ~0.65–0.72 s; the 2 s screenshots were a capture artefact, as v34 said); `#mods` → `#home` is intended. The first pixel audit counted image padding: Equipment art was already x3 (48 px in a 56 px box), the real fault was the art filling its slot.
- **Done:** integer scales (emblems, slots, room frames, related cards, boss summary, mechanic chips, builder icons, logo coin, lock badges); curio tiles square with a 2 px rarity edge and flat fill, framed tiles use the frame as the only edge with its window centred on the icon (gold was 2 px off, silver 4 px left / 3 px up); Equipment art x2 in a 48 px slot, tiers as full-width rows, two-line names everywhere, tier letters in Silkscreen (Pixelify draws B like 8, C like O, 5 like S); "Curios" tab (nav, crumbs, title, hub button, search hints), CLAUDE.md naming updated.
- **Left:** icons whose source is not 16 px (23/24/48/128 px renders in Equipment, 15/21 px room objects) still scale unevenly; CSS cannot fix them, the icons need re-rendering at 16 px. Pixelify Sans still draws digits ambiguously outside the tier letters. The v43 block sits at the end of style.game.css; folding the 25 older layers into one stylesheet is the next pass.
- **Checks:** check.sh green (3,878 detail pages, 2,140 gear + 333 sets, 0 script errors).

## v44 — pixel restore, pass 2 — branch `claude/determined-dirac-u2c3ca` (33a1607), not merged yet
- **Asked:** frame inside frame on the infobox picture; rounded and pixel mixed; icons not uniform; assets used formulaically (the same gold frame for several rarities); make sure new assets cannot bring old errors back; use the asset library; learn from Linggango's own style; tell what the library can be used for.
- **Done:** one frame per rarity drawn for the wiki (`pack_audit/rarity_frames.py`, dark metal tinted by rarity, ornament grows with rarity, Must-Have crest with a star; x2 on tiles, x6 in the infobox); infobox picture = wall + one frame + item x6; sprite icons instead of emoji (`pack_audit/uiicons.py`, `ui()`); Act air from Goety and Hexerei particles; square corners everywhere; room particles one size; paintings at their real block size; odd-sized icons fitted by ux.js; headings in Monocraft (Pixelify drew B like 8, C like O, f like F); `build/style_check.js` in check.sh (fails on rounded corners, fractional pixel scales, emoji icons; lists frames inside frames); README "Pixel rules"; footer credits Goety, Hexerei, Monocraft.
- **Checks:** check.sh green (3,878 detail pages, 2,140 gear + 333 sets, 0 script errors, style guardrails clean; one frame-in-frame left to look at: the Build planner side pane).
- **Open:** information architecture ("messy, hard to understand") not started; Build planner side pane; mod-family glyphs in CSS (◈ ✧ ✠…) still text; library effects beyond the four Act particles (shortlist) not used yet.

## v45 — pass 3 — branch `claude/determined-dirac-u2c3ca` (0e63086), not merged yet (user: "khoan hãy merge")
- **Asked:** better page background; thinner frames, less neon, Minecraft colours (use the assets); re-sprite the slot / curse-ring badges in the tile corner to fit the frame; detail pages: How to get as pictures (crafting table, the mob or boss that drops it, rituals); stats easier to read, sources can go, add element (dark, fire…) and damage type (slash, blunt…); rooms: right direction but formulaic and with broken assets at large width, be more creative.
- **Done:** `#cave` background (deepslate wall with tuff/cobbled patches and ore veins, seeded, painted once from `bg_*`); palette from vanilla materials (rarity: iron, raw gold, prismarine, amethyst, copper, redstone, gold; muted Act and accent colours); panels one ink line + one bevel; `rarity_frames.py` redrawn as thin slots (2-texel rim, tinted slot, ornament inside); `slot_badges.py` (27 slot names → 22 badges + Curses/Virtues ring); curio How to get: station GUI (grid / smithing row / ritual ring with the altar), drop cards (`mob_faces.py` vanilla faces, spawner for modded mobs, Keeper bag, chests, brushing, containers), ingredients read from text when there is no recipe export; Stats: element + damage chips, effect split per clause with +/− coloured, tooltip joined into sentences (collapsed), config table, no source tags; gear pages the same (element/damage marked "estimate"), tier letters in the body face (Monocraft S = 5); `src/rooms.js`: canvas rooms lit by light levels, a scene per room, frame strips + particles, repaint on resize; style_check: particles at x2.
- **Checks:** check.sh green (3,878 detail pages, 2,140 gear + 333 sets, 0 script errors, style clean; frames to look at: Build planner side pane, gear stat table cell).
- **Open:** IA ("messy, hard to understand") still to do; old `.room` CSS is dead and can go when the stylesheet layers are folded; the 1.20.1 texture clone used by uiicons.py lives in the session scratchpad (re-clone InventivetalentDev/minecraft-assets@1.20.1, sparse `assets/minecraft/textures`).

## v46 — pass 4 — branch `claude/determined-dirac-u2c3ca` (c437579), not merged yet
- **Asked (with gear_dump.json):** icons still not the mods' own; Keeper-gated said three times; tile frames not sharp, colours not nice, smaller slot badges; item frames in rooms useless and space-hogging; rooms overlit, ugly/hidden/cluttered assets; box shapes not Minecraft enough, not uniform; filter bar on Curios broken.
- **Done:** gear_runtime.json = the 6.6.6hf in-game dump (2,472 items; 292 items' modifiers differ from the 6.6.5b4 dump; the 6.6.5b4 file is kept in the session scratchpad only); `pack_audit/name_icons.py` (lang → ids, tags → a member, models → icons) feeding name_ids.json, new tag_ids.json / mob_ids.json, gear_icons.json; one unlock line per curio; Stats = tooltip if it has numbers, else the summary; CSS rarity rims on tiles and the infobox; 5x5 badges; `pack_audit/gui_panels.py` nine-slices (panel, card, inset) on every box; vanilla text fields, button-like selects; filter bar regrid; rooms without frames (home lists → `slotRow` inventory slots), fewer lamps, higher room light.
- **Not solved:** modded mobs have no face (their spawn eggs are tinted templates; Cataclysm etc. are tier B) → spawner stand-in; Upgrade Forge and Blood Altar have no flat icon (3D models); the Mythic notch on tiles is hidden by an old `.t::after` rule.
- **Checks:** check.sh green (3,878 detail pages, 2,140 gear + 333 sets, 0 script errors, style clean).

## v47 — pass 5: motion and speed — branch `claude/determined-dirac-u2c3ca`, not merged yet
- **Asked:** learn UI, animation, performance, consistent Minecraft shapes and sensible asset use from minecraft-guides.com (not its colours). Also asked about github.com/morluto/rea.
- **Studied (Playwright, 5 pages):** motion = one-shot rise on scroll-in (IntersectionObserver `.is-in`, 0.55–0.7 s, cubic-bezier(.2,.7,.2,1), staggered), press-down buttons, XP-bar reading progress with sparks, reduced-motion gating; frameless item grids; pixel corner brackets on screenshots; panels with cut corners.
- **Done:** tiles rise once per Act instead of looping; `.rv` reveal for sections/cards; `.zz` pause off screen and in hidden tabs; `content-visibility` on Acts; icons as data: URLs; batched pixel fitting; rooms paint via ResizeObserver, one-image shading, transform frame strips; press-down buttons; XP bar (`#xpb`). Curios page load 2.4 s → 0.95 s; idle style work 910 ms/4 s → 0.
- **REA:** a reverse-engineering MCP (binaries, JS/Electron, .NET, websites); not installed — the site's CSS and timings were readable directly with Playwright, and the pack's data comes from its jars and the in-game dump.

## v48 — pass 6: article layout and type — branch `claude/determined-dirac-u2c3ca`, not merged yet
- **Asked:** learn more from minecraft-guides.com; the wiki still looks rough next to it.
- **Measured there:** titles in a block face (Minecrafter 52/36/24 px, capitals); body 19 px / 1.7; reading column ~750 px + 350 px side; tables of separate cells with a dark edge, inner light rim and a solid underside; callouts the same "block" in colour; pixel dividers between sections; hero with drifting motes.
- **Done:** Jersey 15 (OFL, `build/fonts/`) for titles; hero band on the Act's wall with motes; flowing sections + dividers; block shape for cards, callouts, infobox, table cells; non-sticky side column with sticky TOC; summary-first Stats; hub titles larger, no empty side-boss box. check.sh green; Curios page 0.87 s, article 0.49 s.

## v49 — merged to main; new gear, station icons, side-boss pictures, clearer layout — main at 1de459d
- **Asked:** merge to main; reorganise information and layout; modded mobs have no face, Upgrade Forge and Blood Altar no icon; ~270 new items in the 6.6.6hf dump have no page.
- **Merged:** main fast-forwarded to the branch (aeb784d, CI green), then to 1de459d.
- **Gear:** `pack_audit/gear_new.py` → `patches/gear_new.json`, stage `gear_added`: 86 new pieces (24 melee, 21 ranged incl. Brutality throwables, 3 magic, 38 armor in 9 sets); left out with reasons: 252 mining tools, 52 with no modifiers, 2 heads. 18 pieces have no readable Act (Thermal utility armor, Malefic Helm, Monocle) and say so. The earlier "~270" was the raw difference; the real gap was 493 ids, most of them tools and upgrade stages.
- **Icons:** `pack_audit/block_render.py` draws cube and OBJ models isometric; Blood Altar and Upgrade Forge now have icons. Drops by side bosses show the boss's arena picture and link to its page; modded mob textures stay unused (tier B).
- **Layout:** hub "Start here" (4 questions); Bosses page lists side bosses by Act; side-boss crumbs under Bosses; Curios: relic levels folded, legend above the tiles, 72 tiles per Act then "Show all"; nav "Build planner".
- **Checks:** check.sh green: 3,973 detail pages, 2,226 gear + 342 sets, 0 script errors, no frame inside a frame.

## v50 — review pass (logic, UI, data) — main
- **Asked:** stop updating the summary page; review logic, UI and data bugs and fix them (screenshots: Recently added, footer, hub Equipment, armor stands, legend).
- **Audits:** `uiaudit.js` (overflow, broken images, clipped text, bad links/text over 50 routes) and `dataudit.js` (Acts vs gates and ingredients, duplicate names, stat ranges, set Acts, drop chances), both in the session scratchpad.
- **Fixed:** 2 curios raised to their ingredient's Act (Gold Medal); a latent bug in boss_order's Act comparison (Warden/Wither Acts counted as 0 — caught when it lowered Warden Spine and Necrotoxic Shell in a first run, reverted); "Recently added" subtitle named the wrong mods → "New in 6.6.6"; tooltip "Uncommon · Uncommon"; footer credits; clipped item ids; Curses/Virtues badge invisible → ring icon; armor stands drawn from armor layer textures.
- **Checked and left:** loot-first curios with later recipes (Fire Gauntlet, Tearstone Ring, Chthonic Nectar); gear with alternative recipes; Whisperwaltz speed 20 is the game's value; 17 curio and 51 gear names shared across mods (pages show the mod); 103 one-piece "sets" (single armor pieces ranked in the armor list).

## v51 — fix round: recipes, side bosses, tier names, 3D-only icons, ring badge — main
- **Asked (screenshots):** relic slider at Max, inconsistent side-boss cards, tier-list names broken mid-word, a curio "text recipe" row, dark placeholder icons, Start-here cards and the Path tab marker, the ring badge plate on curio tiles.
- **Recipes:** `pack_audit/curio_recipes.py` + `kubejs_recipes.js` (runs the pack's KubeJS server scripts under node with a stand-in recipe event). The jar recipes alone matched the wiki for 6 of 30 curios: the pack replaces them with KubeJS (`e.remove` + `e.shaped`, 3274 files under `kubejs/data`). Now 70 of 86 crafted curios have a real grid (44 Crafting Table, 16 Hellfire Forge, 10 Alchemy Array), ingredient names + icons added. Patch step `patches/curio_recipes.py` runs first in `apply_all.sh`. Ring of Life moved V → VII (its pack recipe needs Crystal Heart, Act VII). 14 source lines name fewer/other ingredients than the pack's recipe (listed by the script); the grid wins, the line is hidden behind it.
- **UI:** side-boss cards = key-drop slot + name + "Drops X", arena picture only as a darkened background; tier tiles 92px, names wrap by word (hyphens, 3 lines); placeholder for model-only gear at full strength with a "3D" tag; ring badge 16px with an outline, no plate; Start-here titles aligned (2-line slot), shorter first card; Path tab: Act-coloured bar under the label (no underline, no arrow); relic ability head keeps − + together; slider rows wrap instead of squeezing.
- **Icons:** Ars Nouveau spell books (geo `spellbook_closed`), Bow of Weapon Projectiles, Mossy Hammer, Stiff Chainsword, Soaked Gorescythe, Resonator, plus the 6 model renders + Spectralibur from v50. Still placeholders: 4 Cataclysm weapons + Potatiesh (Java models), Enchanter's Bow (geo renders only its trim), 2 Nether Exploration shotguns (jar not in the download). Thermal utility armor dropped from `gear_new.json` (jar missing: no name/icon/recipe).
- **Could not reproduce** the slider knob running past its track (Chromium 1100–1440 px, Curios bar, curio page, planner column); hardened the layout anyway.

## v52 — data pass: boss stats, portraits, drop chances; gear sources and icons — branch `claude/beautiful-dirac-904jsz` (046cd8a), not merged to main yet
- **Asked:** this session, data first: boss pictures and backgrounds, boss drops, equipment stats and pictures, curio info.
- **Source:** 27 mod jars from `edge.forgecdn.net` (names from `assets/sources.csv`), read with javap. The modpack zip (1343057/9304214) is not reachable under a guessable name, so the pack's own configs/kubejs loot are not read; pages say when a number is a mod default.
- **Boss stats:** `pack_audit/side_bosses/stats.py` → `patches/side_stats.json`: 78 side bosses with health/armor/toughness/attack (attribute builders, Goety/Soulslike/BoMD/Qliphoth/Revelation config defaults, entitybalance.json override). Stats table on side-boss pages with Hardmode ×2.1; Keeper pages now show the BST numbers (they were computed but never displayed). Geburah and Ice Hermit have none (hit/sin mechanic; `revelationfix` jar unknown).
- **Portraits:** `jmodel.py` (stack machine over javap text: vanilla createBodyLayer, HumanoidModel.createMesh, nested static helpers, lionfishapi AdvancedModelBox constructors) + `jrender.html/js` (vanilla ModelPart cube/UV rules) + `pack.py` → `patches/side_imgs.json`: 37 side bosses. Left out: Mutant Enderman (custom arm class renders as a stick), Crone (model not followed), Ice Hermit.
- **Drops:** `loot_chance.py` → `patches/side_drops.json`, chances and counts for 18 quest-book/boss_extra bosses; 12 drops stay "—" (dropped in code). Divine Gear and Malkuth Fist icons from GeckoLib item models.
- **Gear:** Goety robes/crowns were Curios listed as 0-armor gear: removed by a `drop_curios` stage (2214 → 2198 gear, 339 → 328 sets). Sources for Too Many Bows (BowLootConfig tiers), Summonity staves, Malefic Helm, Spectralibur; unverified ones marked. Icons for 4 Cataclysm weapons from Java item models. Still placeholders: Enchanter's Bow, Potatiesh, 2 Nether Exploration shotguns.
- **Not done:** scene pictures carry third-party watermarks (minecraft-guides.com), so they were not reused as side-boss backgrounds. Curio summaries that looked short were checked: they already hold the numbers.
- **Checks:** check.sh green (3,931 detail pages, 2,198 gear + 328 sets, 0 script errors).

## v53 — spacing rules — main (186f041); v52 merged to main (046cd8a)
- **Asked:** commit to main; we never had a spacing rule in the design: audit and fix spacing on every page.
- **Audit:** `build/migrations/spacing_audit.js` (Playwright, 11 routes): computed margin/padding/gap off a scale, vertical gaps between siblings, boxes touching, text close to its box edge. Before: ~100 off-scale selector/property pairs per route (3, 5, 6, 7, 9, 10, 11, 14, 18, 22, 26 px…); side column 48 px between panels (gap + margin both); section gaps gap + margin; browser p/ul margins 13–17 px in sections; chips with text 2 px from the edge.
- **Rule:** `--s1..--s8` = 4 8 12 16 24 32 48 64 px (v5.css); `build/migrations/spacing_tokens.py` moved ~1150 values onto it (nearest step, ties up; 0/1/2 px, negatives, em, calc and >64 px left alone). Rhythm block at the end of style.game.css gives each role one step (README "Spacing rules"). `style_check.js` now fails on off-scale px spacing.
- **Result:** article rhythm exactly 32 / 16 / 24 / 8; overflowing text on the Bosses page 13 → 2 at 1440 px, 20 → 2 at 1100 px (drop line wraps to two lines). check.sh green. Inventory slot grids stay edge to edge on purpose (game slot pitch).

## v54 — pack config for bosses, gear effects from code, measurement harness — main (8d0d935)
- **Asked:** more data and models; the most correct curio and equipment lists; equipment must measure the effects of armor and weapons.
- **Pack zip found:** `Linggango-V6.6.6hf.zip` (edge.forgecdn.net/files/9304/214/). Range requests answer 404 on that CDN, full GETs work (that is why earlier sessions thought it unreachable). All 429 mod jars of the manifest downloaded to the session scratchpad.
- **Boss stats with pack configs:** `stats.py W OVERRIDES`: 66 bosses changed (Ignis ×200 → 90,000 HP, cap 50,000/hit; Maledictus 31,500; Ancient Remnant 15,750; Underworld Knight 78,000 / 400 armor; Apostle 3,333 / 666 armor; Tyros +2,000). AttributeFix caps max health at 1,000,000, so these hold. Column "Most damage per hit".
- **Gear effects:** `pack_audit/gear_fx.py` (javap over hurtEnemy / onArmorTick / inventoryTick / use / releaseUsing + own helpers; effect names via srg→Mojang map and the mods' registry classes) → 263 items with effects, 429 with tooltip lines. Scored: poison/wither/fire/instant damage on hit (35 melee weapons gain DoT), Strength/Resistance/Health Boost/Absorption worn (no set had one in code: set bonuses mostly live in event handlers).
- **In-game measurement:** `kubejs/server_scripts/lgw_measure.js` + `measure/prep.py` ready. Running a Forge server here was blocked by the session's safety classifier (external code); the Forge installer and its 65 libraries were fetched and SHA-1-checked (maven.creeperhost.net mirror = official hashes; maven.minecraftforge.net runs at ~10 KB/s). Waiting on the user: allow running the server here, or run the script in their own game.
- **Curio list:** not re-ranked this round.

## 2026-10-28 (late): gear measured in game
- `build/pack_audit/kubejs/server_scripts/lgw_measure.js`, run by the user in their own game (the container may not run the pack's
  server). Seven rounds to get it working; what each taught, for the next KubeJS script:
  - Rhino: `var` only (const/let in a re-called function = "redeclaration"); some Mojang names are not mapped on some classes
    (FakePlayer.clearFire, setYRot, Pig.hurt): call through a Mojang-then-SRG lookup (`LGW.K`, SRG matched by descriptor from
    server.txt + joined.tsrg); never `==`/`===` null on Java values (KubeJS specialEquals makes an empty ItemStack equal null): typeof.
  - Armageddon tier locks (`*ToolsDealingDamagesPreventionProcedure`) cancel LivingAttackEvent for a tier's tools until that
    tier's Keeper advancement; Forge's award() refuses FakePlayers, so the criteria are granted on AdvancementProgress directly.
  - Finding a cancelling listener: post the event, then replay it listener by listener on the bus id with the most listeners
    (Forge bus was 453 here; each mod has its own bus).
- Result (1,038 weapons, 328 sets) → `pack_audit/measure/import.py` → `patches/gear_measure.json` → stage `gear_measure`.
  Percent-of-health weapons (Nightfall 5,060 on the 100k pig) and uncharged energy tools are flagged and keep the attribute hit.
- First run's attribute part also added 115 items to `gear_runtime.json` (dump_gear.js had missed them).
- Open: wiki text for Armageddon's Keeper locks per item (needs tag membership: forge:diamond_tools… + Armageddon config list);
  re-measure "grows" weapons on a 1,000-health target to split %-health from conditions; curio attributes not measured yet.

## 2026-10-29: ranking audit, re-measured weapons, curios measured and tiered
- Pack rules the ranking now follows (read from config + bytecode): Apothic armor a/(a+armor) (toughness only blunts shred),
  13% damage floor, a hit after armor never over half max health, hit_soft_cap x3 on stacked accessory hit bonuses (sqrt past it),
  lifesteal cap 10% of max health a tick, boss_intake (unbeaten bosses: >=30 s fight, ~10% a burst), Terramity accessory stacking
  (2nd 50%, 3rd 25%), ladder_difficulty (+1% mob health/damage a level, up to 200 by keepers + 30 hardmode). Floor + cap are in
  gEHP; soft cap, Terramity stacking, ladder levels and damage affinity are NOT modelled yet (GHIT is still a hand table).
- Fixes from measurements: cardboard sword 0; 23 thrown/shot items out of Melee; cursed/LP-bound weapons keep stats + condition;
  JDT uncharged tools keep stats; 12 median-estimated sets measured with no armor; Resonarium (durability absorbs hits) bounded by
  the floor; once-weapons average swings; tiers vs the 5th best (one outlier had pushed whole Acts to D).
- lgw_measure_extra: %-max-health weapons fitted (Nightfall 60+5%, BotRK 41+1%, Valettein 24+3% full-health only), scored at 1,000 HP.
  Turning the pig failed (moveTo on Pig maps to m_20219_, a 5-arg overload mismatch): front/behind not measured (Shadowstep x7 unknown).
- Curios: 1,318 measured; Equipment -> Curios tab (357 tiered). Pitfalls of a bare tester handled: GCTX conditions (53 not tiered),
  test hit cancelled = block on cooldown (21, not scored), half-health cap with low max HP, +0.1 attack speed for any non-Armageddon curio.
- Open: ranged/magic/summon weapon damage is still an Act estimate (lists flat at S/A early); measure shots/spells/minions in game.
  Curio "rarity" (r) on the Curios page is untouched (Act-weighted quantile), the measured tiers live under Equipment.

## 2026-10-28: Stats explained (main c0a785a)
- Mechanics -> new Stats tab (`#mechanics/stats` scrolls to it): Armor Penetration (Brutality, %) vs Lethality (Brutality, flat,
  after pen) plus the look-alikes (Iron's armor pierce, TerraCurio armor pass, Celestial Core pen, Goety Revelation needle/enchant
  piercing, Puffish shreds); the separate crit chances (Brutality 0% base, failed roll cancels jump crits, x1.4; TerraCurio own x1.5
  roll; Iron's crit damage additive; GTBCS spell crit; TMB bows); dodge; lifesteal (melee) vs omnivamp (all); damage types; summons.
- Curio stat lines: `statHint` in app.js gives stat names a dotted underline, hover tip, click -> the Stats tab (`a.sth` in CSS).
- Read from the V6.6.6hf jars. Not confirmed in code: Puffish shred/life steal scaling, how TerraCurio and Brutality crit rolls
  combine, Slash/Pierce/Blunt bonuses, Goety soul stealing, Goety summon potency, Opposing Force summon damage.
- Open, left as is (nothing removed): 11 l2backpack curios + heavy_key are not in 6.6.6hf; ~25 instance curios are missing from the wiki.
- Changes page (`#changes`, main 37c77879): plain-language update log, newest first, hand-written in `changesPage()` in app.js.
  Linked from the top nav, quick search (ux.js PAGES) and wikiNav Tools. Add a new dated `<section>` at the top for each update.

## 2026-10-29: review of the outside edits; Stats explained rewritten from code (main d497dfc)
- Asked: two commits on main by collaborator Ou1cK5CoP3 (c0a785a Stats tab, 37c7787 Changes page) — check them. Build reproduced
  byte for byte, no injected code, check.sh green. Warden 700 / Wither 500 HP right (entitybalance.json). Wrong: the Changes line
  "Act II boss armor" (Arion is Act III, Eldorath Act IV) and several Stats claims (below). The user was told to confirm the
  collaborator is wanted (GitHub: write access).
- Fixed: Keeper armor back in each Act's row; Warden melee 18.5/35/52.5 (vanilla 30 + pack +5); Mechanics lede + quick search
  mention stats; Changes page: Oct 29 entry, Oct 28 completed (curios measured, gear measured, ranking).
- Stats explained rewritten (pack zip 9304214 + all 455 jars to scratch, Vineflower 1.10.1). What the code says:
  - Armor step (LivingEntity.getDamageAfterArmorAbsorb HEAD): Lethality Guard (lethalityfix jar, mixin priority 1) runs first when
    the attacker has Brutality lethality/armor_pen or Apothic pierce/shred: armor×clamp(2−pen,0,10), shred and pierce ×(1−min(0.02·T,0.6)),
    max 0, then lethality; excess lethality past 0 armor = +10%/point of the 0-armor hit (config). Else Brutality (priority 1200) cancels
    for every Player attacker with plain armor. So Iron's Lib armor_pierce (@Redirect getArmorValue) and Goety Revelation
    armor_penetration (RevelationFix ASM after CombatRules call) never run on player hits. TerraCurio maps crit_chance, ranged
    velocity/damage, dodge, mining speed, armor_pass onto Apothic attributes when attributeslib is loaded (ApothicHelper.preset).
  - Apothic overwrites CombatRules: dmg × A/(A+armor), A=10 (<20) else 10+(dmg−20)/2; toughness unused except blunting shred/pierce.
    Protection 1−min(0.025p,0.85).
  - Crits: CriticalHitEvent listeners: L2DT HIGHEST, Apothic HIGH (vanilla crit → max(mod, crit_damage)), NORMAL: Brutality
    (charged >0.9 && roll < chance−1 → ALLOW + mod = critical_strike_damage, else DENY), Iron's Lib (+crit_damage−1), LGT Echelon
    reforge crit (non-vanilla only), TerraCurio (disabled by the Apothic mapping); LOWEST: LGF wing bonus. Forge NORMAL order across
    mods is not fixed (parallel mod construction). Apothic crit is a second roll at LivingHurt HIGH on every hit with a living
    getEntity (mobs 5% base too); chains above 100% with crit_damage×0.85. GTBCS spell crit base chance 0 / damage ×1.0.
  - attributefix caps (enabled): brutality armor_penetration 1.95, dodge_chance 1.5, critical_strike_damage 3; attributeslib
    dodge_chance 0.4. Resistance rescaled by linggango_fixes (I 20% … X 60%, +0.04%/level after).
  - Linggango Tweaks: hit soft cap measures LivingHurt+LivingDamage growth (knee 3, sqrt past it; summons exempt), damage floor
    min(13% raw, entering) at LivingDamage LOWEST, hit cap 50% max HP, lifesteal cap 10% max HP per tick of dealing damage.
    Roll: i-frames roll 4 / dash 3 + Sidestep + round(dodge_window) (≤4); charges floor(roll_count); cooldown × 20/roll_recharge.
  - Not traced: Opposing Force / Goety summon stats, Ars Nouveau perks, l2hostility extra_difficulty, Iron's casting_movespeed details.
- Open: measure in game (lgw_measure) to confirm the Brutality crit gate, the dead Iron's/Goety Revelation pierce on player hits,
  and which NORMAL CriticalHitEvent listener runs last.

## 2026-10-29 · measure round 3 (claude/beautiful-dirac-904jsz, main a2f1a62ea)
- lgw_measure_third full run: grows weapons re-swung with the pig turned (KubeJS setRotation/setPositionAndRotation work where
  setYRot/moveTo did not): nothing hits harder from behind; Shadowstep is a steady ×7. Valettein 3% max HP lands on ~79% of
  swings and on half-health targets (the extra run's "full only" was missed swings). 1.5× swings = Apothic crits, out of means.
- Blocks, 10 melee hits ~1–2 s apart: Ace of Iron 3/10, Opal Necklace, Ethereal Eclipse Emblem, Nullifying Dice 1/10 → `blk`
  scored (13% of a blocked hit counted). Halo of the End halves each hit; Earth Promise −1/3. Ace of Iron now Epic.
- Shots: 113/118 read 0, yet Frostbite / Winter Bow left their effect → the arrow lands, damage cancelled or zeroed? Shots left
  out (import_third skips a run where most read 0). Script now draws like a player (use → 40 ticks → releaseUsingItem); the
  third test is a probe (plain arrows owned / unowned, projectiles around, pig's last source, arrow hit through listeners).
- Next: user runs lgw_measure_third_test; read the probe, fix the shot, rerun the full third run, then score RA from shots
  (needs an assumed fire rate; label it as such).

## 29 Oct 2026 (session: review, share links, motion)
- Stats: upstream rewrote the section from the mods' code; the local corrections were dropped. Checked: Warden 700 HP, Wither 500 HP, Goblin Lord armor 12, Eldorath armor 18, Arion armor 15/20 against `entitybalance.json`.
- Build share links now store item indices (`#build/<p>/<fingerprint>/<slot>=<index>~lvl~abilities~stars`). Old `#build/<p>/<slot>=<id>` links still load. Stale links show a warning. The fingerprint changes whenever the item list changes.
- Motion: relic icon shine and tile bob, and Path particles, run only on hover or not at all. The title drift and two floating icons still loop; waiting on the user.

## 29 Oct 2026 (session: consumables, main e64da4364)
- Build planner has a Consumables row (5 permanent home boons, not in totals), a Food buffs row (linggango_tweaks' three meal tiers, one at a time, plus Golden Apple) and a Potions row (6 combat potions). Share link parts: `|*` home boons, `|^` food, `|~` potions.
- Checked against `linggango_tweaks-common.toml`: food tiers 5/10/15 % and 10/15/20 min; higher tiers replace lower ones.
- Potion and Golden Apple numbers are vanilla, not from the pack. Strength II was corrected to +6 melee damage. Enchanted Golden Apple was dropped: no source found for its numbers. Still to check in game: Golden Apple, Jump Boost II.
- Phone width (375px): the consumables grid stacks and does not scroll sideways.
- Still open: Path title drift and the two floating icons (user has not decided).

## 29 Oct 2026 (later): motion off — main (see commit on main)
- Title backdrop drift (`.pano`) and the floating icons (`ipfloat` on `.ip-icon` and `.emb`) are off, as the user asked. Relic glint stays on hover only.

## 30 Oct 2026: Path lazy build, Path particles off, patch notes backlog (main e0b022cb9)
- Path panels build on first open (`pPanelInner`); the first Path tab is still built eagerly. The Path side-panel particle layer (`.pmap .envfx`) is hidden: it had 104 infinite animations.
- Planner: Food and Potions sections removed; consumables row fixed on phones.
- Discord patch notes 6.6.5b1 to 6.6.6 are in `docs/PATCH_NOTES_6.6.5-6.6.6.md` (this branch). Nothing from them is on the site yet; numbers still need checking against the jars.
- Still open: Path scroll lag not measured in a visible browser pane; class best-set view waiting on the user's go-ahead.

## 30 Oct 2026 (later): Equipment best loadout (main 9c4393d29)
- Equipment page has a "Best loadout at <Act>" block above the tabs: per playstyle, the top weapon and the top armor set from the existing pools (`gLoadout`, build/src/gear.js). Every mod's gear is in the pool.
- Not done: a curio row, a mobile check, and a visual check of the armor-set side at other Acts.

## 2026-10-30: deploy through GitHub Actions; working rules rewritten
- Build outputs (`index.html`, `static/`, `dist/`) and the generated `build/src/gear_data.js`, `build/src/wiki_data.js` are no longer committed (git-ignored). Rebuilt from a clean checkout they come out byte for byte the same (sha1 of all six outputs compared). Each data change used to add about 40 MB to the history.
- `.github/workflows/site.yml` replaces `check.yml`: build, `check.sh`, the in-place derivations (`data.js`, `curio_tiers.json`) committed up to date, `fx3d.js` reproducible, then deploy to Pages. Pull requests are checked, not deployed. A failing commit no longer goes live (before, Pages published `main` directly and CI ran afterwards). Playwright pinned to 1.63.0; actions on their current majors. `/build.txt` on the site names the deployed commit; the offline file keeps its URL `/dist/Linggango_Relic_Wiki.html`.
- New `build/site_check.js` (run by `check.sh`): loads the deployable site (index.html + static/) and fails on a missing file or a script error; `check.js` only covers the offline file. Tested by hiding one static file: it fails as it should.
- New `build/shot.js`: screenshots of routes (`node build/shot.js '#gear' --width 375`) so a session can look at what it changed.
- Notes moved to `docs/NOTES.md` on `main` (one commit = the change and its note), with `docs/PATCH_NOTES_6.6.5-6.6.6.md`. Removed from `workspace`: the Vercel/React agent skills (`.claude/skills/`, `skills-lock.json`), unrelated to this site and never loaded from that branch.
- CLAUDE.md rewritten in the order work happens. Fixed two wrong rules: "edit `build/src/*`" (two files there are generated) and "`build.py` after a front-end edit" (it skips the curio tiers). Added: look at changed pages, one file per thing, the notes format. `README.md` added for visitors; `.claude/settings.json` lets sessions run the build, check and git commands without prompts.
- Checked: `check.sh` passes here (patches idempotent, invariants, every detail page on the shared layout, style rules, site check).
- Still open: Equipment, "Best loadout at Act 0–I": the Summon row shows an empty weapon slot and a dash, and its armor card (Chainmail) drops out of the grid onto its own line (seen with `shot.js '#gear'` at 1440 px).
- Still open: the history before this change stays about 360 MB; shrinking it needs a history rewrite and force push, only if the user asks.

## 2026-10-31: tools audited and fixed before the renovation (branch claude/sweet-wozniak-zz1wtd)
- Asked: review every tool made so far (extraction, model rendering, pixel art), learn from open-source code, improve them before the big renovation. Full write-up, with what is still open in order: `docs/RENOVATION_PREP.md`.
- Rendering: `block_render.py` rewritten to draw block models as the 1.20.1 GUI does (constants read from client-1.20.1.jar with javap: the GUI's two lights, `display.gui`, normals without the slot's y flip); the old one used a true-isometric view from the south-east and never showed a furnace's front. New `mcassets.py` is the one resource reader (`.mcmeta` first frame, parents merged, `separate_transforms`, tint, smallest lossless PNG); `name_icons.py` and `gear/icons.py` use it. Render pages open in place through `render_page.js`.
- Security: `geo2three.js` ran Molang as JS (`new Function` behind a letter whitelist, escapable through `math.constructor.constructor`, in the site bundle). Now a parser that builds closures; the 75 boss expressions give the same values; `fx3d.js` rebuilt; 22 boss pages match the old build pixel for pixel.
- Data shown on the site: Tongbi, the Sculptor's portrait showed its back (re-rendered from Mowzie's Mobs 1.8.2, Modrinth, SHA-1 checked; `pack.py` now merges instead of rewriting `side_imgs.json`); bee and enderman mob faces cut wrong (`uiicons.js` regenerated, everything else byte for byte the same); 18 effect lines with misread numbers (Strength XXI for 3 ticks) now shown without the number and not scored, rule in `check.js`.
- Extraction (synthetic javac tests, all passing; nothing re-extracted, jars not here): mjvm signed `iinc`, long/double stack forms, Java float/int arithmetic, unknown switches, config matching by whole namespace; `gear_fx.py` arguments by descriptor and chance direction; new `lootlib.py` for the four loot tools; `recipes.py` overrides replace; `snbt.py`; `jmodel.py` small fixes; no absolute paths.
- Payload: icons re-encoded losslessly (offline file 18.70 → 16.51 MB, 5,806 icons pixel-identical, AE2 untouched); `shot.js --diff` compares routes with an earlier build (tolerance 2/255; Chromium's text wobbles by 1).
- Checked: vanilla blocks rendered side by side with the old renderer; `name_icons.py` end to end on a repo copy with the vanilla jar; the three render pages on synthetic models; shot diffs of 8 main routes and 22 boss pages; `check.sh` (see the commit).
- Still open (reasons in `docs/RENOVATION_PREP.md`): re-run the readers on the pack; one class layer and one interpreter; missing producers of `side_stats.json`; vanilla light, no antialiasing and lossless output in the three.js tools and `fx3d` (changes the site's portraits: needs the owner's approval); 181 model icons fitted at 128 px; armor stand pose; tint colours; `pixelfix.py` on `workspace`; icon table and lazy pictures for the payload.
- Branch: this session pushes to `claude/sweet-wozniak-zz1wtd` (the session's assigned branch), not `main`; nothing is deployed until it is merged.

## 2026-10-31 (later): the open items deployed ("triển khai tất cả": merge, the game's light on portraits, re-read the pack)
- Pack 6.6.6hf downloaded (zip + 453 mods/resource packs, plain curl; names from `assets/sources.csv` on workspace); Mojang 1.20.1 server mappings + MCPConfig joined.tsrg made the SRG → Mojang field map for `gear_fx.py`. None of it is committed (Mojang's mappings may not be redistributed whole).
- Keeper portraits: drawn once by `pack_audit/boss_portraits.js` with the game's inventory light, orthographic, no antialiasing, 256 px shown 1:1 (128 px on phones) → `patches/boss_portraits.json`; boss pages show them as pictures. `fx3d.js` (three.js bundle), `fx3d.src.js`, `fx3d_build.sh`, its CI step and `B3` in data.js (moved to `patches/boss_models.json`, tool input) are gone. Offline file 16.51 → 14.98 MB.
- `geo2three.js` gained `vanillaMaterial` / `VANILLA_LIGHT` (light.glsl on raw sRGB, entity and GUI-item vectors from the bytecode); `armor_render.html`, `geo_icon_render.html`, `side_bosses/jrender.html` use it with antialiasing off.
- Armor stands: hat layer, legs 0.9/0.4 (`HumanoidArmorModel`), GeckoLib armour bones posed with the limbs; 122 sets re-rendered and packed losslessly by new `armor_pack.py` (1.5 MB → 0.66 MB). 57 more sets matched by `armor_prep.py` came out as a bare mannequin and were left out.
- `gear_fx.json` re-read from the jars (624 items). Changes checked in bytecode: Goety scythes burn for `fireAspect × 4` (now "for a time the item's code works out"), Blood Magic sentient weapons' Absorption is amplifier 127 for an array-read time, Naga Fang reads Poison IV like the game measured; Simply Swords' `getReference(...)` unwrap was lost by the new stack pass and fixed. Lines marked doubtful: 18 → 5. `gear.js` shows a code-computed fire or heal without inventing a number.
- `side_drops.json` re-read with `lootlib.py`: e.g. Crone glowstone 55 % → 37 % (worked out by hand: 3–6 rolls, 1 in 8, count 0–4).
- `pixelfix.py` + `palettes.py` moved from workspace to `build/pack_audit/` and fixed (exact colours; ×12 round trip exact).
- Checked: `check.sh` green (9 scripts now); shots of boss pages at 1440 and 375, a set page, gear effect sections.
- Merged to `main` as the user asked (CLAUDE.md: push to main); the site workflow's result is in the session's reply.
- Still open (`docs/RENOVATION_PREP.md`, "Still open"): the wide gear scan to bring `recipes.py`/mjvm fixes into `gear_table.json`; one class layer and interpreter; the missing producers, without which the 37 side-boss portraits cannot be redrawn with the game's light; model icons at 32 px; tint colours; the icon table and lazy pictures.


## 2026-10-31 (later): agent skills chosen and wired in (branch claude/funny-faraday-dmmg0w)
- Asked: the owner installed the Agency Agents app (159 personas synced to `~\.claude\agents` on their Windows machine) and shared a "Top 10 Claude Code Skills, October 2026" image; research the repos and integrate what fits into the working process.
- Found: a user-global `~/.claude/agents` install reaches Claude Code on that machine only; a cloud session loads account plugins (claude.ai → Customize → Plugins, synced into the container) and the repo's own `.claude/`. The account catalog has the official Superpowers (obra, 6.4.2) and two Caveman variants; Ponytail, UI UX Pro Max, Graphify, Addy Osmani agent-skills, Understand Anything, Archify and Impeccable are not in it.
- Done: `docs/AGENT_TOOLS.md` (where a skill can live and who sees it; the ten repos and Agency Agents: what, licence, fit, decision); `.claude/skills/ponytail/` (SKILL.md + LICENSE copied verbatim from DietrichGebert/ponytail `main` @96608e0, MIT); `CLAUDE.md` "Skills and agents" (plan with superpowers into `docs/plans/`, ponytail as the code style, "done" = verification ran, unattended sessions pick the recommended approach but the look still waits for approval). Superpowers itself is installed by the owner from the catalog, not by a commit.
- Left out, with the reason in `docs/AGENT_TOOLS.md`: Caveman (reply style), UI UX Pro Max and Impeccable (house taste against the Minecraft GUI identity, scripts/binaries blocked in auto mode), Addy Osmani's pack (overlaps superpowers, loses its shared references when installed piecemeal), the three code-graph tools (ARCHITECTURE.md already does the job for 129 files), Agency Agents personas (no capability beyond CLAUDE.md).
- Checked: no build source changed, so no rebuild or shots; `check.sh` not run. The ponytail SKILL.md parses as a skill (frontmatter name/description present) and has no scripts.
- Still open: the owner installs Superpowers from the catalog and starts a new session for the hook to load; the `docs/plans/` folder appears with the first plan; merging this branch to `main` is the owner's call (CLAUDE.md: push to main; this session was assigned a branch).

## 2026-10-31 (later still): one process around the six steps (branch claude/funny-faraday-dmmg0w)
- Asked: research and add the connectors, skills, plugins and open-source projects that help this repo, then join new and old into one standard process for the best output.
- Superpowers is on the account now (its 15 skills loaded in this session), so this task ran through `brainstorming` as the first architectural job: classified, approaches laid out, the recommended one taken (unattended session). Spec and plan in one file: `docs/plans/2026-10-31-standard-workflow-design.md`.
- Done: CLAUDE.md "Skills and agents" became "Process (what happens around steps 1–6)": classify (spike / bounded / architectural; only architectural work gets a plan in `docs/plans/`), facts before code with connectors as reference only, smallest complete change (ponytail), bugs → `systematic-debugging` → invariant, done = evidence (steps 3–4 plus the `site` run read with the GitHub connector), review before merge for architectural work. `docs/AGENT_TOOLS.md` gained "Connectors" (GitHub, Firecrawl/Parallel; Figma and the rest not for this repo) and "Open-source tools" (in use; ruff and `node --check` kept as hand tools).
- Spike that decided against a lint gate: `ruff check build` (defaults) gives 715 findings; the 28 in real-bug classes were read one by one and are all intentional (NaN tests, the `exec` prelude in `gear/extra.py`, loop closures called in the same iteration, a `memo={}` cache). `node --check` on 27 JS files: clean. So `check.sh` stays a behaviour gate; linters run by hand before a consolidation pass.
- Checked: GitHub connector `actions_list` on `site.yml` returns the runs (the last two on `main` green, run 2 = c731fa9), so the process's "live" step is executable from a session. No build source changed: no rebuild, shots or `check.sh`.
- Still open: merging this branch to `main` is the owner's call (two commits: skills chosen; process). The Law repo is outside this session's scope; the same account-level Superpowers applies there, its own CLAUDE.md would be the counterpart.

## 2026-10-31 (later): audit fix pass
- Scope: the wiki and its build were audited end to end (data, scoring, copy, layout on desktop and phone, accessibility, the checks) and the confirmed findings fixed. This entry starts with the eight commits made on the branch before the audit, which had no entry; the fix pass, how it was checked and what it left open are added below by the integration commit.
- Branch: `claude/sweet-wozniak-zz1wtd`; `main` is still at c731fa9b1, so none of this is deployed until the branch is merged.
- Payload (ef39953d1): `gear_data.js` writes an icon shared by several ids once (5.10 → 4.76 MB). New generated `wiki_pics.js` holds the pictures only detail pages show (armour stands, guide-book pages, Goety ritual layouts): the offline file inlines it, the site fetches it after the first page is drawn and redraws a page that needed one (`loadPics`, `picsLoaded`, `needPics`); 1.2 MB less on the first load.
- Icons (d2ae95370, 7d68e9a00): 176 of the 181 model icons, which were 128 px renders shrunk by dropping pixels, are drawn as the slot shows them (element models by `block_render`, GeckoLib items by `geo_icon_render.html` with the item's `display.gui` and the GUI light; three blank icons now draw; 313 → 95 kB). New `tints.py` reads the colours `ItemColors` multiplies into tinted layers from the jars: 102 icons tinted, 89 spawn eggs added for `mob_ids.json` (all 77 vanilla eggs equal the Minecraft Wiki's table). 69 gear icons and 151 curio-page icons had been drawn from resource packs the README bans (All Rights Reserved); they are redrawn from the mods' own or vanilla textures. `mcassets.NO_ART` is the one list of banned packs (22, by file name) and `Assets` drops them whoever passes them. Pyrium Staff and Wand of Final Light had no other flat picture and have no icon until their models are rendered.
- Side bosses (e3e5344cb, abf0d818a): 77 portraits redrawn at 256 px from the mods' own models with the Keepers' camera and the game's light, lossless PNG (1,454 kB of WebP → 876 kB). Crone, Ice Hermit and Mutant Enderman have one for the first time; the 12 pictures fetched from fandom/wiki.gg (CC BY-SA, shown without the credit the licence asks for) are gone, so no wiki picture is left (`wimg.py`, `wdl.py` removed). `jmodel.py` runs `setupAnim` at rest, new `reg.py` reads the EntityType registrations, `bgeo.py` + `boss_portraits.js --in/--out` + `pack.py` do the GeckoLib ones; `geo2three.js` also discards texels under alpha 0.1 when blending (Keepers byte for byte the same; 4 armour renders and Lich change by a few pixels). A Path card with a portrait but no scene takes the boss's biome as its background (Ice Hermit's had none).
- Gear table and readers (ef0460e0d, 3934a6370): `mjvm.srg_tables`, lost in the rewrite, is back, so the wide gear scan runs again; `gear/wide/srgjar.py` builds the SRG server jar without Forge's installer and equals Forge's own jar of the official server pack class by class (5,460/5,460). The scan was re-run on the 6.6.6hf jars (106 namespaces); `gear_table.json` took from it the recipe lists, with the pack's recipes in place of the mods' at the same id (1,731 lists). That moves Composite Material's obsidian armour from Act V to VI: the pack's `kubejs/data` recipe is a smithing upgrade of a netherite piece.
- Reference (4d554c3d2): the pack author's own server pack (383 jars) is the reference for jars, data and configs. Checked on 2026-10-31 against the CurseForge set: the same classes, data, `mods.toml` and KubeJS; the same configs except FTB Quests (encrypted with a fresh key each time) and one client-only Quark option (`build/README.md`, "Regenerating from the pack").
- Docs: `build/README.md` and `build/ARCHITECTURE.md` brought in line with the code at 7d68e9a00: rooms are the headers of Curios, Equipment, the Build planner, Bosses and Mechanics, with no item frames; the Act pages are live and only the mod and slot pages redirect; `curio_recipes.py` is named as the third in-place writer of `data.js`; the tier rule compares with the fifth best item; GSTEP is 1.24; item counts, file sizes and line counts re-measured.
- Checked: `check.sh` green at 7d68e9a00 (4 min 12 s): patches idempotent and the build reproducible, 0 broken invariants, 72 Path cards all with a background, 2,198 gear pages and 328 sets, 3,931 detail pages on the shared layout, style rules, site check (0 missing files, 0 script errors). The docs: each figure measured again against the code (line counts, file sizes, `gear_runtime.json` items, the live `GSTEP`, the `room(` call sites and the `.room3` count per route), and `node build/shot.js '#act/5'` draws the Act page at 1440 and 375.
- Still open (`docs/RENOVATION_PREP.md`, "Still open", has the full list): the wide gear scan could not replace `gear_table.json`, because 52 armour pieces and 56 items of the table come from producers that are not in the repo (`fallback.json`, nested jars), so only its recipe lists were taken, and its ~2,000 items need comparing one by one before the table is replaced; one class layer and one interpreter (`classlib.py` on jawa under mjvm; jmodel, gear_fx and iss_armor still parse `javap` text, and jmodel runs a method straight through, so a loop body runs once); `attrs.py` and `cfg.py`, the producers of `side_bosses/stats.py`'s inputs, are not in the repo, so `side_stats.json` cannot be regenerated from the pack.
- The fix pass itself (commits 0a24ea45d … eef54f182 on the branch, the audit and its plan in the session): 149 findings from
  21 finder/verifier agents (144 confirmed by an adversarial verifier, 3 refuted), rated and planned by Fable (max) into 11
  file-disjoint groups and 31 chunks, fixed by Sonnet (simple) and Opus (complex) agents in one worktree per group, then
  cherry-picked here in the plan's order. By reader impact:
  - Scoring: Goety's `spell_potency` (+1 read as +100 %) and `casting_speed` no longer count as Iron's spell power (Goety
    attributes keep their namespace in `gear_runtime.py`, `gear_data.py` and `gear.js`), so the Mage lists at Acts IV–XII move
    (Dark V S → A; best Mage armour Frost IV, Geomancer V–Dragon, Etherite XI–XII). Summon Power is flat (+2 on Summoner's
    Bangle: Mythic → Uncommon, +100 % → +10 %) and Summon Duration is not damage; Resistance follows Linggango Fixes' curve
    (0.2 + 0.04444 a level). Curio "Measured in game" rows print flat attributes as flat ('+4 Lethality', not '+400 %') and
    movement speed against its 0.1 base; `gMod` has an explicit percent set; knockback resistance ×10; tier text names the
    fifth best, as the code does.
  - Gear facts from the pack: locks come from the pack's gate tags only (`gear_gated.json`; 66 lock changes, every lock names
    its boss, GATEN = UNL); `boss_order` reads every ingredient (it skipped the first of 1,858 recipes) and folds 6.1/6.2 in
    order (Dinosaur Bone Club 0 → V, The Great Frost II → III, Sword of the Nightlord V → VII, Buster Gauntlet VI → VII,
    Withered Ribcage and Void Sword V → VI, three Lethality blades Dragon → VI by their tag); the 24 Mystical Agriculture armour
    pieces the pack disables are hidden from the tier lists; 20 one-piece "sets" are 3 four-piece families (Living, Robe,
    Darkness, plus Geomancer, MekaSuit, space suits, hazmat, scuba, diving: 328 → 313 sets); Tide Piercer, Trumpet Axe and
    Hand of Death say their recipe needs a mod the pack lacks; attack damage and speed read from the game's own measurement
    (Holy Moonlight Sword 41 → 7); 51 "sets the target on fire" rows that belonged to the arrow are gone; the pack's 64
    `renameItem` names apply (`renames.json`: Concentrated Bronze, Animal Leather, Stinky Hat).
  - Curios: 15 recipes as KubeJS and the datapack order make them (`curio_eff_recipes.json`); Unique Accessories drop chances
    from the config (0.2–15 %, not 100 %); Terra Curio chances from the loot tables (`curio_drops.json`); ~30 Brutality
    attribute lines from the jar; 14 curios that need a boss-only drop sit at that boss's Act; the ghost War Horn is gone
    and Sweetheart Necklace, Vanir Mask and Pocket Universe are in (1,319 → 1,321 curios; `#i` indices from 1026 moved);
    Cradle of Rebirth is Must-Have (owner decision); Drowned Belt 4 points a level; Panic Necklace in the Accessory slot.
  - Bosses: the Armageddon Keepers, Wither and Ender Dragon are exempt from Hardmode (`armageddon_bosses.json`); the Dragon
    is 600 HP / 30 armour (`ender_dragon_configuration.json`); 33 side bosses take the pack's `soul_bosses` pins (Ignis
    3,200 HP); Meet Your Fight melee multipliers, the Monster flag, Apostle toughness 66, Rosalyne's books; attacks listed once
    per phase under the phase's title; summon ingredients name their treasure bag; the Keepers carry the game's names (The
    Discord, Fourth Calamity); six side bosses show their in-game name beside the wiki name (Chorusent, Monarch of Chaos, The
    Decaying King, Fallen Icon / Harbinger of Moonlight, Echo of Tyros, Old Champion's Remains / Frenzied Shade; owner
    decision, routes unchanged); AE2 gates list the add-ons' parts; ritual types named from JEI; guide text without markup.
  - Front end: one stat icon per line, exact Act numerals in filters, a pill's × removes one token, counts match Curios, Enter
    in the header box applies, '/' types inside boxes; I'm-here redraws Continue and opens its Act, saved state checked per
    key, bad hashes get a page, side-boss lists by their own Act; the planner's picker scrolls into view on phones, keyboard
    focus kept across redraws, no sidebar on #build, share links report dropped items, conditional lines out of Stat totals,
    estimates marked (chip, faded loadout picks); Mechanics draws 60 ritual rows at a time with named filters; one cell per
    missing loadout pick (NOTES 674's item, closed), Equipment search over every match, switches redraw in place; touch
    wording on phones; the October 31 Changes entry.
  - Layout: detail pages one column below 1181 px; Curios Acts, footer, Equipment bars and loadout, hub slot list, room heads
    (positive width at every room width, a plain lit wall under the title on phones) fixed at 375–1024 px; section headings
    30 px, sub-heading rhythm, planner select, cell labels, boot frame (no layout shift: fonts off the critical path, body
    classes set at boot), focus ring on the Path, reduced motion honoured, touch targets ≥ 24 px, dead `.lhero` CSS gone;
    owner-approved contrast: tier letters and the ingredient panel in dark ink, one Mythic red (#ec6b5f), text Act titles
    below 480 px.
  - Checks: `check.js` awaits every picture's decode on 1,405 curio, Keeper and side-boss pages, `apply_all.sh` fails when
    the tier run crashes, `shot.js` names the hub shot; `style_check.js` has a phone pass (375–1180 px); the audit's data and
    scoring bugs are invariants in `check.js` (Goety keys, Summon Power, Resistance, measured rows, gates, set families,
    disabled gear, loadout cells, Hardmode, soul pins, Keeper names). The chunks' full invariant texts are in the session's
    workflow reports (`scratchpad/audit`), not all ported: see still open.
- Checked: Act dump before/after the pass (`compare_acts.py`): exactly the moves above, nothing else; the planner's joint
  checks (Dark MA 1.296, Frost/Geomancer/Etherite loadouts, bangle rank 1, Halo 2.195, 0 items below their gate, 0 unnamed
  gates, 1 Geomancer set, Tide Piercer untiered, no duplicate set names, Dragon 600, no "Keeper of the Calamities"); shots
  of the main routes, Equipment, Bosses, Mechanics, a curio, gear and set page at 1440 and 375 against the pre-pass baseline
  (changes only where intended); `check.sh` green on the final tree (6 min 16 s: 0 broken invariants, 313 sets, 1,407 pages with pictures all decoding, 3,918 detail pages on the layout, style and site checks pass).
- Still open: the collected per-chunk invariants beyond the ones above (a11y_check.js: CLS, long tasks, contrast, focus,
  accessible names; the full content scans) — the plan's checks chunk 2, skipped to finish the session; Crucible Sword's
  damage (dump 41, game 30, hit 9: needs a fresh measurement); the #gear lede at 320 px (below the 375 px target); the
  Mechanics AE2 gates table is ~7,000 px tall at 375 px (one chip per line); `stats.py`, `summons.py` and `goety.py` were
  fixed but not re-run (their inputs are not in the repo: the JSON was hand-edited to what they would write); `gear_fix.json`
  carries 37 stale ids the pipeline never applies; the icon pass (own-3/own-4, `docs/RENOVATION_PREP.md` item 5).

## 2026-11-01: process changes after the audit fix pass
- Asked: delete the leftover fix branches, list what the whole session did, rate how it worked, improve the process. The
  11 local `fix-*` branches (never pushed; every commit is on `main`, checked by subject) and 19 scratch worktrees are gone.
- Repo changes (plan and reasons: `docs/plans/2026-11-01-process-after-audit.md`): `.gitattributes` merges `docs/NOTES.md`
  as a union; invariants live one file per topic in `build/checks/` (the audit's moved to `audit-2026-10-31.js`), loaded by
  `check.js`; hand corrections to curios go into `build/patches/curio_fix.json`, applied first by `apply_all.sh`, so
  `data.js` is written by scripts only (Cradle of Rebirth's Must-Have is the first entry). CLAUDE.md Process: big passes
  ship high-severity first, one finding per file group, one review per group, a token budget and model split, a dry run of
  workflow scripts, at most two parallel builds, generated files committed with their cause; README and CLAUDE.md tables
  follow.
- Checked: `apply_all.sh` leaves `data.js` byte-identical (curio_fix: 0 changes); `curio_fix.py` on a test file set,
  added and removed curios and a second run changed nothing (then reverted); a probe file in `build/checks/` turned
  `check.js` red (exit 1) and the audit invariants passed; `check.sh` green (see the commit).
- Still open: the per-chunk invariants of the audit not yet ported (now a matter of adding files to `build/checks/`);
  the other audit items listed in the 2026-10-31 entry; Wave 2F (one class layer and one interpreter).

## 2026-11-01: the audit's leftovers ("chạy tiếp các mục còn lại")
- Invariants: the 111 the fix chunks wrote but did not land are in `build/checks/` (gear 24, curios 20, bosses 13, routes 12,
  text 8) and a new `build/a11y_check.js` run by `check.sh` (16: first paint with slow fonts, boot classes and layout
  shift, scroll and focus on Equipment and the planner, contrast, visible Tab focus, accessible names, search keys, saved
  state, share links, room heads at 4 widths, touch wording, reduced motion). 11 were duplicates, 6 already in the tree,
  2 could not fail and were dropped. Check files may `await patchJSON('x.json')` (check.js exposes `build/patches/`).
  Each file was shown to fire on broken data. `check.sh` now takes about 10 minutes (CLAUDE.md and README updated).
- The invariants found five live bugs, fixed: Goety attribute labels showed their namespace ('+0.1 Goety.Soul Discount':
  `gAttr` now prints 'Soul Discount (Goety)'); 15 Unique Accessories curios lacked the vanilla chests and mobs the pack's
  config gives them (`curio_fix.json`; mod's own loot modifiers are active: `global_loot_modifiers.json` has
  `replace: false`, `curio_dedupe.js` only swaps recipes); Redstone vs Redstone Dust; a stale `MINFO` entry for Celestial
  Artifacts; Enter on a planner slot's × dropped focus when a preset had overfilled the slot (focus now goes to the next ×).
- Icons (own-3/own-4): chests, ender chest, archwood chest, shield, red banner, two plushies and Pyrium Staff drawn from
  their renderers' bytecode (client jar remapped to SRG with Mojang's 1.20.1 `client.txt` + `joined.tsrg`, not committed)
  with vanilla or the mod's own textures, 32 px, display.gui, GUI light; `build/checks/icons.js`. Four gear items still
  have no icon (Spell Bow, Potato Staff, two Nether Exp shotguns), listed in the check so the list can only shrink.
- Rooms grow by whole blocks when the title does not fit (owner's choice); props move down with the floor; repainted after
  the web fonts load. Checked 320–1440 px on the five rooms: no title on the floor; 288 px kept at 1280 and 1440.
- Mechanics AE2 gates: 12 parts per Act, the rest behind 'N more' (7,250 → 3,156 px at 375 px).
- `icon2.py`, `icon3.py`, `mkicons.py`, `gui_icons.py` deleted (RENOVATION_PREP called them retired; nothing called them).
- Correction: the "37 stale ids in gear_fix.json" of the 2026-10-31 entry are not stale: the items exist in the pack's jars
  (Sword of the Elements, Simply More Mimicry, Too Many Bows) and wait for the wide gear scan; their notes stay.
- Plan for the rest: `docs/plans/2026-11-01-classlib-and-producers.md` (Fable): producers `attrs.py`/`cfg.py` first, then
  one class layer, one interpreter with frame merging, and jmodel/gear_fx on it, each proved by byte diffs.
- Checked: `check.sh` green (10 min 11 s; a11y_check 88 s); shots of the rooms, the AE2 table, the icon pages.
- Still open: P1, 1A, 1B, 1C and P2 of that plan; Crucible Sword's damage (needs a game server); the four gear items
  without an icon.
- P1 of the classlib plan done (feed84b73): `side_bosses/attrs.py` (attribute builders and superclass chains on mjvm's VM,
  writes `attrs.json` + `supers.json`) and `cfg.py` (the nine config classes' defaults) replace the lost producers;
  `stats.py` now regenerates `side_stats.json` from the jars: the 82 committed rows byte-identical, one new row, Ice Hermit
  (268 HP, 4 armor, 10 attack; `IceHermitEntity.createAttributes()` in RevelationFix 4.7, the jar nested in Goety
  Revelation, never read before). `stats.py` fixed: a bare registry name ('endersent', also Goety's) picked the wrong
  class and dropped Endersent's row with a fresh `reg.json`; invariant in `checks/bosses.js`. `summons.py` reproduces
  `summons.json` byte for byte; the hand-written Sigil of Calamity text is kept in its `INFO` table. MAN moved to
  `man.json`; `assemble.py`/`loot.py`/`geofind.py` read the committed `map.json`/`info.json`. Order in pack_audit/README.
  Checked: `check.sh` green on this tree (run by the implementing agent); Ice Hermit page shot at 1440 and 375.
  Still open: the RevelationFix jar has to be unpacked next to the mods by hand before `reg.py`; 1A, 1B, 1C, P2.
- 1A of the classlib plan done (3f14acc8a): `build/gear/classlib.py` (sorted class path, first jar wins, cached class
  files, supers/interfaces/find_method, descriptors with slots, typed constants, bootstrap methods, constant-pool scans,
  services, mods.toml) under `mjvm.py`; `iss_armor.py` reads the jar (no javap) and `--gear-stats` rewrites
  `gear_stats.json` `iss_materials`; the audit's synthetic javac tests are in `build/tests/bytecode/` (`run.py`, 99 checks,
  a hand tool). Proved: the wide gear scan's 106 `ext_raw` files identical before and after (ignoring timings);
  `iss_mats.json` identical; P1 still reproduces `side_stats.json`; the site build byte-identical; `check.sh` green
  (implementing agent), `run.py` green here. Not run end to end: `tints.py` and the old `gear_extract.py` (they compile and
  build `VM` the same way). Still open: 1B, 1C, P2.
- 1B stopped and dropped at the owner's choice ("kế hoạch quá phức tạp, chạy hàng giờ mà không đem lại kết quả quá lớn"):
  1B, 1C and P2 change tools, not pages. Its unfinished work was discarded with its worktree; the plan file says when to
  take them up again. Lesson for the process: a tool refactor whose proof is "byte-identical output" earns its hours only
  when a reader-visible fix needs it; plan it then, not ahead.
- Still open: the wide gear scan (RENOVATION_PREP item 1, with P2); Crucible Sword's damage (needs a game server); four gear
  items without an icon.
- Process (CLAUDE.md, "Process"), from this session's mistakes: value first (say what a reader sees before work over an
  hour; refactors proved only by identical output wait for a visible need), who does it (under 30 minutes without an agent,
  resume stopped agents, clean up worktrees the same day), `check.js` during work and `check.sh` once per wave, and docs say
  only what was checked (two wrong claims of 2026-10-31 were corrected above). The Facts bullet now points at
  `build/checks/`.
- The `site` workflow skips commits that only touch Markdown, `docs/`, `.claude/` or `.gitattributes` (`paths-ignore`;
  checked first that no build or check step reads a Markdown file). Docs-only pushes no longer cost an 8–10 minute run;
  `/build.txt` then names the last commit that changed the site (CLAUDE.md step 6 says so).
- Faster checks: the per-page text checks of `checks/routes.js` (data-t, raw game text, ids in recipe lists, gear leads,
  curio raw ids, side links) run inside `check.js`'s own pass (PAGE), so the 3,918 detail pages are drawn once, not twice;
  `check.sh` runs `check.js` beside `style_check` → `a11y_check` → `site_check` (those three in sequence, so a11y's timings
  are not taken under three browsers). Local `check.sh`: 10 min 11 s → 6 min 21 s, green. Proved the moved checks still
  fire: a probe that broke one curio's text before the loop made `check.js` report `#i5` and exit 1.


## 2026-11-08: plan for a multilingual wiki (vi, ru, pt, es); no code changed
- Wrote `docs/plans/2026-11-08-multilingual.md` (spec and plan in one file, draft awaiting the owner's approval). Nothing in `build/`
  or the site changed; `apply_all.sh` was run once only to measure, and left `git status` clean.
- Measured (build of `b0c2c0e`): no i18n mechanism exists; UI text sits inside `app.js` template literals; the code reads English
  back out of data (`RCV` `app.js:1527`, `Key requirement` `app.js:1267`, icon regexes `AIRG`/`fmt` `app.js:778-784`); the embedded
  fonts lack Russian (66/66 letters missing in all three) and most Vietnamese letters (54-55/74 missing); the data holds about
  18.2k unique strings (about 770k characters, of which about 24k are Java class names) but `src`/`src0`/`why` collapse to
  272/300/111 sentence patterns; item names, tooltips and Patchouli text belong to the mods and exist in the game's own lang files
  (one mod sampled, Ars Nouveau, ships ru_ru, pt_br, pt_pt, es_es and vi_vn).
- Checked against sources: DeepL supports VI, RU, PT-BR and ES with glossaries (API Free: 500,000 characters a month), from its
  documentation today.
- Still open (with the reason): D1 to D4 of the plan need the owner's answer (pt-BR or pt-PT, neutral Spanish or es-ES, Vietnamese
  item names in English or translated, who pays for translation); official-lang coverage of the 383 jars is not measured (needs the
  pack); whether upstream Monocraft has Cyrillic and Vietnamese glyphs is not checked; the token estimates are rough (plus or minus
  50%) until the Phase 1 pilot.

## 2026-11-08: multilingual, Phase 0 measured (owner approved the plan: "làm"; D1 to D4 at their defaults)
- Added `build/i18n/harvest.py` (`fetch`, `vanilla`, `build`): streams every jar of the CurseForge manifest (454 of 455 files; one
  has no file listed on cfwidget), keeps only lang and Patchouli files, drops the jar (56 MB cache, under 3 minutes in the cloud
  session); `build` writes `build/i18n/official/{ru,pt,es,vi}.json` (names by id, English text to official text; pt is pt_br only,
  es tries es_mx then es_es) and prints coverage. No site source changed, so `check.sh` was not run.
- Measured, 306 mods with a lang file: ru_ru 170, pt_br 114, es_es 91, es_mx 70, vi_vn 36 ship; pt_pt adds one mod without pt_br.
  Official names exist for ru 49%, es 23%, pt 20%, vi 9% of the 3,519 curio and gear ids; verbatim English text found and
  translated for 53%, 29%, 25%, 10% of the 6,604 strings that are game text (of 24,909 unique strings). Curio `fx` is wiki-written
  (1% verbatim). The plan's L1 claims and its token estimate were wrong and are corrected in the plan (sections 3.2, 3.5, 6, 13).
- `RCV` and `Key requirement` need no change (the code keeps reading English; only the print step translates). Icons: the set comes
  from the English line, a per-language table only places them (spike: positions found 61% ru, 84% es on unmodified drafts).
- Fonts: real Monocraft has all of Cyrillic (the embedded subset has none) but only part of Vietnamese; no pixel font has both.
  The comparison image went to the owner. Waiting for their pick of V1 / V2 / V3 for Vietnamese; ru needs no decision.
- Still open: the owner's Vietnamese font choice (recommended V2); glossary; Phase 1 (engine, language menu, vi interface).
  Unverified: token cost per 1,000 characters (pilot), ru layout growth, licence note for translated mod text (plan section 10).

## 2026-11-08: multilingual, Phase 1 slice (engine and page shell in vi, ru, pt, es)
- Added `build/src/i18n.js` (`t`, `tn`, `shell`, `setLang`, the menu), `build/i18n/ui.json` (34 keys by 5 languages), `build/i18n/glossary.json`
  (12 starting terms), `checks/i18n.js`; `build.py` checks the table against the page (key used but missing, English differs, key
  unused, `{x}` / tags / links differ) and writes one pack per language (inline in the offline file, `static/lang-xx.<hash>.js` on the
  site, fetched only when chosen); `shot.js --lang`; `site_check.js` loads `?lang=vi` and checks that a blocked pack leaves English.
  The header, nav, filter column headings, footer (except the credits paragraph) and the language menu change with the language.
  Hub, lists and every page body stay English until Phase 2 and 3.
- A bug found on the way, fixed: `app.js` already uses `data-i` (the Path's Act tabs), so the first draft's `shell()` rewrote those
  buttons. i18n now owns `data-lg`, `data-lgh`, `data-lga`; `build/README.md` says so. The "cycle every language and come back to
  English: outerHTML must be identical" check is what caught it.
- Checked: `apply_all.sh` builds; `site_check.js` green; `checks/i18n.js` run on the offline file returns no findings, and two
  deliberate faults (a `{x}` left in a translation, a missing pack) are both reported; pixel diff of six English routes (home, gear,
  g12, bosses, mechanics, build) against the previous build with motion off: only the header differs (the menu, and the search box
  narrowed to make room), the page bodies are identical; screenshots of vi, ru, pt at 1440 px and 375 px looked at.
- Not yet recorded here: the result of the full `build/check.sh` (started, still running when this entry was written; the `site`
  workflow runs it on this push too). Nothing was pushed to `main`; the work is on `claude/busy-ride-88rgef`.
- Still open: the owner's choice of Vietnamese font (V1, V2 or V3; ru uses upstream Monocraft and needs no choice) and the fonts
  step itself; the page-body strings (Phase 2) and the data text (Phase 3); the icon placement tables per language; the pilot that
  measures tokens per 1,000 characters; native review of ru, pt, es (the glossary and `ui.json` are unreviewed).

## 2026-11-08: correction to the Phase 1 entry above (header layout), and the check.sh result
- The commit `e53d039` put the language menu as a fourth item of the one-row header. That was wrong: the full `check.sh` failed on
  `style_check` ("768px #mechanics: the AE2 heading lands under the header (-28 px)"; the previous build passes), and measuring
  showed the menu falling outside the 64 px header at 1000 to 1100 px and the header growing a row at 768 and 900 px. My earlier
  pixel diff only covered 1440 px and missed it. Its NOTES line "only the header differs" was true at 1440 px only.
- Fix: the menu is a stone button inside the right end of the search box (`.sbox`, `style.game.css`); the wrapped header (search on its
  own row) now starts at 1180 px instead of 900 px, and at 1320 px for ru and pt whose nav is wider (767 and 754 px against 640;
  English needs 1171 px for one row with a 240 px search box, vi 1103, es 1194). `html{scroll-padding-top:176px}` follows the same range.
- Checked after the fix: header geometry equals the previous build at 768 and 900 px; across 5 languages by 5 widths the menu is
  always inside the header and inside the search box; `style_check` passes; `site_check` passes; `checks/i18n.js` returns nothing and
  still reports its two deliberate faults; six English routes against the previous build with motion off: 0.148% of pixels differ
  on each, the size of the menu button. English readers also see a two-row header at 901 to 1180 px now (it was one row with a 70 to
  170 px search box): a visible change, flagged for the owner.
- The result of the second full `build/check.sh` is recorded in the line after this one once it has finished.
- Result of the second full `build/check.sh` (on `083aace`, the header fix): green. Invariants 0 broken; 3,918 detail pages off the shared
  layout 0; page text 0 problems; style: passes (the 768 px AE2 failure is gone); a11y and timing 0 broken; site check passes.

## 2026-11-08: multilingual, fonts for ru and vi (the owner chose V2 for Vietnamese)
- ru: `Monocraft-Cyrillic.woff2` and `Monocraft-Bold-Cyrillic.woff2` (about 3 KB each, from the v4.2.1 release), same family as Monocraft with a
  `unicode-range`, so Russian labels and titles use Monocraft itself. vi: `VT323-Vietnamese.woff2` (VT323, SIL OFL 1.1, about 20 KB), family
  `VT323 vi`, `size-adjust:127%`, used for titles and labels under `html[lang=vi]`; body text stays Be Vietnam Pro. Credit added to the footer's
  Art paragraph (still English by design), `fonts/README.md`, `OFL-VT323.txt`. The offline file inlines the faces (+about 33 KB); the site serves them
  as files fetched only when the text needs them.
- Checked: `checks/i18n.js` font block passes on the offline file and reports each of two deliberate faults (Cyrillic faces removed; VT323
  removed); `site_check.js` loads the Cyrillic and VT323 files from the site build with no failed request; six English routes against the
  build before i18n: 0.148% of pixels differ on each (the menu button), fonts change nothing in English; vi and ru pages at 1440 px looked at.
  A first font test (text width against the browser's default font) gave a green result that proved nothing, because Chromium picks a system
  face per missing glyph; replaced by asking which faces the text loads.
- Still open: Russian body text is the system font (Be Vietnam Pro has no Cyrillic); Phase 2 and 3 text; icon placement tables; the
  Vietnamese labels in VT323 should be looked at by the owner on real pages beyond the home page.- Full `build/check.sh` on the tree of this entry (fonts for ru and vi): green, exit 0 (invariants 0 broken, 3,918 detail pages off the shared
  layout 0, page text 0 problems, style passes, a11y and timing 0 broken, site check passes with the fonts).


## 2026-11-08: multilingual, Phase 2 group (a): hub, Act pages, The Path, navbox
- JS sentences now use the English as the key: `T("…{x}…",{x})` and `TN(n,"{n} curio","{n} curios")` (`src/i18n.js`, hash `hsh`; the same hash in
  `i18n/tmlib.py`, checked equal on strings with accents, Cyrillic and an empty string). Translations: `i18n/tm/<lang>.json`; English-on-purpose:
  `i18n/keep.json`; `i18n/trlog.js` crawls the site for sentences built from variables (`i18n/tr_log.json`); `build.py` checks hash, `{x}`, tags and
  plural forms and prints coverage; `checks/i18n.js` fails when the hub or an Act page asks for a sentence without a translation or a keep entry.
- Converted: `crumb`, `actL` / `actF`, `wikiNav` (the navbox that ends every detail page), the active-filters bar, the title-screen buttons, the four
  Start-here cards, The Path (heading, per-Act panel, "I'm here", "Your run"), the hub sections (Equipment, Must-Have, Curio slots, Mythic, New in
  6.6.6) and the Act page (heading, lede, "Opened by beating", "Next boss", "Showing … of …", not found). 88 literal sentences and 29 built from
  variables; 104 translated into each of vi, ru, pt-BR, es (by the assistant, unreviewed by a native speaker), 13 kept in English by design.
- New terms for the owner to look at: "The Path" is translated (vi "Lộ trình", ru "Путь", pt "O Caminho", es "El Camino") since it is the wiki's own concept;
  "Act" is vi "Act", ru "Акт", pt "Ato", es "Acto"; the Russian sentences put a boss name after a colon so it stays in the nominative.
- Proof the English did not change: `<main>` innerHTML, tab title and title-screen buttons for 34 route states (17 routes, with and without "I'm here") are
  identical to the build before this group, character for character (blob URLs and the `seen` / `seen2` classes normalised). The comparison found one
  bug of mine (a single-quoted string that does not interpolate `${}`), fixed. Russian titles use Monocraft throughout (the first look mixed Cyrillic
  from Monocraft with "II" from Jersey 15). Screenshots of the hub, an Act page and a gear page's navbox in vi, ru, pt, es looked at.
- Full `build/check.sh` on this tree: green, exit 0 (invariants 0 broken, 3,918 detail pages off the shared layout 0, page text 0 problems, style passes,
  a11y and timing 0 broken, site check passes).
- Still English on these pages, on purpose for the next groups: slot names (Charm, Ring … have official translations in the Curios mod), the filter column
  and role chips (group b), curio text, the Act title pictures (images made by the pack), the credits in the footer. The pilot that measures tokens per
  1,000 characters is not done: the 104 sentences were translated in this session without a count.

## 2026-11-09: multilingual, Phase 2 group (b): the Curios page, the filter column, slot names
- The sidebar (role, rarity, mechanic and element chips, the mod / slot / Act selects) is built once, in English, when the page loads. A language change
  does not rebuild it: `relabelSide` (app.js, called from `useLang`) writes each chip's label from the English it remembers (`b._en`), so filter keys, saved
  filters (`lgw2`) and shared links stay English. The query also understands a role named in the reader's language (`role:ближний`); `d._q` is cleared on a switch.
- Converted: the filter bar (search box, field list, buttons, the "How it works" paragraph, the Relic level controls), the active-filter pills, the Curios
  page (heading, lede, legend, tier headers, table view, "Show all N curios"), the curio card, the slot badge and the hub's slot list, the "N / TOTAL curios"
  count and the index list. `tmlib.scan_msgids` now reads sentences written between backticks.
- 127 new sentences, 244 per language in `tm/`, all four languages covered 244 of 244. The game's own text is used where it exists: slot names from the
  Curios mod (Charm, Ring, Necklace, Head, Hands, Belt, Body, Feet, Back, Bracelet, Accessory, Spellstone) and Iron's Spells school names (Fire … Eldritch), read
  from the jars; `keep.json` is now `{"all": […], "<lang>": […]}`: vi keeps English for slot and school names (D3), rarity names and mod-specific slots stay English
  everywhere. A term clash found and fixed: the official ru "Призыв" and es "Invocación" mean the Evocation school, so the Summon role is "Призыватель" (ru) and
  "Invocador" (es).
- English output: HTML of 51 route states (17 routes, plain / "I'm here" / filters on; main, sidebar, title, title-screen buttons) equals the build before this group
  character for character, with one deliberate exception: "1 items" now reads "1 item" (`TN`) for an Act with one curio under a filter. The comparison caught one bug
  of mine again (a single-quoted string that does not interpolate, on the Must-Have star), fixed. `i18n/domdump.js` and `i18n/domcmp.py` are now in the repo.
- Checked: `checks/i18n.js` clean; deliberate faults reported (a translation deleted → named; the Melee chip not relabelled → named, and "role:ближний" not found);
  `build.py` rejects bad hashes, `{x}`, tags and plural forms; full `build/check.sh` green, exit 0 (invariants 0 broken, 3,918 detail pages off the shared layout 0,
  page text 0 problems, style passes, a11y and timing 0 broken, site check passes). Screenshots of the Curios page in ru and vi at 1440 px looked at.
- Still English: the tooltip and the curio detail page (next group, together with curio text), the equipment pages, bosses, mechanics, changes, the Build planner;
  mod names; rarity names; curio and gear names and texts (Phase 3). Token cost of the 127 sentences was not counted.

## 2026-11-09: multilingual, Phase 2 group (c1): the shared detail-page frame, tooltip and the game's own item names
- Item names: `build.py` merges the game's own names and verbatim texts (`i18n/official/<lang>.json`) into each pack's `tr`, keyed by the hash of the English a
  page shows (ids are mapped to English names from the data); a sentence of ours wins. New `TD(en)` in `i18n.js` (the same lookup, not logged, no placeholders)
  wraps 70 name prints (`esc(x.n)`) in app.js and gear.js, the tab titles of curio, gear and set pages, and search (`qf` also holds the localized name, cleared on a
  language switch). A name without an official translation stays English, as it does in the game. The offline file grew from 13.93 to 14.33 MB (the packs are inline);
  on the site each language is a separate file.
- Converted: the `article()` frame (On this page, Back to top, the "Checked against" line, Copy / Copied / Press Ctrl+C, the curio breadcrumb) and the tooltip's
  own sentences (kind, Evolves from / into, Locked until, Requires the, Must-Have, luck window, estimate). 13 new sentences, 257 per language, 257 of 257 covered.
- English did not change: HTML of 51 route states equals the build before group (b) except "1 item" (noted under group b); the tooltip HTML of 35 curios (plain,
  Keeper-gated, ring-gated, Must-Have, evolving, estimate, luck window) is identical character for character (`tipdump`, a scratch script, not kept).
- `checks/i18n.js` now also draws a curio, a gear and a set page and builds the tooltip of seven kinds of curio in every language and requires every sentence they ask
  for to be translated or kept. Full `build/check.sh` green, exit 0.
- Seen while looking at screenshots, not a bug: the h1 of a detail page is missing in a plain screenshot taken 0.8 s after load in every language (it fades in); the
  Russian title wraps to two lines at 56 px, which fits.
- Still English on a curio page: everything in the body (How to get it, Stats, Used to craft, the source lines) and the effect text; that is group (c2) and Phase 3.

## 2026-11-09: multilingual, Phase 2 group (c2): the body of the curio page
- Converted the whole body of the curio detail page in `app.js` to `T`/`TN`/`TD`/`N`: section headings, Must-Have / Scarce banners, Keeper and ring gates, source cards
  (Boss drop, Mob drop, treasure bag, chests, Trade…), the recipe window (Ingredients, "any {tag}", how-to-place text), the stats tab (Element, Damage, stat names
  with their hints), the relic table and the relic level panel, the Duplicates card (Stacks / Doesn't stack, set ladder). `N("…")` is a new no-op marker for
  sentences kept in constant tables (STATH, DMGT, SKL, SKW, STHOW, how-text); they print through `T(x)` and `tmlib.scan_msgids` reads them.
- 131 new sentences translated by me in ru, pt, es, vi (390 per language, 390 of 390 covered). All unreviewed by a native speaker. The damage-type labels
  (Slash/Pierce/Blunt/Magic/Projectile) and "Relic" (ru реликвия, pt relíquia, es reliquia; vi stays Relic) are new terminology choices to review.
- English did not change: `<main>` + sidebar of 51 route states equal the build before group (b) except "1 item"; tooltips of 35 curios identical; HTML of 50 curio pages
  (relic, each stacking kind, ladder, Must-Have, Keeper and ring gates, evolution, and the relic panel after moving the level slider) identical (`pagedump.js`, a scratch script).
- `checks/i18n.js` draws 11 more kinds of curio page (relic with the slider moved, each rule above) in every language and requires every sentence to be translated or
  kept. It caught 3 sentences hidden in a constant table at once (how-text of a recipe); wrapped in `N()`, translated.
- Looked at: ru and vi curio pages at 1440 px (Drowned Belt, Ultra Sniffer Fur), the relic panel in ru. full `build/check.sh` green, exit 0 (invariants 0 broken, detail pages off the shared layout 0, page text 0 problems, style passes, a11y and timing 0 broken, site check passes), run on a copy of the tree taken before the next group's edits.
- Open: numbers use the browser's separator (`toLocaleString()` without a locale; ru should read "2 100"); the curio effect, source and note texts (`fx`, `src`, `st`, `why`) stay English until Phase 3.

## 2026-11-09: multilingual, Phase 2 group (d1): Equipment
- `gear.js` converted: the Equipment list (title, per-Act lede, Act strip, Best loadout, tabs, search, counts with plural forms, the five-paragraph "How the tiers are worked out"),
  weapon and armor pages (lead, How to get, Stats, Bonuses, Effects, every branch of Measured in game, Tier by Act, infobox, navbox), set pages, the weapon and set tooltips, and the
  "Measured in game" section of curio pages. `GROLE`, `GKIND`, `GSLOT`, `GMK`, `GWHEN` are read through `T()` by `gT()`, so the ~20 places that print a role needed no edit.
- Left English on purpose (Phase 3): the stat lines of tooltips and Bonuses (`fmt()` places icons by English words), effect and attribute names (`gAttr`, `gCName`).
- 187 new sentences (577 per language, 577 of 577 covered), translated by me, unreviewed by a native speaker. New terms to review: Playstyle, Loadout, Toughness, "tier list".
- English did not change: 205 captures (8 states of the Equipment list, a search with and without hits, show-all, 76 weapon/armor pages covering each measured branch, 13 sets, 16 curios
  with a measured section, 89 tooltips) are identical after dropping timing noise (`data-px`, `style`, the room canvas); the 51 route states and 50 curio pages as before. Scratch scripts, not kept.
- Real bug found by looking: in ru and pt the Equipment list showed a red "Wiki error: ResizeObserver loop completed with undelivered notifications" (the room paints, longer
  text then changes its height). It is the browser's harmless notice, so `app.js` no longer shows it; `site_check.js` loads `?lang=ru#gear/5/ME/w` fresh and requires no error box
  (verified it fails on a build with the old handler).
- `checks/i18n.js` draws Equipment pages and gear tooltips in every language; it caught the lowercase slot ids in the measurement data ("charm") at once (fixed with `gSl`).

## 2026-11-09: multilingual, Phase 2 group (d2): Build planner and Bosses
- Converted in `app.js`: the Build planner (title, lede for touch and mouse, progress bar, starter builds, add/remove, picker and search, warnings, the side panel with totals, relic
  levels and effects, evolve, the stale and lost link notes) and Bosses (the list, Keeper pages, the three vanilla bosses with their summon steps, side boss pages, stat tables and
  the Hardmode notes, previous/next). Sentences kept in constant tables (VSUM, stat table columns, `kind`) use `N()`.
- Left English on purpose (Phase 3): attack descriptions and where to find a side boss (`b.attacks`, `b.find`), the `BST` rules, `SUM[k].use/info`, the Weak to / Looting Charm cells
  of the ACTS table, stat names in the build totals.
- 155 new sentences (732 per language, 732 of 732 covered), mine, unreviewed by a native speaker. "Hardmode", "Keeper" and "Boss Soul" stay English in all four; vanilla item names
  in the summon steps are written in English in brackets for ru, pt, es.
- English did not change: 106 captures (the list, 14 Keeper and vanilla pages, 71 side boss pages, the planner with each starter build, picker with and without a hit, inspector,
  side panel, a consumable, a relic in the build, a lost link) identical; the 205 Equipment captures and 51 route states as before. Scratch scripts, not kept.
- Real bug found by looking: `build.py` merged the game's own translations after our `keep` list, so Vietnamese showed "Vòng Cổ" for Necklace beside English slot names (D3). It now skips
  the game's text for a sentence in `keep`; `checks/i18n.js` requires that no `keep` sentence has a translation in the pack (tried by injecting one: reported).
- Open: the Progress label of the planner bar wraps to two lines in Vietnamese (narrow label column), not touched because it is a look change.

## 2026-11-09: multilingual, Phase 2 group (e): Mechanics, Changes, mod pages, footer
- A scratch script (`mkwrap.py`, not kept) wrapped the static text of the HTML lines in `mechPage`, `changesPage` and `modPage` with `T("…")`: a whole element, inline tags included,
  simple `${expr}` as `{a}`, `{b}`; the rest by hand. A bold-only stat name (`<b>Dodge Chance</b>`) stays English on purpose (the names the game and the mods print). The footer's Art
  credits (its links kept as they are) are now `foot.p3` in `ui.json`; "Back to top" and "Search results" follow the language (refreshed by `relabelSide`); ritual ingredient names go through `TD`.
- 383 new sentences + 19 effect descriptions (through `TD`) translated by me: 1,117 per language, 1,117 of 1,117 covered. Unreviewed by a native speaker. `trlog.js` also visits
  `#boss/warden`, `#gear`, `#build`, `#mods`, `#mod/Brutality`.
- English did not change: 68 captures (Mechanics with the ritual filter in six states and "show more", Changes, the Mods list, all 56 mod pages, the footer, the two aria-labels) are
  identical except two intended differences: `<option value="Craft">` (the option text is translated, so the value carries the English the filter compares with) and `data-lgh="foot.p3"`.
  Also identical: 106 Bosses/planner captures, 205 Equipment captures, 51 route states except "1 item".
- Left English (Phase 3): the curio effect, stat, source and why lines, mod blurbs, the stat lines of tooltips, the changelog's item and mod names.
- `checks/i18n.js` now also draws Mechanics (with its ritual filter), Changes, the Mods list and a mod page in every language; looked at: ru Mechanics table, vi footer at 375 px.

## 2026-11-10: multilingual, Phase 3 (data text), the curio effect line (`fx`): done
- A curio's one-line effect (`d.fx`, 1,256 distinct lines, 82k characters) now prints through `fxT(d)` = `TD(d.fx)` in the picker, the planner side panel, the Effects pane, the card,
  the table, the curio page lead and Stats fallback, and the tooltip. `d.fx` itself stays English: scores, search and the effect hints read it; search also indexes the translated line.
  Vanilla item names in recipe lists, links and slots now go through `TD` too (the game's own names, e.g. Phantom Membrane → Мембрана фантома).
- All 1,256 lines are translated into vi, ru, pt, es (scratch files `fx_b01..11.txt`, merged with a scratch script that checks every number of the English line appears in each translation;
  the only differences were "3×" written out as "втрое", "tres veces", "triple"). Effect, item and mod names inside a line stay as the game prints them: vanilla effects use the game's own
  names in ru, pt, es (Слабость, Fraqueza, Debilidad…), modded effects and all names stay English in vi (D3). All by me, unreviewed by a native speaker. One Spanish slip
  ("recibís", a voseo form in a neutral-Spanish pack) was found and fixed while merging; a grep for "recibís/tenéis/vosotros/podéis" over the batch files finds nothing else.
- English did not change: the step only adds translations to `build/i18n/tm/*.json` (git shows no other file changed), the build prints "1117 of 1117 sentences asked for are translated"
  for all four languages, `inv7.js` (the i18n invariants, clean and with a deliberate fault) passes. Pages looked at: a ru and a vi curio page (#i300, #i40).
- Open: the stat lines (`st`, 2,972 distinct), source lines (`src`, ~1,480, templated by the patch scripts: top patterns "Craft at a Crafting Table from…",
  "Key requirement: locked behind the…", "Combine at a Tinkerer's Workshop:…") and `why` lines (~40 templates) stay English. Seen and not chased: in `shot.js` captures of a curio page the hero title is blank in every language, English included (the capture is taken before the title's reveal); a 3 s element screenshot of the ru page draws it.

## 2026-11-10: multilingual, Phase 3 (data text), the source lines (`src`): done
- A curio's source lines ("How to get it" list, the tooltip's last two lines) are put together by the patch scripts from a few clause shapes joined with "; ". Instead of one translation per
  concrete line (607 distinct lines shown, 648 distinct clauses), `srcT` (app.js, before `howText`) matches each clause against ~40 shapes (`SRCSH`, `SRCSUF` for the part after "Hardest ingredient: X — ")
  and says it with `T("sentence with {slots}")`: mob and item names go through `TD` (the game's own names), place and structure names stay as the mods print them, "and N more places" is a plural
  (`TN`), a percentage takes the decimal comma (and, in es, " %"). 83 clauses and lines no shape fits (fragments of lines joined by "; " inside brackets, one-off sentences) are whole entries in the pack. English never
  goes through `srcT` (it returns the line it was given). The loot cards' "+N more" is now `T("+{n} more")`.
- Round trip: with an empty pack every clause that a shape matches comes back as it went in (589 clauses, 0 wrong; the harness ignores articles and "place/places" in the check); 86 clauses match no shape and are the hand entries.
  All 607 distinct lines are translated in vi, ru, pt, es.
- English did not change: `howText`, the loot cards and the tooltip's source lines are byte-identical for all 1,321 curios against the committed build; 50 curio pages and 35 tooltips identical.
- New invariant in `build/checks/i18n.js`: every effect line (`fx`) has an entry in each pack, and every source line shown has a translation (`srcT(line) !== line`); checked with a deliberate fault (a deleted template, a deleted effect line).
- Terms chosen (unreviewed): "gate" (Netherite gate) → vi cổng, ru барьер, pt barreira, es barrera (the Keeper gate in Mechanics reads "bloqueio/bloqueo de Keeper"; the two differ in pt/es);
  "treasure bag" → vi túi kho báu, ru мешок с сокровищами, pt bolsa de tesouro, es bolsa del tesoro; "vanilla" kept in vi/pt/es, ru ванильный.
- Open: place and structure names inside lists stay English (e.g. "Ancient City" in a chest list but "Древний город" in a mod-page list); the stat lines (`st`, ~2,800 distinct lines shown in the hover tooltip and the folded
  "In-game tooltip") are still English; `why` lines are not shown anywhere but the "Off the act" page.

## 2026-11-10: multilingual, Phase 3 (data text), boss pages: done
- Every sentence on the 14 Keeper / vanilla boss pages and the 71 side-boss pages is now translated: the attack lists (names and descriptions, from `BINFO[].ph[].at` and `SIDEB[].attacks`), "where to find it"
  (`SIDEB[].find`), the drop notes and chance texts, the summon items' own text (`SUM[].info`, the part after "Allow you to spawn X!" is still dropped), the Keeper rules and notes from `BST`, `VBI` and the Acts table.
  995 strings (47.7k characters), written by me in 8 batches (`boss_b01..08.txt`) and merged by the same scratch script as the effect lines. The data file stays English; the display sites call `TD(...)`
  (attack `d`, `ph`, `title`, drop `note`, `count`, `chance`, side `find`, `drops_note`, `src_note`, source labels, machine labels, "Weak to", the vanilla boss line, "Good to know").
- Found by scanning every boss route in ru for English text nodes (`bossleft.js`, scratch): 996 distinct nodes before, 196 after, all of them names (bosses, items, machines, mods) and four lists of item names.
- English did not change: the 106 Bosses / boss / side-boss / Build planner captures are identical to the committed build.
- New invariant (`build/checks/i18n.js`): every attack, find and summon text of three words or more has an entry in each pack. A translation of "Sanghor" (a kept name) slipped in and was removed; the existing invariant caught it.
- Terms chosen (unreviewed): attack names are translated (they are the wiki's labels, not the game's); effect names the game has (Slowness, Weakness, Hunger, Levitation, Darkness…) use the game's own names in ru, pt, es and stay English in vi; modded effects (Stun, Hemorrhage, Chaos State, Void Flame, Sunburn, Amaterasu, Frenzy, Wet) stay English everywhere;
  boss, item, structure and mod names stay English. Found and fixed while writing: vi "Brews" had been written as "Gạo nấu" (rice cooking), now "Thuốc ủ".
- Open: item names inside lists stay English in ru, pt, es (e.g. "Geomancer Staff, Geomancer Beads…"), as do boss names and epithets ("The Famine, First Calamity").

## 2026-11-10: multilingual, Phase 3 (data text), Equipment attribute lines and the guide book: done
- Equipment tooltips, the item page's Bonuses list and the set page's piece list printed "+8% Attack Speed" and "12 Armor" in English in every language. `gAL` (gear.js, before `gBonus`) keeps the number
  (decimal comma, " %" in es) and says the attribute name through `TD`: 96 new names (all 119 the gear tables produce; the spell schools' "Spell Power", Luck, Omnivamp and Lethality stay English on purpose),
  next to the 7 that the Build planner already had. English returns the line as it is.
- The guide book (`GUIDE`, "From the guide book" on curio and gear pages): the 205 distinct texts (43k characters) translated; the book and entry titles are names and stay English. `guideHtml` now calls `TD`.
- English did not change: 205 Equipment captures and 50 curio pages identical to the committed build; invariants added to `build/checks/i18n.js` for both (every gear attribute name and every guide text of three words or more has an entry).
- Found while writing the Vietnamese lines for the boss pages (already corrected there): none new here. A few guide texts are the mods' own jokes or lore ("He's the DEADLIEST minecraft player…"); translated as written.
- Open: the stat lines `st` (hover tooltip and "In-game tooltip") are still English; item names inside lists, and names in general, stay English in ru, pt, es.


## 2026-11-10: multilingual, Phase 3 (data text), curio tooltip stat lines `st`: done
- The raw stat lines of a curio (`d.st`: the hover tooltip and "In-game tooltip" on the curio page) were English in every language. `stT` (app.js, before `statLine`) says a line as a whole sentence through `TD`, else
  through `gAL` ("+8% Name" keeps the number and says the name), else leaves it. `gAL` (gear.js) now also takes "(multiplies the final value)", "N second cooldown" (shape `{n} second cooldown`) and "+1.5x Name" multipliers.
- Translated into vi, ru, pt, es: 1,658 prose lines (by hand, in 13 batches), 90 attribute names, shapes and sentence fragments, 5 multiplier names, and 86 lines vi, pt and es lacked (ru already had them from the
  game's own translations). 2,972 distinct lines exist; after this 1,112 still show English in ru, of which 1,014 are "Name: value" config lines (e.g. "Damage bonus: 1.5") and 98 are titles, tags and names.
  Config-style lines, titles and item/mob names stay English on purpose; the numbers in them are not localised either.
- The tag check in `build.py` (a translation must keep the English's tags and links) read "(<3m)" as a tag; it now only counts tags that start with a letter, in both places it appears (lines 73 and 103).
- English did not change: tooltip dump (40 curios) and curio-page dump identical to the committed build. The Equipment dump differs from run to run in one inline `style` attribute of the page header
  (`<div class="rhead" style=…>` present or not); the committed build differs from itself the same way (two sequential runs of it), so it is a timing effect, not text. Looked at the ru tooltip of the Enigmatic Amulet
  and the es tooltip of the Dueling Glove: wrapping and decimals fine ("+1,5x Daño infligido…").
- New invariant (`build/checks/i18n.js`): every tooltip line that is not config-style, a title, a tag or one of the names kept on purpose (Spell Power, Cast, Luck, Lethality, Omnivamp, Tenacity) is translated in each pack; it found 86 gaps
  in vi, pt and es that the first pass (done with ru in mind) had missed.
- Open: locale number formatting (`toLocaleString()` without LANG: ru should group with a space); the `why` lines (only on the "Off the act" page); the relic table rows (`relicRows`); item and place names inside lists in ru, pt, es;
  the Vietnamese "Progress" label wraps (a look change, needs approval); native review of ru, pt, es (all machine-translated, unreviewed); terms to review: gate (cổng / барьер / barreira / barrera), treasure bag, Curio / Act, attack names.

## 2026-11-11: multilingual, Phase 3 (data text), number grouping and the relic panel: done
- Numbers with a thousands group (AE2 cell tables, "takes {xp} relic XP", the DISK sentence) called `toLocaleString()` with no language. `nL` (i18n.js) now groups by language: ru "2 100 000", pt and es "2.100.000" (es leaves a 4-digit number
  ungrouped, 1234,5), vi like English with commas because its decimals keep the dot; English still leaves it to the browser, so it is unchanged. The plural-count helper `tn` uses `nL` too.
- Relic panel (the level slider, abilities and stats on the 49 relic pages and in the tooltip): `rlStat` said the mod's value format in English ("%1$s seconds.") with a dot decimal. It now says the format through `TD` and the number through
  `dec`; 89 stat names ("Maximum duration", "Speed multiplier"…) and 27 formats translated in vi, ru, pt, es (es writes " %"). Ability names (Fins, Gills, Leap…) and the stat names Charms, Stun, Frostbite stay English as names.
  Known small flaw: ru "%1$s блоков" is wrong for 1, 21… (the values are mostly 2.5–64, fractions read as "2,5 блока"; left).
- English did not change: the panel (`rlBody`) and tooltip (`rlTip`) HTML of all 49 relics and the Mechanics page are identical to the committed build.
- New invariants (`build/checks/i18n.js`): `nL` groups by language; every relic stat name and every format with words in it has an entry in each pack and `rlStat` translates in ru.
- Checked and dropped from "still open": the Off the act page (`outside()` in app.js and its `why` lines) is never called, so no reader sees it; I left the dead function alone. A scan of ru on Home, Equipment, Bosses, Build planner,
  Mechanics, Changes, a curio page, an equipment page and the Path shows only names (curios, bosses, items, mods, licences) and the labels "Must-Have", "Armor Toughness", "Max Mana" as English.
- Open: ru plural of "блоков"; item and place names inside lists in ru, pt, es; relic ability names; "Name: value" config lines in the tooltip; the Vietnamese "Progress" label wraps (a look change, needs approval);
  native review of ru, pt, es (machine-translated, unreviewed).

## 2026-11-11: multilingual, đợt 2: kế hoạch (chưa sửa code)
- Bạn giao 4 việc (làm tiếp; dịch hết trừ danh từ riêng; nâng độ hay và chính xác; bố cục dễ cập nhật). Viết `docs/plans/2026-11-11-i18n-quality-and-structure.md`: hiện trạng đo được, khảo sát (Weblate glossary/checks, GEMBA-MQM, MQM-APE, trang dịch của Minecraft Wiki, spike mạng cho dịch ngược cục bộ), gói A (cấu trúc và công cụ), B (chất lượng), C (dịch hết) và tiêu chí xong.
- Đo mới: 3.454 tên vật phẩm (1.304 curio + 2.150 gear), đã dịch nhờ bản chính thức: ru 1.731, es 824, pt 719, vi 336; 1.014 dòng tooltip "Tên: giá trị" (791 nhãn, 280 giá trị) còn tiếng Anh.
- Chưa kiểm chứng và đã ghi trong kế hoạch: dịch ngược bằng opus-mt (mới thử đường tải/cài, chưa chạy), kiến thức gettext/i18next, danh sách đầy đủ check của Weblate.
- Open: chờ bạn chốt chính sách tên vật phẩm và dòng phụ tên Anh (mục 4 của kế hoạch) trước khi làm gói C3; gói A, B1, B6, C1 không phụ thuộc quyết định này.

## 2026-11-11: multilingual, đợt 2, gói A (bố cục, công cụ) và B1/B6 (đo chất lượng): xong
- Bạn chốt: dịch danh từ chung + luôn hiện tên Anh; dòng phụ tên Anh nhỏ được duyệt (chưa làm, thuộc gói C3).
- **Cấu trúc**: TM tách từ `tm/<lang>.json` thành `tm/<lang>/<miền>.json` (ui, fx, st, src, boss, guide, relic, gear, vocab; `names` sẽ có ở gói C3), `tmlib` đọc/ghi theo miền; gói `window.I18N` của 4 ngôn ngữ sau di chuyển bằng nhau từng khóa với trước di chuyển (so JSON đã phân tích, không so byte).
  Mỗi mục có `s` (llm / official / human); `merge.py` ghi mục mới `llm`. `docs/I18N.md` mô tả vòng cập nhật 7 bước.
- **Công cụ trong repo** (`build/i18n/tools/`, trước đây nằm ngoài repo): `status.sh` (phủ theo miền, mục chưa dịch, mục mồ côi), `todo.js`, `merge.py` (kiểm số/placeholder/thẻ, `--domain`, `--dry`), `inv.js` (invariant i18n trong 15 giây thay vì 6 phút), `identity.sh` (chứng minh tiếng Anh giống hệt: tooltip, trang curio, Equipment, 51 trạng thái route), `leftover.js`, `domains.js`, `qa.py`, `terms.py`, `vanilla_terms.py`, `split_tm.py`.
- **Phát hiện thật**: nhiều bản dịch chính thức của mod là bản cũ (ru_ru.json cũ hơn en_us.json): số đổi chỗ ("+0.1% Attack Speed" hiện "+10% Knockback Resistance"). Bị dùng sai trong gói: ru 57, es 24, vi 1 dòng tooltip (đếm trước khi lọc). `build.py` nay bỏ cặp chính thức có số/placeholder khác câu Anh hoặc có bản dịch là một câu Anh khác của file: ru 144, es 47, vi 1, pt 0 cặp. Chín dòng tooltip ru, một dòng es chỉ còn nhờ cặp sai đó, đã dịch lại.
- **qa.py** tìm ra: ru/pt/es còn dấu chấm thập phân trong "×1.5", "×1.4", "×2.1" (8 chuỗi), es thiếu dấu cách trước % (5 chuỗi): đã sửa. Còn 53 mục "hard" về glossary (Warden/Ender Dragon dịch lẫn lộn, Power…), thuộc gói B3.
- **terms.py** so với `official/vanilla_terms.json` (1.624 từ vanilla của Mojang bằng vi/ru/pt/es, vi đủ 1.608): ru nói "Огнеупорность / Сопротивление огню" trong khi game nói "Огнестойкость", "Медленное падение" so với "Плавное падение", "Насыщение" so với "Насыщенность"… 2.816 cặp (chuỗi, từ) lệch, 521 chuỗi ru / 425 pt / 494 es / 899 vi; một phần là cố ý (trường phép, Power). Gói B3 duyệt các chuỗi này.
- English: giống hệt (identity.sh: tips, pages, gear identical; 51 routes 0 differences).
- Open: A3 (gộp keep.json vào glossary), A5 (xuất .po), B2 (dịch ngược cục bộ), B3 (duyệt thuật ngữ và mẫu 5%), B4, B5, C1–C4; bật `qa.py --strict` trong check.sh khi hết 53 mục hard.

## 2026-11-11: multilingual, đợt 2, gói C1 (dòng "Tên: giá trị") và từ vựng chính thức: xong
- **C1**: 1.103 dòng tooltip kiểu "Tên: giá trị" (nhãn 759 phần, 41 giá trị là tên) nay dịch ở cả 4 ngôn ngữ: `cfgT` (app.js, trước `stT`) dịch nhãn từng phần ("A — B", "A › B", "[active]", "(unlocks at relic lvN)", "Chest chance in …", "Drop chance from …") qua `TD`, và giá trị theo dạng (số, yes/no, "(game-rule default)", "(code default)", "N s", "… m/s", dòng ability của relic: "Cooldown 16 seconds ~ 12 seconds (at relic level 0; …) · max level … ⚙ pack tweak: …" dùng chính các mẫu đơn vị của bảng relic). 710 nhãn × 4 ngôn ngữ dịch tay, domain `cfg`; từ chính thức của game/mod làm gợi ý (`official/mod_terms.json`, `official/vanilla_terms.json`).
- Invariant mới trong `build/checks/i18n.js`: mỗi phần của nhãn có mục trong gói (trừ viết tắt ≤4 ký tự và tên trong keep); dòng cấu hình không còn được miễn.
- **vi**: theo "dịch hết trừ danh từ riêng", bỏ 20 từ khỏi `keep.json` của vi (tên slot Back, Belt, Body, Bracelet, Charm, Feet, Hands, Head, Necklace, Ring, Accessory và 9 trường phép Fire, Ice, Lightning, Holy, Ender, Blood, Evocation, Nature, Eldritch) và dịch bằng bản chính thức (Curios: Đai, Vòng cổ, Nhẫn, Bùa…; Iron's Spells: Lửa, Băng, Sét, Thánh, Gọi hồn…). Còn giữ Bundle và Spellstone. Chip slot và trường phép trong vi giờ hiện tiếng Việt: cần bạn xem.
- `adopt_official.py`: dùng bản dịch chính thức cho chuỗi ≤5 từ không phải câu hoặc đang còn tiếng Anh (vi 16, ru 89, pt 54, es 52 mục; "Bone Lord" => "Властелин костей", "Burden of Desolation" => "Бремя Опустошения", "Inscrutable Eye" => "Olho Inescrutável"). Bản dài vẫn của tôi.
- `official/mod_terms.json` (3.748 cụm Anh dùng trong wiki có bản dịch chính thức ở ít nhất một mod: ru 3.441, pt 1.856, es 1.863, vi 857) và `official/vanilla_terms.json` làm nguồn thuật ngữ cho B3.
- Phát hiện: nhiều từ vanilla tôi viết khác game: pt "Jump Boost" game nói "Supersalto", "Mining Fatigue" "Exaustão", "Looting" "Saque"; es "Looting" "Saqueo", "Haste" "Prisa minera", "Attack Damage" "Daño por golpe"; vi "Attack Damage" "Sức tấn công", "Armor Toughness" "Độ bền áo giáp"; ru "Fire Resistance" "Огнестойкость". Gói B3 sẽ sửa các chuỗi lệch.
- English: giống hệt (identity.sh).
- Open: B3 (thuật ngữ vanilla/mod, mẫu 5%), C2 (95 tên ability relic + tiêu đề tooltip), C3 (tên vật phẩm + dòng tên Anh phụ), ru/es/pt: dịch tên slot và trường phép như vi (hiện còn như cũ), B2, A3, A5, B4, B5.

## 2026-11-11: multilingual, đợt 2, gói B3 (thuật ngữ game) và kiểm bằng máy: xong
- `tools/align_terms.py`: nói từ của game theo cách game nói, hai loại luật: (a) từ tiếng Anh còn sót trong bản dịch (hiệu ứng, thuộc tính, phù phép, mob vanilla: "Cho Speed II" => "Cho Tốc độ II", "Wither Skeleton" => "Bộ xương Wither", pt "Looting" => "Saque") thay bằng từ chính thức (`vanilla_terms.json`), chỉ khi đứng riêng (không sau/ trước một từ viết hoa khác, không sau "of"/"the": tên riêng); (b) cách nói của riêng tôi bị `terms.py` bắt lệch: pt "Super Pulo" => "Supersalto", "Fadiga de Mineração" => "Exaustão"; es "Salto mejorado" => "Supersalto", "Prisa" => "Prisa minera", "Resplandor" => "Luminiscencia", "daño de ataque" => "daño por golpe"; ru "стойкость брони" => "твёрдость брони", "Огнеупорность" => "Огнестойкость", "Усталость" => "Утомление", "Медленное падение" => "Плавное падение", "Дурное знамение" => "Дурной знак", "урон атаки" => "урон при атаке", "сопротивление отбрасыванию" => "сопротивление к отбрасыванию". Đã sửa: vi 415 + 123, ru 148 + 9, pt 85 + 4 + 54, es 187 + 4 + 39 mục. Số chuỗi còn lệch (không kể từ mơ hồ): vi 523 => 140, ru 156 => 99, pt 97 => 34, es 157 => 35; phần còn lại phần lớn là dương tính giả (tên riêng như "Looting Charm", từ nằm trong từ dài hơn).
- Cố ý không đổi: vi dùng "máu" thay "Sinh lực" (game vi nói Sinh lực; "máu" là cách người chơi Việt nói); Luck, Power, Wither, Flame giữ như cũ (nghĩa mơ hồ theo ngữ cảnh: B4).
- Glossary: Warden vi "Kẻ cai ngục", Ender Dragon vi "Rồng Ender"; thêm cờ `loose` (không kiểm) cho Changes, Equipment, Build, Slot, Curio (hay nằm trong tên riêng/động từ) và `ignore` cho "Boss Soul", "Terra Curio", "Ender Dragon Act".
- `adopt_official.py` có một bản dịch chính thức tệ (es "Al asesinar Criaturas estás dropean +25 % de experiencia."): đã sửa tay; bài học: chỉ nên nhận bản chính thức cho tên/tiêu đề, không cho câu có động từ (còn nhận cả một số câu ngắn ở es/pt, đã xem qua danh sách).
- **qa.py --strict vào `check.sh`**: các luật cứng (typography, ending, symbols, brackets, script, plurals, glossary) hiện 0 lỗi nên CI chặn lỗi mới ở bản dịch; luật mềm (english, same, length, start) chỉ báo.
- English: giống hệt (identity.sh).

## 2026-11-11: multilingual, đợt 2, gói C3 (tên vật phẩm) và dòng tên Anh phụ: xong
- **Tên vật phẩm**: 3.204 tên curio, gear và bộ giáp chưa có bản chính thức nay dịch ở cả 4 ngôn ngữ (14 lô, miền `names` trong `build/i18n/tm/<lang>/names.json`; chỗ game đã có tên chính thức thì dùng tên đó, tên riêng/viết tắt/từ mod tự đặt giữ nguyên bằng `=`). Đo trên bản build: trong 3.450 tên khác nhau của curio và gear, vi 3.324, ru 3.372, pt 3.311, es 3.322 tên khác tiếng Anh (96–98%).
- Quy ước ghi trong `docs/I18N.md` (mục "Names and proper nouns"): vi Title Case, ru/es chữ thường sau chữ đầu, pt Title Case; vật liệu nói như game (Netherite: vi Netherite, ru незеритовый, pt Netherita, es netherita; Obsidian vi "Hắc Diện Thạch"); kim loại do mod đặt giữ chữ Anh ở vi/pt/es, ru viết bằng chữ Cyrillic; hậu tố cấp "(Lv 3)" thành "(Cấp 3)", "(ур. 3)", "(Nv 3)", "(niv. 3)".
- **Dòng tên Anh phụ** (đã được duyệt): `enAlt(name)` ở app.js, một dòng nhỏ mờ dưới tiêu đề trang curio, trang gear và trang bộ giáp (`article({alt})`, CSS `.ip-alt` trong `build/style.game.css`); `enTip(name)` cùng dòng đó trong tooltip curio và gear (CSS `#tip .tnen` trong `v5.css`). Chỉ hiện khi tên đã dịch; tiếng Anh và tên còn tiếng Anh không có dòng này. Ô tìm kiếm đã tìm theo cả hai tên từ trước (`qf`).
- Invariant mới trong `build/checks/i18n.js`: ≥90% tên vật phẩm đã dịch ở mỗi ngôn ngữ; dòng phụ có cho tên đã dịch, không có cho tên còn tiếng Anh và không có ở tiếng Anh.
- Kiểm: `apply_all.sh` xanh, `inv.js` sạch, `qa.py --strict` 0 lỗi cứng, `identity.sh`: tips, pages, gear giống hệt và 51 route 0 khác biệt (English không đổi). Ảnh chụp: trang curio ru 1440 px (tên Nga + dòng Anh dưới tiêu đề), trang gear vi 375 px, tooltip ru và en; tooltip en không có dòng phụ.
- Phát hiện, chưa sửa: (1) tiêu đề trang Equipment ở ru bị cắt bên phải ở 375 px ("ТИР-ЛИСТ СНАРЯЖЕНИЕ" rộng hơn khung; có từ trước, không do đợt này). (2) Miền `boss` còn 145–148 chuỗi chưa dịch, phần lớn là tên riêng của boss, id loot table và tên máy của mod; còn lại là tên vật phẩm kiểu "X Treasure Bag", "X Relic", "Infinite X" cần dịch theo cùng quy ước (đợt sau).
- Open: C2 (95 tên ability relic + tiêu đề tooltip), "Treasure Bag/Relic/Infinite" trong miền boss, ru/es/pt tên slot và trường phép như vi, B2, A3, A5, B4, B5; native review ru/pt/es vẫn cần.

## 2026-11-11: multilingual, đợt 2, gói C3 tiếp (miền boss, tên slot, tên ability relic): xong
- **Miền boss, 80 tên**: vật phẩm thả/triệu hồi và tên máy của mod dịch theo quy ước C3 ("Colossal Iron Ingot", "Medal of Doom", "Infinite Fiery Wither Skull", "Create Mechanical Crafter" => tên mod giữ nguyên + tên máy theo bản chính thức của mod: vi "Máy Chế Tạo", ru "Механический сборщик", pt "Fabricador Mecânico", es "Ensamblador mecánico"). Còn English có chủ ý: tên boss và danh hiệu ("Arion, Tyrant of the Emerald Wrath"), tên mod, id loot table ("mod loot table: goety:…"), "X Treasure Bag", "X Relic" (từ của pack, đã nằm nguyên trong các câu mô tả đã dịch; muốn đổi thì phải sửa cả các câu đó: 11 câu × 4 ngôn ngữ).
- **Tên slot** còn tiếng Anh ở cả 4 ngôn ngữ nay dịch: Anklet, Binding Key, Blasphemy, Elytra, Glove, Heart, Hostility Curse, Living Armour, Magnetizer, Sacrament, Scroll, Spellbook, Talent; Bundle (vi/pt/es) và Spellstone (vi/es) cũng bỏ khỏi `keep.json` và dịch (từ vanilla/mod chính thức khi có: Elytra vi "Cánh Cứng", Bundle vi "Túi Bọc", pt "Trouxa", es "Saco"). Còn English: Focus (tên lớp vật phẩm Ars; các tên "Focus of X" đã giữ nguyên chữ này). Ô tìm kiếm vẫn dùng khóa tiếng Anh (`slot:Anklet`).
- **Tên ability relic**: kiểm bằng bản build: 95 tên, ru thiếu 2, pt/es thiếu 3, vi thiếu 5; vi "Epitaph" nay "Văn Bia". Còn lại là tên riêng (Bonk, Modal Soul, The Court Of The Crimson King; vi thêm Entropy).
- Kiểm: `apply_all.sh` xanh, `inv.js` sạch, `qa.py --strict` 0 lỗi cứng, `identity.sh` giống hệt (tips, pages, gear; 51 route 0 khác biệt). Ảnh: trang slot Anklet ru 375 px.
- Open: C2 tiêu đề tooltip, B2 (dịch ngược), B3 (mẫu 5%), B4 (ngữ cảnh Luck/Power/Wither/Flame), A3, A5, B5; native review ru/pt/es.

## 2026-11-11: multilingual, đợt 2, gói A5/B2/B3 và lỗi bố cục khi dịch: xong
- **A5 (người bản ngữ duyệt)**: `build/i18n/tools/review.py export <lang> [--domain ui,vocab] [--all]` xuất bảng CSV (id, domain, state, english, translation, ok, comment; UTF-8, mở được bằng Excel/Google Sheets), `import` nhận lại: dòng sửa được kiểm như `merge.py` (cùng chữ số, `{placeholder}`, thẻ; dòng sai bị bỏ qua và liệt kê) rồi thành `human`; dòng đánh `x` ở cột `ok` thành `human` nguyên trạng. Thử vòng đi-về trên ru/ui (1.200 dòng): sửa 1, xác nhận 1, bỏ 1 dòng mất placeholder, 1 chỉ có ghi chú; diff TM đúng 2 dòng. Chỉ dẫn trong `docs/I18N.md` ("Reviewing as a native speaker"). Thay cho `.po` ở kế hoạch (CSV người không rành kỹ thuật dùng được ngay).
- **B2 (dịch ngược) no-go**: cài torch CPU + opus-mt-ru-en, 120 chuỗi ru/ui trong 12 s; 25 chuỗi điểm thấp nhất không có lỗi thật (máy dịch ngược kém hơn bản dịch; một chuỗi chỉ lộ ra là câu tiếng Anh mơ hồ "…and is what the score uses", bản dịch cả 4 ngôn ngữ hiểu đúng theo câu trước). Không đưa vào repo.
- **B3 (mẫu)**: đọc ngẫu nhiên 90 chuỗi ru/ui và 20 chuỗi pt/ui (tất cả đạt); không thấy lỗi nghĩa trong mẫu. Kiểm nhất quán "Power": ru/pt/es/vi nói "Fishing Power"/"Magic Power LII" nguyên chữ Anh trong câu nhưng dịch ở nhãn riêng ("Сила рыбалки"); chưa sửa (tên chỉ số của mod trong câu, cùng nhóm với "Spell Power" giữ nguyên).
- **Lỗi bố cục có thật khi đổi ngôn ngữ, ở 375 px** (không có ở tiếng Anh): (1) màn hình tiêu đề (hub) ru/pt/es/vi: ô tìm kiếm, nút "Планировщик билдов"/"Planejador de build" và dòng chân trang tràn ra ngoài khung, hai dòng góc chồng lên nhau; (2) tiêu đề trang Equipment ru ("ТИР-ЛИСТ СНАРЯЖЕНИЕ") bị cắt bên phải. Sửa trong `build/style.game.css`: `html:not([lang="en"])` cho `.title-scr`/`.tbtns` (cột `minmax(0,1fr)`, nút được xuống dòng, `.tcorner` xếp dọc ≤480 px) và `.room3 .rhead:has(.gem)>div{min-width:0}` + `overflow-wrap:anywhere` cho tiêu đề phòng. Tiếng Anh giống từng điểm ảnh (shot.js `--diff`, hub và Equipment ở 375 và 1440 px: 0 điểm đổi; 5 trang khác cũng 0). Invariant mới trong `build/style_check.js` (4 ngôn ngữ × hub, Equipment, trang curio ở 375 px): đỏ 7 lỗi khi bỏ bản sửa, xanh khi có.
- Phát hiện, chưa sửa: tên vật phẩm nằm trong câu mô tả (ví dụ "Withered Demon Heart", "Wanderer's Fallen Shard") vẫn viết tiếng Anh dù trang và danh sách đã dịch; thay trong câu cần xử lý biến cách của tiếng Nga nên để dành. Phông Silkscreen vẽ chữ "Я" như "А" có đuôi trong tiêu đề ru (phông, không phải bản dịch).
- Open: B4 (ngữ cảnh), B5 (nhãn trạng thái trong menu: cần duyệt giao diện), tên vật phẩm trong câu, native review ru/pt/es.

## 2026-11-11: multilingual, đợt 2, tìm nhanh (ô tìm trên đầu trang) và sắp xếp theo tên đã dịch: xong
- **Phát hiện**: lời trước ("tìm kiếm tìm cả hai tên") chỉ đúng cho bộ lọc trên trang Curios. Ô tìm nhanh ở đầu trang và ở trang chủ (`ux.js`, danh sách thả xuống) chỉ biết tên tiếng Anh: gõ tên đã dịch không ra gì, và mọi chữ trong danh sách (tiêu đề nhóm, "Recently opened", "Keeper, opens Act …", "Nothing is called …", phím tắt) viết cứng bằng tiếng Anh, không qua `T()`.
- **Sửa**: chỉ mục tìm nhanh lấy tên người đọc thấy (`TD`) làm tên hiển thị và tên Anh làm tên phụ (khớp tên Anh xếp thấp hơn một chút); mọi chữ trong danh sách qua `T()`/`TN()` (25 câu mới, 4 ngôn ngữ, gồm số nhiều của ru/pt/es); chỉ mục dựng lại khi đổi ngôn ngữ (`QSRESET` gọi từ `relabelSide`). Tìm không dấu ở vi/ru/pt/es (`fold` trong `app.js`: mỗi chữ không ASCII thành một chữ không dấu, nên vị trí tô sáng không lệch; vi "ao choang" ra "Áo Choàng", ru "е" khớp "ё"); `qNorm` của bộ lọc Curios dùng cùng `fold`. Tiếng Anh: giữ nguyên chữ (`fold` chỉ hạ chữ thường khi ngôn ngữ là en).
- **Sắp xếp**: mục lục A–Z ở Curios và cột Curio/Effect của bảng xếp theo tên đã dịch (`nameCmp`, so sánh theo ngôn ngữ), trước đây xếp theo tên Anh nên danh sách tiếng Việt trông lộn xộn. Tiếng Anh xếp như cũ.
- Kiểm: HTML danh sách thả xuống ở tiếng Anh giống hệt (10 truy vấn, 88.664 ký tự, bản build trước và sau); `identity.sh` giống hệt; invariant mới: `checks/i18n.js` (thứ tự `nameCmp` ở 4 ngôn ngữ, thứ tự Anh không đổi; đỏ khi đảo chiều so sánh), `a11y_check.js` (4 ngôn ngữ: tên hiển thị, tên Anh, tên không dấu đều ra mục đó; câu "không thấy gì" đã dịch; đỏ 4 lỗi khi bỏ tên Anh phụ khỏi chỉ mục). Ảnh chụp: vi "ao choang", ru "кольцо" và "ring of the seven".
- `leftover.js` trên vi (14 route): phần chữ Anh còn lại là tên riêng, tên mod/boss, "Act …" và "Must-Have" (giữ có chủ ý); không còn chữ chrome tiếng Anh.
- Open: như đợt trước (tên vật phẩm trong câu mô tả, nhãn trạng thái trong menu, B4, native review).

## 2026-11-11: multilingual, đợt 2, tên nguyên liệu (công thức, nghi thức, bảng AE2): xong
- **Phát hiện**: `NM` (tên mọi vật phẩm xuất hiện trong công thức, cây công thức, nghi thức Goety, bảng AE2) có 1.639 tên; 698 tên chưa dịch ở ít nhất một ngôn ngữ (curio và gear đã dịch ở C3 nhưng nguyên liệu như "Nether Star", "Pumpkin Pie", "Cosmilite Ingot" thì chưa).
- **126 tên vanilla** lấy từ `official/vanilla_terms.json` (trạng thái `official`; vi viết hoa từng chữ cho khớp quy ước tên: "Thân Cây Xiêm Gai"); ngôn ngữ nào game không có tên thì giữ nguyên Anh (ví dụ "Sculk" ngoài ru, "TNT" ở pt/vi). **572 tên còn lại** dịch tay trong 3 lô theo quy ước C3 (vi "Phôi X" cho Ingot theo bản chính thức, "Khối X"; ru chữ thường và phiên âm kim loại; Focus/Rune/Orb giữ tên trường phép Air/Earth/Fire/Water/Aqua/Geo như đã quyết). Không dùng `mod_terms.json` cho nhóm này: kiểm tay thấy nhiều cặp sai ("Fortune's Favor" ru "Винтовка фортуны", es "Necronomicon" = "Cetro de Sangre", mã màu § dính trong bản dịch).
- Đo lại trên bản build: tên nguyên liệu khác tiếng Anh ở vi 1.608, ru 1.627, pt 1.608, es 1.609 trên 1.639 (phần còn lại: tên riêng, từ viết tắt, "=" có chủ ý). `qa.py --strict` 0 lỗi cứng; `inv.js` sạch; `identity.sh` giống hệt (tiếng Anh không đổi). Ảnh: trang Mechanics ru.
- Quy ước thêm: "Spirit of Chaos/Dread/Despair" (trước giữ nguyên ở miền boss) nay dịch cùng các "Spirit of …" khác vì cùng một chuỗi Anh dùng chung một bản dịch.
- Open: như trước.

## 2026-11-11: multilingual, đợt 2, tên vật phẩm trong câu (tham chiếu ⟦…⟧), tên bộ giáp, nhãn nguồn bản dịch, vòng cập nhật một lệnh: xong
- **Tham chiếu tên trong câu**: một bản dịch gọi vật phẩm bằng `⟦English⟧`, `build.py` viết tên của đúng ngôn ngữ vào chỗ đó (`tmlib.resolve_refs`); tên chỉ nằm một chỗ (`names.json`), đổi ở đó thì mọi câu đổi theo. Kết quả: vi 385, ru 327, pt 323, es 314 tham chiếu (trước đây các câu giữ tên Anh). pt/es: `refs.py gender` sửa mạo từ theo giống và số của tên (pt 25, es 12 chỗ sửa; tên mở đầu bằng mạo từ riêng như "El ojo omnividente" bị bỏ mạo từ khi đứng sau mạo từ); ru: dạng cách trong `forms/ru.json` (84 tên, nháp bằng một bộ biến cách nhỏ rồi tôi sửa tay các lỗi: "Ведьминой шляпы", "Криптокошелька", "Сердца Бездны"…); dạng cách chưa có thì giữ tên Anh, không bao giờ ra sai cách. 7 chỗ ru để Anh (số đếm trước tên số nhiều).
- **Rộng hơn**: 1.341 tên vanilla (vật phẩm, khối, sinh vật) lấy từ bản dịch chính thức của game (`adopt_vanilla.py`, trạng thái `official`), 27 tên "X Treasure Bag/X Relic" của boss, thuật ngữ "Treasure Bag", "Magic Power" (`refs.json`); vi đổi "relic" còn viết Anh thành "di vật" trong 45 chuỗi (ru/pt/es đã dịch từ trước; "Relics"/"More Relics" là tên mod, giữ). Còn lại English có chủ ý: tên boss và danh hiệu, tên mod (`refs.json` → `protect`).
- **Tên bộ giáp**: 239 tên (trước đó chỉ có tên từng món): "Bộ Thánh Kỵ Sĩ Bị Nguyền", ru "Набор «Проклятый паладин»", es "Conjunto «Paladín maldito»" (mẫu `{set} set` của ru/es đặt tên trong «»). Tiền tố bộ giáp (vd "Dark Metal") không được coi là tên khi nằm trong câu: "Dark Metal Ingot" không bị cắt đôi.
- **Nhãn nguồn bản dịch** (đã được bạn cho phép làm hết): một dòng nhỏ mờ ở chân trang, chỉ hiện khi không phải tiếng Anh: vi: "Bản dịch: 13% là cách nói của chính game, 0% đã được người bản ngữ kiểm tra, 87% là dịch máy và còn chờ người kiểm tra" (ru 15/0/85) kèm liên kết báo lỗi; số lấy từ trạng thái `s` trong TM (`meta` của gói, `build.py`). Tiếng Anh ẩn dòng này, hub và Equipment tiếng Anh giống từng điểm ảnh.
- **Cơ chế cập nhật**: `bash build/i18n/tools/update.sh [--identity DIR]` = build + liệt kê cái chưa dịch (câu theo miền, tên vật phẩm, tên chính thức của game chưa nhận) + tên Anh còn nằm trong câu + chạy kiểm tra; `names_todo.js` (tên chưa có mục, mọi nơi: curio, gear, bộ giáp, nguyên liệu) + `names_show.py` + `adopt_vanilla.py`; `refs.py scan/apply/gender/patch/forms/check`; `check.sh` chạy thêm `refs.py check --strict`; invariant "không dấu ⟦⟧ nào lọt vào trang" trong `checks/i18n.js`. Tất cả mô tả trong `docs/I18N.md` (các mục mới: "Names inside sentences", "Updating item names", "Who wrote the words").
- Kiểm: `apply_all.sh` xanh, `inv.js` sạch, `qa.py --strict` 0 lỗi cứng (đọc bản đã viết tên ra), `identity.sh` giống hệt. Ảnh 375 px: chân trang ru và vi (dòng nhãn nằm gọn, nút lên đầu trang không đè lên dòng cuối: thêm `margin-bottom: var(--s8)` cho `.strans`; lần chạy `check.sh` đầu đỏ vì tôi viết `56px`, ngoài thang spacing của `style_check.js`), trang gear `#g12` ru và es (không tràn). Chưa chụp riêng một trang bộ giáp; tên bộ giáp được `inv.js` và `qa.py` kiểm, không phải bằng ảnh.
- Open: B4 (ngữ cảnh Luck/Power/Wither); native review ru/pt/es (nhãn chân trang đang nói 0% đã duyệt: đúng sự thật).

## 2026-11-11: diện mạo mới, giai đoạn 1: trang chủ "The climb" (Con Đường lúc hoàng hôn), trên nhánh, chưa vào `main`
- **Bối cảnh**: chủ wiki yêu cầu "nâng cấp đột phá, đổi mới hoàn toàn đồ họa". Vòng 1 tôi gửi ba bản xem thử chỉ đổi màu bằng CSS trên bố cục cũ (Kho Cổ Vật, Deep Dark, Aurora): bị chê "quá xấu". Bài học: tô lại màu không phải đổi mới; cái đẹp của các trang tham khảo đến từ hình của game đặt cỡ lớn. Vòng 2: xem 14 trang (Hytale, LoL Universe, Star Citizen wiki, paimon.moe, Project Amber, Modrinth, Terraria wiki…) và 4 repo (`Mojang/ore-ui`, `MadeBaruna/paimon-moe`, `StarCitizenTools/mediawiki-skins-Citizen`, `maomentai817/pixel-ui`), dựng ba bản mới bằng 20 ảnh dựng 3D boss có sẵn (`BPORT`, trước đây trang chủ và trang Curios không dùng). Chủ wiki chọn **hướng 1 "Hoàng hôn trên Con Đường"** và bảo làm tiếp, tinh chỉnh. Spec + kế hoạch: `docs/plans/2026-11-11-the-climb.md`; một dòng ghi quyết định trong mục Design của `CLAUDE.md`.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`; site đang chạy không đổi vì chưa vào `main`):
  - Trang chủ mở bằng The Path: trời hoàng hôn (mặt trời vuông, 90 sao, hai dãy núi, ba đám mây; sinh từ bộ số có hạt giống cố định nên lần nào cũng như nhau), bậc thang 13 bậc, mỗi bậc là một Act bằng khối `PTEX` của Act đó, trên bậc là Keeper phải hạ ở Act ấy (`NEXTB`); Act XII không có Keeper nên đặt emblem của Act. Bậc là tab như cũ (bấm, phím mũi tên, Home/End); bậc đang mở có viền vàng; "I'm here" dựng cột sáng và nhãn "You are here", các bậc trước đó có dấu ✓.
  - Phần tiêu đề (wordmark, câu "The Keepers are watching!", ô tìm, ba nút theo Act của người đọc, số liệu) nằm trên trời; chú thích "The Path" dùng lại câu đã dịch. Không thêm chuỗi dịch mới.
  - Bảng Act có thêm rương sáng kiểu vanilla: 36 curio mạnh nhất của Act (`byRank`), ô nhuộm theo độ hiếm; dựng khi Act mở (không dựng trước).
  - Trên trang chủ, header lấy màu đỉnh trời khi trang ở đầu; cuộn xuống thì về như cũ.
  - Dưới 1100 px tiêu đề xếp dọc, bậc thang thành dải cuộn ngang và tự giữ bậc đang mở ở giữa.
  - CSS: khối "The climb" ở cuối `build/style.game.css`; bỏ 79 luật cũ của màn hình tiêu đề và thanh The Path (đã đếm bằng script xóa).
- **Kiểm**: `bash build/check.sh` exit 0 sau lần sửa cuối (invariants 0 broken, style sạch, a11y 0 broken, site_check sạch, `qa.py --strict` 0 lỗi cứng). Lần chạy trước đó đỏ hai chỗ, đã sửa: `style_check` bắt `padding:7px 10px 6px` ngoài thang spacing (nhãn "You are here"), và `routes.js` bắt thứ tự heading h2 → h4 ở tiêu đề rương (nay là `<p class="cht">`, không phải heading). Invariant mới `build/checks/climb.js` (số bậc = số Act, chữ của bậc là nhãn Act, bậc có texture, Keeper đúng `NEXTB`, rương đúng `byRank` và không quá `CHESTN`, "I'm here" đánh dấu đúng bậc): xanh trên bản build, đỏ 12 lỗi khi đổi kỳ vọng Keeper sang Act kế bên. Các trang khác không đổi: 10 route (`#home #gear #g12 #bosses #boss/arion #mechanics #build #changes #act/3 #i9`) ở 1440 và 375 px giống từng điểm ảnh với bản build của `8c0a917` (`shot.js --diff`, ảnh gốc cũng chụp ở chế độ giảm chuyển động; lần so đầu lệch giả 0,05–0,9% vì ảnh gốc chụp khi còn chuyển động). Ảnh trang chủ đã xem: 1440 px (mặc định; "I'm here" ở Act IV; cuộn tới bảng Act và rương), 1920, 1200, 900, 375 px (đầu trang và dải bậc thang), tiếng Nga 1440 và 375 px, tiếng Việt 1440 px; không ảnh nào tràn ngang (`scrollWidth` ≤ `clientWidth`).
- **Phát hiện, chưa sửa** (ngoài phạm vi đợt này):
  1. Phông chữ thường `--body: "Be Vietnam Pro"` không được nhúng vào site (`static/style.*.css` chỉ có `@font-face` cho Jersey 15, Monocraft, VT323 vi; máy này `fc-match` trả về Inter): máy nào không cài sẵn thì chữ thường hiện bằng phông hệ thống. Cần quyết định nhúng hay đổi sang phông đã có.
  2. `build/src/v5.css` còn 51 selector `.hero` của một hero rất cũ (cũng là cảnh hoàng hôn); không còn phần tử nào mang class `hero` (grep `class="…hero…"` trong `app.js` chỉ ra `ip-hero` và `mhero`), nên chúng chết hẳn. Chưa dọn vì đan với `@keyframes drift` mà `#bgfx` còn dùng.
  3. Ảnh boss là 256 px; ở trang chủ hiện cao 132–211 px CSS nên trên màn hình mật độ 2x bị phóng tới 1,65 lần, hơi mềm.
  4. Ở tiếng Nga, tên Keeper đã dịch dài ("Эльдорат Древний Строитель") xuống ba dòng trên mặt bậc (vẫn nằm gọn trong bậc); `kShort` chỉ rút gọn tên tiếng Anh (cắt ở dấu phẩy hoặc " the ").
- **Open**: giai đoạn 2–5 trong plan (trang Curios, các trang boss/gear/Equipment/Build planner/Mechanics, ảnh boss cỡ lớn, dọn `.hero`); chủ wiki xem ảnh giai đoạn 1 rồi mới làm tiếp; chỉ đưa vào `main` khi chủ wiki đồng ý. Các mục open của đợt multilingual giữ nguyên (B4, native review ru/pt/es).

## 2026-11-11: diện mạo mới, đợt 2 trên trang chủ: bảy góp ý của chủ wiki (hình boss có animation, vách đá có quặng phát sáng, rương, chân trang)
- **Bối cảnh**: chủ wiki mở bản thật (file offline tôi gửi) và nêu 7 chỗ cần cải tiến; chi tiết từng mục và cách xử lý ở `docs/plans/2026-11-11-the-climb.md` mục 6, hướng cho các tab khác ở mục 7.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, chưa vào `main`):
  1. Một chữ Linggango ở đầu trang: bỏ wordmark khỏi hero (bỏ luôn ảnh base64 23 kB khỏi `app.js`), `h1` là dòng "The Keepers are watching!" kèm "Linggango Wiki:" ẩn (`.vh`).
  2. Chỗ nối: chân bậc thang chìm vào chính vách đá (`.climb::after`); `--cave` nay đặt trên `:root` thay vì chỉ trên `#cave`.
  3. Vách đá: `main` trong suốt trên trang chủ nên vách hiện lại (trước đó `main:not(#_):not(#__){background:#151517!important}` trải hết bề ngang che mất); các khối vàng, redstone, lapis, kim cương, ngọc lục bảo phát sáng (`.og`: khối sẵn có của vách + 30 khối thêm ở hai mép), chỉ hiện trên trang chủ.
  4. Hình boss dựng lại: `node build/pack_audit/boss_portraits.js --figs` viết `build/patches/boss_figs.json` (13 hình, 1,11 MB; `BFIG` trong `wiki_data.js`): 12 Keeper mỗi con một dải 12 khung hình của vòng `idle` (WebP), lấy điểm giữa hai chân làm trục, cắt theo điểm ảnh thật, cỡ theo chiều cao trong game (căn bậc hai, kẹp 0,8–1,25, tối đa 520 px nguồn); bậc Act XII là Apollyon (`ENDB`, ảnh tĩnh từ `side_imgs.json`). `boss_portraits.html` có thêm `figure()` và `still()`.
  5. Tương tác: Keeper của bậc đang mở và Keeper dưới con trỏ phóng to, có quầng sáng màu Act, năm tia lửa bay lên và chạy vòng `idle`; các Keeper khác thu nhỏ, tối đi. Vùng trống phía trên mỗi bậc thuộc về bậc đó (hình không nhận con trỏ, vì hình rộng sẽ che bậc bên cạnh).
  6. Phần dưới: bỏ bốn thẻ "Start here" và hàm `startHere`, `heroFloat`; Must-Have, Mythic (18 đầu), New in 6.6.6 (18 đầu), Equipment thành bốn rương 9 ô ngang; còn lại khối Curio slots. Chân trang ba cột đều, khối Art thành ba cột chữ bên dưới (mọi trang). Trang chủ ở 1440 px: 4400 px còn 3004 px.
  7. Dọn: 33 luật CSS chết (`.adv`, `.sq*`, `.feat`, `.fc`, `.latest`, `.hcols`) và 8 mảnh lẫn trong luật khác; bỏ phép kiểm `.latest` trong `style_check.js`; `routes.js` (ui-desktop-15) chuyển từ thẻ Start-here sang nút "See N curios" của bảng Act.
- **Kiểm**: `bash build/check.sh` exit 0 trên cây cuối (invariants 0 broken, style sạch, a11y 0 broken, site_check sạch, `qa.py --strict` 0 lỗi cứng, refs 0). Ba lần chạy trước đỏ, đã sửa: (a) `style_check`: bậc đầu vẽ mép cỏ bằng một lớp nền nên bị tính là texture phóng ×6,92 (nay mép cỏ là `b::before`, texture khối 64 px = ×4), và bốn `h2` của rương 26 px (luật: `h2` ≥ 30 px, nay 30 px); (b) `checks/climb.js` báo 23 lỗi giả "no block texture": file này `await` giữa các bậc, mà trang vẽ lại thêm một lần khi địa chỉ đổi, nên nó cầm các phần tử cũ đã bị thay (nay chờ 80 ms sau khi đổi địa chỉ rồi mới đọc); (c) `checks/routes.js` 13 lỗi vì còn thử thẻ Start-here (nay thử nút "See N curios" của bảng Act: đúng Act, đúng số). `climb.js` nay kiểm: mỗi bậc có hình trong `BFIG` và ảnh rộng đúng w×n; Keeper có vòng lặp; boss của `ENDB` là side boss của đúng Act đó; `h1` là dòng chữ có tên wiki, không còn ảnh. Các trang khác: 10 route (`#home #gear #g12 #bosses #boss/arion #mechanics #build #changes #act/3 #i9`) ở 1440 và 375 px, màn hình đầu giống từng điểm ảnh với bản build của `4d27957` (`shot.js --diff`); chân trang đổi ở mọi trang (có chủ ý) nằm dưới màn hình đầu nên không nằm trong phép so này, tôi xem nó trên trang chủ. Ảnh trang chủ đã xem sau lần sửa cuối: 1440 px (mặc định; di chuột vào bậc VIII; "I'm here" ở Act IV với bảng Act và rương; bốn rương và Curio slots; chân trang), 900 px, 375 px (dải bậc thang). Chưa xem lại sau đợt này: 1920 px, tiếng Nga, tiếng Việt, trạng thái chọn một bậc khác bậc đầu.
- **Phát hiện, chưa sửa**:
  1. `BFIG` nằm trong `wiki_data.js` nên trang nào cũng tải 1,11 MB hình của trang chủ; có thể chuyển sang `wiki_pics.js` (tải sau lần vẽ đầu) nếu thời gian tải thành vấn đề. Lần đo của `a11y_check`: first paint vẫn 0,3 s.
  2. Dải `walk` (tư thế thứ hai) chưa dựng; dữ liệu có sẵn cho 11 trong 12 Keeper (Ender Dragon không có `walk`).
  3. Vách đá phát sáng mới chỉ bật trên trang chủ; các trang khác giữ vách tối như cũ cho tới khi chủ wiki duyệt hướng ở mục 7 của plan.
  4. Các mục chưa sửa của đợt 1 còn nguyên: phông "Be Vietnam Pro" không nhúng; 51 selector `.hero` chết trong `v5.css`; tên Keeper tiếng Nga dài xuống ba dòng.
- **Open**: chủ wiki duyệt hướng cho Curios, Equipment, Changes (bản xem thử nhanh đã gửi cho Curios và Equipment); đưa trang chủ vào `main` khi chủ wiki đồng ý. Các mục open của đợt multilingual giữ nguyên.

## 2026-11-11: diện mạo mới, đợt 3: hoàng hôn phủ kín màn hình, quặng lóe thưa, boss luôn động và biết đi, căn phòng lan ra cả trang
- **Bối cảnh**: chủ wiki xem bản đợt 2 và nêu 4 điểm. Điểm 4 bác hướng tôi đề xuất ở mục 7 của plan (chép dải hoàng hôn sang các tab): **trang phụ giữ căn phòng của mình và căn phòng lan ra cả trang**. Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 8; đề xuất nâng cấp cách dùng cho ba tab chính ở mục 9 (chờ chọn). Mục Design của `CLAUDE.md` ghi quyết định này.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, chưa vào `main`):
  1. Hero cao bằng màn hình trừ header (`100svh - var(--toph)`; `--toph` đo từ header bằng `ResizeObserver` trong `pathMapWire`); chiều cao bậc và cỡ hình theo chiều cao màn hình (`--fs` .78 / .886 / 1 / 1.12).
  2. Quặng: bỏ quầng sáng thường trực. Khối quặng tối như vách; mỗi khối theo nhịp riêng 14–30 giây lóe ba chấm đá quý (điểm ảnh khác deepslate trơn từ 90 trở lên) rồi tới ba chấm khác; khối thêm ở hai mép 30 → 18.
  3. Boss: `boss_portraits.js --figs` nay chọn góc nhìn hẹp nhất cho từng boss (20/30/45/60°), viết thêm `build/patches/boss_walks.json` (11 vòng `walk`, 1,39 MB; Ender Dragon không có), mỗi vòng cắt theo điểm ảnh của riêng nó nhưng chung trục giữa và mặt đất với vòng `idle`. Trên trang: mọi Keeper luôn chạy `idle`; chỉ vào (hoặc tới bằng bàn phím) thì đổi sang `walk` (`BWALK` đi cùng `wiki_pics.js`, tức tải sau lần vẽ đầu; chưa tải xong thì vẫn là `idle`); boss không được chọn thu vừa bậc của mình (`--fit`, tối đa 1,2 lần bề ngang bậc); bậc được chỉ hoặc đang mở nhô cao; mỗi bậc có hạt không khí của Act (`envFx`) và một vệt sáng chạy dọc cầu thang.
  4. Căn phòng lan ra cả trang (`rooms.js rWall`, CSS `.rwall`): tường của phòng nối dài phía sau cả trang, rộng bằng cửa sổ, đúng từng cột khối với căn phòng đầu trang (cột trụ giữ nhịp 7/8/9 khối kể cả bên trái tiêu đề), tối hơn trong phòng, mỗi ô lặp (2 nhịp cột × 12 khối) có hai đèn lồng so le chiếu sáng quanh nó; sàn của phòng nằm ở chân trang; căn phòng đầu trang bỏ khung. Có ở Curios, Equipment, Bosses, Build planner, Mechanics. **Changes** nay có phòng `vault` (beacon) thay cho tiêu đề trơn, và nhãn Added/Changed/Fixed/New có ô màu (`.ck`).
- **Kiểm**: `bash build/check.sh` exit 0 trên cây cuối (invariants 0 broken, style sạch, a11y 0 broken, site_check sạch, `qa.py --strict` 0 lỗi cứng). Lần chạy trước đó đỏ, đã sửa: `a11y_check` báo 104 lỗi "reduced motion #: envFall on I runs for ever": luật `#pmap .ptrack .envfx{display:block}` của tôi đè lên luật tắt hạt khi người đọc chọn giảm chuyển động (nay tắt lại trong khối `prefers-reduced-motion`). Invariant mới `build/checks/rooms.js`: sáu trang có phòng đều có tường (có ô đã vẽ, rộng bằng cửa sổ, tới đầu trang, không làm trang cuộn ngang), trang chủ và `#i5` không có; đỏ 1 lỗi khi đổi kỳ vọng thành "`#gear` không có tường". `climb.js` thêm: mỗi vòng `walk` thuộc một hình có animation, ảnh rộng đúng w×n, cao lệch không quá 12% so với `idle`; mỗi bậc có hạt không khí và vệt sáng. Đo trong trình duyệt (1440×900): hero cao 836 = 900 − 64 (header); chỉ vào bậc V thì dải `walk` hiện (`data-wk=1`, dải `idle` ẩn) và bậc cao 276 px; 34 khối quặng chạy `oreTwinkle` (khối đo được: 24,3 s). Điện thoại 375 px với "I'm here" ở Act IV: dải bậc thang rộng 375 px, nội dung 1350 px, đã tự cuộn 149 px để bậc IV nằm giữa (lần đầu nó rộng 1248 px và không cuộn: `align-items:start` của lưới desktop còn hiệu lực trong bố cục cột; đã sửa). Trang chi tiết không đổi: 5 route (`#g12 #boss/arion #act/3 #i9 #side/Apollyon`) ở 1440 và 375 px, màn hình đầu giống từng điểm ảnh với bản build của `06a52e5` (`shot.js --diff`). Ảnh đã xem: trang chủ 1440 (mặc định; chỉ vào bậc V và bậc IX), 1920×1000; Curios 1440 (đầu trang và sau khi cuộn) và 375; Equipment, Bosses, Changes 1440 (kèm chân trang Changes). Chưa mở ảnh: Build planner, Mechanics (chỉ có invariant `rooms.js` xác nhận có tường), Changes 375, tiếng Nga và tiếng Việt.
- **Phát hiện, chưa sửa**:
  1. Cỡ boss: Arion (3,1 khối trong game) vẫn nhỏ rõ so với các boss khác; muốn đều hơn thì nâng `LO` trong `boss_portraits.js` (hiện 0,8) rồi chạy lại `--figs`.
  2. Apollyon (bậc XII) vẫn là ảnh tĩnh: không có mô hình trong `boss_models.json`.
  3. `BFIG` (1,21 MB) vẫn nằm trong `wiki_data.js`, mọi trang đều tải; `BWALK` thì đã đi cùng ảnh trễ.
  4. Tường phòng được đặt theo vị trí căn phòng lúc vẽ; nếu header đổi chiều cao sau đó mà bề ngang phòng không đổi (hiếm) thì hàng khối của tường lệch vài điểm ảnh so với phòng cho tới lần vẽ lại.
  5. Còn nguyên từ các đợt trước: phông "Be Vietnam Pro" không nhúng; 51 selector `.hero` chết trong `v5.css`; tên Keeper tiếng Nga dài xuống ba dòng.
- **Open**: chủ wiki chọn các nâng cấp cách dùng ở mục 9 của plan; đưa nhánh vào `main` khi chủ wiki đồng ý. Các mục open của đợt multilingual giữ nguyên.

## 2026-11-11: diện mạo mới, đợt 4: bỏ Best loadout, boss hết nhỏ và hết xéo, trời sống động thay cho hạt, rương theo tông trang, UX trang Changes
- **Bối cảnh**: chủ wiki xem bản đợt 3 (kèm một ảnh chụp phần rương của trang chủ) và nêu 6 điểm. Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 10; các ngách cải thiện tiếp theo ở mục 11 (chờ chọn).
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, chưa vào `main`):
  1. Equipment: bỏ khối "Best loadout" (`gLoadout`, 8 luật CSS `.gld/.gload`), ba phép kiểm gắn với nó (`checks/audit-2026-10-31.js`, `checks/gear.js`, `style_check.js`) và mục "Added: Best loadout at each Act" của ngày 30/10 trong trang Changes (mục duy nhất của nhóm Added hôm đó).
  2. Hình boss (`boss_portraits.js --figs`, chạy lại): mọi boss cùng góc nhìn 30° (đợt 3 tôi cho mỗi boss một góc 20–60° để khung hẹp nhất, làm Iron Colossus và Goblin Lord trông xéo); sàn dưới của luật cỡ 0,8 → 0,95; thêm `bw` (bề ngang thân: phần giữa khung chứa 86% điểm ảnh) và trang thu boss theo `bw` thay vì cả khung, nên Arion không còn bị thu nhỏ vì thanh kiếm; Ender Dragon có `fly` và vẽ lớn 1,45 lần (khung 744×545 px nguồn): lơ lửng trên bậc, nằm sau các boss bên cạnh, ra trước khi được chọn hoặc được chỉ.
  3. Trang chủ: hạt không khí chỉ còn ở bậc đang mở và bậc được chỉ (5 hạt). Mây và gió ẩn ở màn hình từ 1100 px trở xuống (mây trôi sau phần chữ xếp dọc). Trời sống: 5 đám mây trôi ngang, tia nắng xoay chậm và quầng sáng thở sau mặt trời, 3 tốp chim tự vẽ (7×4 điểm ảnh, hai khung), 3 vệt gió; các lớp trời xê dịch theo con trỏ (`--mx/--my`, đặt trong `pathMapWire`).
  4. Rương: bốn kệ của trang chủ là khung `.gui` chuẩn với khay ô tối nhuộm theo độ hiếm; rương của Act là khay chìm trong bảng Act. Không còn nền sáng `#c6c6c6`.
  5. Changes: thanh lọc theo loại (All kinds, Changed 11, Fixed 4, Added 9; số đếm lấy từ chính trang) và nhảy tới ngày; mỗi ngày gập mở ở dòng ngày (hai ngày mới nhất mở sẵn), dòng ngày mang số đếm theo loại. Không thêm chuỗi dịch.
- **Kiểm**: `bash build/check.sh` exit 0 trên cây cuối (invariants 0 broken, style sạch, a11y 0 broken, site_check sạch, `qa.py --strict` 0 lỗi cứng). Các lần chạy trước đỏ, đã sửa: (a) `checks/i18n.js`: "no translation for Removed" ở cả 4 ngôn ngữ: tôi tưởng chuỗi này đã có bản dịch; nó không có và trang cũng không có nhóm Removed nào, nên bỏ loại đó; (b) `checks/text.js`: "Changes page: no dated section": phép kiểm đọc cả `h2`, nay `h2` còn chứa số đếm, nên nó đọc nhãn của nút gập; (c) `a11y_check`: 5 lỗi "reduced motion #: envFall on I runs for ever": luật mới cho bậc đang mở/được chỉ lại đè luật tắt hạt khi giảm chuyển động (lần thứ hai cùng một kiểu lỗi; nay luật tắt dùng đúng bộ chọn đó). Invariant mới `build/checks/changes.js` (mọi nhóm là một loại đã gắn nhãn; số trên chip = số mục; chọn một loại thì chỉ còn loại đó và ngày không có nó bị ẩn; "All kinds" trả lại hết; ngày mới nhất mở, ngày cũ nhất gập; một lần bấm gập/mở đúng một lần kể cả ở lần ghé thứ hai; chip ngày mở ngày đó): xanh; đỏ 1 lỗi khi đổi kỳ vọng thành "ngày cũ nhất mở". `climb.js` thêm: hình nào cũng có `bw` trong khung; chỉ hình có `fly` mới bay. Trang không được đổi: 6 route (`#g12 #boss/arion #act/3 #i9 #home #bosses`) ở 1440 và 375 px, màn hình đầu giống từng điểm ảnh với bản build của `cd6a4a2` (`shot.js --diff`). Ảnh đã xem: trang chủ 1440 (mặc định; chỉ vào bậc VIII và bậc III), các kệ và rương Act, Equipment, Changes 1440 (mặc định và khi chọn Fixed), Changes 375 (không cuộn ngang: 375/375), dải bậc thang 375 quanh bậc của rồng (ảnh này chụp trước khi ẩn mây ở màn hình hẹp; sau thay đổi một dòng CSS đó tôi chỉ chạy lại `check.sh`, chưa chụp lại). Chưa xem: trang chủ 1920 px, tiếng Nga và tiếng Việt sau đợt này. Mây, chim, gió, tia nắng và dịch chuyển theo con trỏ tôi chỉ thấy qua ảnh tĩnh; phần chuyển động được kiểm gián tiếp (không lỗi script, `a11y_check` xác nhận tắt hết khi giảm chuyển động), tôi không quan sát được chúng chạy.
- **Phát hiện, chưa sửa**:
  1. Apollyon (bậc XII) vẫn là ảnh tĩnh; Ender Dragon không có vòng `walk`.
  2. `boss_figs.json` nay 1,43 MB (rồng lớn hơn) và vẫn nằm trong `wiki_data.js`, mọi trang đều tải.
  3. Trang Changes chưa có mục nào nói về diện mạo mới và việc bỏ Best loadout: viết khi đưa lên `main` (cần dịch 4 ngôn ngữ).
  4. Còn nguyên từ các đợt trước: phông "Be Vietnam Pro" không nhúng; 51 selector `.hero` chết trong `v5.css`; tên Keeper tiếng Nga dài xuống ba dòng; tường phòng đặt theo vị trí lúc vẽ.
- **Open**: chủ wiki chọn trong các ngách ở mục 11 của plan; đưa nhánh vào `main` khi chủ wiki đồng ý. Các mục open của đợt multilingual giữ nguyên.

## 2026-11-11: diện mạo mới, đợt 5: hình boss ở trang Bosses và trang từng Keeper, khay ở Curios; đính chính hai điều tôi ghi sai
- **Bối cảnh**: tôi liệt kê năm ngách cải thiện (plan mục 11), chủ wiki trả lời "làm". Tôi hiểu là làm các ngách đó; việc đưa lên `main` chưa được nói rõ nên chưa làm. Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 12.
- **Đính chính** (hai điều tôi đã viết ở các mục trước và đã nói với chủ wiki):
  1. "Phông Be Vietnam Pro không được nhúng nên máy không cài sẵn sẽ hiện phông hệ thống": sai một nửa. Site tải phông này từ Google Fonts (`build/src/template.html` dòng 8–9); nó chỉ rơi về phông hệ thống khi mở file offline lúc không có mạng hoặc khi Google Fonts bị chặn. Tôi chỉ nhìn `@font-face` trong `static/style.*.css` và `fc-match` mà không đọc `template.html`.
  2. "Act 0–I có 614 ô, phải cuộn rất xa mới tới Act II": sai. Một Act chỉ hiện 72 curio đầu và nút "Show all" (`TMORE=72` trong `app.js`). Vì vậy thanh Act dính tôi đề xuất có lợi ích nhỏ và **không làm**.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, chưa vào `main`):
  1. Trang Bosses: thẻ của mỗi Keeper mang hình của chính nó (`cardFig`: hình `BFIG`; Warden và Wither dùng ảnh chân dung `BPORT`), vòng `idle` chạy khi chỉ vào hoặc focus thẻ; lưới thẻ tối thiểu 300 px một cột (trước 260, tức 4 cột thay vì 5 ở 1440 px).
  2. Trang riêng của Keeper: khung hình chạy vòng `idle` của `BFIG` thay cho ảnh tĩnh 256 px (boss không có trong `BFIG` giữ ảnh `BPORT`). `figHtml` là một hàm dùng chung cho bậc thang trang chủ, thẻ Bosses và khung hình; luật `.pk` thành luật chung.
  3. Curios: curio của Act đang mở nằm trong khay chìm; khung độ hiếm và dấu góc của ô giữ nguyên.
  4. Apollyon (bậc XII của trang chủ): ảnh tĩnh nay nhấp nhô nhẹ (`stillBob`). Không dựng được animation thật: mô hình của nó là mô hình Java đọc từ bytecode (`pack_audit/side_bosses/jmodel.py`), animation nằm trong mã của mod.
  5. Không làm: nhúng phông (xem đính chính 1; để chủ wiki quyết), chuyển `BFIG` sang tệp trễ (nay trang Bosses và trang Keeper cũng dùng nó).
- **Kiểm**: `bash build/check.sh` exit 0 trên cây cuối, xanh ngay lần chạy đầu (invariants 0 broken, style sạch, a11y 0 broken, site_check sạch, `qa.py --strict` 0 lỗi cứng). Invariant mới ở cuối `build/checks/bosses.js`: mỗi thẻ ở trang Bosses mang hình `BFIG` của Keeper, không có thì ảnh `BPORT`, không có nữa thì emblem; khung hình ở trang `arion`, `ender_dragon` (hình) và `warden` (ảnh chân dung) đúng loại: xanh; đỏ 14 lỗi khi đảo kỳ vọng của thẻ. Trang không được đổi: 8 route (`#g12 #i9 #act/3 #gear #changes #mechanics #build #side/Apollyon`) ở 1440 và 375 px, màn hình đầu giống từng điểm ảnh với bản build của `7bd304d` (`shot.js --diff`). Ảnh đã xem: Bosses 1440 và 375, trang Arion 1440, trang Sanghor 375, Curios 1440, trang chủ 1440. Chưa quan sát: vòng `idle` chạy khi chỉ vào thẻ và trên khung hình (chỉ thấy khung đầu qua ảnh tĩnh; `a11y_check` xác nhận nó tắt khi giảm chuyển động), nhấp nhô của Apollyon, bản tiếng Nga và tiếng Việt.
- **Phát hiện, chưa sửa**: ở ảnh chụp trang `#boss/arion` phần tiêu đề lớn phía trên dòng mô tả để trống; ảnh của bản build trước cũng vậy (hai bản giống từng điểm ảnh ở đợt 3 và 4), tôi chưa tìm hiểu là do thời điểm chụp hay do trang. Các mục chưa sửa của những đợt trước giữ nguyên (51 selector `.hero` chết trong `v5.css`; tên Keeper tiếng Nga dài; Changes chưa có mục về diện mạo mới).
- **Open**: chủ wiki quyết có nhúng phông không và khi nào đưa nhánh vào `main`. Các mục open của đợt multilingual giữ nguyên.

## 2026-11-11: diện mạo mới, đợt 6: giá kệ trang chủ, nhóm con ở Equipment, curio đúng class
- **Bối cảnh**: chủ wiki gửi ảnh phần kệ của trang chủ và nêu 3 điểm: (1) phần này còn xấu (lỗi hiệu ứng, sắp xếp, bố cục); (2) Equipment phân loại chi tiết hơn (súng riêng, summon Goety hay Summonity…) và nêu đề xuất; (3) curio cho mỗi class phải đúng tác dụng của class đó, không phải relic chung chung. Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 13.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, chưa vào `main`):
  1. Trang chủ: tắt `glint` trong khay (quầng tím nhòe là hiệu ứng này bị kéo giãn theo ô 48 px); bốn kệ 2×2 thành một giá `.rack`, mỗi kệ một hàng (tiêu đề và mô tả bên trái, 18 ô bên phải, `SHELFN`), ô tối có vạch màu độ hiếm ở chân, nhãn Act dưới ô; hàng Equipment thêm bốn nút playstyle.
  2. Equipment: nhóm con dưới các playstyle (`GSUB`, `gSubOf` trong `gear.js`): Ranged → Bows / Crossbows / Guns / Thrown and other (súng nhận theo tên vì không mod nào có lớp súng chung; nỏ và cung theo lớp vật phẩm; hai ngoại lệ ghi rõ trong `GSUBX`: Galeforce là cung, Blowgun không phải súng); Summon → Summonity / Goety theo mod. Nhóm con chỉ lọc danh sách, hạng S–D giữ nguyên của cả playstyle. Địa chỉ `#gear/<act>/<role>/w/<nhóm>`; đổi Act giữ nhóm, đổi playstyle thì bỏ.
  3. Curios của Equipment: mặc định chỉ hiện curio làm tăng chính đầu ra của playstyle từ 2% trở lên (`gOwn`: `GOFF[r]` trên các thuộc tính đo được của curio; `GOWN=.02`); phần còn lại (giáp, máu, né…) ở nút "Survival, any playstyle". Không đổi `gCurioScore` hay `gTiers`, nên hạng Power của trang Curios không đổi (build in "curio_tiers … unchanged").
  4. Sáu nhãn mới có bản dịch ở cả 4 ngôn ngữ (`merge.py --pairs`, miền `ui`): Bows, Crossbows, Guns, Thrown and other, For {role}, Survival, any playstyle.
- **Số đo từ bản build** (Act XII): Ranged 114 món được xếp hạng = Bows 60 + Crossbows 3 + Guns 27 + Thrown and other 24; toàn bộ vũ khí tầm xa không ẩn: 77 cung, 7 nỏ, 34 súng, 26 ném/khác. Summon: Summonity 19, Goety 4, ngoài nhóm 1 (The Blood Staff). Curio riêng class trên tổng được xếp hạng: Melee 44/75, Ranged 12/59, Mage 50/60, Summon 17/32. Trước thay đổi, sáu món đứng đầu danh sách của cả bốn class là cùng sáu relic phòng thủ (Etherium Core, Dimensional Will, Halo of The-End, Soul Lantern of Illusion, Ankle Monitor, Nano Machines).
- **Kiểm**: `bash build/check.sh` exit 0 trên cây cuối, xanh ngay lần chạy đầu (invariants 0 broken, style sạch, a11y 0 broken, site_check sạch, `qa.py --strict` 0 lỗi cứng; build không báo chuỗi nào thiếu bản dịch). Invariant mới ở cuối `build/checks/gear.js` (equip-groups): mọi vũ khí tầm xa thuộc đúng một trong bốn nhóm; Railgun là súng, Blowgun và Gungnir không phải, Crossbow là nỏ, Bow là cung; vũ khí summon đúng nhóm theo mod; trang Guns chỉ hiện súng, mỗi món dưới đúng hạng của cả playstyle, và số trên các nút cộng lại bằng "All kinds"; hai góc nhìn curio của Mage chia đủ và đúng phía: xanh; đỏ 1 lỗi khi đổi kỳ vọng thành "Bow là nỏ". Trang không được đổi: 9 route (`#g12 #i9 #act/3 #home #bosses #changes #mechanics #build #boss/arion`) ở 1440 và 375 px, màn hình đầu giống từng điểm ảnh với bản build của `219ced1` (`shot.js --diff`). Ảnh đã xem: giá kệ trang chủ ở 1440 và 375 px (không cuộn ngang: 375/375), Equipment `#gear/12/RA/w/gun` và `#gear/12/MA/c` ở 1440, `#gear/12/RA/w` ở 375 (375/375), `#gear/12/SU/c` tiếng Việt (nhãn mới hiện đúng: "Cho Triệu hồi", "Sống sót, mọi lối chơi"). Chưa xem: bản tiếng Nga, Bồ, Tây Ban Nha của các nhãn mới (chỉ có `qa.py` và build xác nhận có bản dịch).
- **Phát hiện, chưa sửa**:
  1. Mage và Melee chưa có nhóm con. Mage nên chia theo hệ phép (cần đọc thuộc tính phép vũ khí cộng); Melee theo dáng vũ khí (cần lớp vật phẩm, phân theo tên sẽ sai).
  2. Trong danh sách curio riêng class, thứ tự và hạng vẫn theo tổng điểm (đầu ra × sống sót), nên một curio tăng 2% phép kèm nhiều giáp vẫn có thể đứng cao. Xếp theo riêng mức tăng đầu ra là một thay đổi nữa, cần chủ wiki chọn.
  3. "Blaster" (macabre) được xếp vào Guns theo tên dù lớp của nó là kiếm; tôi chưa kiểm trong game nó bắn hay chém.
  4. Các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki chọn các đề xuất ở mục 13.4 của plan; đưa nhánh vào `main` khi chủ wiki đồng ý. Các mục open của đợt multilingual giữ nguyên.

## 2026-11-11: diện mạo mới, đợt 7: nhóm con cho Melee, Mage, Summon và khay curio riêng class xếp theo mức tăng đầu ra
- **Bối cảnh**: sau đợt 6 tôi nêu bốn đề xuất (Mage theo trường phái, Melee theo dáng, Summonity chia Whips và Staffs, xếp curio riêng class theo đúng mức tăng đầu ra); chủ wiki trả lời "làm hết các đề xuất". Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 14.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, chưa vào `main`; làm trực tiếp, không dùng agent):
  1. `gSubOf(g, r)` trả về danh sách nhóm (một vũ khí có thể thuộc nhiều nhóm). Melee: 9 nhóm theo dáng, đọc từ trong tên rồi tới lớp vật phẩm (`GMEL`, `GMELC`). Mage: `Any school`, 11 trường phái (đọc từ `*_spell_power`), Goety, Ars Nouveau, Other. Summon: Summonity, Goety, Whips, Staffs and other. Ranged giữ như đợt 6.
  2. Khay curio của Equipment, nhóm "For {role}": pool riêng `"o"` (`gPool`, `gCurioGain`), xếp và chia hạng theo mức tăng đầu ra của playstyle (≥ `GOWN` = 2%). `gCurioScore`, pool `"c"` và hạng Power không đổi; nhóm "Survival, any playstyle" xếp như cũ.
  3. Câu giải thích ở chân trang đổi theo nhóm đang xem (khay riêng class nói nó xếp theo cái gì); thêm một dòng "Groups" vào "How the tiers are worked out". 14 chuỗi mới ở 4 ngôn ngữ (`merge.py --pairs`, miền `ui`).
- **Số đo từ bản build** (Act XII; số này là đo, không phải dự đoán): Melee 285 món = Swords 191 + Greatswords 8 + Axes 20 + Spears and polearms 8 + Daggers and knives 23 + Scythes 10 + Hammers and maces 6 + Staffs and wands 6 + Other 13. Mage 58 món: Any school 4, Fire 10, Ice 2, Lightning 6, Ender 10, Eldritch 8, Holy 4, Nature 6, Blood 2, Evocation 2, Aqua 3, Goety 1, Ars Nouveau 1, Other 9; 10 món thuộc hai trường phái. Summon 22 món: Summonity 17, Goety 4, Whips 7, Staffs and other 15. Không món nào ngoài nhóm. Curio riêng class: Melee 51 (đợt 6: 44), Ranged 14 (12), Mage 50 (50), Summon 21 (17); đầu danh sách chỉ đổi ở Melee (Divine Immolation +110% lên đầu).
- **Kiểm**: `bash build/check.sh` exit 0 trên cây cuối, xanh ngay lần chạy đầu (invariants 0 broken, style sạch, a11y 0 broken, site_check sạch, `qa.py --strict` 0 lỗi cứng, `refs.py check` 0, build không báo chuỗi nào thiếu bản dịch; `curio_tiers: 249 … unchanged`). Invariant `equip-groups` ở cuối `build/checks/gear.js` viết lại cho cách chia mới: mỗi vũ khí đã xếp hạng nằm trong ít nhất một nhóm hợp lệ của playstyle; Melee và Ranged chia đúng một nhóm mỗi món; 25 vị trí đã biết (Railgun là súng, Blowgun và Gungnir không, Claymore là kiếm hai tay, Pyrium Staff là Fire, Soul Whip vừa Summonity vừa Whips…); mọi nhóm có món nào ở Act XII thì trang của nó chỉ hiện món thuộc nhóm và mỗi món dưới đúng hạng của cả playstyle; số trên nút hợp lệ (Melee, Ranged cộng đủ); khay riêng class đúng điều kiện ≥ 2%, xếp giảm dần, không lẫn sang khay kia, trang hiện đúng thứ tự: xanh. Đỏ khi đảo cố ý từng kỳ vọng: "Claymore là sword" (1 lỗi), thứ tự mức tăng ngược (4 lỗi), "nhóm không chứa món" (440 lỗi). Trang không được đổi: 10 route (`#g12 #i9 #act/3 #home #bosses #changes #mechanics #build #boss/arion #`) ở 1440 và 375 px, màn hình đầu giống từng điểm ảnh với bản build của `5c94b3f` (`shot.js --diff`). Ảnh đã xem: Equipment `#gear/12/ME/w/dagger`, `#gear/12/MA/w/fire`, `#gear/12/ME/c` ở 1440; `#gear/12/MA/w` ở 1440 tiếng Nga; hàng nhóm của Mage, Melee, Summon ở 375 px (không cuộn ngang: 375/375 cả ba). Chưa xem: trang `#gear/12/SU/w/whip` (chụp nhưng chưa mở), bản vi, pt, es của các nhóm mới (chỉ có build và `qa.py` xác nhận có bản dịch), các Act khác ngoài XII.
- **Phát hiện, chưa sửa**:
  1. Ở tiếng Nga "Evocation" (trường phái Mage) và "Summon" (playstyle) cùng được dịch là "Призыв" (bản dịch có sẵn trong kho dịch, tôi không đổi vì không có nguồn để đối chiếu); hai nút nằm ở hai hàng khác nhau nhưng đọc dễ lẫn.
  2. Nhóm theo tên có thể sai ở vài tên lạ: các vũ khí của mod Cataclysm (The Annihilator, The Immolator, Infernal Forge, Void Forge…) nằm ở Other vì tên không nói dáng, còn tôi không chắc dáng thật của chúng; "Trembling Slammer" cũng vậy.
  3. Nút Geo hiện 0 món ở Act XII nên bị ẩn; Goety chỉ còn 1 món vì phần lớn trượng Goety nằm dưới ngưỡng hạng (dưới 25% món thứ năm) và không được xếp hạng.
  4. 10 món của Mage và 21 trong 22 món của Summon nằm ở nhiều nhóm nên số trên các nút không cộng lại bằng "All kinds" (Melee và Ranged thì cộng đủ, và được kiểm).
  5. Các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki chọn tiếp trong mục 14.6 của plan nếu muốn; đưa nhánh vào `main` khi chủ wiki đồng ý. Các mục open của đợt multilingual giữ nguyên.

## 2026-11-12: nhánh `claude/amazing-wozniak-jflbuy` vào `main` (`64e0a55`), site đã chạy bản mới
- Chủ wiki bảo "merge lên main". `main` đang ở `8c0a917`, là tổ tiên trực tiếp của nhánh, nên đây là fast-forward 7 commit (`4d27957` … `64e0a55`): không có merge commit, không ghi đè lịch sử.
- **Kiểm sau khi đẩy**: workflow `site` run #14 (commit `64e0a55`) `success`, 5 phút 26 giây. `/build.txt` trên site ghi `64e0a55d766f914910270e711cd92e35145a458c 2026-11-12T00:55:18Z`. Các script đang chạy trên site chứa mã mới (`gCurioGain` ở `gear.js`, `ENDB` ở `app.js`). Mở trang thật bằng trình duyệt: trang chủ 13 bậc và 13 hình boss; `#gear/12/MA/w` có nhóm "All kinds 58 | Any school 4 | Fire 10 | Ice 2 | Lightning 6 | Ender 10 …"; `#changes` có 8 chip; 0 lỗi script, 0 request lỗi.
- Các dòng "chưa vào `main`" trong các mục ngày 2026-11-11 (đợt 1 đến 7) đúng vào lúc viết; từ nay không còn đúng.
- **Hai việc không làm khi merge** (nói rõ để khỏi hiểu nhầm là đã làm):
  1. Quy tắc "Review before merge" của `CLAUDE.md` cho việc kiến trúc: tôi không chạy `/code-review` riêng trên nhánh trước khi vào `main` (nó khởi động nhiều agent, trái với yêu cầu không dùng agent nếu chủ wiki không bảo). Có `bash build/check.sh` xanh ở mỗi đợt, nhưng đó là kiểm tra tự động, không thay cho một người đọc lại mã.
  2. Mục trên trang Changes nói về diện mạo mới: `build/checks/text.js` buộc ngày "Last checked" ở chân trang không cũ hơn mục Changes mới nhất. Thêm mục ngày 12/11 nghĩa là phải đổi "Last checked 31 Oct 2026", tức khẳng định dữ liệu được kiểm lại, mà tôi chưa kiểm lại. Chờ chủ wiki quyết (và cần dịch 4 ngôn ngữ).
- **Open**: mục Changes về diện mạo mới (trên); `/code-review` nếu chủ wiki muốn; các ý nhỏ ở `docs/plans/2026-11-11-the-climb.md` mục 14.6; các mục chưa sửa của những đợt trước giữ nguyên (51 selector `.hero` chết trong `v5.css`; tên Keeper tiếng Nga dài; "Evocation" và "Summon" cùng là "Призыв" ở tiếng Nga). Các mục open của đợt multilingual giữ nguyên.

## 2026-11-12: diện mạo mới, đợt 8: hình boss ở trang chủ nhìn thẳng, đứng giữa bậc, hết đè
- **Bối cảnh**: chủ wiki: "các model boss trang chính còn đè lên nhau, ý tưởng tốt nhưng chưa thật sự đẹp, còn lệch nhau, tìm hướng"; kèm dặn không thêm mục vào tab Changes cho tới khi chủ wiki nói "cập nhật Changes" (đã giữ: đợt này không đụng `changesPage` hay dữ liệu Changes). Chi tiết và số đo: `docs/plans/2026-11-11-the-climb.md` mục 15.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, commit `683716d`, chưa vào `main`; làm trực tiếp, không dùng agent):
  1. `figure()` (`pack_audit/boss_portraits.html`): tâm ngang là tâm thân (cột chia điểm ảnh của thân thành hai nửa bằng nhau), đáy khung là mặt đất (hàng của gốc thực thể) thay cho điểm ảnh thấp nhất; có thêm tùy chọn `fly` cho Ender Dragon (không có mặt đất).
  2. `boss_portraits.js --figs`: mọi Keeper nhìn thẳng (`YAW = 0`, trước 30°); rồng có góc riêng (`yaw 210`), thu hẹp tối đa 350 px nguồn; `boss_figs.json` và `boss_walks.json` tạo lại (1,04 MB và 1,27 MB).
  3. `style.game.css`: rồng bay cao hơn một nấc (`--s8`, nhấp nhô thêm `--s2`). `checks/climb.js`: thân hình (trừ rồng) lệch tâm bậc ≤ 6 px và thân hai hình liền kề không đè nhau.
- **Số đo từ bản build** (1440 px, bậc 111 px; `ov1.js`, không nằm trong repo): tâm thân lệch tâm bậc ≤ 3 px (trước tới 26); thân đè nhau 0 cặp (trước 2); khung đè 4 cặp trong 12, mỗi cặp 2–6 px, riêng rồng 24 px (trước 7 cặp, tới 156 px). Hình thường đứng cách mặt bậc đều 6 px. Ảnh đã xem: trang chủ 1440 và 1920 (mặc định), chỉ vào bậc III và bậc VIII (phóng to), dải bậc thang 375 px ở hai vị trí cuộn, và dải hình của rồng phóng 3 lần.
- **Kiểm**: `node build/check.js` xanh (invariants 0 broken, page text 0 problems, script errors 0), chạy sau khi build lần cuối. Invariant mới thử đỏ bằng cách siết ngưỡng (6 lỗi), rồi trả lại, xanh. **Chưa chạy** `bash build/check.sh` đầy đủ (thêm style_check, a11y_check, site check): bắt buộc trước khi đẩy vào `main`.
- **Một lỗi của chính tôi trong lúc làm**: lần đầu tôi đặt `fly` và `yaw` riêng của rồng nhưng không truyền chúng vào lời gọi vẽ, nên rồng bị cắt ở mặt đất và vẫn nhìn từ phía sau; thấy ở ảnh dải hình (cánh bị cụt), sửa trước khi commit.
- **Phát hiện, chưa sửa**: (1) hình nhìn thẳng phẳng hơn hình xéo (đổi lấy hàng đều, hết đè); chủ wiki cần xem lại bằng mắt. (2) Bậc Elvenite Paladin ghi "Dragon" thay vì số La Mã (nhãn của Act, có từ trước đợt này; tôi chưa tìm hiểu). (3) Chuyển động (idle, walk, rồng bay) chỉ thấy qua ảnh tĩnh. (4) Các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki duyệt hình mới trước khi đưa vào `main`; khi đó chạy `bash build/check.sh`, đẩy, và xác nhận run `site` xanh; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 9: hình boss ở trang chủ vẽ ở texel nguyên, ánh hoàng hôn, viền (thay cho "nhìn thẳng" của đợt 8)
- **Bối cảnh**: sau đợt 8 chủ wiki nói boss vẫn rất xấu, xin hướng; tôi dựng bảng so sánh bốn cách vẽ (ngoài repo) và chủ wiki chọn "hàng 4" (ánh hoàng hôn, xoay 14°, viền). Đợt này **thay** quyết định "mọi Keeper nhìn thẳng (`YAW = 0`)" ở mục đợt 8 bằng góc 14° (thẳng hơn với boss có vũ khí thò ra); các số đo đè và lệch tâm của đợt 8 đã đo lại ở dưới. Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 16. Phần "hoàng hôn" (bậc đá, chân trang) tôi đã đưa hai hướng mockup ở tin nhắn trước; chủ wiki chưa chọn, chưa làm.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, commit `2fc6acc`, chưa vào `main`; trực tiếp, không dùng agent):
  1. `boss_portraits.html`: `figure()` có `texel`, `lit: 'sun'`, `outline`, `frames` theo vòng; `still()` có viền. `boss_portraits.js --figs`: chọn texel chẵn, chọn góc theo độ thò ra của vũ khí, rồng cỡ theo bề ngang. `boss_figs.json` và `boss_walks.json` tạo lại.
  2. `style.game.css`: `image-rendering: pixelated` cho `.pk`, bỏ bóng đổ lệch, thêm bóng tiếp đất. `build/README.md`: dòng `boss_figs.json` viết lại. `checks/climb.js`: hai invariant mới.
- **Số đo từ bản build** (1440 px): thân đè nhau 0 cặp; tâm thân lệch tối đa 5 px; khung đè 4 trong 12 cặp (15 px và 40 px là lớn nhất, đều phần trong suốt); `boss_figs.json` 1,00 MB (trước 1,04), `boss_walks.json` 1,46 MB (trước 1,27). Ảnh đã xem: trang chủ 1440 (mặc định) và 1920, chỉ vào bậc III (Arion), cắt hai nửa dải hình ở 2×, trang Bosses 1440, trang `#boss/arion` 1440. Sau khi viết dòng này tôi xem thêm: dải bậc thang ở 375 px (đoạn Dragon đến Sanghor; hình đứng đúng bậc, không đè) và `#boss/sanghor` 1440 (khung hình có viền, sắc nét; tiêu đề h1 trống trong ảnh chụp sớm là lỗi chụp đã ghi từ trước, tiêu đề hiện dần). **Chưa xem**: `#bosses` 375 (có chụp, chưa mở), tiếng Nga và tiếng Việt.
- **Kiểm**: `node build/check.js` xanh (invariants 0 broken, page text 0 problems, script errors 0), chạy sau khi build lần cuối. Hai invariant mới thử đỏ bằng cách đổi kỳ vọng (11 lỗi mỗi cái), rồi trả lại, xanh. **Chưa chạy** `bash build/check.sh` đầy đủ: bắt buộc trước khi đẩy vào `main`.
- **Một lỗi của tôi trong lúc làm**: lần đầu tôi tạo một tệp tạm `poses.js` trong thư mục repo (lỡ lệnh `cat >` chạy trước khi `cd`); tôi chuyển nó ra ngoài trước khi commit, `git status` sạch.
- **Phát hiện, chưa sửa**: (1) tay Iron Colossus và Nyxaris hơi ngả hồng do skin sáng, màu ánh sáng cần chủ wiki duyệt; (2) Discord và Sanghor vẫn lạ vì model; (3) cỡ texel giữa các boss khác nhau (2 đến 4 px trên màn hình); (4) bậc Elvenite Paladin ghi "Dragon" thay vì số La Mã (có từ trước); (5) các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki duyệt hình mới và chọn hướng cho phần hoàng hôn (hướng 1 hay 2); rồi `bash build/check.sh`, đưa vào `main`, xác nhận run `site` xanh; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 10: cột bậc thang là khối đá, bỏ dải mờ ở chân, rồng và Apollyon làm lại
- **Bối cảnh**: chủ wiki: rồng và Apollyon còn khá xấu; ý tưởng tốt, chỉnh layout hay cột cho đẹp và wow hơn; bỏ hẳn phần mờ ở chân trang (tôi hiểu là dải mờ ở đáy phần hoàng hôn). Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 17.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, commit `4a3ac93`, chưa vào `main`; trực tiếp, không dùng agent):
  1. Rồng: góc nhìn mới (`yaw -30, pitch 20`), 12 khung. Apollyon: `still()` bỏ vạch lạ trên mũ, nâng phần đen, viền sáng phía mặt trời, viền tối, tối chân, vẽ gấp đôi, `pixelated`. `boss_figs.json` tạo lại (1,19 MB).
  2. `style.game.css`: bậc = mặt trên sáng + đường cắt cứng + thân tối, mép trên mang màu Act; dải mờ 56 px ở đáy phần hoàng hôn thay bằng mặt đất đá cứng cao 40 px.
  3. `checks/climb.js`: ảnh tĩnh của boss cuối cũng phải `pixelated` (trước: không được).
- **Số đo từ bản build** (1440 px): thân đè nhau 0 cặp; khung đè 5/12 cặp (phần trong suốt); chân mọi hình cách mặt bậc 6 px. Ảnh đã xem: trang chủ 1440 và 1920, chỉ vào bậc VIII, ba bậc cuối ở 375 px, Apollyon cắt 3 lần. Chưa xem: `#bosses`, trang Keeper, tiếng Nga và tiếng Việt sau đợt này.
- **Kiểm**: `bash build/check.sh` đầy đủ **xanh** (patches idempotent và build lặp lại được, curio_tiers unchanged, qa 0 hard findings, invariants 0 broken, page text 0 problems, style, a11y và timing 0 broken, site_check 0 missing files và 0 script errors), chạy trên đúng bản đã commit.
- **Lỗi của tôi trong lúc làm**: (1) Apollyon bị nhỏ một nửa và lơ lửng do `ux.js` ép tỉ lệ nguyên cho ảnh `pixelated` ≤ 256 px (xem plan mục 17.2); thấy ở ảnh chụp, tìm bằng đo kích thước thật của phần tử, sửa trước khi commit. (2) Lệnh Python sửa CSS đầu tiên hỏng giữa chừng vì một chuỗi trùng hai chỗ; lệnh chạy theo kiểu "tất cả hoặc không", nên không có thay đổi dở.
- **Phát hiện, chưa sửa**: (1) tôi bỏ vài điểm ảnh của model Apollyon (mặt phẳng mỏng nhìn nghiêng): nếu chủ wiki muốn giữ thì cần dựng lại từ jar của mod; (2) các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki duyệt; ba mục còn lại của "hướng 2" (hạ thấp hoàng hôn, rương Act cạnh thẻ Keeper, gập credit chân trang) chờ chọn; đưa vào `main` khi chủ wiki nói; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 11 và 12: cột nhỏ có khoảng trời, bầu trời pixel art, cột không đen, tư thế boss
- **Bối cảnh**: chủ wiki (đợt 11) muốn các cột tách xa nhau cho trời thoáng, boss và cột nhỏ lại, trỏ chuột lên thì to ra mức ban đầu; (đợt 12) bỏ phần mờ đen của cột, nâng art bầu trời, chọn pose và hướng đẹp hơn cho boss và căn với cột, và hỏi cách nâng art cho cột. Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 18.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, commit `6246784` và `cbd891b`, chưa vào `main`; trực tiếp, không dùng agent):
  1. `style.game.css` và `app.js`: `--rest` .66 cho bậc và hình Keeper, lề giữa các cột, trỏ chuột `--r: 1`; bỏ lớp tối của cột.
  2. `app.js`: `skyArt` (vẽ trời và đất, mây) và `skyPaint` (hai canvas `.dart0` và `.dart1`, nhớ theo cỡ); `style.game.css`: canvas, mây có sprite, bỏ đồi `clip-path`.
  3. `boss_portraits.js`: `YAWS`, `PROT` mới; `boss_figs.json` và `boss_walks.json` tạo lại.
  4. `checks/climb.js`: một invariant mới (bậc nhỏ, hình nhỏ khi nghỉ).
- **Số đo từ bản build**: ở 1440 px mỗi bậc chiếm 66% ô, hình vẽ ở 0,62 cỡ gốc; sơn bầu trời 60 ms ở 1488×836; dữ liệu hình 1,28 MB và 1,63 MB. Ảnh đã xem: trang chủ 1440 (mặc định, cắt 2× hai nửa dải hình) và 1920, chỉ vào bậc III (Arion) và bậc VI (rồng), dải bậc thang 375 px (đoạn giữa), bầu trời dựng riêng ngoài trang trước khi đưa vào. Sau khi viết dòng này tôi xem thêm trang chủ 1920 (ổn) và 375 px (không tràn ngang; nhưng hero cao ~1500 px nên lâu đài và đảo nổi, đặt theo tỉ lệ chiều cao, nằm giữa phần chữ: một đảo nổi nằm sau đoạn mô tả "Pick an Act…", đọc vẫn được). **Chưa xem**: `#bosses`, trang Keeper, tiếng Nga và tiếng Việt; chuyển động của mây, chim và việc to ra khi trỏ chuột.
- **Kiểm**: `bash build/check.sh` đầy đủ **xanh** cho cả hai commit, mỗi lần chạy trên đúng bản đã commit (patches idempotent, curio_tiers unchanged, qa 0 hard findings, invariants 0 broken, page text 0 problems, style, a11y và timing 0 broken, site_check 0 missing files và 0 script errors). Invariant mới thử đỏ hai lần (13 lỗi mỗi lần) rồi xanh.
- **Lỗi của tôi trong lúc làm**: (1) bậc mở lúc đầu còn to và hoạt ảnh `figPop` bắt đầu từ cỡ cũ (xem plan 18.2); (2) một lệnh chạy nền ghép `&&` làm cả chuỗi chạy nền nên ảnh chụp ra chậm và tôi đọc nhầm là thiếu tệp; không ảnh hưởng mã.
- **Phát hiện, chưa sửa**: (0) trên điện thoại cảnh núi, lâu đài, đảo đặt theo tỉ lệ chiều cao của hero nên nằm giữa phần chữ; nên neo cảnh vào đáy hero (cao tối đa khoảng 880 px). (1) phần hạ thấp hoàng hôn, rương Act cạnh thẻ Keeper, gập credit chân trang chưa làm; (2) art cho cột chờ chủ wiki chọn; (3) bậc Elvenite Paladin ghi "Dragon" thay vì số La Mã (có từ trước); (4) các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki duyệt ảnh và chọn hướng art cho cột; đưa vào `main` khi chủ wiki nói; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 13: cột xây bằng gạch, rồng đậu trên cột, bầu trời hài hoà với cột và boss
- **Bối cảnh**: chủ wiki bảo bắt đầu nâng cấp cột (theo ba hướng tôi đề xuất), nâng tiếp bầu trời cho hài hoà với cột và boss, chỉnh boss cho hài hoà với cột, và nói Ender Dragon khá kì lạ. Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 19.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, commit `165927c` và `0c6bc58`, chưa vào `main`; trực tiếp, không dùng agent): `app.js` (`colFx`, `skyArt`, `skyPaint`: lâu đài, sương, đất neo đáy, bộ nhớ đệm bằng `ImageData`); `style.game.css` (cột: gạch, dải màu Act, ánh sáng chung, điểm sáng, viền, hạt `--u`; nền đất tím; bóng Keeper; `.perch`); `boss_portraits.html` và `.js` (`perch`: đặt chân từng khung, rồng nhìn thẳng); `checks/climb.js` (cột, bầu trời, rồng); `boss_figs.json` tạo lại (rồng 1 bản ghi).
- **Kiểm**: `bash build/check.sh` đầy đủ **xanh** trên `0c6bc58` (lượt đầu trên `165927c` đỏ, xem plan 19.5). Chi tiết số đo và ảnh đã xem ở plan 19.6.
- **Lỗi của tôi trong lúc làm**: hai lỗi ở plan 19.5 (canvas bộ nhớ đệm rỗng trong `check.js`; commit chứa bản thử đỏ). Thêm: lần đầu tôi mã hóa ô SVG với dấu nháy kép không thoát, làm hỏng khai báo `background` (cột mất gạch); thấy ở ảnh chụp (cột không có đường gạch), sửa bằng cách mã hóa lại.
- **Phát hiện, chưa sửa**: (1) Keeper còn tối hơn cột; (2) hướng "dải rune" cho cột; (3) phần hạ thấp hoàng hôn, rương Act cạnh thẻ Keeper, gập credit chân trang; (4) chưa rõ vì sao canvas bộ nhớ đệm trở về rỗng trong `check.js`; (5) bậc Elvenite Paladin ghi "Dragon" thay vì số La Mã (có từ trước); (6) các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki duyệt ảnh; đưa vào `main` khi chủ wiki nói; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 14: art hoàng hôn, lâu đài về mỏm đá bên phải, mặt trời tròn, trăng và mây cao
- **Bối cảnh**: chủ wiki: "nâng cấp art hoàng hôn, lâu đài nằm giữa khá vô lý". Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 20.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, commit `efb3528`, chưa vào `main`; trực tiếp, không dùng agent): `app.js` (`skyArt`: mặt trời tròn vẽ pixel, trăng, mây cao, dãy núi xa thứ tư, mỏm đá bên phải với lâu đài, đảo nổi dời chỗ; `skyPaint`: biến `--sunb`); `style.game.css` (`.dsun` chỉ giữ tia quay, bỏ quầng nhấp nháy `sunHalo` và luật `bottom: 300px` của điện thoại).
- **Kiểm**: `bash build/check.sh` đầy đủ **xanh** trên `efb3528`; chi tiết ở plan 20.4. Không thêm invariant mới (plan 20.5a).
- **Lỗi của tôi trong lúc làm**: lần đầu viết lại `skyArt` bằng một lệnh Python tìm chuỗi theo thụt lề sai (hai khoảng trắng thay vì một), lệnh báo lỗi trước khi ghi nên không có thay đổi dở; làm lại với thụt lề đúng. Lần đầu mặt trời nằm sai chỗ (đĩa vẽ cao hơn tia sáng CSS) vì tia vẫn đặt theo `bottom: 30%`: thấy ở ảnh chụp, sửa bằng biến `--sunb`.
- **Phát hiện, chưa sửa**: (1) mỏm đá ở 1920 hơi như khối chữ nhật; (2) trên điện thoại mặt trời bị núi che gần hết; (3) rương Act cạnh thẻ Keeper, gập credit chân trang, dải rune, độ sáng Keeper so với cột; (4) bậc Elvenite Paladin ghi "Dragon" thay vì số La Mã (có từ trước); (5) các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki duyệt ảnh; đưa vào `main` khi chủ wiki nói; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 15: sửa mỏm đá lâu đài (một lỗi vẽ thật), mặt trời trên điện thoại, vệt sáng ở dải cột
- **Bối cảnh**: chủ wiki: "tiếp tục nâng cấp". Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 21.
- **Đã làm** (nhánh `claude/amazing-wozniak-jflbuy`, commit `6127517`, chưa vào `main`; trực tiếp, không dùng agent): `app.js` (`skyArt`: dãy núi xa vẽ sau mỏm đá, đỉnh mỏm theo đỉnh dãy núi, sườn, ánh sáng, mỏm nhỏ; mặt trời đặt theo đỉnh dãy núi); `style.game.css` (vệt sáng `friezeRun`, tắt khi giảm chuyển động).
- **Kiểm**: `bash build/check.sh` đầy đủ **xanh** trên `6127517` (chi tiết ở plan 21.5). Không thêm invariant.
- **Lỗi của tôi trong lúc làm**: (1) mỏm đá ở bản `efb3528` có lỗi vẽ (hộp tối thẳng đứng dưới đỉnh dãy núi, plan 21.1) mà tôi đã gửi ảnh và nói "hơi giống khối chữ nhật vì mặt tối ở sườn phải": chẩn đoán sai, chỉ đúng sau khi cắt 2× ảnh và thấy cạnh thẳng đứng; (2) tôi chèn một chú thích `//` ở giữa một dòng `const ... , nz=noise(9)`, làm mất `nz`; thấy ở lượt chụp đầu ("nz is not defined" trong cả ba ảnh), sửa trước khi commit.
- **Phát hiện, chưa sửa**: (1) độ sáng Keeper so với cột; (2) rương Act cạnh thẻ Keeper, gập credit chân trang, dải rune; (3) bậc Elvenite Paladin ghi "Dragon" thay vì số La Mã (có từ trước); (4) các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki duyệt ảnh; đưa vào `main` khi chủ wiki nói; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: nhánh `claude/amazing-wozniak-jflbuy` vào `main` lần hai (`028bd27`), site đã chạy bản mới
- Chủ wiki bảo "merge". `main` đang ở `103f645`, là tổ tiên trực tiếp của nhánh, nên đây là fast-forward 18 commit (đợt 8 đến 15 của diện mạo mới: hình boss ở texel nguyên và ánh hoàng hôn, bậc thang nhỏ có khoảng trời, cột xây bằng gạch, rồng đậu trên cột, bầu trời pixel art, lâu đài trên mỏm đá). Không có merge commit, không ghi đè lịch sử.
- **Kiểm sau khi đẩy**: workflow `site` run #15 (commit `028bd27`) `success`. `/build.txt` trên site ghi `028bd27bb8b15ccc1cbda8cccaf5249de5b21f8f 2026-11-12T05:18:36Z`. Mở trang thật bằng trình duyệt: 13 bậc, 13 hình boss, rồng có `perch`, hàm `skyArt` có, canvas bầu trời rộng 372 điểm ảnh, 13 cột có gạch, 39 điểm sáng, không có lỗi script. Chưa xem ảnh trang thật bằng mắt (chỉ kiểm bằng mã).
- Mã đi vào `main` đã qua `bash build/check.sh` xanh ở commit `6127517` (commit cuối có đổi mã); hai commit sau đó chỉ đổi NOTES và plan.
- **Hai việc không làm khi merge** (nói rõ để khỏi hiểu nhầm là đã làm): (1) quy tắc "Review before merge" của `CLAUDE.md`: không chạy `/code-review` (nó chạy nhiều agent; chủ wiki dặn không dùng agent nếu không bảo); (2) mục Changes: chủ wiki dặn chưa cập nhật tới khi nói "cập nhật Changes", nên trang Changes chưa có mục nào về diện mạo mới.
- **Open**: mục Changes khi chủ wiki nói; độ sáng Keeper so với cột; rương Act cạnh thẻ Keeper; gập credit chân trang; `/code-review` nếu chủ wiki muốn; các mục chưa sửa của những đợt trước giữ nguyên.

## 2026-11-12: diện mạo mới, đợt 16: hết giật khi trỏ chuột, idle 24 khung, chữ và bố cục hero, các kệ, bố cục Equipment
- **Bối cảnh**: chủ wiki nêu bốn điểm (chữ và bố cục màn hình chính; boss khi trỏ chuột và lúc thở chưa mượt, lag; Must-Have, Mythic… còn xấu; tìm hướng cho bố cục Equipment), tôi nêu số đo và phạm vi, chủ wiki trả lời "làm hết, 24 khung, còn có cả bố cục". Chi tiết và mọi số đo: `docs/plans/2026-11-11-the-climb.md` mục 22. Làm trực tiếp, không dùng agent.
- **Đã làm** (nhánh `claude/fervent-volta-4697s9`, không phải `main`: site chưa chạy bản này): (1) `style.game.css`: lớp màu cột không blend và không nền `fixed`, vệt sáng dải cột không blend, vệt sáng bậc thang trượt bằng `translate` (trước: 36 đến 61 khung quá 33 ms khi trỏ chuột, sau: 1 đến 21, thường vài khung); (2) `boss_portraits.js` và `boss_figs.json`, `boss_walks.json`: idle 24 khung (rồng cũng 24), walk 16; (3) `app.js` và CSS: dòng thông tin thành chip, tiêu đề lettering như logo game, tấm nền cho đoạn mô tả (sửa một lỗi có từ trước: màu đoạn mô tả là xám chứ không phải kem), ô tìm và ba nút một hàng; (4) kệ trang chủ thành tủ trưng bày (tiêu đề có vạch màu, chip đếm, "See them all →", khay ô 64 px hàng đầy), kệ Equipment là lộ trình; (5) Equipment: banner thu còn 176 px từ 1181 px trở lên, điều khiển thành ba tầng; (6) `checks/climb.js` và `checks/gear.js`: invariant mới, thử đỏ từng cái (plan mục 22.7); `build/README.md`: số khung.
- **Giá phải trả của 24 khung, đo được**: dữ liệu hình 1,28 → 2,88 MB và 1,63 → 2,85 MB; bộ nhớ trình duyệt +127 MB; khung quá 33 ms lúc idle 3 đến 7 trên 235 (trước 0 đến 1). Chưa đo trên điện thoại hay GPU thật.
- **Kiểm**: `bash build/check.sh` lượt đầu đỏ (style 3 lỗi, a11y 2 lỗi, xem plan 22.9), lượt hai trên đúng cây đã sửa: exit 0. Trang không được đụng so với bản trước (`shot.js --diff`, 9 route ở 1440 và 375 px): `#build` giống từng điểm ảnh; các trang khác khác 0,1 đến 1,2% điểm ảnh, tôi mở một ảnh diff (`#g12`): chỉ là chữ tiêu đề đang hiện dần và hạt lấp lánh, không phải thay đổi thật (đã ghi từ trước). Ảnh đã xem: trang chủ 1440, 1920, 375, ru và vi ở 1440; kệ ở 1440, 375; Equipment ở 1440 (Weapons, Curios), 1024, 375.
- **Lỗi của tôi trong lúc làm**: (1) lệnh `awk` gom số đo hover đọc sai cột nên mất kết quả, phải đo lại; (2) lần đầu hero ở 375 px mất chữ vì `order` đẩy bậc thang lên đầu; (3) tiếng Nga làm ô tìm co còn 158 px vì cột `max-content` của lưới: đổi sang `.tact` (flex); (4) luật `!important` chung giấu vạch tiêu đề kệ và đè màu mô tả; (5) link "See them all" ban đầu trỏ `#slot/*?r=`, trang đó đã bỏ nên về `#home`, chỉ thấy khi bấm thử; (6) hai invariant mới lần đầu thử đỏ không bắt được (plan 22.7); (7) `check.sh` lượt đầu đỏ (plan 22.9).
- **Phát hiện, chưa sửa**: `#hq` (ô tìm hero) nhận 14 px và màu xám `#e0e0e0` từ luật chung thay vì 16 px kem như CSS của nó ghi (tôi không đổi vì chưa ai chê); các mục chưa sửa của những đợt trước giữ nguyên (độ sáng Keeper so với cột, rương Act cạnh thẻ Keeper, gập credit chân trang, dải rune, bậc Elvenite Paladin ghi "Dragon").
- **Open**: chủ wiki xem chuyển động thật (tôi chỉ có ảnh tĩnh) và duyệt giao diện; bộ nhớ và dữ liệu của 24 khung trên điện thoại (nếu nặng: hạ khung walk, hoặc lấy mẫu 1× cho idle); tiếng Bồ và Tây Ban Nha của hero chưa xem; đưa vào `main` khi chủ wiki nói (site chỉ triển khai từ `main`); mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 17: icon kệ nhỏ lại, sóng khi trỏ chuột, hết lag khi quét chuột, lớp animation cho cả wiki
- **Bối cảnh**: chủ wiki xem bản xem thử đợt 16 và nêu ba điểm (icon curio ở trang chính to quá; animation trang chủ vẫn lag, thêm hiệu ứng sóng khi trỏ chuột; thêm animation sạch và đẹp cho cả wiki). Chi tiết và mọi số đo: `docs/plans/2026-11-11-the-climb.md` mục 23. Làm trực tiếp, không dùng agent.
- **Đã làm** (nhánh `claude/fervent-volta-4697s9`, không phải `main`): (1) icon kệ 48 px, 18 cột như khay Act; (2) **nguyên nhân lag đã đo**: parallax ghi `--mx` và `--my` lên cả `.climb` nên mỗi lần chuột động, mọi nút bên dưới tính lại style (10,4 ms một lần, 2626 ms trong 4 giây quét chuột); nay ghi lên bầu trời; (3) sóng bằng lò xo trong `pathMapWire` (cỡ bậc theo khoảng cách tới chuột, bậc dưới chuột đầy cỡ, hai bên 0,55, bậc thứ hai 0,64), chỉ trên máy có chuột và không giảm chuyển động; (4) lớp animation `--mo-*`: trang chủ mở từng dòng, kệ và khối chính của Bosses, Mechanics, Changes hiện dần một lần mỗi lượt vào trang, ô rơi vào lần lượt và nhấc khi trỏ, nút Equipment nảy khi đổi, hero và ores tạm dừng khi không thấy; (5) `checks/climb.js` (sóng, icon kệ) và `checks/motion.js` mới, đã thử đỏ.
- **Số đo**: quét chuột 4 giây: 93 khung, trung bình 43 ms (trước) → 139 đến 152 khung, 26 đến 29 ms (sau), tính lại style 2626 → khoảng 1200 ms; máy cloud render bằng phần mềm, chưa đo GPU thật.
- **Kiểm**: `bash build/check.sh` xanh ngay lượt đầu trên cây đã sửa. Ảnh đã xem: kệ ở 1440, hai trạng thái sóng ở 1440 (chuột ở bậc VI và giữa VI, VII), hero ở 250 ms, kệ ở 160 ms sau khi cuộn tới. Giảm chuyển động và 375 px: đã thử bằng mã (không sóng, không tràn ngang), chưa xem ảnh.
- **Lỗi của tôi trong lúc làm**: lỗi cú pháp `-(x)**2` làm build đỏ với thông báo sai hướng; ngoặc của khối `watch()`; phép thử ngôn ngữ ban đầu sai hàm (plan mục 23.7).
- **Phát hiện, chưa sửa**: chi phí tính lại style mỗi phần tử cao bất thường (khoảng 34 µs) và `Layerize` 6 đến 11 ms mỗi lần, đều chưa giải thích được; invariant icon kệ không đỏ khi tiêm CSS từ ngoài (phép so sánh thì đã thử đỏ); các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki xem chuyển động thật trên bản xem thử và chỉnh độ gắt của sóng nếu cần; bộ nhớ và dữ liệu hình trên điện thoại; đưa vào `main` khi chủ wiki nói; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 18: kệ gọn lại, Apollyon hết lệch, nền hoàng hôn thêm mây, bảng so sánh render boss
- **Bối cảnh**: chủ wiki xem bản xem thử đợt 17 và nêu: nâng cấp nền hoàng hôn nữa; nâng cấp model boss và sửa Apollyon lệch; kệ Must-Have… còn xấu (icon quá to so với ô, chữ chia Act xấu và thừa), Equipment khá vô dụng. Ảnh chụp kèm lộ một lỗi của tôi: kệ Equipment đệm 12 ô trống. Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 24. Làm trực tiếp, không dùng agent.
- **Đã làm** (nhánh `claude/fervent-volta-4697s9`, không phải `main`): (1) kệ: ô 56 px, icon 32 px, bỏ nhãn Act, vừa số ô theo bề rộng (`shelfFit`), bỏ kệ Equipment; (2) Apollyon: lệch +15,1 px do luật `transform-origin` 88% (và 12%) của bậc cuối và bậc đầu, đã bỏ, invariant nay đo hình đã vẽ ở cả 13 bậc; (3) nền: mây khối pixel-art có ánh sáng theo dải, dãy núi xa, thông và sương ở dãy giữa, mặt trời lớn hơn, sao nhiều hơn; (4) bảng so sánh bốn hướng render boss gửi chủ wiki (chưa đổi code boss).
- **Kiểm**: `bash build/check.sh` xanh ngay lượt đầu. Thử đỏ: Apollyon (trả luật cũ: 13 px), tỉ lệ icon (ép 52 px: 3 lỗi). Ảnh đã xem như plan 24.6.
- **Lỗi của tôi trong lúc làm**: kệ Equipment đệm ô trống (đợt 17); mây làm lại hai lần trước khi đọc ra là mây.
- **Open**: chủ wiki chọn hàng 2, 3 hoặc 4 ở bảng boss (hoặc nói rõ "nâng cấp model" là gì khác); có muốn thẻ "gear cho Act của bạn" thay kệ Equipment không; xem nền và kệ trên bản xem thử; đưa vào `main` khi chủ wiki nói; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 19: hình boss nét hơn, nền gọn và đẹp hơn
- **Bối cảnh**: chủ wiki hỏi có cách nâng cấp boss nào "nét hơn" không, và muốn nền nâng cấp tiếp một cách toàn diện nhưng clean, không rối. Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 25. Làm trực tiếp, không dùng agent.
- **Đã làm** (nhánh `claude/fervent-volta-4697s9`, không phải `main`): (1) hình boss dùng làm mịn của trình duyệt thay cho lấy mẫu gần nhất (texel không nguyên ở 0,31 và 0,47 cỡ dải hình làm cạnh lởm chởm); đảo ngược lựa chọn "pixelated" của đợt 9, trả lại bằng một dòng CSS; (2) nền: bỏ vệt mây cao, vệt gió, hai mây trôi và một khối mây tĩnh; thêm quầng sáng dọc chân trời.
- **Kiểm**: `bash build/check.sh` xanh ngay lượt đầu; thử đỏ invariant `auto`. Ảnh đã xem: bảng so sánh A/B ở 125%, nền ở 1920, 1440, 375.
- **Open**: chủ wiki chọn giữ làm mịn hay trả về pixelated; chọn hàng boss (2, 3, 4) hoặc nói "nâng cấp model" là gì khác; thẻ "gear cho Act của bạn"; đưa vào `main` khi chủ wiki nói; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 20: boss theo hàng 3, nền mịn gấp đôi, lâu đài chi tiết
- **Bối cảnh**: chủ wiki bảo áp hàng 3 của bảng boss và tiếp tục nâng cấp nền (độ pixel, chi tiết lâu đài). Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 26. Làm trực tiếp, không dùng agent.
- **Đã làm** (nhánh `claude/fervent-volta-4697s9`, không phải `main`): (1) boss: `gradeCanvas` (màu theo hoàng hôn và đổ bóng mềm ở chân) áp lên mọi dải hình và ảnh Apollyon, `boss_figs.json` và `boss_walks.json` tạo lại (3,17 và 3,15 MB); (2) nền vẽ ở 2 px một điểm ảnh (`skyArt(w,h,2)`, hệ số K), cùng bố cục, gấp đôi chi tiết, thời gian vẽ giữ như cũ (58, 96, 37 ms) nhờ bỏ cấp phát theo từng điểm ảnh; (3) lâu đài vẽ lại: gạch xếp lớp, mái ngói, cổng vòm có song chắn và đuốc, cửa sổ vòm sáng, cờ hiệu, hai tháp bên; (4) invariant "nền vẽ ở 2 px".
- **Kiểm**: `bash build/check.sh` xanh ngay lượt đầu; thử đỏ invariant mới. Ảnh đã xem: nền ở 1920 (phóng 2×), 1440, 375; hàng boss ở 1440.
- **Phát hiện, chưa sửa**: ở màn 125% điểm ảnh 2 px thành 2,5 px thiết bị (không nguyên), chưa xem ảnh ở 125%; các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki xem lại nền và boss trên bản xem thử; thẻ "gear cho Act của bạn"; đưa vào `main` khi chủ wiki nói; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 21: nền: lâu đài liền núi, đảo bay tránh mây, mịn hơn, khói lâu đài
- **Bối cảnh**: chủ wiki chỉ hai chỗ vô lý (lâu đài vs núi, đảo bay vs mây) và muốn thêm chi tiết, mịn hơn. Chi tiết: `docs/plans/2026-11-11-the-climb.md` mục 27. Làm trực tiếp, không dùng agent.
- **Đã làm** (nhánh `claude/fervent-volta-4697s9`, không phải `main`): (1) mỏm đá tối dán lên núi bỏ đi; dãy núi xa tự nhô thành đỉnh cùng màu, có mặt đá, nền đá dưới lâu đài, đường uốn lượn, thông theo cụm, sương chân núi mờ dần; (2) đảo bay đặt vào chỗ trời trống (không đè khối mây, mặt trời, lâu đài, đảo khác, đất, và chữ của hero: `skyPaint` đo hộp chữ từ trang và đưa cho `skyArt`), đảo xa mờ dần về màu trời; (3) ba mây trôi chuyển xuống dải 56–59% để khỏi cắt qua khối mây; (4) dither Bayer 8×8, 48 dải màu, thêm hai dãy núi; (5) ống khói và khói (CSS); (6) `skyArt` trả thêm `layout`.
- **Kiểm**: `bash build/check.sh` xanh ngay lượt đầu. Invariant mới trong `build/checks/climb.js` (đảo không đè khối mây / chữ / lâu đài / mặt trời, mây trôi tránh khối mây, tường lâu đài có đá bên dưới, khói đúng trên ống khói) đều đã thử đỏ một lần; lần thử đỏ đầu của luật khói không đỏ (hộp lâu đài quá cao) nên đổi sang đo điểm ảnh. Ảnh đã xem: nền ở 1920 (phóng 2×), 1440, 375. Thời gian vẽ 69 / 119 / 90 ms (đợt 20: 56 / 120 / 42 ms).
- **Phát hiện, chưa sửa**: điện thoại 375 không còn đảo nào (chữ chiếm); chuyển động (khói, mây trôi) chưa thấy chạy; chưa xem ảnh ở 125%; các mục chưa sửa của những đợt trước giữ nguyên.
- **Open**: chủ wiki xem lại nền trên bản xem thử; thẻ "gear cho Act của bạn"; đưa vào `main` khi chủ wiki nói; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: diện mạo mới, đợt 22: sửa các chỗ vô lý của nền, thêm chi tiết
- **Bối cảnh**: chủ wiki bảo "tiếp tục nâng cấp cộng thêm sửa các chỗ vô lý" (không chỉ cụ thể). Tôi soi ảnh phóng 2× theo từng vùng và liệt kê; chi tiết ở `docs/plans/2026-11-11-the-climb.md` mục 28. Làm trực tiếp, không dùng agent.
- **Đã làm** (nhánh `claude/fervent-volta-4697s9`, không phải `main`): (1) viền sáng núi đúng hướng ngược sáng (mặt trời sau dãy núi xa, bên trái), các lớp núi tách nhau bằng màu thay vì đường viền, chân núi dither dưới một điểm ảnh; (2) đuốc ở cổng lâu đài không còn bị nhà giữ che (lỗi từ đợt 20); (3) mây né chữ trong suốt, lâu đài, mặt trời, mặt trăng; (4) chim bay dưới chân chữ; (5) sao mờ dần về phía chân trời; (6) mặt trời và mặt trăng tránh chữ trên màn thấp và máy tính bảng, tia nắng quay đúng tâm mặt trời; (7) chi tiết mới: đèn lâu đài nhấp nháy, sao băng, đá vỡ dưới đảo, khói dither.
- **Kiểm**: `bash build/check.sh` xanh ngay lượt đầu. 15 lần thử đỏ cho các invariant mới trong `build/checks/climb.js` (một lần thử viền sáng và một lần ép 45% cho mây trôi không đỏ ngay: đã sửa cách đo / đổi độ cao thử). Ảnh đã xem ở 1920, 1536, 1440, 1366, 1280, 768, 375. Thời gian vẽ 74 / 121 / 54 ms.
- **Phát hiện, chưa sửa**: cột Act sáng đều, chưa theo hướng mặt trời (bên trái); chuyển động (nhấp nháy, sao băng, khói, chim) chưa thấy chạy thật; điện thoại 375 không có đảo; chưa xem ở 125% và các ngôn ngữ khác.
- **Open**: chủ wiki xem lại nền trên bản xem thử; thẻ "gear cho Act của bạn"; đưa vào `main` khi chủ wiki nói; mục Changes khi chủ wiki nói "cập nhật Changes".

## 2026-11-12: kế hoạch nghiên cứu hiệu năng (chưa sửa mã)
- **Bối cảnh**: chủ wiki muốn kế hoạch tìm hiểu, nghiên cứu và tham khảo cách tăng hiệu năng toàn wiki mà không đổi phần nhìn. Kế hoạch: `docs/plans/2026-11-12-performance.md` (kiến trúc, nên chỉ có nghiên cứu trước; chờ chủ wiki duyệt rồi mới thực hiện).
- **Đã làm**: đo số gốc sơ bộ (một lượt mỗi hồ sơ, máy chủ cục bộ gzip, giả lập mạng và CPU bằng CDP, Chromium dựng hình bằng phần mềm của container), phân tích thành phần các tệp dữ liệu, đọc header thật của site đang chạy (`curl`: GitHub Pages chỉ gzip, `cache-control: max-age=600`). Không đổi tệp nguồn nào.
- **Phát hiện** (chi tiết và số ở mục 2 của kế hoạch): màn đầu đợi cả ba tệp dữ liệu (7,7 MB gzip) vì script `defer` chạy theo thứ tự; `wiki_data.js` của nhánh này nặng hơn bản đang live khoảng 1,3 MB gzip (dải hình Keeper 24 khung); LCP 8,6 s ở hồ sơ máy tính 10 Mbps và 45,9 s ở hồ sơ điện thoại 1,6 Mbps (sơ bộ, chưa lặp).
- **Cập nhật cùng ngày**: chủ wiki trả lời câu 1: laptop là chính. Đo thêm hồ sơ laptop 50 Mbps (một lượt): LCP 3,2 s ở CPU 1× và 4,0 s ở CPU 2×, long task dài nhất 381 và 704 ms; thời gian chia khoảng nửa mạng nửa CPU và phần CPU tăng khi CPU yếu hơn, nên kế hoạch đổi thứ tự ưu tiên (việc CPU của lần vẽ đầu và vẽ trước dữ liệu sau lên đầu; Service Worker và phông chữ xuống thấp) và đổi mục tiêu số. Thêm điều chưa biết: phần tử LCP có đợi `wiki_pics.js` không.
- **Cập nhật 2**: chủ wiki trả lời câu 2: chưa cần Service Worker; hướng A5 loại khỏi kế hoạch, mục tiêu "vào lại ≤ 1 s" bỏ.
- **Open**: chủ wiki trả lời câu 3, 4 ở mục 8 và nói "duyệt" thì mới bắt đầu bước 0; mọi số đo cần lặp 5 lượt trước khi dùng làm số gốc; các mục "chưa biết" ở mục 2.

## 2026-11-12: hiệu năng, bước 0–2 (công cụ đo, nghiên cứu, xếp hạng; chưa sửa `build/src`)
- **Bối cảnh**: chủ wiki duyệt kế hoạch (laptop là chính, chưa cần Service Worker, ảnh Keeper tách tệp và bản offline giữ nguyên là mặc định). Kết quả đầy đủ ở `docs/plans/2026-11-12-performance.md` mục 9.
- **Đã làm**: `build/perf.js --load` (máy chủ gzip + `max-age=600`, bốn hồ sơ, 5 lượt trung vị); số gốc; hồ sơ CPU, vết main thread, đếm số lần `skyArt` chạy, thử bỏ `gear_data`, phủ CSS, thành phần DOM, vi đo eval so với `JSON.parse`, nén lại lossless toàn bộ ảnh nhúng, ba biến thể bản sao (không nền, một lần vẽ nền, biến mặt trời lên `.dsky`). Không đổi tệp nguồn nào của site.
- **Phát hiện chính**: (1) nền hoàng hôn chạy 3 lần khi tải đầu (khóa bộ nhớ đệm có hộp chữ dịch vài điểm ảnh) và là phần JS lớn nhất lần tải đầu: một lần vẽ giảm script 360 ms, không vẽ giảm 739 ms (CPU 2×); đây là hệ quả của các đợt 20–22 của chính phiên này; (2) base64→nhị phân không bớt byte, `JSON.parse` không nhanh hơn: hai giả thuyết của kế hoạch bị loại bằng đo; (3) nén lại lossless bớt khoảng 2,0 MB ảnh nhúng, giống hệt từng điểm RGBA; (4) 73% DOM nằm trong `aside#side` ẩn; (5) trang chủ không khởi động nếu thiếu `gear_data` (gear.js đọc `GE` ở cấp cao nhất).
- **Open**: chủ wiki duyệt bảng xếp hạng ở mục 9 (đặc biệt việc nền hiện sau chữ một nhịp nếu vẽ trong Worker) rồi mới sửa mã; số đo vẫn từ Chromium dựng hình bằng phần mềm của container, chưa có máy thật; phủ ảnh base64 trần (`IC`, `UI`, `BPORT`) chưa quét; chưa thử đồng thời các hướng.

## 2026-11-12: hiệu ứng thực hiện kế hoạch hiệu năng (đợt 1, 2, 3a, 4)
- **Bối cảnh**: chủ wiki duyệt ("làm") bảng xếp hạng ở `docs/plans/2026-11-12-performance.md` mục 9. Làm trực tiếp, không dùng agent; chi tiết, số đo và các việc chưa làm ở mục 10 của kế hoạch.
- **Đã làm** (nhánh `claude/fervent-volta-4697s9`): (1) `skyArt` nhanh gần gấp đôi, ảnh giống hệt từng byte, `fit()` bớt 12 lần bố cục ép đồng bộ; (2) `pack_audit/recode_webp.py`: dải Keeper nhỏ hơn 40% (lossless, giống hệt từng byte RGBA); (3) `PIMG` sang `wiki_pics.js` với `pathRefill`/`needPics()`; (4) trang chủ không dựng chỉ mục thanh bên ẩn và đo `--toph` trước khi dựng; `perf.js --load`; invariant mới ở `site_check.js` (ảnh về muộn).
- **Kiểm**: `bash build/check.sh` xanh (chạy sau đợt 4, trước khi thêm invariant của `site_check.js`); `site_check.js` mới xanh và thử đỏ bốn lần; DOM 15 tuyến giống hệt bản cũ; `shot.js --diff` 0 điểm ảnh khác. Số đo 5 lượt: LCP laptop 3,16 → 2,52 s, CPU 2× 4,35 → 3,18 s, 10 Mbps 8,57 → 6,41 s; byte 11,07 → 9,65 MB.
- **Phát hiện, chưa sửa**: mục tiêu số của kế hoạch chưa đạt; `gear_data.js` chưa tách (xem kế hoạch mục 10); nền vẫn vẽ 3 lần khi tải đầu; tính lại style và CPU lúc đứng yên (animation) chưa đụng; chuyển `SIMG` bị bỏ vì làm trang Act mất ảnh (so DOM bắt được).
- **Open**: chủ wiki quyết có tách `gear_data.js` không và có chấp nhận nền hiện sau chữ một nhịp (để vẽ nền một lần) không; đo trên máy thật; đưa vào `main` khi nói "merge"; mục Changes khi nói "cập nhật Changes".

## 2026-11-12: nhánh `claude/fervent-volta-4697s9` vào `main` (`83d9a91`), rồi mục Changes từ 31/10 đến 12/11
- Chủ wiki bảo "merge rồi cập nhật tất cả thay đổi từ 31/10 vào changes". `main` ở `32ff1fb`, tổ tiên trực tiếp của nhánh, nên đây là fast-forward 16 commit (đợt 16 đến 22 của diện mạo mới, kế hoạch hiệu năng đợt 1, 2, 3a, 4, `perf.js --load`, `recode_webp.py`, invariant ảnh về muộn trong `site_check.js`). `bash build/check.sh` xanh trên cây này trước khi đẩy (lần chạy riêng sau commit cuối). Workflow `site` run #16 (commit `83d9a91`) `success`; `/build.txt` ghi `83d9a91` lúc 15:52:31Z (hàng đợi của GitHub mất khoảng 18 phút trước khi chạy).
- **Mục Changes** (`changesPage` trong `build/src/app.js`): thêm ba ngày mới (12/11, 11/11, 1/11) và bổ sung ngày 31/10 bằng các thay đổi của đợt rà soát mà mục cũ chưa nhắc (điểm trang bị, khóa gear, curio, boss, điện thoại, trợ năng, build planner). Ngày theo ngày **lên site** chứ không theo ngày làm: đa ngôn ngữ (8–10/11 làm) lên site 11/11 (run #13 là lần đẩy đầu tiên của nó), diện mạo mới lên 12/11 (hai lần đẩy 00:55Z và 05:18Z). Nguồn: tiêu đề commit trên `main` (lấy thêm lịch sử bằng `git fetch --deepen`, bản clone là shallow) và các mục NOTES của những ngày đó; mỗi câu viết từ một dòng NOTES đã kiểm. Câu về tốc độ dùng số đo của kế hoạch hiệu năng (LCP 3,16 → 2,52 s, 11,07 → 9,65 MB, đo giả lập).
- 34 câu mới có bản dịch vi, ru, pt, es (`merge.py --domain ui --pairs`, `llm`, chưa người bản ngữ xem): tên mục và tên mod giữ tiếng Anh như các mục cũ; "Best loadout" giữ nguyên tên. Build in "1253 of 1253". Ba ngày tháng báo "numbers vi" (số tháng khác số ngày) như "31 tháng 10, 2026" đã có.
- **Chân trang**: `build/checks/text.js` (ui-desktop-20) buộc ngày "Last checked" không cũ hơn mục Changes mới nhất, nên đổi "Last checked 31 Oct 2026" thành "12 Nov 2026" (template.html và `foot.p2` của 5 ngôn ngữ trong `i18n/ui.json`; build vẫn "1253 of 1253"). Lần chạy đầu của `check.sh` đỏ đúng invariant này (0 chỗ khác đỏ). Đây là điều mục NOTES ngày 12/11 (đợt 8) đã nêu và chờ chủ wiki quyết: ngày đó nay khẳng định site được kiểm lại hôm nay (`check.sh` xanh trên dữ liệu hiện tại), **không** phải dữ liệu vừa được đọc lại từ pack (lần đọc lại gần nhất: các tool đọc jar ngày 1/11). Nếu chủ wiki muốn ngày đó chỉ nói về dữ liệu thì đổi câu ở `foot.p2` và `text.js`.
- **Chưa đưa vào Changes**, cố ý (không thấy được với người đọc): công cụ đo, `recode_webp.py`, bộ vẽ nền nhanh hơn (chỉ nhắc qua câu "Loading"), invariant, tài liệu, quy trình, classlib, tải dữ liệu theo trang. Ngày 8–10/11 không có mục riêng (đa ngôn ngữ nằm ở 11/11).
- **Kiểm**: `check.sh` đỏ ba lần trước khi xanh, mỗi lần một chỗ khác: (1) `text.js` ui-desktop-20 (ngày chân trang, xem trên); (2) `qa.py --strict` 8 lỗi cứng ở các câu mới: tôi để "Ender Dragon" nguyên chữ Anh (glossary: vi Rồng Ender, ru Эндер-дракон, pt Dragão de Ender, es Enderdragón) và viết "+0.1%" với dấu chấm ở ru/pt/es (cần dấu phẩy; es còn cần "0,1 %" cách chữ), đã sửa bằng `merge.py --pairs`; (3) một lần `a11y_check` báo "contrast: no .mtabs a text to test on #mechanics", chạy lại riêng thì 0 lỗi và lần `check.sh` sau xanh: **đây là lỗi chập chờn của chính phép kiểm** (không do thay đổi này: không đụng Mechanics), chưa tìm nguyên nhân (nghi chờ trang Mechanics vẽ xong). Lần chạy cuối: `EXIT 0`, invariants 0 broken, qa 0 lỗi cứng, a11y 0 broken, site_check sạch. Ảnh đã xem: trang Changes ở 1440 tiếng Anh và tiếng Việt, 375 px tiếng Nga.
- **Open**: đọc lại bản dịch Changes bởi người bản ngữ cùng các mục cũ; `gear_data.js` chưa tách; nền vẽ 3 lần khi tải đầu; các mục "chưa làm" của kế hoạch hiệu năng (mục 10).
- **Sau khi đẩy mục Changes** (`0603d8c`): run #17 `success` (đứng hàng đợi khoảng 11 phút, chạy 8 phút); `/build.txt` ghi `0603d8c` lúc 16:21:15Z. Mở site thật: trang Changes có bảy ngày (12/11, 11/11, 1/11, 31/10, 30/10, 29/10, 28/10), mục đầu là "New home page, The Climb", chân trang ghi "Last checked 12 Nov 2026", không có lỗi script; `?lang=vi#changes` ra "Trang chủ mới, The Climb". Hai commit chỉ có NOTES sau đó không chạy workflow (`paths-ignore`).

## 2026-11-13: CLAUDE.md, mục mới "Models, agents and replies" (thay hai gạch "Who does it" và "Budget")
- **Bối cảnh**: chủ wiki muốn phiên chính giữ một mô hình (Fable) từ đầu, agent được giao mô hình rõ ràng (Opus soát, Sonnet viết code, Haiku đọc file), câu trả lời ngắn.
- **Đã kiểm trước khi viết** (tài liệu chính thức, đọc ngày 13/11): code.claude.com `prompt-caching` ("Each model has its own cache"; đổi effort giữ cache trên Fable 5.1+, Opus 5.5, Sonnet 5.5, Haiku 5.5 khi dùng gói đăng ký; subagent thường không đọc cache của phiên chính, chỉ fork đọc; skill có `model:` riêng cũng là một lần đổi mô hình); `sub-agents` (thứ tự chọn mô hình: tham số khi gọi → frontmatter → `CLAUDE_CODE_SUBAGENT_MODEL` → mô hình phiên chính; Explore chạy Opus với gói đăng ký; subagent nạp CLAUDE.md, trừ Explore/Plan); `costs` (CLAUDE.md nên dưới 200 dòng). Giá API (skill claude-api, bảng ngày 3/11): Fable 5.2 $8/$40, Opus 5.5 $4/$20, Sonnet 5.5 $2/$10, Haiku 5.5 $0.10/$0.50 mỗi triệu token; đọc cache Fable 5.2 và Opus 5.5 cùng $0.20.
- **Sửa một giả định**: agent **không** "lấy cache của Fable". Agent mới chạy mô hình khác bắt đầu từ ngữ cảnh trống (brief + CLAUDE.md + file nó mở); chỉ fork đọc cache phiên chính và fork luôn chạy mô hình của phiên chính. Agent tiết kiệm vì rẻ hơn và giữ file dài ngoài ngữ cảnh chính, không phải vì dùng chung cache.
- `dp-*` (lệnh `/dieuphoi`) có trong `~/.claude/agents` của phiên cloud này, đã ghim haiku/low, sonnet/medium, opus/high; mục mới trỏ tới lệnh đó.
- **Kiểm**: chỉ đổi Markdown, không build, không chạy `check.sh` (không đụng site; `paths-ignore`). CLAUDE.md đếm lại bằng `wc -l`.
- **Open**: quy tắc chỉ có hiệu lực ở phiên mới mở từ `main` (CLAUDE.md nạp lúc mở phiên) — chờ chủ wiki nói "merge"; câu "`~/.claude/agents` on a machine reaches that machine only" ở mục Process có thể không còn đúng (phiên cloud này có `dp-*`), chưa kiểm cơ chế đồng bộ; tuỳ chọn ép mặc định bằng `CLAUDE_CODE_SUBAGENT_MODEL` trong `.claude/settings.json` chưa làm (ngoài phạm vi).

## 2026-11-14: Mechanics tách thành bốn trang (việc 1 trong 3 của `docs/plans/2026-11-14-mechanics-effects-spells.md`)
- **Bối cảnh**: chủ wiki muốn (1) tách các mục của Mechanics thành trang riêng mà không thêm tab vào thanh chính, (2) Effects đủ mọi hiệu ứng trong game, (3) một tab mới cho mọi spell. Trả lời câu hỏi của tôi: spell theo phương án A (dữ liệu thật từ jar và ô clip), phạm vi chỉ spell của Iron's Spellbooks và addon (Goety, Ars sau); thêm: tìm công cụ trích hiệu ứng để có video spell, bản quyền "không cần lo". Làm trực tiếp, không dùng agent. Đã duyệt thứ tự 1 → 2 → 3; ở phiên này mới làm xong việc 1 và ghi kế hoạch cả ba.
- **Đã làm** (nhánh `claude/epic-curie-t1o8oh`, chưa vào `main`): `mechPage` (app.js) vẽ một mục mỗi trang: `#mechanics/goety`, `/ae2`, `/effects`, `/stats`; `#mechanics` và đuôi lạ (`#mechanics/nonsense`) mở Goety. Thanh phụ `.mtabs` dưới phòng là link thật, trang đang mở có `aria-current="page"` (xanh như tab đang mở của thanh chính; CSS ở dòng nhóm nút texture của `style.game.css`). Thanh chính vẫn sáu tab. Mỗi mục là một hàm, chỉ mục đang mở được dựng (bảng ritual, bảng ô nhớ AE2 và bảng Effects không còn dựng khi không xem). Breadcrumb "Home / Mechanics / <mục>", title "Mechanics · <mục> · Linggango Wiki". Hai link cũ (`#mechanics/effects` từ trang item, `#mechanics/stats` từ Changes) nay mở thẳng trang đó thay vì cuộn tới mục. Stats vẫn một trang, mười một mục nhỏ cuộn trong trang như cũ. Không có câu tiếng Anh mới (build: 1253 trên 1253 câu có bản dịch hoặc giữ tiếng Anh); ba nhãn tab đi qua `N()` như mục "Craft/Enchant".
- **Đổi so với bản đã duyệt**: không làm trang chọn mục riêng cho `#mechanics`; thanh phụ luôn hiện đã là bộ chọn và trang chọn cần câu mô tả dịch ra bốn ngôn ngữ.
- **Check sửa theo route mới**: `style_check.js` (thêm ba route vào danh sách và vào luật khoảng cách h3; phép thử 768 px chuyển từ tab AE2 sang tab Armor của Stats, vì tab AE2 nay là link), `a11y_check.js` (độ nặng của bốn trang), `checks/i18n.js` (ba trang còn lại vẽ ở từng ngôn ngữ, không có `{x}` hay undefined). Invariant mới `checks/mechanics.js`: mỗi trang chỉ có đúng một `section.s`, thanh phụ có bốn link đúng thứ tự, đúng một tab đang mở, thanh chính chỉ đánh dấu Mechanics và chỉ có một tab Mechanics, breadcrumb và title đúng, `/effects` không có bảng ritual, `/goety` có, `/stats` có đủ neo.
- **Kiểm**: `bash build/check.sh` xanh (exit 0, 5 phút 24 giây; invariant 0 lỗi, a11y 0 lỗi, style, site, i18n). Lượt đầu đỏ 6 invariant, cả sáu do chính check mới (nó gọi `render()` mà không đợi `hashchange` đánh dấu tab nên thanh chính còn đánh dấu trang trước); sửa theo cách `rooms.js` làm, chạy riêng file đó: 0 lỗi, rồi thử đỏ (mong `#mechanics/effects` mở AE2): 3 lỗi báo đúng. Ảnh đã xem bằng `shot.js`: Goety 1440 và 375, Effects 1440, Stats 1440 và 375, AE2 375 và 1440. Ảnh Effects 375 chụp trước khi đổi màu tab nên chưa thấy tab xanh ở đó (cùng bố cục với Stats 375). Chưa xem: ảnh tiếng khác (vi, ru, pt, es), phone ở 768 và 1024.
- **Tìm công cụ video spell** (chưa chạy thử gì, chi tiết bảng ở kế hoạch, mục Việc 3): container có Java 21, `ffmpeg`, `xvfb-run` và Mesa `swrast_dri.so`; truy cập được Mojang, Forge maven, Modrinth, CurseForge, Drive (`curl -I`: 200 hoặc 302); link Drive chủ wiki gửi là `serverpack-slim-6.6.6hf.zip` (877,854,222 byte, đọc qua metadata, chưa tải). Mẫu đọc README: `IceyyDev/Vps-Renderer` (ghi bằng ReplayMod rồi render CPU bằng llvmpipe, nhưng cho Fabric 26.1, chưa đọc mã). Chưa xác nhận: build ReplayMod cho Forge 1.20.1 (Modrinth không trả bản nào theo bộ lọc), cú pháp `/cast` của Iron's, client chạy được dưới llvmpipe ở đây.
- **Open**: (1) việc 2: Effects đủ mọi effect, cần tải pack và đọc đăng ký `MobEffect` từ jar; (2) việc 3: tab Spells (dữ liệu từ jar, đếm số spell rồi báo), clip làm sau bằng bước thử một spell một clip có giới hạn thời gian; (3) tìm kiếm nhanh (`ux.js` `PAGES`) vẫn chỉ có một dòng "Mechanics", chưa thêm dòng cho Effects, Stats… (cần câu mô tả dịch); (4) mục Changes chưa nhắc việc tách trang, đợi chủ wiki nói "cập nhật Changes"; (5) quyết định tài khoản Minecraft để chạy client (bản quyền của chủ wiki hoặc tài khoản offline cho CI); (6) đưa vào `main` khi chủ wiki nói "merge".

## 2026-11-14 (tiếp): Effects đủ, tab Spells, nghiên cứu công cụ quay clip (việc 2 và 3 của `docs/plans/2026-11-14-mechanics-effects-spells.md`)
- **Bối cảnh**: chủ wiki bảo "làm tất cả và nghiên cứu thêm các dự án mã nguồn mở trước khi chốt phương án quay spell". Link Drive họ gửi là `serverpack-slim-6.6.6hf.zip`; tải về `/home/user/pack` (ngoài repo): 877,854,222 byte, SHA-1 bắt đầu `4f74fb7b` như `build/README.md`, 383 jar. Client vanilla 1.20.1 tải từ Mojang (tên effect vanilla). Cần `pip install jawa` cho `gear/classlib.py`.
- **Effects** (`build/pack_audit/effects.py` → `patches/effects.json`, `effect_icons.json`; trang `#mechanics/effects`): 952 effect trong 81 mod. Nguồn mỗi dòng ghi ở trường `src`: 475 + 27 + 4 + 6 có đăng ký `MobEffect` đọc được từ bytecode, 48 + 15 do gear dùng (`gear_fx.json`), 377 có tên và icon và tên viết trong code của jar nhưng bộ quét không theo được chỗ đăng ký (đánh dấu † trên trang). 33 effect vanilla khớp danh sách `effect.minecraft.*` trong lang client 1.20.1. Loại và màu đọc được ở 512 effect, modifier thuộc tính ở 128 (vanilla Speed +20%, Slowness −15% khớp với code); số còn lại để trống, không đoán. 246 tên hoặc icon (chỉ có lang hoặc chỉ có icon, không có mã nào dẫn tới) không đưa vào, trang nói con số đó. Mô tả là chữ lang của chính mod (326 effect có); 18 mục viết tay cũ (food buff, effect của Linggango, vanilla) vẫn còn đủ (invariant). Cột "Given by": gear từ `gear_fx.json`, curio có chữ nêu tên effect (như cũ) và spell gây ra effect đó. Trang vẽ 60 dòng mỗi lần, có tìm kiếm, lọc theo mod và loại; `#mechanics/effects/<id>` mở sẵn bộ lọc.
- **Giấy phép icon effect**: giữ quy tắc `build/README.md`: chỉ icon của vanilla và của jar có giấy phép MIT, Apache, CC0, CC BY, LGPL, BSD, MPL (274 icon); không lấy từ All Rights Reserved hay giấy phép riêng (328 dòng) và không bao giờ từ Iron's Spellbooks, Terramity, Relics, Ars Nouveau, Cataclysm, Goety. Invariant `checks/effects.js` canh điều này. Nếu chủ wiki muốn bỏ giới hạn này cho effect như đã bỏ cho spell, nói tôi.
- **Spells** (`build/pack_audit/spells.py` → `patches/spells.json`, `spell_icons.json`; tab thứ 7 `#spells`, thẻ cho từng spell; `#spells/<id>` mở sẵn bộ lọc): 195 spell (Iron's 107, T.O Magic 'n Extras 49, GTBC's Geomancy Plus 14, Refined Mod 9, Peyro's Scythe 6, SomakeSpells 6, Deeper and Darker: Spellbooks 4; bỏ `NoneSpell`). Đọc từ constructor mỗi lớp spell: id, độ hiếm, trường phái, cấp tối đa, hồi chiêu, mana (gốc và mỗi cấp), thời gian niệm, kiểu niệm (INSTANT 70, LONG 110, CONTINUOUS 16 trước khi bỏ NoneSpell), lang của mod cho tên và mô tả; `config/irons_spellbooks_spell_config` của pack ghi đè (9 file, tắt 4 spell: echoing_strikes, heartstop, death_smoke, hunters_mark). 42 spell có effect gây ra (đọc từ trường registry trong lớp spell) và nối sang trang Effects; hai chiều. **Chưa đọc sát thương** (công thức nằm trong `getDamage()` mỗi spell, phụ thuộc Spell Power); trang nói rõ. Fireball được canh bằng invariant: số đọc bằng `javap` (RARE, FIRE, cấp 5, 25 s, mana 60 + 15 mỗi cấp, niệm 40 tick, LONG).
- **Giấy phép icon spell**: chủ wiki nói "không cần lo vụ bản quyền" khi giao việc 3, nên 189 icon spell (nhiều cái của mod All Rights Reserved như Iron's) được đưa vào `wiki_pics.js` (khoảng 0,5 MB, tải sau khung hình đầu). Đây là ngoại lệ có chủ ý, chỉ cho Spells; gỡ bằng cách bỏ `spell_icons.json` khỏi `wiki_data.py`.
- **i18n**: 12 câu mới cho Effects (cộng một câu viết lại) và 15 câu cho Spells, đã dịch vi, ru, pt, es bằng `merge.py --pairs` (chưa người bản ngữ xem); nhãn tab `nav.spells` trong `i18n/ui.json`; `build.py`: 1281 trên 1281 câu có bản dịch; `qa.py --strict`: 0 lỗi cứng.
- **Nghiên cứu quay clip** (agent sonnet đọc README và mã nguồn qua raw.githubusercontent, tôi kiểm vài điểm): Replay Mod: Modrinth chỉ có bản 1.20.1 cho Fabric, bản Forge 1.20.1 chưa xác nhận; Flashback chỉ Fabric (giấy phép cấm phát lại); `headlesshq/headlessmc` và `mc-runtime-test` hỗ trợ Forge 1.20.1 và chạy client dưới Xvfb; `icxyy/Vps-Renderer` (ReplayMod + llvmpipe trên VPS không GPU, dùng `LIBGL_ALWAYS_SOFTWARE=1`, `GALLIUM_DRIVER=llvmpipe`, `MESA_GL_VERSION_OVERRIDE=4.6`) cho Fabric 26.1, dùng làm mẫu; CraftGround không hợp (1.21 trở lên, Fabric); `madgique-tickrate-changer` và `tickrate-api` có bản Forge 1.20.1 trên Modrinth (chưa thử). Lệnh `/cast <casters> <spell> [level]` của Iron's nằm ở `command/CastCommand.java` (agent đọc; tôi xác nhận tệp có thật, HTTP 200, chưa đọc lại cú pháp); với người chơi thì niệm bình thường kể cả thời gian niệm, với thực thể khác thì niệm ngay. Iron's 3.15.6 cần: forge 47.4.0+, playeranimator, geckolib 4.8.2+, curios 5.14.1+, irons_lib 1.20.1-1.
- **Kiểm**: `bash build/check.sh` xanh (exit 0; invariant 0 lỗi, a11y 0, style, site, i18n) ở bản có cả ba việc. Lần chạy trước (chỉ Mechanics và Effects) đỏ một invariant: check cũ tìm hàng `#eff-bleeding` mà id hàng đã đổi; sửa rồi chạy riêng hai file: 0 lỗi. Mỗi invariant mới thử đỏ (đổi kỳ vọng): `effects.js` báo 33 lỗi, `spells.js` báo 2, `mechanics.js` báo 3. Ảnh đã xem: Effects 1440 và 375 (bảng cuộn trong khung, trang không cuộn ngang), Spells 1440 và 375, Mechanics bốn trang như mục trước. Chưa xem: ba trang ở 768 và 1024 px, tiếng vi/ru/pt/es.
- **Open**: (1) clip spell: chưa chạy thử client Minecraft nào (xem mục cuối của phiên này nếu có); (2) sát thương spell chưa đọc; (3) mô tả vanilla còn trống ở nhiều effect (lang vanilla không có mô tả; không tự viết số từ wiki ngoài); (4) 425 effect chưa đọc được loại và modifier; (5) tìm kiếm nhanh (`ux.js` `PAGES`) có dòng Spells nhưng chưa có dòng riêng cho Effects và Stats; (6) mục Changes chưa nhắc tab Spells, Effects đầy đủ và việc tách Mechanics (đợi "cập nhật Changes"); (7) đưa vào `main` khi chủ wiki nói "merge"; (8) tài khoản Minecraft để chạy client (bản quyền của chủ wiki hay offline cho CI).

## 2026-11-14 (tiếp 2): clip cho spell, quay bằng client Minecraft thật (việc 3, phần video)
- **Bối cảnh**: chủ wiki cho phép dùng thêm mod camera, effect, shader, resource pack để quay dễ và đẹp hơn (bản quyền "không cần lo"). Kết quả đầy đủ và công thức: `docs/plans/2026-11-14-mechanics-effects-spells.md`, mục "Clip: công thức đã chạy".
- **Đã chạy được trong container này** (đo, không phải dự đoán): Forge 1.20.1 (47.4.29, `portablemc forge:1.20.1`, JVM hệ thống Java 21) + Iron's 3.15.6 và bốn thư viện của nó, vẽ bằng Mesa llvmpipe dưới Xvfb 854x480, khoảng 13 khung hình khác nhau mỗi giây (118 khung khác nhau trong 9 s, `mpdecimate`); máy chủ Forge phẳng cục bộ nhận lệnh qua FIFO; `/cast RenderBot <spell> <cấp>` cho người chơi niệm thật (thanh niệm, hoạt ảnh, hạt, nổ). Camera: **Shoulder Surfing Reloaded 5.3.1** (mod camera chủ wiki gợi ý) đặt người niệm bên trái khung hình và mục tiêu (golem sắt không AI) bên phải, không bị che; Embeddium 0.3.31 đã cài chung nhưng chưa đo có nhanh hơn không.
- **Công cụ** `build/pack_audit/spell_clips.py` (chạy khi cần, cần pack và client đang chạy, không nằm trong `check.sh`): quay từng spell, tự nhận góc nhìn qua vai từ ảnh chụp (F5 qua XTEST đôi khi mất phím; không được di chuyển con trỏ vì game bắt chuột), tự đóng màn hình Ender Chest do spell Pocket Dimension mở, đo chuyển động và quay lại clip quá tĩnh. Mục tiêu và lỗi đã gặp: mẫu đầu quay nhầm góc nhìn trước mặt (đạn bay về phía camera); màn hình Ender Chest nằm lì đè lên nửa sau của loạt đầu (30 clip hỏng, quay lại); số đo "thay đổi trung bình" không tin được cho hiệu ứng nhỏ, chuyển sang đếm điểm ảnh đổi (>35 mức xám) so với khung đầu.
- **Trên site**: `build/clips/*.mp4` (92 tệp, mỗi spell một clip, tổng 3,1 MB, H.264 High yuv420p 480x270 15 fps không tiếng, dài 5,5 đến 10 s) được `build.py` chép vào `static/clip.<ns>__<spell>.mp4` và `<html data-clips>` chỉ đường; thẻ spell có `<video controls preload="none">` khi có clip. Bản offline `dist/Linggango_Relic_Wiki.html` không có clip (không có `data-clips`). `wiki_data.py` dừng build nếu có clip cho spell không có trong `spells.json`.
- **Kiểm**: `bash build/check.sh` xanh (exit 0; invariant 0 lỗi, a11y 0, style, site, i18n). `site_check.js` thêm kiểm "clip được vẽ trên trang Spells và mọi tệp có trong `static/`", thử đỏ bằng cách dời `clip.irons_spellbooks__fireball.mp4`: báo "missing file for irons_spellbooks:fireball", trả lại thì xanh. `checks/spells.js` thêm: clip chỉ cho spell có thật, trang offline không có `<video>`. `ffprobe`: h264, High, 480x270, yuv420p. Ảnh đã xem: Spells 1440 (thẻ có khung video). **Chưa thấy clip phát trong trình duyệt**: Chromium của Playwright không có giải mã H.264 nên khung video chỉ hiện vòng quay tải; cần mở site thật bằng Chrome, Firefox hoặc Safari để xem.
- **Chưa làm, vì sao**: 13 spell của Iron's quay xong nhưng không thấy hiệu ứng (abyssal_shroud, devour, frostbite, gluttony, planar_sight, pocket_dimension, sacrifice, sculk_tentacles, sonic_boom, spectral_hammer, spider_aspect, touch_dig, wololo), chưa rõ do tác dụng nhỏ hay do lệnh không kích hoạt được; 90 spell của addon cần thêm khoảng 19 jar phụ thuộc vào máy chủ và client; shader không dùng (README của `icxyy/Vps-Renderer` nói dưới 1 khung hình mỗi giây khi dùng shader trên CPU; tôi chưa tự đo); ReplayMod không có bản Forge 1.20.1 trên Modrinth; tickrate (hai mod phụ thuộc), resource pack của pack (cần bản client CurseForge) chưa thử.
- **Giấy phép và tài khoản**: clip chứa hình và hiệu ứng của mod All Rights Reserved (Iron's…): ngoại lệ có chủ ý theo lời chủ wiki, chỉ cho clip và icon spell. Client được chạy bằng tài khoản offline `RenderBot` trong container; `headlesshq/headlessmc` ghi rằng tài khoản offline chỉ dành cho CI, và chủ wiki chưa quyết chuyện bản quyền game; nếu muốn đổi sang tài khoản thật cần chủ wiki tự đăng nhập, tôi không nhận mật khẩu.
- **Open**: (1) mở site thật xem clip phát; (2) quay 13 spell còn thiếu (thử mục tiêu khác, đặt trước trạng thái) và 90 spell addon; (3) đo Embeddium, thử resource pack "Linggango Textures" cho giống game; (4) các mục Open của entry trước (sát thương spell, Changes, tìm kiếm nhanh, merge, tài khoản Minecraft).

## 2026-11-14 (tiếp 3): quay lại clip với Target Dummy, số sát thương, shader nhẹ và mod addon (169 clip)
- **Bối cảnh**: chủ wiki bảo tải thêm mod "MmdummymM" để có đối tượng và hiện sát thương, thêm mod hỗ trợ quay showcase và vài shader cho đẹp. Mod đó là **MmmMmmMmmMmm / Target Dummy** (Modrinth `mmmmmmmmmmmm`; jar `dummmmmmy-1.20-2.0.12-forge`, id mod `dummmmmmy`, cần Moonlight Lib 2.16.39). Chi tiết công thức: `docs/plans/2026-11-14-mechanics-effects-spells.md`, mục "Clip: công thức đã chạy".
- **Thêm vào môi trường quay**: Target Dummy + Moonlight Lib (hai phía), Damage Numbers 1.4.0, Oculus 1.8.0 (+ Embeddium 0.3.31) với shader **Potato Lite v5.1**, và các mod addon spell cùng phụ thuộc lấy từ server pack: T.O Magic 'n Extras, GTBC's Geomancy Plus, Refined Mod, Peyro's Scythe, Deeper and Darker: Spellbooks. Camera vẫn Shoulder Surfing; bộ quay có thêm `--target`, `--target-nbt`, `--dist`, `--width`, `--fps`, `--ns`.
- **Số đo thật** (đếm khung hình khác nhau khi niệm một spell, quay 30 fps): vanilla khoảng 13 khung/giây, Embeddium + Oculus + Potato Lite khoảng 26 khung/giây (158 khung trong 6 s), **Complementary Reimagined r5.9.3** khoảng 1 khung/giây (7 khung trong khoảng 5 s): không dùng được trên CPU.
- **Lỗi đã gặp và cách xử lý**: `GeckoLibOculusCompat` 1.0.1 làm Forge từ chối nạp (GeckoLib 4.8.4 tự xử lý), `oculusparticlefix` 1.0 làm client sập (mixin tìm lớp `net.coderbot.iris.fantastic.ParticleRenderingPhase` không có trong Oculus 1.8.0): cả hai để ra ngoài. Máy chủ không khởi động với addon: Geomancy Plus cần Mowzie's Mobs, một mod khác cần Caelus (thêm hai jar từ server pack, tìm bằng đoạn lặp dò lớp thiếu); **SomakeSpells** lỗi đăng ký `ModMobEffects` mà tôi chưa tìm ra phụ thuộc thiếu nên bỏ (6 spell chưa quay). Worker khởi động lại giữa lượt quay (76 trên 185 đã xong); dựng lại môi trường và quay tiếp (bộ quay bỏ qua clip có sẵn).
- **Kết quả**: 185 spell quay xong (Iron's 105, T.O Magic 49, Geomancy Plus 14, Refined 8, Deeper and Darker 4, Peyro's Scythe 5). 169 clip có chuyển động nhìn thấy (ngưỡng 30 điểm ảnh đổi so với khung đầu), tổng 9,7 MB, vào `build/clips` (167 clip loạt mới 640 px 20 fps, 2 clip loạt cũ 480 px ở chỗ loạt mới tĩnh). 16 spell không thấy hiệu ứng nên chưa có clip: Iron's abyssal_shroud, frostbite, gluttony, planar_sight, pocket_dimension, sacrifice, sculk_tentacles, sonic_boom, spectral_hammer, spider_aspect, touch_dig, wololo; darkermagic:summoned_warden; peyroscythe illusion_crazy, illusion_fear, young_for_you. Hình hiện sát thương có nhưng nhỏ (Target Dummy đứng cạnh người niệm, số nổi bé ở 640 px); chưa chỉnh camera hay kích cỡ chữ.
- **Kiểm**: `bash build/check.sh` xanh (exit 0; invariant 0 lỗi, a11y 0, style, site: "spell clips drawn on the Spells page, every file in static/"). Đã xem ảnh một clip mỗi nhóm mod (Fireball, vortex_punch, petrivise, summoned_shattered): hình rực hơn nhờ shader, mục tiêu hiện bên phải người niệm, hiệu ứng addon chạy. **Chưa thấy clip phát trong trình duyệt** (Chromium của Playwright không giải mã H.264); chưa xem site thật.
- **Giấy phép, tài khoản**: như mục trước (clip và icon spell dùng hình mod All Rights Reserved theo lời chủ wiki; client chạy bằng tài khoản offline `RenderBot` trong container). Thêm: các mod và shader tải qua Modrinth CDN, chỉ dùng cục bộ để quay, không đưa vào repo (chỉ có clip).
- **Open**: (1) mở site thật bằng Chrome, Firefox hoặc Safari xem clip phát; (2) 16 spell tĩnh và SomakeSpells (6) chưa có clip; (3) số sát thương còn nhỏ: thử `offset_x`, `offset_z` của Shoulder Surfing hoặc cỡ chữ của Damage Numbers; (4) resource pack "Linggango Textures" cho giống game (cần bản client CurseForge); (5) mục Changes, sát thương spell trên trang, tìm kiếm nhanh, merge vào `main` (mục trước).

## 2026-11-14 (tiếp 4): đính chính về clip spell, và nghiên cứu cách làm lại
- **Đính chính**: entry "(tiếp 3)" ghi "169 clip có chuyển động nhìn thấy". **Sai.** Chủ wiki xem bản xem thử và báo gần như mọi clip không thấy hiệu ứng, trông giống nhau, chất lượng thấp. Kiểm lại 12 clip (2 khung mỗi clip): chỉ khoảng 4 clip thấy rõ hiệu ứng (ice_spikes, summon_vex, starfall, tidal_wave). Nguyên nhân đã thấy: (1) cả loạt cuối quay bằng góc nhìn **trước mặt**: bộ nhận góc nhìn chỉ kiểm nhân vật có lệch trái không, mà Shoulder Surfing cũng dời nhân vật sang trái ở góc trước mặt (đo trên một khung: lệch 0,42, qua ngưỡng 0,475), nên hiệu ứng bay ra sau lưng nhân vật và mục tiêu bị che; log không ghi "camera lost" lần nào; (2) thước đo "số điểm ảnh đổi" bị đánh lừa bởi số sát thương nhỏ và camera đang chuyển, nên clip hỏng vẫn qua; (3) theo mã Iron's (agent đọc, `api/spells/AbstractSpell.java` khoảng dòng 255 và 278–281), `/cast` khi người chơi **đang niệm dở** sẽ huỷ phép đang niệm thay vì niệm phép mới, và `CastCommand` luôn trả 1 nên không báo lỗi; spell niệm lâu hoặc liên tục ở clip trước làm hỏng clip sau; (4) spell cần mục tiêu dò bằng tia từ mắt theo hướng nhìn, có tầm riêng (Devour 9, Frostbite 48; `Utils.preCastTargetHelper`). `build/clips` (169 tệp) và thẻ video trên trang Spells vẫn nằm ở nhánh, chưa vào `main`; không nên đưa lên site như hiện tại.
- **Nghiên cứu (agent sonnet, nguồn trong báo cáo, phần tôi chưa tự kiểm ghi rõ)**: không có media cho từng spell sẵn có để dùng lại: iron.wiki (repo `iron431/Irons-Spellbooks-Docs`, `_data/spell_data.yml` 110 spell) chỉ có icon PNG và ảnh chụp, "All rights reserved"; Modrinth của Iron's không có gallery theo spell; Replay Mod 1.20.1 chỉ có bản Fabric (replaymod.com và Modrinth), Flashback không có bản 1.20.1; YouTube có video "EVERY Spell in Iron's Spells 'n Spellbooks (1.20.1)" (kênh Lorthorn, 28:08, chương theo trường phái, không theo spell; mô tả ghi CC BY 4.0, tôi chưa kiểm) và một video showcase T.O Magic không có chương.
- **Open**: chủ wiki chọn hướng làm lại (xem trả lời trong phiên); cho tới khi có clip tốt, không merge phần clip.

## 2026-11-14 (tiếp 5): Effects và Spells lấy danh sách từ game đang chạy; ẩn clip chưa duyệt
- **Bối cảnh**: chủ wiki bảo "đảm bảo mọi effect đều có trong game" và cải thiện cách trình bày Mechanics (phần trình bày: đề xuất ở trả lời trong phiên, chờ duyệt, chưa sửa mã).
- **Bản xuất từ game** (nguồn đứng đầu theo `CLAUDE.md`, Facts): `build/pack_audit/kubejs/server_scripts/lgw_registry.js` chạy trong server pack 6.6.6hf đầy đủ (383 mod, Forge 47.4.20, Java 21; thêm `kubejs/lgw_registry_auto.json` để tự chạy khi server tải xong) ghi `kubejs/lgw_registry.json`: **973 effect, 314 spell, 0 lỗi**; chép vào `build/patches/game_registry.json`. Server không tự dừng sau khi ghi (lệnh `stop` trong script không có tác dụng), tôi dừng bằng tay.
- **So với trang cũ**: Effects thiếu 42 effect và có **21 effect game không đăng ký** (bộ quét jar nhận nhầm, vd. `ars_nouveau:shield`, `lethality:*`); Spells chỉ có 195 trên 314 (thiếu SomakeSpells 44, Legendary Spellbooks 30, T.O Magic 25, Peyro's Scythe 15, Ars 'n' Spells 8…; bộ quét bỏ sót spell kế thừa gián tiếp và lớp lồng nhau) và có 6 spell game không có (vd. `irons_spellbooks:thunder_step`).
- **Đã sửa**: `effects.py` lấy danh sách, loại, màu và modifier từ bản xuất (973 effect, đủ loại cho cả 973, modifier cho 260; tên, mô tả, icon vẫn từ jar; 55 effect không có tên trong lang hiện tên tạo từ id). `spells.py` lấy **danh sách** từ bản xuất (314 spell, đủ tên và icon), quét mọi lớp trong jar của các mod có spell; số liệu (cấp, hồi chiêu, mana, độ hiếm, trường phái) vẫn đọc từ mã và cấu hình vì số liệu trong bản xuất là giá trị mặc định (mọi spell cấp 1, evocation, 200: cấu hình spell của Iron's có lẽ chưa nạp lúc script chạy); 96 spell chưa đọc được trường phái và số liệu hiện "—". Câu mô tả hai trang viết lại theo nguồn mới (dịch vi, ru, pt, es).
- **Lỗi dữ liệu tìm thêm**: `gear_fx.json` ghi 14 effect với namespace của mod món đồ thay vì mod sở hữu effect (`goetyawaken:wane` là `goety:wane`; lethality, brutality → terramity; traveloptics → cataclysm). Sửa ở chỗ nối dữ liệu (`wiki_data.py`), chưa sửa trong `pack_audit/gear_fx.py`.
- **Clip**: build chỉ dùng clip có id trong `build/clips/approved.json` (hiện rỗng: chưa clip nào được người xem duyệt), nên trang Spells không còn hiện clip hỏng; 169 tệp vẫn ở `build/clips`, không xoá.
- **Invariant mới**: `checks/effects.js` và `checks/spells.js` so danh sách trên trang với `game_registry.json` hai chiều (thiếu và thừa); `site_check.js` không đòi clip khi chưa có clip được duyệt. Chạy riêng ba file: 0 lỗi (lượt đầu `effects.js` báo 14 lỗi gear ở trên, đã sửa). `bash build/check.sh` xanh (exit 0; invariant 0, a11y 0, style, site, i18n). Ảnh đã xem: Spells 1440 (314 trên 314, không còn khung video).
- **Open**: đọc số liệu spell từ game sau khi cấu hình đã nạp (chạy `/kubejs custom_command lgw_registry` khi có người chơi, hoặc gọi sau `ServerStarted`); sửa `gear_fx.py`; chọn hướng clip; duyệt hướng trình bày Mechanics.

## 2026-11-14 (tiếp 6): cải thiện hướng B (quay trong container), ảnh minh hoạ ba hướng cho Mechanics
- **Bối cảnh**: chủ wiki chọn hướng B (tự quay trong container) và muốn "tìm mọi cách cải thiện"; muốn xem ảnh từng hướng trình bày Mechanics.
- **Sửa ở bộ quay** (`pack_audit/spell_clips.py`, chưa quay cả loạt): (1) camera: nguyên nhân gốc của góc nhìn trước mặt là Shoulder Surfing `remember_last_perspective = true` nhớ góc cũ; config client giờ tắt góc nhìn thứ nhất, sau lưng và trước mặt (`first_person_enabled`, `third_person_back_enabled`, `third_person_front_enabled = false`, `remember_last_perspective = false`, `decoupled_camera = false`), nên chỉ còn góc qua vai, không bấm F5 nữa; (2) nhắm: `tp ... facing entity @e[type=dummmmmmy:target_dummy] eyes` để spell cần mục tiêu tìm thấy hình nhân; (3) đợi hết thời gian niệm trước spell sau (một `/cast` khi đang niệm sẽ huỷ phép đang niệm); (4) quay 1280x720, nén CRF 26; (5) máy chủ và client nạp thêm SomakeSpells, Legendary Spellbooks, Ars 'n' Spells (+ Ars Nouveau), Caster Curios Bonus, Legendary Monsters, Architectury, Cloth Config (dò lớp thiếu tự động).
- **Không được**: Madgique's Tickrate Changer (Forge 1.20.1) làm máy chủ không khởi động ("Critical injection failure" ở mixin `patchServerTickrate`), nên không quay chậm được; ở 1280x720 client ra khoảng 11 khung hình mỗi giây (67 khung khác nhau trong 6 s).
- **Thử 8 spell** (đã xem từng clip qua 4 khung): góc qua vai đúng cả 8; fireball, heal, summon_vex rõ; devour, ray_of_frost, lightning_lance có nhưng nhỏ (thấy số sát thương); frostbite, abyssal_shroud không thấy gì. Hiệu ứng còn nhỏ vì camera xa và hình nhân cách 7 khối.
- **Mechanics**: ba ảnh minh hoạ dựng trên nội dung thật của mục "One hit" (chèn vào trang đã build, chưa sửa mã): tóm tắt + thẻ; sơ đồ bấm được + máy tính giáp; hướng dẫn hai cột + mục lục dính + hộp lưu ý + phần chi tiết gập. Chờ chủ wiki chọn.
- **Open**: chỉnh khung hình (FOV, khoảng cách, hình nhân gần hơn, chữ sát thương to hơn), xem lại từng clip rồi ghi vào `build/clips/approved.json`, quay đủ 314 spell; chọn hướng Mechanics.
## 2026-11-14 (tiếp 7): nghiên cứu chất lượng clip spell (bản 2: CMDCam, 960×540, sân khấu); Mechanics hướng 2 bản nâng cấp
- **Bối cảnh**: chủ wiki dặn chưa quay đủ, nghiên cứu kỹ cách nâng chất lượng và độ đẹp clip; chọn hướng 2 cho Mechanics và muốn bản đẹp hơn, có đồ hoạ, dễ hiểu.
- **Clip, đã kiểm chứng trong container** (từng mục có ảnh hoặc số đo trong phiên này): (1) `/cast` của Iron's nhận mọi sinh vật (đọc `CastCommand` bằng javap), và **CMDCam 2.2.1** (LGPL, có lệnh máy chủ `/cam-server`) tách camera khỏi người niệm: góc ngang, trượt chậm, FOV 50; (2) cửa sổ **960×540** vẽ 42–50 khung/giây so với 18–24 ở 1280×720 (đếm bằng `mpdecimate`), nên clip 30 fps không lặp khung; (3) Target Dummy có độ cao mắt lạ: nhắm vào mắt làm phép bay lên trời; nhắm vào ngực thì trúng; (4) Black Hole rơi cách 40 khối dưới sàn vì tia chọn vị trí không dừng ở dummy: cột barrier vô hình sau dummy sửa được; (5) áo choàng Iron's cộng spell power (×1.2, holy ×1.4) dù có tag `AttributeModifiers:[]`; một modifier `multiply` cho từng thuộc tính đưa về 1.000 (đọc lại bằng `/attribute ... get`); (6) giờ 12300 là chỗ trời hồng tím mà nhân vật vẫn sáng (so 8 mốc giờ); shader Potato Lite giữ lại (tắt chỉ nhanh hơn khoảng 25% mà ảnh phẳng); (7) H.264 960×540 CRF 24: SSIM 0,983, 0,5–3,7 MB một clip; AV1 nhỏ hơn khoảng 45%, SSIM 0,986, nhưng iPhone và Mac đời cũ không phát được.
- **Đã thử và bỏ**: Tickrate API (quay chậm làm thời gian niệm sai: Fireball còn khoảng 1 s thay vì 2 s), ReplayMod/ReForgedPlay (không có bản Forge 1.20.1), Madgique's Tickrate Changer (máy chủ không khởi động, phiên trước).
- **Công thức** ghi ở `docs/plans/2026-11-14-mechanics-effects-spells.md` ("Clip: công thức đã chạy", bản 2); `build/pack_audit/spell_clips.py` viết lại theo bản 2 và chạy thử lại 2 spell (Fireball, Ice Block): ra clip và poster đúng. 8 clip thử và mockup ở trang xem thử (artifact riêng, chưa chia sẻ). Chưa quay cả loạt, chưa duyệt clip nào (`approved.json` rỗng).
- **Mechanics hướng 2 bản nâng cấp**: 9 bước có icon, chia ba nhóm màu (phía người đánh, phía mục tiêu, sau đòn), cột sát thương co theo từng bước, bảng công thức của bước đang chọn, thanh trượt thử đòn; điện thoại xếp dọc với thanh ngang. Công thức soft cap đối chiếu với jar: `knee × √(m ÷ knee)`, knee 3.0 (`AccessoryLimitsMath.softened`, `linggango_tweaks-accessory_limits.toml`), trùng câu "×10 lands as ×5.5" của trang. Mockup lưu ở `docs/plans/2026-11-14-mechanics-stats-mock.js`; chưa sửa `app.js` (đổi giao diện cần chủ wiki duyệt).
- **Không chạy check.sh**: lần này không đổi nguồn của trang (chỉ công cụ quay và tài liệu; `apply_all.sh` và `check.js` không gọi `spell_clips.py`).
- **Open**: (1) chủ wiki duyệt cách quay bản 2 rồi mới quay đủ 314 spell; (2) chỗ chứa clip: khoảng 300 clip × 1,1 MB không nên vào `main` (hiện `build/clips/` đã có 169 clip cũ, khoảng 9,7 MB, trong git); (3) poster chọn khung khác nhất đôi khi là lúc khói che người niệm (Fireball): cần cách chọn khác; (4) spell làm người niệm bay lên (Aqua Missiles) ra khỏi khung; (5) duyệt Mechanics hướng 2 rồi mới đưa vào `app.js`; (6) câu trong config ("after your weapon and crit already counted") có thể lệch với trang (bước 4 gồm Apothic crit): chưa kiểm.
## 2026-11-14 (tiếp 8): clip spell bản 3: đồng hồ chậm (libfaketime), render 1080p, xuất 720p 60 fps
- **Bối cảnh**: chủ wiki muốn showcase đẹp, nét, mượt, chính xác hơn bản 2 (960×540, 30 fps).
- **Cách mới, đã kiểm chứng**: máy chủ và client chạy dưới libfaketime cùng tốc độ ×0.25 (`LD_PRELOAD=.../libfaketimeMT.so.1 FAKETIME='+0 x0.25'`), cả game chậm đều; cửa sổ 1920×1080 vẽ 12–14 khung mỗi giây thật; ffmpeg ghi 15 khung/giây thật rồi đổi về giờ game thành 60 fps; thu nhỏ còn 1280×720 (lanczos) H.264 CRF 23. Bằng chứng: Java dưới libfaketime ×0.5 làm `sleep`, `parkNanos`, `wait`, `nanoTime` chậm đúng một nửa; Fireball rời gậy ở giây 2,75 cả khi quay thường lẫn ×0.25 (so 12 khung cách 0,25 s); 8 spell thử đạt 47–57 khung mới mỗi giây trên 60.
- **Kiểm tra độ chính xác**: Fire Breath không hiện số sát thương trên dummy; đo bằng iron golem 1000 máu: mất máu như nhau khi có và không có cột barrier (971,9 → 904,4 so với 971,7 → 903,6), nên chỉ là số bị lửa che.
- **Sự cố trong phiên**: chạy thử nén video song song làm game giật (Summon Vex 19 khung mới cả clip, Fissure 27/s); quay lại riêng thì 51/s. Ghi vào công thức: không chạy việc nặng khác khi đang quay.
- **Poster**: khung nhiều màu phép nhất mà người niệm chưa bị che (Hasler–Süsstrunk); tốt cho Fireball, Black Hole, Ice Block, Lightning Lance, Fire Breath; Fissure, Summon Vex ra khung sớm (phép màu xám): chọn tay khi duyệt.
- **Mã**: `build/pack_audit/spell_clips.py` viết lại theo bản 3 (lệnh gửi theo lô, chờ theo tick game, số bù spell power tính một lần cho mỗi bộ áo), chạy thử lại 1 spell (Ray of Frost: 1280×720, 60 fps, 0,9 MB). Công thức ở plan, mục "Clip: công thức đã chạy" (bản 3). Không chạy check.sh: không đổi nguồn của trang.
- **Open**: (1) chủ wiki duyệt bản 3 rồi mới quay đủ (khoảng 5 giờ cho 314 spell); (2) chỗ chứa: bản 3 trung bình khoảng 1,5–2 MB một clip, 314 clip có thể 500–600 MB, không vào `main`; (3) Lightning Lance bay qua đầu dummy khi nhắm vào ngực (đúng hành vi của phép, có thể nhắm thấp hơn cho phép bay); (4) các mục open của "tiếp 7" còn nguyên.
## 2026-11-14 (tiếp 9): Mechanics Stats lên `main`; clip bản 3 quay đủ, rồi tìm ra lỗi nhắm và quay lại
- **Bối cảnh**: chủ wiki duyệt clip bản 3 và hướng 2 của Mechanics ("duyệt, triển khai rồi merge"), chọn nhánh `workspace` để chứa clip.
- **Mechanics Stats** (commit 2254e2984): mục "One hit" thành 9 bước có icon, ba nhóm màu, cột sát thương co theo từng bước, bảng công thức và thanh trượt; điện thoại xếp dọc. Ảnh đã xem trong phiên này: `#mechanics/stats` 1440 và 375 (đủ 9 bước, cột 30 → 120 → 103,9 → 75 → 75 → 20), `#spells`, `#effects`, `#home` 1440.
- **Clip, chỗ chứa**: build chỉ lấy clip có id trong `build/clips/approved.json`, tệp nằm ở `clips/` của nhánh `workspace` (`build/clips_fetch.sh` lấy về `build/clips3`; CI đặt `LGW_CLIPS_REQUIRED` để không deploy khi thiếu clip đã duyệt).
- **Quay đủ bản 3**: 306 spell (314 trừ 8 spell tắt trong config: `irons_spellbooks:echoing_strikes`, `heartstop`, `peyroscythe:black_flame_wings`, `death_smoke`, `mundus`, `ryan_tempest_edge`, `refined_mod:hunters_mark`, `somakespells:reverberation`). Hai sửa ở bộ kiểm tra trong lúc quay: (1) độ mượt đo bằng khung lặp (lệch dưới 0,02 mức xám), vì `mpdecimate` coi cảnh tĩnh là giật; (2) Summon Ender Chest mở màn hình rương Ender và để nguyên, che 52 clip liền sau (#119–170); bộ dò cũ (điểm ảnh xám) không thấy màn hình nhỏ ở 1080p; bộ dò mới đo dải trời bị làm tối (độ sáng từ 135 trở lên xuống khoảng 55 khi có màn hình), 52 clip quay lại đều đạt từ 55,6 khung/giây.
- **Duyệt bằng mắt** (bảng 5 khung mỗi clip, cả 306): giữ 169, loại 137; lý do loại: 95 "không thấy gì", 8 ô Ars trống, 7 chỉ vài hạt, 4 chỉ số sát thương, 9 hiệu ứng ra ngoài khung hoặc che camera, còn lại lẻ tẻ. 169 clip giữ: trung bình 1,68 MB, tổng 284 MB, trung vị 59,5 khung/giây; Solar Chorus 27,3 (giật thật).
- **Nguyên nhân của nhóm "không thấy gì"**: thử với husk (sinh vật sống) thì lần đầu husk biến mất vì máy chủ ở độ khó peaceful; đặt easy thì husk đứng yên mà Blight, Root, Chain Lightning vẫn không ra gì, nên không phải do dummy. Đọc lại góc nhìn của người niệm (`data get entity RenderBot Rotation`): `[-90, -8.93]`, tức ngước lên 8,9°. `tp … facing x y z` chạy từ console tính góc từ **chân** (atan(1,1 ÷ 7) = 8,93°), trong khi Iron's dò mục tiêu bằng tia từ **mắt** theo hướng nhìn (`Utils.preCastTargetHelper`): tia đi qua đầu dummy, phép cần mục tiêu không niệm, phép bay vọt qua đầu dummy (Lightning Lance, Death Laser). Trong 21 spell của Iron's có gọi hàm đó, 14 bị loại; 7 vẫn hiện (Haste, Ice Block…; có lẽ vì chúng có cách niệm khác khi không có mục tiêu, chưa đọc mã để kiểm).
- **Sửa** (`pack_audit/spell_clips.py`): đặt góc bằng số, từ mắt (1,62) vào ngực (1,1): `tp RenderBot x -60 z -90 4.57`; độ khó theo mục tiêu (`--target husk` cần easy); lệnh `summon` không còn dấu cách thừa ở cuối (lỗi tôi gây ra khi thêm `--target`, làm dummy không xuất hiện ở lần thử đầu; loạt quay chính chạy bằng mã cũ nên không bị). Thử lại 6 spell trên dummy: Blight (vầng xanh), Root (rễ mọc), Chain Lightning (tia nối, 18), Devour (18), Fireball nổ tại dummy (34,8), Lightning Lance trúng (38,5).
- **Hệ quả**: cả 306 clip bản 3 nhắm lệch, nên quay lại cả loạt (đang chạy, khoảng 5,5 giờ, ra `clips_v4`); `approved.json` để rỗng cho tới khi duyệt lại, nên lần đưa lên này trang Spells chưa có clip. Công thức ở plan (bước 5, 8, 9).
- **Kiểm tra**: `bash build/patches/apply_all.sh` (exit 0); `bash build/check.sh` exit 0 (a11y và timing 0 lỗi, script 0 lỗi, site đủ tệp).
- **Open**: (1) duyệt 306 clip mới, đẩy clip được giữ lên `workspace` (`clips/`), ghi `approved.json`, check, merge; (2) Solar Chorus giật: quay lại riêng khi máy rảnh; (3) 169 clip bản 1 (khoảng 9,7 MB, `build/clips/*.mp4`) vào `main` theo lần merge này; build không dùng chúng (đọc `build/clips3`); chưa xoá, chờ chủ wiki quyết; (4) các mục open của "tiếp 7", "tiếp 8" còn lại (số liệu spell từ game sau khi config nạp, `gear_fx.py`, câu config về crit).
## 2026-11-14 (tiếp 10): clip bản 4 (nhắm từ mắt) quay đủ, duyệt, 184 clip lên tab Spells
- **Bối cảnh**: tiếp "tiếp 9": quay lại cả 306 spell với góc nhắm từ mắt, duyệt bằng mắt, đẩy clip được giữ lên `workspace`, gắn vào tab Spells.
- **Quay**: 306/306 clip ra `clips_v4` (1280×720, 60 fps). Container bị thu hồi một lần giữa chừng; khởi động lại sân quay bằng một script (Xvfb, máy chủ và client dưới libfaketime, chờ RenderBot vào, gửi F1 để ẩn HUD) rồi chạy tiếp. Bài học: luôn để một tác vụ nền mà harness theo dõi chạy suốt lúc quay, nếu không container bị thu hồi khi phiên im lặng.
- **Duyệt** (bảng 5 khung mỗi clip; clip khó quyết thêm bảng 10 khung; buff lên chính người niệm thì cắt khung ở độ phân giải đầy đủ): giữ 181, loại 125 (bản 3: giữ 169). Lý do loại, theo ghi chú khi duyệt: 61 không thấy gì (gồm 8 ô Ars trống), 20 ra ngoài khung hoặc che camera, 19 chỉ vài hạt, 13 chỉ một vầng sáng nhỏ trên ngực người niệm (Blood Rush, Combustion…: xem ở độ phân giải đầy đủ vẫn quá nhỏ để làm showcase), 4 chỉ số sát thương, 3 thú triệu hồi hiện rồi biến mất, 5 lý do khác. Thunderstorm: dò độ sáng từng khung (15 khung/giây), không khung nào có tia sét, chỉ tia lửa nhỏ, nên loại.
- **3 spell pha lê** (Crystalline Conduit, Geo Conductor, Weeping Cluster) mọc ở khối đầu tiên mà tia nhìn chạm tới, tức cột barrier sau dummy, nên ở bản 4 bị cắt ở mép phải. Thêm `--pitch` vào `spell_clips.py` (commit 66abbb0d8), quay lại với `--pitch 14` (`clips_v4p`): cả ba mọc đúng trên dummy, giữ cả ba. Tổng giữ **184**.
- **Đưa lên**: `build/clips/approved.json` 184 id; commit d3350d513 trên `workspace` thêm `clips/` (184 mp4 + 184 poster webp, 297 MB mp4; trung bình 1,61 MB; trung vị 59,7 khung/giây, thấp nhất Mechanized Predator 47,5). `build/clips_fetch.sh` lấy về đủ 184; sửa câu "about 500 MB" trong đầu script thành "about 300 MB" cho đúng.
- **Kiểm tra**: `bash build/patches/apply_all.sh` exit 0, `static/` có 184 clip; `bash build/check.sh` exit 0 (a11y và timing 0 lỗi, script 0 lỗi, "spell clips drawn on the Spells page, every file in static/"); ảnh đã xem: `#spells` 1440 và 375, `#spells/traveloptics:vortex_of_the_deep` 1440 và 375, `#spells/gtbcs_geomancy_plus:weeping_cluster` 1440. Ở 375, lần chụp đầu khung video đen; chụp lại chờ 4 s thì poster hiện (ảnh 960×540 tải được, `video.error` rỗng), tức chỉ là chụp sớm. Chromium của Playwright không phát H.264 nên không xem được clip chạy trong ảnh chụp; Chrome, Edge, Firefox, Safari phát được.
- **Open**: (1) 169 clip bản 1 (`build/clips/*.mp4`, khoảng 9,7 MB) vẫn trong `main`, build không dùng; chờ chủ wiki quyết giữ hay bỏ; (2) 61 clip "không thấy gì", phần lớn là Traveloptics (39 loại trên 69) và Iron's (30 trên 104): có thể cần điều kiện riêng (Wololo cần một con cừu; spell cận chiến, spell cần mục tiêu sống); chưa đọc mã từng spell; (3) Solar Chorus ở bản 4 bị loại vì thú triệu hồi che camera nửa clip (41,6 khung/giây); (4) 8 spell Ars (`ars_n_spells`) niệm ô trống, cần nạp glyph trước khi quay; (5) các mục open của "tiếp 7", "tiếp 8" còn lại.
## 2026-11-15: bỏ 169 clip bản 1 khỏi `main`; tìm cách quay các spell bị loại: thêm 49 clip (tổng 233)
- **Bối cảnh**: chủ wiki duyệt "bỏ clip cũ, tìm cách lấy được tất cả spell".
- **Clip cũ**: gỡ 169 tệp `build/clips/*.mp4` (bản 1, khoảng 9,7 MB) khỏi `main` bằng `git rm`; build đọc clip từ `build/clips3` (nhánh `workspace`), không đọc thư mục này. `build/clips/` chỉ còn `approved.json`.
- **Nguyên nhân của 122 spell bị loại ở bản 4**, mỗi cái đã kiểm bằng mã trong jar hoặc bằng clip thử:
  - spell Eldritch phải được học (`AbstractSpell.canBeCastedBy`: `requiresLearning` mà chưa `isLearned` thì không niệm): thêm `execute as RenderBot run learnSpell learn_all` lúc bắt đầu (Eldritch Blast, Sculk Tentacles, Telekinesis hiện ra);
  - `server.properties` của sân quay có `spawn-animals=false`, `spawn-npcs=false`: máy chủ xoá mọi động vật và dân làng mỗi tick, kể cả con được triệu hồi (kiểm bằng console: bò, sói, gấu, ngựa, gà đều biến mất ngay, husk và zombie ở lại). Đổi thành `true` (sinh tự nhiên vẫn tắt bằng gamerule `doMobSpawning`): Summon Horse, Summon Wolves, Wololo, Young for You hiện ra;
  - độ khó peaceful xoá quái thù địch vừa triệu hồi: các spell triệu hồi quái chạy ở easy (Warden, Sculk Snapper, các boss summon của Traveloptics);
  - 7 spell của Traveloptics bắt buộc cầm vũ khí riêng (`checkPreCastConditions` so món ở tay chính với `TravelopticsItems`): cầm đúng món (Apex Harvest, Galena Shatter, Shear of the Stars, Skypiercer hiện ra; Gyro Slash, Extinction, Supernova vẫn không);
  - camera: spell lớn hoặc thú triệu hồi bị cắt hay che ống kính: thêm camera `mid`, `wide`, `far`, `farup` (Black Hole), `sky` (bầu trời), `tclose` (cận mục tiêu), `behind` (Weeping Wall nhìn từ sau người niệm);
  - nhắm xuống sàn (`pitch` 14) cho spell mọc ở chỗ nhìn (Sculk Tentacles, Spectral Hammer trên một ô đá, Chaos Cradle, Overflow); dummy đứng gần cho spell cận chiến (`gap` 1,8: Flaming Strike);
  - mục tiêu là sinh vật sống hoặc thù địch (husk, cừu xanh, husk có AI), mục tiêu thứ hai (Psychic Bolt), niệm nhiều lần (Wall of Fire), triệu hồi Vex trước (Vigor Siphon), tắt bảng tên trên bản sao băng (Frost Step), bật chu kỳ ngày đêm (Made in Heaven);
  - lỗi của công cụ tìm ra trong lúc thử: trời đêm làm bộ dò giao diện tưởng có màn hình mở, bấm Escape và mở menu tạm dừng (Crimson Moon lần đầu); nay bỏ qua khi spell tự đặt giờ.
- **Mã** (`build/pack_audit/spell_clips.py`): bảng `SETUP` theo từng spell (vũ khí, mục tiêu, độ khó, góc nhìn, camera, khoảng cách, độ dài clip, lệnh trước và sau khi niệm), thêm `CAMS` và các mục tiêu `sheep`, `pig`, `husk_ai`; phần mô tả đầu file ghi yêu cầu `spawn-animals=true`.
- **Kết quả** (88 spell có thiết lập, quay 5 đợt, xem từng clip bằng bảng 10 khung): giữ 49, loại 39. Tổng clip trên trang Spells: 233 (184 cũ + 49). 4 poster chọn tay vì khung tự chọn bị vụ nổ che hoặc chưa có thú (Summon Horse, Glacier, Blood Howl, Black Fireball). `workspace` commit 7f104976b: thêm đúng 98 tệp, không sửa tệp cũ.
- **Không quay được**:
  - 34 spell không có cách nào cho ra hình đáng xem: 8 ô Ars (`ars_cross_1`–`8` chỉ là chỗ chứa phép Ars người chơi tự ghép rồi gắn vào sách, không có hiệu ứng riêng); 18 buff chỉ tăng chỉ số (Blessing, Permafrost, Charge…; Combustion cùng loại, quay thử cận cảnh vẫn không thấy gì, nên tính vào nhóm 39 bên dưới); Recall và Pocket Dimension (người niệm rời sân quay), Summon Ender Chest (chỉ mở giao diện rương), Planar Sight (chỉ đổi tầm nhìn của người chơi); Counterspell, Jet Steam, Spectral Blink, Tremor Step cần thao tác của người chơi thật;
  - 39 spell có thử mà vẫn không đạt: Call Forth the Dead King, Echo of the Abyss, Supernova, Extinction, Annihilation Geyser, Energy Beam (không ra gì); Thunderstorm (không tia sét nào lọt khung); Sonic Boom, Hydroshot, Rainfall, các spell kiếm của Refined (hiệu ứng quá nhỏ); ba spell Connection (không thấy dây nối); Sinfire Embrace (đòn `/damage` không tính là đòn cận chiến nên không bắt lửa); và các mục khác ghi trong `review5.tsv` của phiên.
- **Kiểm tra**: `bash build/patches/apply_all.sh` exit 0, `static/` có 233 clip; `bash build/check.sh` lần đầu exit 1 với một lỗi "#gear at 1440px: room not painted" (bước chờ tối đa 10 s để phòng được vẽ) trong lúc game client vẫn chạy và chiếm CPU; phiên này không đổi mã trang nào; tắt game rồi chạy lại: exit 0 (a11y và timing 0 lỗi, script 0 lỗi, "spell clips drawn on the Spells page, every file in static/"); ảnh đã xem: `#spells/irons_spellbooks:black_hole` và `#spells/traveloptics:primordial_steed` ở 1440, thẻ Glacier ở 375 (poster chọn tay hiện, `video.error` rỗng).
- **Open**: (1) 73 spell còn không có clip: thẻ của chúng có thể ghi một dòng vì sao (ví dụ "chỉ tăng chỉ số"), đó là đổi giao diện nên chờ chủ wiki duyệt; (2) các spell kiếm của Refined và Gyro Slash có lẽ cần đòn đánh thật (bot không vung được kiếm bằng lệnh); (3) Echo of the Abyss có thể cần nước; (4) các mục open cũ còn lại.
## 2026-11-15 (tiếp): "tìm mọi cách": thêm 25 clip spell (tổng 258 trên 306), bốn kỹ thuật quay mới
- **Bối cảnh**: chủ wiki yêu cầu tìm mọi cách cho 73 spell chưa có clip.
- **Đọc mã**: hai agent đọc bytecode của từng spell còn lại (ghi chú ở scratchpad của phiên, không vào repo); mọi điều dưới đây đã kiểm lại bằng clip hoặc console.
- **Nguyên nhân mới tìm ra**:
  - `/cast` vẫn chịu thời gian hồi của spell (Supernova 180 s, Call Forth the Dead King 3600 s, tính theo giờ game): mọi lần quay lại một spell trong vòng hồi đều không ra gì, nên nhiều kết quả "không thấy gì" ở các vòng thử trước là sai. Sửa: `clearCooldowns player RenderBot` và `clearRecasts player RenderBot` trước mỗi clip.
  - Annihilation Geyser và Energy Beam chỉ niệm được từ sách phép (`canBeCastedBy` từ chối mọi nguồn khác; Geyser còn đòi đúng sách Annihilator's Protocol): đặt sách vào ô curio rồi bấm phím niệm V thật.
  - Spell chỉ thay đổi cái người chơi thấy (Planar Sight, Pocket Dimension, Recall, Eek, Astral Sense, Spectral Blink): quay bằng mắt người chơi (camera `eyes`).
  - Spell cần người chơi thao tác: bấm phím thật qua XTEST (chạy nước rút cho Tremor Step, ngồi xuống cho Spectral Blink).
  - Buff chỉ tăng chỉ số: clip "trước và sau", tức tia phép cùng hệ trước buff, niệm buff, tia đó lần nữa, số sát thương trên dummy tăng (Charge: Magic Missile 11.4 lên 13.4; Combustion: Firebolt 7.2 lên 11.3; Blessing 9 lên 10.4; Blood Rush 5.1 lên 5.9; Earthbound, Permafrost 12.6 lên 14.5; Eldritch Gambit 18 lên 20.8).
  - Frostbite cần một sinh vật đóng băng hoàn toàn bị người niệm giết (husk `TicksFrozen:1000`); Sacrifice cần Vex của người niệm đứng yên cạnh mục tiêu; Touch Dig cần một khối quặng; Illusion Crazy cần con vật thứ hai cho husk quay sang đánh.
- **Mã** (`build/pack_audit/spell_clips.py`): `xinput` (phím, click, giữ nút chuột), camera `eyes`, `vfar`; mục tiêu `pyromancer`, `husk_frozen`, `none`; khoá `lead` (lệnh trước khi niệm), `nocast` (niệm bằng phím thật), `level`, `nogui`; `--difficulty`; ô sách phép được dọn trước mỗi clip; xoá hồi chiêu trước mỗi clip.
- **Kết quả**: thêm 25 clip (danh sách trong `approved.json`), tổng 258. 7 poster chọn tay (Frostbite, Planar Sight, Pocket Dimension, Thunderstorm, Eek, Rainfall, Evasion). `workspace` commit 792657261: thêm đúng 50 tệp, không sửa tệp cũ.
- **Còn 48 spell không có clip**:
  - 9 không thể hiện ra: 8 ô Ars (chỗ chứa phép người chơi tự ghép, không có hiệu ứng riêng) và Violent Skreech (hạt hiệu ứng của nó đến từ Alex's Mobs, pack không có);
  - Supernova, Extinction, Gyro Slash: ngôi sao và hố đen của Supernova hiện ra khi niệm từ console (đã chụp), nhưng không bao giờ hiện trong lần quay, kể cả khi cầm vũ khí lâu, xoá hồi chiêu, niệm mồi một lần trước, quay góc nhìn thứ nhất; chưa rõ vì sao (ghi nhận: lần `/cast` đầu tiên sau khi vừa đưa vũ khí vào tay không ra gì, lần thứ hai ra);
  - còn lại hiệu ứng quá nhỏ hoặc không thấy dù đã thử: các buff phản ứng khi bị đánh (Abyssal Shroud, Ambush Thorns, Floodgate, Reversal, Lingering Strain, Damned Demomans), ba spell Connection, Bloodmark, spell kiếm của Refined, Sonic Boom, Throw, Counterspell, Greater Heal, Gluttony, Spider Aspect, Summon Ender Chest (màn hình rương nhỏ trong khung), Echo of the Abyss, Jet Steam, Call Forth the Dead King, Despair, Ender Corruption, Evocation Fortitude, Submerge, Overgrowth, Blood Cut, Lightning Spear, Resonant Pulse, Ram Tchum (hạt hiệu ứng từ alshanex_familiars, pack không có), Fossilized Fury, Annihilation Resonance, Illusion Fear, Sinfire Embrace.
- **Kiểm tra**: `bash build/patches/apply_all.sh` exit 0, `static/` có 258 clip; `bash build/check.sh` exit 0 (chạy khi đã tắt game; a11y và timing 0 lỗi, script 0 lỗi); ảnh đã xem: `#spells/legendary_spellbooks:annihilation_geyser` và `#spells/irons_spellbooks:charge` ở 1440, thẻ Planar Sight ở 375 (poster chọn tay hiện, `video.error` rỗng).
- **Open**: (1) 48 spell trên; (2) Supernova, Extinction, Gyro Slash: thử quay ngay sau một lần niệm thành công từ console, hoặc tìm vì sao lần niệm trong chuỗi quay không tạo thực thể; (3) thẻ của spell không có clip có thể ghi lý do (đổi giao diện, chờ duyệt).
## 2026-11-15 (tiếp 2): thêm 26 clip spell (tổng 284 trên 306): niệm mồi, cuộn giấy, ô Ars, kẻ tấn công thật
- **Bối cảnh**: chủ wiki yêu cầu tiếp tục tìm cách cho 48 spell còn thiếu.
- **Chẩn đoán**: thêm `--diag` vào `spell_clips.py`: không quay, bật HUD, chụp màn hình góc nhìn người chơi 4 lần sau mỗi lần niệm để đọc thông báo lỗi của spell. Đọc được: Illusion: Be Fear "This spell requires a target" (chuồng barrier chặn tia nhắm), Echo of the Abyss "You must be underwater" (lệnh tp cùng tick với lần niệm), Bloodmark "point 1/4 … 4/4 marked … connected" (spell chạy, chỉ là camera không thấy).
- **Nguyên nhân mới tìm ra, kiểm bằng console và clip**:
  - vừa đưa vũ khí vào tay thì lần `/cast` đầu không ra gì, lần thứ hai mới ra (console thử hai lần). Thêm khoá `prime`: niệm bỏ một lần, chờ hết thời gian niệm, xoá hồi chiêu rồi mới quay. Supernova (ngôi sao, vụ nổ, hố đen), Extinction (thiên thạch), Gyro Slash ra hình nhờ cách này;
  - Call Forth the Dead King chỉ niệm được từ cuộn giấy (`canBeCastedBy`: chỉ `CastSource.SCROLL`); lần thử trước cuộn giấy bị cây gậy thay mất trước khi niệm (lệnh `pre` chạy trước lệnh đặt vật phẩm vào tay). Nay cuộn giấy nằm trong `hold`, giữ chuột phải suốt 15 s niệm: boss hiện ra;
  - 8 ô Ars (`ars_cross_1`–`8`) chạy một phép Ars Nouveau lưu trong NBT của vật phẩm (`arsnspells:cross_spells`, `proxy_pool_id` = số ô; `ArsCrossProxySpell.onCast` tìm ở ô sách phép rồi hai tay); người niệm ở creative để khỏi tốn mana Ars. Mỗi ô được gắn một phép ví dụ do phiên này chọn (lửa, sét, băng, gọi sói, nanh, gọi xương, vòng nanh, lửa lan); **clip là ví dụ, không phải phép cố định của ô**;
  - `/cast` nhận cấp vượt cấp tối đa trong config (Ender Corruption cấp 10 có amplifier 9): buff hệ quay "trước và sau" ở cấp 10 cho chênh lệch rõ (Ender Corruption 12.6 lên 16.7; Evocation Fortitude 15.7 lên 23.5; Submerge 12.6 lên 18.9);
  - buff phản ứng khi bị đánh cần kẻ tấn công thật: một husk có AI và Strength đứng sát người niệm (Abyssal Shroud né đòn, Floodgate sóng nước, Damned Demoman's nổ lửa khi máu thấp, Reversal phản đòn nhờ niệm lại liên tục mỗi 8 tick);
  - spell bay ra từ mắt người niệm quay bằng góc nhìn thứ nhất (Despair, Lightning Spear); Greater Heal và Gluttony quay góc nhìn thứ nhất có HUD (máu tụt rồi đầy lại; thanh mana 0 lên 26 trên 47 khi ăn, đã tắt hồi mana tự nhiên và thu nhỏ thanh mana bằng modifier, gỡ ở clip sau); Bloodmark quay từ trên cao (camera `top`).
- **Mã** (`build/pack_audit/spell_clips.py`): `--diag`, `--prime`, khoá `prime`, `hud`; `ARS_EXAMPLES` và `ars_staff()`; camera `top`; mục tiêu đứng yên lâu hơn cho buff phản ứng; mỗi clip gỡ chế độ creative, modifier mana và ô sách phép.
- **Kết quả**: thêm 26 clip, tổng 284. 13 poster chọn tay. `workspace` commit 72ec0a910: thêm đúng 52 tệp, không sửa tệp cũ.
- **Còn 22 spell không có clip** (đã thử, kết quả trong `review7.tsv` của phiên): Ambush Thorns, Annihilation Resonance, Aspect of the Spider, ba spell Connection, Blood Cut, Counterspell, Fossilized Fury, Frost Strike, Illusion: Be Fear, Jet Steam, Lingering Strain (chỉ thấy số sát thương bị chia nhỏ), Moon Slash, Overgrowth, Paralyzing Skreech (thiếu mod Alex's Mobs), Ram Tchum (thiếu mod alshanex_familiars), Resonant Pulse, Sonic Boom, Storm Blade, Summon Ender Chest (màn hình rương nhỏ), Throw.
- **Kiểm tra**: `bash build/patches/apply_all.sh` exit 0, `static/` có 284 clip; `bash build/check.sh` exit 0 (đã tắt game; a11y và timing 0 lỗi, script 0 lỗi); ảnh đã xem: `#spells/traveloptics:supernova`, `#spells/ars_n_spells:ars_cross_4` ở 1440, thẻ Call Forth the Dead King ở 375 (poster chọn tay hiện, `video.error` rỗng).
- **Open**: (1) 22 spell trên; (2) thẻ của 8 ô Ars có thể ghi "clip là một phép Ars ví dụ" (đổi giao diện, chờ duyệt); (3) clip góc nhìn thứ nhất chỉ đạt 27–33 khung/giây (Despair, Lightning Spear, Gluttony), thấp hơn camera CMDCam (khoảng 60).
## 2026-11-15 (tiếp 3): thêm 20 clip spell (tổng 304 trên 306)
- **Bối cảnh**: chủ wiki yêu cầu tiếp tục tìm cách cho đủ video.
- **Nguyên nhân mới tìm ra, kiểm bằng console, màn hình chẩn đoán hoặc clip**:
  - ba spell Connection: lần niệm thứ hai có nối (console tạo được `connection_chain_visual`, chụp thấy xích xanh), nhưng con husk thứ hai đứng sau mục tiêu nên dây nối chạy thẳng về phía ống kính, nhìn đầu mút thì không thấy. Nay con thứ hai đứng cạnh đường giữa người niệm và mục tiêu (`SECOND_SIDE`), camera `mid`; giữa hai lần niệm xoá hồi chiêu và recast;
  - Ambush Thorns: đòn đánh trong lúc đang niệm (30 tick) làm hỏng lần niệm; nay các đòn bắt đầu sau khi niệm xong;
  - Jet Steam cần đang lượn bằng elytra (`isFallFlying`): người niệm mặc elytra (khoá mới `gear`, chạy sau khi mặc áo choàng), dịch lên cao, nhấn nhảy hai lần để mở cánh, rồi niệm; camera `jetc` đặt cạnh đường bay;
  - Overgrowth: buff tăng sát thương cung, nên clip "trước và sau" dùng một phát cung thật (giữ chuột phải): 8 trước buff, 72 sau buff ở cấp 10;
  - Counterspell: một Vex do dummy triệu hồi (sinh vật phép) bị xua tan; Aspect of the Spider ở cấp 30 với dummy bị trúng độc (11.2 lên 19.8); Illusion: Be Fear dùng con heo (husk thù địch vẫn lao vào đánh) và tăng spell power gấp 10 để nỗi sợ kéo dài;
  - spell có hiệu ứng nhỏ bay từ tay người niệm (Sonic Boom, Throw, Moon Slash, Storm Blade, Frost Strike, Blood Cut, Resonant Pulse): quay góc nhìn thứ nhất và cắt phóng to giữa khung (khoá mới `crop`, ffmpeg cắt 960×540 ở giữa ảnh 1920×1080 trước khi thu về 1280×720). Sonic Boom hiện rõ các vòng sóng xanh; Moon Slash hiện vệt trăng lưỡi liềm;
  - Summon Ender Chest: góc nhìn thứ nhất, phóng to, rương có đồ sẵn;
  - Lingering Strain: cùng một đòn 20 trước buff hiện một số 20, sau buff thành bốn số 5;
  - Ram Tchum: clip **tối thiểu** (chỉ thấy số sát thương 9.7 trên dummy đứng gần), vì vòng hạt âm thanh của spell đến từ mod alshanex_familiars, pack không có.
- **Mã** (`build/pack_audit/spell_clips.py`): khoá `gear` và `crop`; camera `jetc`; `SECOND_SIDE`; biến `%(Zm2)d`; dọn 18 mục SETUP trùng khoá (mục sau vốn đã thắng trong dict, nên hành vi không đổi; kiểm bằng cách nạp module và đếm khoá: 119 mục, 0 trùng).
- **Kết quả**: thêm 20 clip, tổng 304. 11 poster chọn tay. `workspace` commit 4f4bcc74e: thêm đúng 40 tệp, không sửa tệp cũ.
- **Còn 2 spell không có clip**:
  - Paralyzing Skreech (`traveloptics:violent_skreech`): **không làm gì trong pack này**. `ViolentSkreechSpell.onCast` (gói `compat`) gọi hạt `alexsmobs:skulk_boom` trước mọi thứ khác; pack không có Alex's Mobs. Kiểm trên console: niệm cấp 8 vào husk 20 máu, husk vẫn 20 máu, không có hiệu ứng nào. Không có gì để quay;
  - Annihilation Resonance: hiệu ứng chỉ nổ khi người niệm đánh chí mạng cận chiến (nhảy rồi chém lúc đang rơi). Ba lần thử bằng phím thật (giữ phím nhảy 3 tick, click chuột trái) đều chỉ thấy nhát chém, không thấy vụ nổ; dừng theo quy tắc thử hai lần cùng hướng.
- **Kiểm tra**: `bash build/patches/apply_all.sh` exit 0, `static/` có 304 clip; `bash build/check.sh` exit 0 (đã tắt game; a11y và timing 0 lỗi, script 0 lỗi); ảnh đã xem: `#spells/irons_spellbooks:sonic_boom`, `#spells/somakespells:chain_connection` ở 1440, thẻ Illusion: Be Fear ở 375 (poster chọn tay hiện, `video.error` rỗng).
- **Open**: (1) Paralyzing Skreech không hoạt động trong pack (thiếu Alex's Mobs): có thể ghi trên trang spell, đó là thông tin mới cho người đọc, chờ chủ wiki quyết; (2) Annihilation Resonance: thử bot đánh chí mạng bằng cách khác (đặt người niệm rơi từ trên cao rồi click); (3) Ram Tchum là clip tối thiểu; (4) các mục open cũ.
## 2026-11-15 (tiếp 4): các hệ phép khác của pack; bước 1: tab con Goety (209 focus)
- **Bối cảnh**: chủ wiki muốn "đầy đủ tất cả phép thuật của tất cả mod" kèm video. Kiểm kê modpack đầy đủ (383 mod): tab Spells đã có đủ mọi spell của hệ Iron's (314, khớp registry); ngoài ra có ba hệ phép riêng chưa có trên wiki: Goety (focus), Ars Nouveau (glyph), Brutality. Chủ wiki chọn làm cả ba, Goety trước, mỗi hệ một tab con. Kế hoạch: `docs/plans/2026-11-15-spell-systems.md`.
- **Nguồn số liệu**: mở rộng `lgw_registry.js` (bản xuất từ game), chạy lại trong server đầy đủ: thêm `goety` (211 item có `getSpell()`; 209 là focus, `goety:soul_healer` và `goetyawaken:starless_night` không phải focus), `ars` (170 glyph: Ars Nouveau 81, Adam's Ars Plus 36, Ars Elemental 27, Too Many Glyphs 14, Ars Omega 4, Not Enough Glyphs 3, Ars Additions 3, Tome of Blood 2) và `brutality` (26 spell trong registry, dù jar có 30 lớp). Chép vào `patches/game_registry.json`, giữ nguyên phần effects và spells cũ (bản mới chỉ khác thứ tự modifier do HashMap).
- **Đếm trước bằng lang file sai ở chỗ**: thiếu ba addon Ars (Too Many Glyphs, Ars Omega, Not Enough Glyphs), thiếu Goety Delight (9 focus) và 6 focus của Linggango Tweaks; danh sách đúng là bản xuất.
- **Mã**: `pack_audit/spell_systems.py` (Goety: tên, mô tả `.info`, mod, loại phép, chi phí linh hồn, thời gian niệm, hồi chiêu; icon từ texture layer0 của model item, 209/209); `wiki_data.py` thêm `window.GSPL`, `GSPLI`; `app.js` thêm hàng tab con (`SPSYS`, `spellsTabs`) và `goetySpells` (tìm, lọc loại, lọc mod; thẻ: chi phí linh hồn, niệm: Tức thì / số giây / Giữ khi 72000 tick, hồi chiêu); `#spells/<chữ>` không phải tên tab vẫn mở Iron's với ô tìm đã điền (trang Effects đang dẫn kiểu này). 6 câu mới dịch vi, ru, pt, es (`merge.py --domain ui --pairs`); "Goety" giữ tiếng Anh.
- **Invariant**: `checks/spells.js` thêm khối Goety: trang khớp hai chiều với focus trong bản xuất, số liệu khớp bản xuất, mỗi loại có màu, tab con đánh dấu đúng, `#spells/<id>` vẫn mở Iron's.
- **Kiểm tra**: `bash build/patches/apply_all.sh` exit 0; `bash build/check.sh` exit 0 (invariant 0, a11y 0, script 0); ảnh đã xem: `#spells/goety` 1440 (209 trên 209, icon, số liệu) và 375, `#spells` 1440.
- **Open**: (1) clip cho 209 focus Goety (bước 3 của kế hoạch: cần thêm Goety và các addon vào server và client quay, niệm bằng focus trong wand); (2) Ars Nouveau, Brutality (bước 1–3); (3) Annihilation Resonance, Paralyzing Skreech như mục trước.
## 2026-11-15 (tiếp 5): tab con Ars Nouveau (170 glyph); sân quay niệm được focus Goety
- **Bối cảnh**: tiếp kế hoạch `docs/plans/2026-11-15-spell-systems.md` (chủ wiki duyệt: cả ba hệ, Goety trước, mỗi hệ một tab con).
- **Ars Nouveau, dữ liệu** (`pack_audit/spell_systems.py`, phần `ars`): 170 glyph theo bản xuất từ game (GlyphRegistry): Ars Nouveau 81, Adam's Ars Plus 36, Ars Elemental 27, Not Enough Glyphs 21, Ars Additions 3, Tome of Blood 2. Loại theo type index của glyph: 11 form, 109 effect, 27 augment, 23 filter. Mana và bật/tắt lấy từ bản xuất; 2 glyph bị tắt trong config pack (Annihilate, Limitless của Adam's Ars Plus).
  - Tier: bản xuất in ra object `SpellTier@…` thay vì số. Tier lấy từ config của pack (`config/<ns>/<glyph>.toml`, `glyph_tier`); đã đối chiếu: 3 object trong bản xuất ứng đúng 3 tier của config (65 glyph tier 1, 57 tier 2, 48 tier 3), không lệch cái nào. Script assert điều này.
  - Glyph `arsomega:` và `toomanyglyphs:` do jar Not Enough Glyphs đăng ký, nên tên mod lấy theo jar chứa assets của namespace đó.
  - Mô tả 170/170, icon 170/170.
- **Trang**: `#spells/ars`. Mã tab Goety được gộp thành một hàm `sysSpells` dùng chung cho Goety và Ars (trường và bộ lọc của từng hệ nằm trong `SYSP`). Id phần tử của Goety giữ nguyên (`#gq`, `#gy`, `#gpl`…); Ars dùng `#aq`, `#ak`, `#ar`, `#am`, `#apl`. Ars lọc theo loại, tier, mod; glyph tắt hiện mờ kèm ghi chú như Iron's. Thêm 8 chuỗi i18n (vi/ru/pt/es), 4 chuỗi khác đã có sẵn.
- **Invariant** (`checks/spells.js`, khối Ars): khớp hai chiều với glyph trong bản xuất; mana, bật/tắt, loại khớp bản xuất; tier từ 1 đến 3 và mỗi object SpellTier chỉ một tier; mỗi loại có màu; trang vẽ 40 thẻ, đếm "170 of 170", tab con đánh dấu đúng, lọc tier 3 cho ra 48. Clip phải thuộc một trong ba tab.
- **Sân quay Goety** (`pack_audit/spell_clips.py --system goety`):
  - Goety không có lệnh niệm, nên người niệm niệm như người chơi: chế độ creative (đọc bytecode `DarkWand.use`: creative bỏ qua kiểm soul energy), cầm Dark Wand có focus, bấm chuột phải (phép tức thì), giữ bằng thời gian niệm cộng 10 tick (phép nạp), giữ 5 s (phép giữ, cast 72000).
  - Focus nằm trong capability của wand (`ForgeCaps.Parent`). Lệnh item không đặt được phần này. 1.20.1 cũng không có slot `contents` cho item entity (thử: "Unknown slot"). Cách dùng: đặt barrel có wand+focus dưới sàn, rồi `item replace … from block … container.0`. Console báo "Replaced a slot on RenderBot with [Dark Wand]".
  - Mặc định theo loại phép (bản xuất `kind`): phép triệu hồi nhắm husk thù địch (minion có cái để đánh; Vexing thử với dummy thì vex chỉ bay quanh), phép khối nhìn xuống sàn 35°, phép chạm đứng gần 1.5 khối.
  - Server quay cần thêm Patchouli (crash `NoClassDefFoundError: vazkii/patchouli/api/PatchouliAPI`) và Ending Library cho Goety Revelation.
  - Clip thử đã xem: Soul Bolt bay trúng dummy (số 4); Vexing triệu hồi vex.
- **Kiểm tra**: `bash build/patches/apply_all.sh` exit 0; ảnh đã xem: `#spells/ars` 1440 và 375 (icon, mô tả, mana, tier, glyph tắt), `#spells/goety` 1440 (không đổi sau khi gộp mã); `checks/spells.js` chạy riêng 0 lỗi.
  - `bash build/check.sh` exit 1 với đúng một lỗi đo thời gian (`#mechanics: long task 209 ms`, giới hạn 200) trong lúc game quay vẫn chạy nền. Trang Mechanics không đổi trong lần này. Chạy riêng `node build/a11y_check.js` thì 0 lỗi. Các phần khác của check.sh: invariant 0, page text 0, script 0, site 0.
- **Open**: (1) quay 209 focus Goety (đang chạy, xem rồi mới duyệt); (2) clip Ars (glyph ghép thành phép ví dụ, augment quay có/không); (3) Brutality (26 phép); (4) Annihilation Resonance, Paralyzing Skreech như các mục trước.
## 2026-11-15 (tiếp 6): tab con Brutality (26 phép)
- **Dữ liệu** (`spell_systems.py`, phần `brutality`): 26 phép theo bản xuất từ game (SpellRegistry của Brutality): Cosmic 6, Brimwielder 5, Umbrancy 5, Celestia 5, Voidwalker 5. Cách niệm theo phân loại đầu tiên: 17 instant, 5 continuous, 4 channelling.
  - Công thức đọc từ bytecode `IBrutalitySpell.getActualCooldown`, `getActualManaCost`, `getActualCastTime`, `getFinalDamage`: giá trị = gốc + hệ số × cấp, rồi mới nhân với curio và thuộc tính của người niệm. Cooldown và cast time tính bằng tick (`checkCooldown` chia số tick còn lại cho 20). Thẻ ghi giá trị gốc và phần cộng mỗi cấp.
  - Tên và mô tả lấy từ lang `spell.brutality.<tên>[.description.N]`; icon lấy từ texture của `getIcon()`.
  - 3 phép Umbrancy (Crescent Dart, Crescent Scythe, Piercing Moonlight) có đăng ký nhưng jar không có tên, mô tả hay icon. Thẻ dùng tên suy từ id và ghi rõ điều này.
- **Trang**: `#spells/brutality` dùng chung `sysSpells` (lọc theo trường phái và cách niệm). Nhãn phân loại "Target" đổi thành "Targeted" vì chuỗi "Target" đã có bản dịch mang nghĩa khác ("Bia Bắn"). Thêm 10 chuỗi i18n.
- **Invariant** (`checks/spells.js`, khối Brutality): khớp hai chiều với bản xuất; số gốc, hệ số mỗi cấp, trường phái, cách niệm, phân loại khớp bản xuất; mỗi trường phái có màu, mỗi phân loại có nhãn; trang vẽ đủ thẻ, đếm "26 of 26", tab con đánh dấu đúng.
- **Kiểm tra**: `apply_all.sh` exit 0; `checks/spells.js` chạy riêng 0 lỗi; ảnh đã xem: `#spells/brutality` 1440 và 375.
  - `bash build/check.sh` exit 1, đúng một lỗi a11y (`contrast: no .chip .n text to test on #home`). Lần trước là một lỗi khác (`long task`), cũng trong lúc game quay chạy nền (đã hạ ưu tiên, vẫn chiếm CPU). Chạy riêng `node build/a11y_check.js` thì 0 lỗi. Các phần khác 0 lỗi.
  - Kết luận: kiểm a11y nhạy với tải máy. Lần sau nên tắt hẳn game trước check.sh, hoặc chạy lại riêng a11y.
- **Open**: clip Brutality (`/brutality spell add` đưa phép vào tome đang cầm; cần thử cách niệm), cùng các mục Open của "tiếp 5".
## 2026-11-15 (tiếp 7): 92 clip Goety lên site; sân quay sẵn chế độ Ars và Brutality
- **Quay Goety** (`spell_clips.py --system goety`): đã quay 132/209 focus, theo thứ tự id.
  - Lượt quay nền dừng ở clip 132 vì chạm giới hạn 2 giờ của môi trường. Lệnh quay chạy tiếp được từ chỗ dừng.
  - Mỗi clip mất khoảng 1,3 phút.
- **Duyệt** 127 clip đầu, xem tấm ảnh 1 khung/giây cho từng clip (bảng ghi trong scratchpad `goety_review.tsv`): 92 dùng được, 29 quay lại, 2 cần chế độ survival, 4 không quay được.
  - **Không quay được**: Command, Order, Troop cần lưu một servant (hoặc loại servant) vào focus trước bằng chuột trái; Recall cần lưu một vị trí trước bằng chuột phải lên một số loại khối.
  - **Lỗi chung, đã sửa trong mã**:
    - phép triệu hồi: minion xuất hiện vài giây sau khi niệm xong (Blasting niệm 3 s, minion đứng dậy ở giây 9 của clip 11 s). Clip triệu hồi nay dài bằng thời gian niệm + 10 s, tối đa 16 s;
    - khiên Bulwark còn trên người niệm suốt 4 clip sau (Burrowing, Call, Carrion, Charge). `effect clear` không xóa được, vì đây không phải hiệu ứng thuốc. Bốn clip này quay lại.
  - **Dựng cảnh riêng** (SETUP), mỗi mục kèm lý do trong mã:
    - phép chạm và nổ quanh người niệm: đặt husk cách 1.5 khối (Banish, Charge, Fire Blast, Frost Nova, Shockwave, Temblor Clap, Trembling, Water Whip);
    - dummy không di chuyển được, nên dùng con heo (Telekinesis, Wind Blast);
    - camera xa hơn: Blink, Barricade, Ghastly, Guardian, Overgrowth, Phantasm (Phantasm quay ban đêm vì phantom cháy dưới nắng chiều);
    - bắn xuống sàn để tạo quả cầu sáng: Glow Light, Soul Light;
    - đặt khối để phép tác động: đá cuội cho Pulverize, bậc thang cho Rotation;
    - kiếm ở tay trái cho Sword;
    - menu phóng to ở góc nhìn thứ nhất: Crafting, Ender Chest;
    - survival có HUD để thấy thanh giáp/tim: Iron Hide, Soul Heal (creative ẩn các thanh này; năng lượng linh hồn đặt bằng `/goety soul set`; cách này chưa thử).
- **Lên site**: 92 clip lên nhánh `workspace` (commit 8535e82aa, đúng 184 tệp mới), `approved.json` từ 304 thành 396 id. Đã xem `#spells/goety` ở 1440 và 375: thẻ có clip và poster.
- **Invariant sửa**: `checks/spells.js` còn một dòng cũ đòi mọi clip phải là spell của Iron's, nên báo sai 92 lỗi. Đã bỏ dòng đó; khối kiểm phía dưới đã đòi mỗi clip thuộc một tab bất kỳ (Iron's, Goety, Ars, Brutality).
- **Kiểm tra**: `apply_all.sh` exit 0; `bash build/check.sh` exit 0 (đã tắt game: invariant 0, a11y 0, script 0, site 0 tệp thiếu). Lần này a11y không lỗi nào, xác nhận hai lỗi a11y trước là do máy bận.
- **Chuẩn bị quay Ars và Brutality** (mã có rồi, chưa chạy thử):
  - `--system ars`: Creative Spell Book chứa phép đặt bằng NBT (theo `SpellCaster.writeTag` và `Spell.serialize`, mã nguồn Ars nhánh 1.20). Người niệm ở creative được bỏ qua kiểm mana (`SpellResolver.enoughMana`). Mỗi glyph được đặt vào một phép nhỏ (`ars_stage`); augment niệm hai lần trong cùng clip, không có rồi có augment.
  - `--system brutality`: tome đúng trường phái, phép đặt bằng NBT (`SpellStorage`). Mana nạp qua thuộc tính `brutality:max_mana` và `mana_regen`, vì Brutality không bỏ qua mana khi ở creative.
  - Sân quay cần thêm 9 jar: Adam's Ars Plus, Ars Additions, Ars Elemental, Not Enough Glyphs, Tome of Blood, Blood Magic (Tome of Blood cần), Brutality, Terramity, Photon (Brutality cần).
- **Dung lượng site**: hiện khoảng 635 MB (GitHub Pages giới hạn 1 GB). Ước tính đủ 209 clip Goety thì khoảng 810 MB, thêm Ars và Brutality (khoảng 196 clip) sẽ vượt 1 GB. Cần quyết cách làm trước khi đưa clip Ars và Brutality lên.
- **Open**: (1) quay nốt 77 focus Goety và 31 clip quay lại (blackguard, blasting, blazing, carrion, burrowing, call, charge, banish, blink, barricade, crafting, ender_chest, fire_blast, frost_nova, ghastly, glow_light, guardian, overgrowth, phantasm, pulverize, rotation, shockwave, soul_light, iron_hide, soul_heal, sword, telekinesis, temblor_clap, trembling, water_whip, wind_blast; tất cả là `goety:<tên>_focus`), duyệt rồi đưa lên; (2) clip Ars và Brutality: thêm 9 jar vào sân quay, chạy thử, quay, duyệt; (3) dung lượng site như trên.
## 2026-11-16: 178 clip Goety; nén lại mọi clip ở CRF 28
- **Nén** (chủ wiki giao "chọn cách nén tối ưu"): H.264 CRF 28, preset slow, tune animation; giữ 1280x720 và 60 fps.
  - Thử trên 4 clip mẫu (Fireball, Blizzard, Vexing, Ignite), tính so với bản CRF 23 medium đang dùng:
    - CRF 26: 68% dung lượng, SSIM 0.984–0.988;
    - CRF 28: 54% (52% với tune animation), SSIM 0.978–0.983;
    - CRF 30: 44%, SSIM 0.970–0.977, sàn nhà bắt đầu mờ khi xem cận.
  - Giữ H.264, không đổi sang AV1 hay VP9, vì Safari không phát được ổn định hai codec đó.
  - `spell_clips.py` nay ghi thẳng ở thiết lập mới. Script mới `pack_audit/clips_reencode.py` nén lại các clip cũ: đọc CRF trong SEI của x264, clip nào chưa CRF 28 thì nén, chạy tiếp được nếu bị dừng.
  - Kết quả: 482 clip từ 471 MB (396 clip) còn 373 MB; `static/` của site khoảng 395 MB, xa giới hạn 1 GB của GitHub Pages.
- **Goety**: đã quay đủ 203 focus (6 focus của Linggango Tweaks còn chờ, xem dưới). Duyệt từng clip, kể cả 3 lượt quay lại:
  - **178 dùng được**, đều lên site;
  - **14 không quay được**:
    - Command, Order, Troop, Call: phải lưu servant vào focus trước;
    - Recall: phải lưu một vị trí trước;
    - Access: phải gắn một Ender Access Lectern trước;
    - Dementor, Dragon Nirvana, Dragon Skyrocket, Nether Meteor, Shadow Clone: focus mang phép rỗng (EmptySpell, cast -1), chính mod mô tả là "Nothing.";
    - Banish, Charge: phép chạm, thử 2 cách (husk + camera bên, husk + góc nhìn người chơi) đều không có tác dụng, nên dừng;
    - Grass Cutting: cỏ đặt bằng lệnh không đứng được, không có gì để cắt;
  - **11 chưa rõ nguyên nhân** (clip không hiện gì): Iron Hide, Lightning Spear, Water Spear, Agony, Chip, Chip Rain, Desert Plagues, Fate Dice, Ghost Missile, Swamp Mine, Love and Fertility.
    - Hai lần chạy chẩn đoán (`--diag`) đều chụp ra màn hình không có HUD, nên không đọc được thông báo lỗi. Đã dừng theo quy tắc 2 lần.
    - Nguyên nhân: Iron Hide đứng đầu danh sách và có cờ `hud`; cờ này bật/tắt HUD bằng F1, còn chế độ chẩn đoán bỏ qua lần bật lại. Đã sửa: `--diag` nay bỏ qua cờ `hud`.
- **Trạng thái còn sót sang clip sau** (tìm ra khi duyệt, đã sửa trong mã):
  - khiên Bulwark: còn 4 clip sau;
  - kiếm ở tay trái của clip Sword: còn 8 clip sau. Nay dọn tay trái trước mỗi clip;
  - quyền lich của Champion: được cấp rồi thu hồi ngay trong chính clip đó;
  - menu tạm dừng: hai clip survival nhìn xuống sàn làm màn hình tối, `gui_open()` tưởng có menu đang mở và bấm Escape, mở ra menu tạm dừng. Hai clip này nay bỏ bước kiểm menu.
- **Dựng cảnh mới**:
  - menu phóng to: Crafting, Ender Chest;
  - survival có HUD: Soul Heal (thấy tim hồi);
  - cừu xanh: Wololo;
  - lúa non, lúa chín, đất, cây non cho các focus làm nông của Goety Delight;
  - cấp quyền lich cho Champion;
  - camera rộng hoặc xa: Sandstorm, Heretic, Blood Rain, Great Meteor;
  - thời gian niệm 10 s: Desert Plagues.
- **Kiểm tra**:
  - `workspace` commit 9ba134577: 568 tệp đổi, gồm 396 clip cũ nén lại, 86 clip Goety mới và 86 poster.
  - `approved.json` từ 396 thành 482 id.
  - `apply_all.sh` exit 0; `bash build/check.sh` exit 0 (đã tắt game; invariant 0, a11y 0, script 0).
  - Ảnh đã xem: `#spells/goety` lọc Goety Delight ở 1440. Phát thử Fireball và Tree Growth trong trang: video 1280x720, thời gian chạy tiếp.
- **Sân quay**: đã chép thêm 12 jar (5 addon Ars, Blood Magic, Brutality, Terramity, Photon, Linggango Tweaks, Class API, Class Enhancement) vào server và client quay. Chưa khởi động lại với các jar này.
- **Open**:
  - (1) 6 focus Linggango Tweaks;
  - (2) clip Ars (170 glyph, trừ 2 glyph pack tắt) và Brutality (26);
  - (3) chạy lại chẩn đoán 11 focus nói trên (mã đã sửa, khoảng 12 phút).
## 2026-11-17: clip Ars Nouveau (123) và Brutality (23) lên site
- **Ars Nouveau** (`spell_clips.py --system ars`): quay 168 glyph. Không quay 2 glyph mà config pack tắt (Annihilate, Limitless). Duyệt từng giây, có 2 lượt quay lại.
  - **123 dùng được.**
  - **45 không quay được**, mỗi glyph có lý do ghi trong bảng duyệt. Chia ba nhóm:
    - (a) Hiệu ứng không có gì để thấy trên sân quay (17 glyph): Soul Rime, Swap Target, Open Domain (chỉ đổi glyph Domain), Life Link, Summon Filter, Watery Grave (cần nước), Bounce, Glide, Slowfall (cần đang rơi), Fortune, Name, Sense Magic, Sensitive, Pierce, Split (với một mục tiêu thì không khác gì), Item Filter, Ten Shadows (phải thuần hoá qua ritual trước).
    - (b) Cần vật phẩm sân quay không có: Mark, Recall (cần Reliquary).
    - (c) Thử 2 lần không thấy tác dụng, nên dừng theo quy tắc: Blue Flame, Eruption, Fracture, Summon Undead (Adam's), Prop Detonate, Retaliate, Aquatic Filter, Charm, Envenom, Poison Spores, Propagate Arc, Evaporate, Gravity, Gust, Harvest, Heal, Redstone Signal, Flatten, Trail.
    - Thêm 6 glyph mới thử 1 lần: Wind Shear, 4 glyph Propagate, Is Baby Filter.
  - **Cách quay**: mỗi glyph đặt trong một phép nhỏ (`ars_stage`):
    - form đi kèm Harm;
    - augment niệm 2 lần trong một clip, lần đầu không có augment, lần sau có (ví dụ Amplify 5 rồi 7; Dampen 5 rồi 3; AOE từ một khối thành bức tường);
    - filter bắn vào đúng loại mục tiêu: husk, quỷ lửa magma, dơi, drowned, nhện, cừu đứng yên.
    - 40 glyph có cách dựng riêng (`ARS_SETUP`), mỗi cách lấy từ mô tả của chính glyph trong jar.
- **Brutality** (`--system brutality`): 26 phép. Người niệm cầm tome đúng trường phái; phép đặt vào tome bằng NBT. Mana nạp bằng thuộc tính, chờ 6 s.
  - **23 dùng được.**
  - **3 không quay được**:
    - Heavenly Flight: chỉ cho khả năng bay, người niệm không tự cất cánh;
    - Dematerialize: husk không bị xoá, cả khi 1000 máu lẫn 20 máu (thử 2 lần);
    - Piercing Moonlight: niệm thì client crash. Tôi không thử lần 2 để giữ sân quay; jar cũng không có texture cho phép này.
- **Lỗi sân quay tìm ra và đã sửa**:
  - Phần không khí phía trên sàn không được dọn: lửa, khối, nước của lần quay trước ở cùng chỗ còn sót sang clip sau. Nay dọn 10 khối phía trên sàn.
  - Conjure Terrain là glyph của Ars Elemental, nhưng mã ghi sai namespace, nên phép mẫu cho AOE mất glyph đó.
  - Mô tả của Iceburst trong bản xuất chỉ là một dấu cách. Nay lấy từ file lang; invariant mới trong `checks/spells.js` kiểm "không glyph nào có mô tả rỗng".
  - Phép nhắm mục tiêu cần tâm ngắm nằm trên con vật. Con heo thấp hơn tầm nhắm nên tâm ngắm đi qua đầu nó; nay dùng husk.
  - Hai phép hồi máu: người niệm bị trừ máu trong 6 s chờ mana nên đã tự hồi đầy. Nay trừ máu 1 s trước khi niệm.
- **Không đưa lên**: 6 focus Goety của Linggango Tweaks. Jar này cần thêm L2 Hostility và các thư viện L2 trong sân quay. Đã thử thêm L2 Library và L2 Complements, server vẫn crash (thiếu `l2hostility`), nên đã gỡ lại.
- **Kiểm tra**:
  - `workspace` commit eda7ce861: thêm đúng 292 tệp (146 clip, đều CRF 28).
  - `approved.json` từ 482 thành 628 id.
  - `apply_all.sh` exit 0; `static/` 465 MB.
  - `bash build/check.sh` exit 0 (đã tắt game; invariant 0, a11y 0, script 0).
  - Ảnh đã xem: `#spells/ars` 1440 và `#spells/brutality` 375, thẻ có clip. Phát thử Summon Wolves và Star Stream trong trang: video 1280x720, thời gian chạy tiếp.
- **Open**:
  - (1) 6 focus Linggango Tweaks: cần thêm L2 Hostility và các phụ thuộc của nó vào sân quay;
  - (2) 11 focus Goety chưa rõ nguyên nhân (mục 2026-11-16);
  - (3) các glyph và phép thử 1 lần ở trên có thể thử lần 2;
  - (4) Annihilation Resonance, Paralyzing Skreech như các mục trước.

## 2026-11-17: Spells thành một thư viện cho 709 phép; lý do cho mọi phép không có clip; thêm 4 clip Goety Awaken
- **Trang Spells mới** (bố cục "thư viện 3 cột" chủ wiki chọn; spec `docs/plans/2026-11-17-spell-library.md`):
  - Một ô tìm kiếm cho cả 4 hệ, chip hệ có số đếm (All 709, Iron's 306, Goety 209, Ars 168, Brutality 26).
  - Cột trái: chip lọc có số đếm sống (Clip, School/type/kind, How it is cast, Rarity của Iron's, Tier của Ars, Mod). Số trên chip là số phép sẽ hiện nếu bấm, với các bộ lọc khác giữ nguyên.
  - Cột giữa: mỗi phép một hàng (icon trong ô slot, tên, nhóm theo màu, hệ, chi phí, hồi chiêu; dấu ▶ ở góc ô khi có clip). Hiện 60 hàng đầu, cuộn tới đâu nạp tới đó. Sắp xếp theo tên, nhóm, chi phí, hồi chiêu.
  - Cột phải: phép đang chọn (clip tự phát, tắt tiếng, lặp; mô tả trong khung tooltip vanilla; các chỉ số trong ô slot; hiệu ứng nó gây ra; lý do khi không có clip; nút Previous/Next).
  - Điện thoại: danh sách một cột, chi tiết mở phủ màn hình, có nút "← Back to the list"; 761–1180 px: bộ lọc gập lên trên, hai cột.
  - Link: `#spells/<id>` mở phép đó (link từ trang Effects vẫn đúng), `#spells/<hệ>` mở một hệ, chữ khác thành từ khoá tìm. Chọn một hàng đổi địa chỉ bằng `replaceState`: trang không vẽ lại, không nhảy lên đầu.
  - Code: `app.js spellsPage` + `spellRows()` (gộp SPL, GSPL, ASPL, BSPL thành một kiểu hàng); CSS "spells: the library" trong `style.game.css`; 35 câu UI mới đã dịch vi/ru/pt/es.
- **Lý do không có clip**: `build/clips/noclip.json` (77 phép: Iron's 2, Goety 27, Ars 45, Brutality 3), lấy từ các lần duyệt clip trước. `patches/wiki_data.py` assert: mọi phép đang bật có clip đã duyệt hoặc có lý do, không có cả hai. Bản build đưa ra `window.SPWHY`; panel chi tiết hiện lý do.
- **Clip mới**:
  - 5 focus Goety Awaken (Chip, Chip Rain, Ghost Missile, Fate Dice, Swamp Mine) bắn entity của mod Meet Your Fight (javap: `lykrast/meetyourfight`). Pack có mod này nhưng sân quay thiếu, nên trước đây niệm không thấy gì. Đã thêm `meetyourfight-1.20.1-1.6.1.jar` vào sân quay rồi quay lại.
  - Duyệt 4 clip đạt: Chip, Chip Rain, Fate Dice, Ghost Missile. Swamp Mine chỉ thấy mìn đặt xuống, chưa nổ trong 10 s, nên không duyệt.
  - Commit `workspace` 3fab6afaa có 8 tệp. `approved.json` từ 628 lên 632 id.
- **Dừng theo quy tắc thử 2 lần**:
  - Linggango Tweaks: sau L2 Damage Tracker và L2 Hostility, jar còn cần Enigmatic Legacy (`NoClassDefFoundError: com/aizistral/enigmaticlegacy/items/CursedRing`). Chuỗi mod đã được gỡ khỏi sân quay; 6 focus giữ lý do.
  - 11 focus Goety "chưa rõ": lượt chẩn đoán thứ 3 có HUD bật, nhưng chat và log server đều không có lỗi. Lượt này tìm ra 5 focus cần Meet Your Fight (đã xử lý ở trên); 6 focus còn lại (Iron Hide, Lightning Spear, Water Spear, Agony, Desert Plagues, Love and Fertility) không gọi mod ngoài nào.
- **Kiểm tra**:
  - `apply_all.sh` exit 0; i18n 1369/1369 câu cho cả 4 ngôn ngữ; `static/` 487 MB (`du -sb`).
  - `checks/spells.js` viết lại phần trang. Nó kiểm: số hàng đầu, dòng đếm, số node dưới 5000, chip hệ, số trên chip lọc khớp số hiện ra, tìm kiếm, Clear filters, nạp hết, chọn hàng không vẽ lại trang, link `#spells/<id>` / `#spells/goety` / chữ, lý do không clip, phép bị tắt. Chạy riêng: 0 lỗi.
  - `site_check.js` nay tìm video trong panel chi tiết; chạy riêng: đạt.
  - Ảnh đã xem: `#spells` 1440, `#spells/irons_spellbooks:fireball`, `#spells/goety:banish_focus` 375 (sheet), `#spells` 1024, `#spells/ars` tiếng Việt, `#spells/goetyawaken:fate_dice_focus` (clip phát).
  - `bash build/check.sh` (đã tắt game): lần đầu style_check báo 3 lỗi. Đã sửa: `gap:3px` thành `var(--s1)`; tên phép trong panel từ h2 (dành cho tiêu đề mục, Jersey 15 ≥ 30 px) thành h3; ◀ ▶ (bị tính là emoji) thành ← →. Lần hai exit 0: invariant 0, a11y 0, script 0, site đạt.
  - Panel chi tiết dừng phía trên nút ↑ cố định (max-height `100vh - 152px`) để nút không đè lên Next.
- **Open**:
  - (1) Khoảng 70 phép còn lại cần cách dựng mới (rơi từ trên cao, nhiều mục tiêu, ao nước, servant gắn vào focus…, xem plan). Chưa làm ở đợt này;
  - (2) 6 focus Goety không gọi mod ngoài nhưng niệm không thấy gì: cần đọc code từng spell;
  - (3) Swamp Mine: cho husk đi vào mìn;
  - (4) Annihilation Resonance, Paralyzing Skreech như các mục trước.

## 2026-11-17 (tiếp): "What makes it stronger" cho từng phép; bản xuất từ game sửa trường phái, cấp, bật/tắt; thêm 5 clip
- **Ý người đọc** ("liệt kê spell power của trường phái làm thay đổi gì ở phép, không cần bao nhiêu"). Chủ wiki duyệt phạm vi "kèm số gốc".
  - **Nguồn**: `pack_audit/kubejs/server_scripts/lgw_spellpower.js`, chạy trong server pack đầy đủ.
    - Với mỗi phép Iron's: lấy các dòng tooltip của game (`getUniqueInfo`) ở cấp thấp nhất và cao nhất, cho một FakePlayer không trang bị.
    - Lấy lại một lần ở cấp cao nhất khi nhân đôi spell power của trường phái, và một lần khi nhân đôi Spell Power chung.
    - Ghi thêm enchant mà mỗi focus Goety nhận (`acceptedEnchantments`).
  - **Chuyển dữ liệu**: `pack_audit/spell_power.py` dựng câu tiếng Anh từ lang trong jar, đánh dấu dòng đổi theo power (p, g) hay theo cấp (l), và ghi `patches/spell_power.json`.
  - **Kết quả**: 314 phép. 268 có ít nhất một dòng tooltip tăng theo spell power; 21 không có dòng tooltip nào.
  - **Panel** có mục "What makes it stronger":
    - Iron's: thuộc tính nào tăng dòng nào, dòng nào tăng theo cấp, và bảng số gốc cấp thấp → cao. Dòng tăng theo spell power đánh dấu vàng.
    - Brutality (đọc javap `IBrutalitySpell`): `<School> School Level` cộng thêm cấp chỉ cho sát thương, và Spell Damage nhân sát thương. Mana, hồi chiêu, thời gian niệm theo cấp của tome.
    - Ars: Spell Power riêng của Ars (perk `ars_nouveau.perk.spell_damage`, mô tả "Increases the damage of your ars spells") cộng vào sát thương; phần còn lại theo augment.
    - Goety: focus mạnh lên theo enchant (liệt kê enchant từng focus nhận). Goety Revelation có thêm Spell Power và Spell Power Multiplier; trang dẫn nguyên mô tả của mod, vì tôi chưa lần tới chỗ code dùng chúng.
- **Sai số liệu tìm ra nhờ bản xuất** (bản xuất sau khi config phép đã dựng: Fireball cấp tối đa 5):
  - Earthquake, Stomp, Touch Dig thuộc Geo, không phải Nature (addon Geomancy Plus chuyển).
  - Cloud of Regeneration đang bị tắt trong game. Phép đang bật giảm từ 709 còn 708.
  - 95 phép không có trong config của pack nay có trường phái và cấp. Trường phái "No school" không còn trên trang.
  - `wiki_data.py` cho bản xuất thắng phần đọc jar. Invariant mới trong `checks/spells.js`: trường phái, cấp, bật/tắt trên trang phải khớp `spell_power.json`; Fireball phải có Damage 10 → 30 và Block Radius tăng theo Fire Spell Power; mỗi panel phải có mục "What makes it stronger".
- **Bài học về server đầy đủ**:
  - `/reload` trong pack này giữ một tick quá 60 s (một mod vũ khí lặp qua item khi kiểm enchant), watchdog dừng server.
  - Config phép của Iron's chỉ được dựng khi có đồng bộ datapack. Script gọi thẳng `SpellConfigManager.onDatapackSync`.
  - Rhino không gọi được `size()` trên `List.of` của Java; phải chép sang `ArrayList`.
- **Clip, đợt dựng mới** (một hướng khác cho mỗi phép đã thử 2 lần):
  - **Lượt A (Ars, Brutality)**:
    - Đạt 3: Glide (rơi từ 10 khối rồi lướt), Knockback (husk có AI nhưng bị làm chậm, bị hất văng), Heal (tự hồi máu, có HUD: tim 4 → 10, mana 99 → 41).
    - Không đạt 12. Lý do mới ghi trong `noclip.json`: Charm, Bounce (cả creative lẫn survival), Evaporate, Luck, Name, Pierce, Sensitive, Slowfall, Split, Wind Shear, Filter: Baby, Heavenly Flight.
  - **Goety, focus ghi sẵn NBT** (khóa đọc bằng javap; servant của RenderBot theo UUID offline):
    - Troop đạt, bản servant đội mũ.
    - Call đạt, dùng bản đầu: servant cháy vì nắng chiều nhưng hiện rõ cạnh người niệm; bản đội mũ thì servant biến mất sau hình nộm.
    - Command không đạt sau 2 lần. Recall không dịch chuyển. Swamp Mine: husk tới người niệm trước khi mìn nổ.
  - `workspace` d19b1e5a5. `approved.json` 637 id; 636 phép đang bật có clip, 72 phép có lý do.
- **Kiểm tra**:
  - `apply_all.sh` exit 0; i18n 1384/1384 câu.
  - `checks/spells.js` chạy riêng 0 lỗi.
  - Ảnh đã xem: panel Fireball, Arrow Rain Focus, Star Burst, Harm (1440), Aqua Missiles (375).
  - `bash build/check.sh` lần đầu: invariant 0, a11y 0, script 0, site đạt; chỉ QA bản dịch báo 1 lỗi cứng (tiếng Tây Ban Nha cần dấu cách trước %). Đã sửa; lần hai exit 0 (QA 0, invariant 0, a11y 0, script 0, site đạt).
- **Open**:
  - (1) Khoảng 60 phép còn lại không có clip. Hầu hết đã qua 3 hướng dựng khác nhau; muốn thêm thì cần đọc code từng phép.
  - (2) Goety Revelation Spell Power: lần tới chỗ code dùng nó để ghi cụ thể hơn;
  - (3) mana, hồi chiêu của 95 phép không có trong config: bản xuất có thể đọc thêm (`getManaCost`, `getSpellCooldown`);
  - (4) các mục open cũ.
## 2026-11-13: xếp hạng Equipment, việc 1 của 4: Act chỉ là điều kiện, không còn là điểm
- **Bối cảnh**: chủ wiki thấy tier list trang bị "kém chính xác và vô lí" và nói Act mở khoá chỉ nên là điều kiện cần. Đã nghiên cứu: Terraria/Calamity (Class setups, Armor progression: chọn tay theo giai đoạn × class, Calamity ghi "thứ tự không phải độ mạnh"), linggango.wiki.gg (Weapon Progression chỉ liệt kê theo boss), wiki từng mod (chỉ bảng chỉ số), Destiny 2 (DPS đo trong game cùng một boss), Monster Hunter (EFR), Prydwen/Game8/KQM (tiêu chí công bố, ABC trong tier), Smogon (theo tỉ lệ dùng), rank-clustering (Bradley–Terry SBM, Annals of Applied Statistics 2026). Kết luận đưa chủ wiki: xếp hạng có cơ sở là một con số chuẩn hoá đo trong điều kiện cố định; không có số thì không xếp. Chủ wiki chọn: chỉ xếp phần đọc được, phần còn lại "chưa xếp hạng", và chuẩn bị đo trong game. Bốn việc, làm lần lượt: (1) bỏ Act khỏi điểm, (2) cách cắt tier, (3) công thức điểm giáp, (4) kỹ năng chủ động của vũ khí melee.
- **Đính chính trong phiên**: tôi đã nói vũ khí Summon sẽ xếp theo % sát thương minion và cung theo config. Kiểm lại dữ liệu: 0/23 vũ khí triệu hồi và 4/144 vũ khí tầm xa có số đọc được (4 món đó chỉ có +% arrow damage); Mage 60/101. Đã báo chủ wiki trước khi sửa mã, chủ wiki vẫn chọn hướng này.
- **Đã làm** (`build/src/gear.js`): bỏ `GSTEP`, `gEstScore`, `gSrc` (+10% "khó kiếm"), `GEST` (melee không đọc được lấy theo cổng) và bộ giáp lấy trung vị của Act. Mage = `GOFF.MA` trên bonus của món (spell power + school, cooldown, cast time, mana; Ars). Ranged, Summon, 1 melee (Ichor Spear) và 2 bộ (Mekanism Hazmat, Scuba) có `sc[r]` null: đứng ở hàng "?" dưới các tier (`gUnranked`, theo tên đã dịch) kèm lý do (`gWhy`); trang món ghi dòng "?" + lý do thay cho kết luận, bỏ mục Tier by Act; `gMain` ưu tiên vai trò có điểm (gậy có hit đọc được mà không bonus phép thành Melee, nếu cũng không lên danh sách Melee thì ghi lý do Mage); tooltip ghi lý do thay cho "≈ ranked by when you get it"; bỏ câu "Faded tiles"; viết lại mục "How the tiers are worked out" cho Mage/Ranged/Summon. 12 câu mới ở vi, ru, pt, es (`merge.py --domain ui --pairs`, `llm`, chưa người bản ngữ xem; 3 câu kết luận lấy lại bản dịch cũ bỏ `{est}`). CSS: `.gunrb>.note` (style.game.css). `build/README.md`, `build/ARCHITECTURE.md` sửa theo.
- **Số sau khi đổi** (Act XII, xếp / chưa xếp): Melee 1011/1, Ranged 0/144, Mage 60/41, Summon 0/24; giáp mỗi vai trò 304/2. Curio tiers: unchanged.
- **Kiểm**: `node build/check.js` 0 broken, 0 lỗi script; invariant mới `tier-act` (`build/checks/gear.js`: điểm Melee đúng bằng DPS, Mage đúng bằng hệ số phép, Ranged/Summon không có điểm khi chưa đo, bộ không số không có điểm, không món nào rơi khỏi cả tier lẫn hàng "?", hàng "?" hiện ở Ranged và Summon) thử đỏ với hai lỗi cài (Bow có điểm, gậy nhân 1,24) rồi xanh; `check.js` cũ sửa: điểm null hợp lệ, bỏ kiểm `GSTEP`, Ranged/Summon vũ khí cần 0 món có tier, nhóm con đếm cả món chưa xếp. `bash build/check.sh` xanh (exit 0: patches idempotent, curio_tiers unchanged, qa 0 lỗi cứng, invariants 0 broken, page text 0, style, a11y và timing 0 broken, site_check 0 tệp thiếu, 0 lỗi script), chạy trên đúng cây được commit. Ảnh đã xem: `#gear/12/RA/w`, `#gear/12/MA/w`, `#gear/6/SU/w` tiếng Việt, trang Bow, Pyrium Staff, Staff Of The Cosmos (1440 và 375), bộ Hazmat của Mekanism; hàng "?" ở 375 px không tràn ngang (đo bằng Playwright).
- **Phát hiện, chưa sửa**: Mage bị dồn hạng (Act XII: 40 S, 20 A trên 60 món) vì hệ số phép chỉ trong khoảng ×1,1–1,8 mà tier là % của món thứ 5: đây là việc 2. Lời mở đầu trang ("ranked against the best you have") chưa nhắc hàng "?". Các bản dịch cũ của câu đã thay vẫn nằm trong `tm` (không dùng).
- **Đo trong game**: phép dò phát bắn (`/kubejs custom_command lgw_measure_third_test`, có từ 29/10, chưa ai chạy) đã sẵn: kế hoạch `lgw_third_test_items.json` từ `prep.py --third --test` (6 món: Bow, Crossbow, Trident, Sun Bow, Frostbite, Cavendish), script hiện tại và hướng dẫn tiếng Việt gửi chủ wiki. Đo minion chưa viết: chờ kết quả phát bắn, vì người chơi giả có thể không điều khiển được minion.
- **Open**: chủ wiki chạy phép dò và gửi `kubejs/lgw_third_test_measure.json`; việc 2, 3, 4; đưa nhánh `claude/tender-euler-ecxplm` vào `main` khi chủ wiki nói (site chưa đổi); mục Changes khi chủ wiki nói.

## 2026-11-17 (tiếp 2): gộp nhánh `claude/tender-euler-ecxplm` (Equipment: Act chỉ là điều kiện) vào main
- Chủ wiki nói "merge". Việc của phiên Spells đã ở main (5d274c77e). Nhánh duy nhất còn việc chưa gộp là `claude/tender-euler-ecxplm`: 1 commit d1f4f243e ngày 13/11 (mục "2026-11-13: xếp hạng Equipment, việc 1 của 4" ngay trên), NOTES khi đó ghi "đưa vào main khi chủ wiki nói". Chủ wiki chọn gộp sau khi được báo hệ quả.
- **Gộp**:
  - Chỉ xung đột ở 4 file `build/i18n/tm/*/ui.json`, vì hai bên cùng thêm câu dịch vào cùng chỗ. Đã giữ cả hai phía; JSON hợp lệ, không trùng khóa (vi 1365 câu, ru/pt/es 1385).
  - `gear.js`, `checks/gear.js`, `check.js` tự gộp được. Kiểm: không còn chỗ nào gọi `GSTEP`, `gEstScore`, `gSrc`, `GEST`.
- **Trên trang**: ảnh `#gear/12/RA/w` cho thấy 144 vũ khí Ranged nằm ở hàng "?" với dòng "Not ranked yet". `#gear/12/MA/w` xếp theo hệ số phép, nhiều món dồn ở hạng S; đây là việc 2 mà mục 13/11 đã ghi.
- **Kiểm**: `apply_all.sh` exit 0 (curio tiers không đổi); `bash build/check.sh` exit 0 (QA 0, invariant 0 kể cả `tier-act`, a11y 0, script 0, site đạt).
- **Open**: việc 2–4 của kế hoạch Equipment (mục 13/11): Mage dồn hạng, đo phát bắn trong game cho Ranged và Summon.

## 2026-11-17 (tiếp 3): Equipment, việc 2 của 4: curio chỉ xếp theo đúng lối chơi của nó; vũ khí Mage chia tier theo phần tăng
- **Ý chủ wiki**: tier list curio của một lối chơi chỉ nên có curio thật sự của lối đó; curio "+dame cho toàn bộ" thì để riêng. Chủ wiki chọn cách A (luật tự động theo số đo và mô tả) và phương án (b): curio dùng chung có tab và tier riêng; làm tự động, không sửa tay.
- **Tìm ra khi đọc dữ liệu** (Act XII, tab "For Melee" có 51 curio trong tier):
  - Bài đo chỉ chém kiếm, nên mọi curio "+X% damage dealt" (Eyepatch, Band of Power, Avenger/Destroyer Emblem…) hiện như curio Melee, còn tab Mage không thấy chúng.
  - Con lợn thử tự thoả điều kiện của curio: đầy máu (Crowbar), không AI (Malice), có mob khác gần (Sin of Greed).
  - Gob's Mask (mặt nạ triệu hồi), Chronicles Of The Firelord (sách phép) và Amplifier Stone có nhát chém đúng ×1,5, nhưng mô tả không nói gì về sát thương. ×1,5 trùng chí mạng khi nhảy của vanilla; Anvil Talisman ("ngã càng nhanh càng đau") đo được +4%, cũng gợi ý người thử đang rơi.
  - Tiền lệ: Terraria wiki chia phụ kiện chiến đấu thành General / Melee / Ranged / Magic / Summon.
- **Đã làm** (`build/src/gear.js`):
  - `gHitKind`: phần nhát chém mà sát thương phẳng không giải thích được phân thành 4 loại.
    - Melee: curio có thuộc tính đổi nhát chém (attack damage, crit, lethality, armor pierce, Slash/Sword damage), hoặc mô tả nói melee damage.
    - Ranged: mô tả chỉ nói ranged damage.
    - Mọi sát thương (`dmg_all`, `gAll`): mô tả nói damage dealt nói chung. Tính cho cận chiến, phát bắn và phép; không tính cho minion.
    - Không tính: không có gì giải thích. Trang curio ghi chú "Not counted" và nghi là chí mạng khi nhảy.
  - `gCurioRoles`, `gOwn`, `gShared`: curio nâng đúng 1 lối chơi (≥ 2%) là của lối đó; nâng ≥ 2 lối là "dùng chung".
  - Tab Curios có 3 nút: "For {role}", "Damage, shared with other playstyles" (mới, tier theo % tăng cho lối đang xem, pool `s`), "Survival, any playstyle". Summon không có curio dùng chung nên nút đó ẩn.
  - `GCTX` thêm điều kiện của mục tiêu và của thời điểm đo: mobs above N%, not hostile / haven't noticed you, per mob within, to larger enemies, oscillates, faster you fall, combos on one mob, in sunlight. Thêm đúng 11 curio, không bỏ curio nào cũ (so tập trước/sau): Crowbar, Malice, Sin of Greed, Law of Scale, Sine/Cosine/Exponential Charm, Anvil Talisman, Necro Crown, Necro Cape, Ancient Stone Mask. Câu "Not tiered" viết lại để nói cả con lợn thử.
  - `gTiers`: vũ khí Mage so theo phần tăng (điểm − 1) thay vì hệ số.
  - Link "See the curio tiers" trên trang curio dẫn đúng tab (own / shared / any).
  - 7 câu mới cho vi, ru, pt, es (`merge.py --domain ui --pairs`, trạng thái llm, chưa người bản ngữ xem). `build/README.md` cập nhật.
- **Số sau khi đổi** (Act XII, curio trong tier):

  | Lối chơi | Riêng (trước → sau) | Dùng chung | Sống sót (trước → sau) |
  |---|---|---|---|
  | Melee | 51 → 32 | 16 | 31 → 31 |
  | Ranged | 14 → 8 | 22 | 47 → 44 |
  | Mage | 50 → 50 | 15 | 10 → 9 |
  | Summon | 21 → 21 | 0 | 15 → 15 |

  - Vũ khí Mage: Act VI từ S21 A1 thành S5 A7 B2 C0 D7; Act XII từ S40 A20 thành S11 A7 B7 C17 D12. Act XII có 6 món, Act VI có 1 món dưới 25% của món thứ 5 nên rời danh sách (tìm kiếm vẫn ra).
  - Hạng Power trên trang Curios (`curio_tiers.json`) đổi ở 56 curio:
    - 21 lên, 5 xuống, 15 giữ hạng nhưng đổi lối chơi.
    - 8 mới có hạng; 7 mất hạng: Crowbar, Sin of Greed, Malice, Law of Scale, Exponential Charm, Charged Redstone Piece, Amplifier Stone.
    - Lý do: bốn món S cũ (Crowbar, Sin of Greed, Malice, Amplifier Stone) rời bảng nên mốc "món thứ 5" hạ xuống; curio "damage dealt" nay tính cả cho Ranged.
- **Kiểm**:
  - Invariant mới `build/checks/curio_class.js`. Nó kiểm:
    - ba tab của một lối chơi không trùng curio; curio riêng không nâng lối khác; curio dùng chung nâng ≥ 2 lối;
    - curio có điều kiện không vào tier;
    - 10 curio đã biết đứng đúng chỗ; Eyepatch cộng như nhau cho Melee và Mage, 0 cho Summon;
    - ba nhát ×1,5 không còn tính cho Melee;
    - Mage Act VI và XII: S không quá nửa danh sách, mỗi món đúng tier theo phần tăng;
    - trang hiện đúng tab dùng chung; Summon không có nút đó.
  - Thử đỏ: cài lại hai lỗi cũ (mọi nhát chém tính là melee; Mage chia theo hệ số) thì báo 79 lỗi; trả mã về thì 0. `checks/gear.js` cũ vẫn 0.
  - `qa.py --strict` 0 lỗi cứng; 1394/1394 câu có bản dịch.
  - `bash build/check.sh` exit 0: patches idempotent, curio_tiers ổn định, invariant 0, page text 0, script 0, a11y 0, site đạt.
  - Ảnh đã xem (`#gear/12/ME/c/shared` 375 px: 375/375, không cuộn ngang):
    - `#gear/12/ME/c/shared` 1440 và 375;
    - `#gear/6/MA/w`; `#gear/12/MA/c/shared` tiếng Việt;
    - chân trang tab riêng và tab dùng chung;
    - trang Gob's Mask: chỉ còn "+25% Summon", có ghi chú "Not counted";
    - trang Crowbar: ghi chú "Not tiered" mới;
    - trang Eyepatch: "+33% Melee, Ranged, Mage", link sang tab dùng chung.
- **Open**:
  - (1) Crit và lethality của Brutality: mô hình vẫn coi là chỉ cận chiến (như `GOFF` trước đây). Crit của Apothic coi là cho cả kiếm lẫn cung. Chưa đọc jar để xác nhận.
  - (2) Curio "damage dealt" được tính cho phép theo lời mô tả, chưa đọc code từng mod.
  - (3) Bốn curio có nhát chém không giải thích được (Gob's Mask, Chronicles Of The Firelord, Amplifier Stone, Charged Redstone Piece): cần đo lại với người thử đứng trên đất (`lgw_measure.js` chưa đặt `fallDistance`/onGround); cần chủ wiki chạy game.
  - (4) Việc 3 (công thức giáp, hệ số k đặt tay) và việc 4 (kỹ năng chủ động của vũ khí melee).
  - (5) Ranged/Summon: chờ đo trong game.
  - (6) Bản dịch 7 câu mới chưa người bản ngữ xem.

## 2026-11-17 (tiếp 4): tier list chính xác hơn mà không vào game: luật kiểm trong jar, review độc lập, 9 lỗi logic
- **Ý chủ wiki**: "làm mọi thứ để cải thiện độ chính xác, logic của tier list mà không cần vào game đo".
- **Nguồn**: jar của pack 6.6.6hf. Lấy danh sách file từ `manifest.json` của modpack zip qua `api.cfwidget.com`, rồi tải jar từ `edge.forgecdn.net`; mạng của phiên cho phép cả hai. Đọc bằng `javap`.
- **Kiểm trong jar, đợt A** (commit `fbbf8fb`):
  - Curio "damage dealt" (Terramity, Meet Your Fight, More Artifacts, Odd Accessories) lấy `DamageSource.getEntity()`, tức người gây sát thương. Áp cho cận chiến, đòn bắn và phép; không áp cho minion. Giả định của đợt trước là đúng.
  - Curio "melee damage" của Terramity kiểm loại sát thương `PLAYER_ATTACK`, nên chỉ cận chiến.
  - Chthonic Shell Casing kiểm khoảng cách tới mục tiêu (> 3 m), không kiểm loại đòn: đòn bắn và phép (`dmg_far`), không phải riêng Ranged.
  - Chí mạng Apothic tung trong `LivingHurtEvent` cho mọi sát thương mà người tấn công là nguồn, kể cả phép: `GOFF.MA` nay tính nó (có câu giải thích mới).
  - Chí mạng Brutality chỉ trong `CriticalHitEvent` (chỉ nhát chém cận chiến). Tỉ lệ = thuộc tính − 1; một nhát chí mạng gây ×1.4 + crit damage; cần lực đánh > 90%.
  - Lethality và xuyên giáp của Brutality: mixin `getDamageAfterArmorAbsorb` hạ giáp mục tiêu thành giáp × (2 − xuyên giáp) − lethality, cho mọi sát thương người chơi gây ra. Loại sát thương phép của Iron's không nằm trong `bypasses_armor`. Vì vậy curio lethality chuyển sang nhóm dùng chung.
  - Resonarium (Deeper and Darker): mỗi mảnh trừ 1/4 sát thương nhận vào và chuyển thành độ bền mất đi. Độ bền là 30 × (11/16/15/13). Lớp đệm 330 điểm chặn khoảng 24 đòn của Keeper Act VI, nên điểm hiện tại (evr đo được) là thấp chứ không phải cao. Giữ nguyên.
  - Tab Survival có bảng riêng (`v`). Trước đó nó lọc từ bảng gộp, nên một curio ×2 sát thương làm mốc và đẩy curio sống sót của Ranged từ 44 xuống còn 9.
- **Review độc lập** (agent Opus, chỉ đọc). Tôi tự kiểm lại từng số trước khi sửa; đúng cả 8 mục. Đợt B:
  1. 69 curio đọc `tk.melee` 1.25 = 10/8, đúng bằng trần nửa máu của người thử 20 máu. 61 curio không nói gì về việc nhận thêm sát thương. Sửa: `gTk` bỏ số đo bị chặn trần; nếu các loại sát thương khác tăng quá trần (Chthonic Cursemark ×2) thì lấy theo chúng. Pegasus Boots không còn bị phạt 13%; Power Glove từ −2% thành +12%.
  2. Divine Immolation: nhát chém đo ×1.4 chính là chí mạng Brutality 100%, công thức lại nhân chí mạng lần nữa (+110%). Sửa: `gCritME` tách hai loại chí mạng (Apothic +50%, Brutality +40%); nhát đo khi chí mạng Brutality ≥ 100% được chia lại. Nay phần tăng là +40%, khớp số đo.
  3. Tab riêng và tab dùng chung bỏ qua cái giá. Sửa: cả ba tab xếp theo `gCurioScore` (sức mạnh × độ bền); lối chơi của curio vẫn xét theo phần sức mạnh. Câu chân trang viết lại, dịch 4 ngôn ngữ.
  4. Bỏ qua `minion_attack_speed`. Sửa: `GOFF.SU` nhân thêm nó. Lead Bell (+12.5% sát thương, −20% tốc đánh) lỗ 10%, rời tab Summon.
  5. Chữ tier trên trang curio lấy từ bảng gộp, khác với tab mà link mở (179/354). Sửa: lấy theo đúng tab.
  6. Tốc độ đánh luôn chia 4. Thật ra tay không của người thử là 4.1; còn curio ghi "+0.5 attack speed (added to base)" là cộng thẳng vào vũ khí. Sửa: `gAsKind` (theo %, cộng thẳng, hoặc nhiễu); `gFront` có thêm tốc độ của vũ khí đầu bảng. Electron Bracelets từ +12.5% thành +22.6%.
  7. Danh sách dưới 5 món lấy món yếu nhất làm mốc (Act 0 Mage: 4 món đều S). Sửa: dưới 5 món thì lấy món mạnh nhất. Nay S1 A1 C1 D1.
  8. `brutality:spell_damage` bị đọc như sát thương phép phẳng của Ars. Sửa: chỉ đọc `ars_nouveau.perk.spell_damage`.
- **Tôi tự tìm thêm**:
  - Phạt máu theo % đo trên người thử 20 máu bị đọc thành số máu cố định (Divine Immolation −99% thành −19). Sửa: `GHPCT` áp đúng tỉ lệ cho build thật. Divine Immolation lỗ 42% và Bruteskin Belt (−50% máu) lỗ 40%, nên cả hai rời bảng.
  - 27 curio có tốc độ đánh ±0.1 dù mô tả không nhắc tới tốc độ đánh (Wither's Spine, Schulk Eye Gem). Đây là nhiễu của bài đo; nó đẩy +2.4% vượt ngưỡng 2% vào tab Melee. Sửa: bỏ qua.
- **Số sau đợt B** (Act XII, riêng / dùng chung / sống sót): Melee 42/18/41, Ranged 7/21/48, Mage 50/16/48, Summon 26/0/52. Hạng Power trên trang Curios: 94 curio đổi so với đầu phiên; số curio có hạng từ 249 lên 252.
- **Kiểm**:
  - `build/checks/curio_class.js` thêm 11 nhóm kiểm cho các lỗi trên; `checks/gear.js` sắp tab riêng theo điểm gộp.
  - Thử đỏ đợt B (bỏ chặn trần, chia 4, bỏ tốc đánh minion, xếp theo phần tăng) báo 89 lỗi; trả mã về thì 0. Đợt A thử đỏ báo 79 lỗi.
  - `qa.py --strict` 0 lỗi cứng; 1395/1395 câu.
  - `bash build/check.sh` exit 0 sau đợt A và sau đợt B (patches idempotent, invariant 0, page text 0, script 0, a11y 0, site đạt).
  - Ảnh đã xem: `#gear/12/ME/c` (không còn Divine Immolation, Chthonic Cursemark); `#gear/0/MA/w` (S1 A1 C1 D1); `#gear/12/SU/c/any` ở 375 px (375/375); trang Eyepatch (S, +33% cho ba lối chơi).
- **Open**:
  - (1) Vũ khí Ranged đọc từ code: mỗi cây Too Many Bows có code bắn riêng (mũi tên riêng, sát thương đặt trong nhánh điều kiện, bắn nhiều mũi). Đọc đúng 144 món là dự án riêng, ước tính hơn 10 giờ. Chưa làm, chờ chủ wiki quyết.
  - (2) Lethality chỉ có một điểm đo (lợn không giáp). Hiệu quả thật phụ thuộc giáp của mục tiêu, nên số trên trang là của mục tiêu 0 giáp.
  - (3) Sát thương minion của Summonity đo được bằng nửa con số trong tooltip (Dragon Mask 0.06 so với +12%). Chưa đọc jar để biết bên nào đúng.
  - (4) Lý do của hệ số k trong điểm giáp ("đánh từ xa thì ít bị trúng đòn") chưa đủ. Với mô hình tích, tần suất trúng đòn là hằng số nên không đổi thứ hạng; k < 1 chỉ đứng được nếu độ bền có lợi ích giảm dần. Chưa sửa vì phải viết lại câu dài đã dịch.
  - (5) Bốn nhát ×1.5 không giải thích được, các mục cũ (việc 3–4, Ranged/Summon đo trong game, bản dịch chưa người bản ngữ xem).
  - (6) Chưa đưa lên `main`: lệnh đẩy lên `main` bị chặn; cần chủ wiki cho phép hoặc tự gộp nhánh `claude/exciting-lamport-9cwni5`.

## 2026-11-17 (tiếp 5): Claude tự đo trong game trên server 6.6.6cf; vũ khí Ranged có tier từ số đo phát bắn
- **Ý chủ wiki**: tìm cách xếp hạng đúng mà Claude tự làm được, không cần chủ wiki vào game. Chủ wiki chọn bản 6.6.6cf, gửi link Drive của server pack và cho đẩy lên `main`.
- **Server**:
  - `serverpack` từ Drive: 877,769,936 byte, SHA-1 `97ee7586f3ae…`, 387 jar, có `linggango_fixes-2.16-leakfix.jar`. Giải nén ở `/home/user/pack/server` (ngoài repo). Đủ 58/58 thư viện của `unix_args.txt`.
  - Chạy headless bằng Java 21 với `-Xmx8G`; `server.properties`: flat, offline, không sinh quái, `max-tick-time=-1`. Lệnh gửi qua `console.txt`. Khởi động mất khoảng 2 phút.
  - So sánh: 6.6.6cf khác 6.6.6hf ở Linggango Fixes (thêm một mixin sửa rò bộ nhớ BWG), Punchy! (client) và 5 `defaultconfigs` có giá trị mặc định. Số liệu wiki vẫn đúng với cf (`build/README.md`).
- **Ba lỗi của bài đo (trước đây do chủ wiki chạy) tìm ra và sửa trong `lgw_measure.js`**:
  1. Người thử đứng cao 3 khối và rơi trong lúc chờ, vì `doTick()` chạy vật lý. Hậu quả: mũi tên bắn ra từ chỗ thấp hơn và bay lọt dưới lợn, và nhát chém lúc đang rơi thành chí mạng khi nhảy ×1.5. Sửa: tắt trọng lực, đặt độ cao rơi về 0. Đo lại: Gob's Mask, Chronicles Of The Firelord, Amplifier Stone, Anvil Talisman đều ra ×1.0, xác nhận ×1.5 cũ là chí mạng do đang rơi.
  2. Không có người chơi thật thì sau 300 tick vanilla ngừng cập nhật vật thể, nên mũi tên đứng yên giữa không trung. Sửa: `forceload add -48 -48 48 48`.
  3. Người thử ở chế độ sáng tạo (do `gamemode=creative` của tôi) chặn 10/10 đòn trong bài thử chặn. Sửa: script tự đặt survival. Importer bỏ một lượt có mọi curio chặn hết mọi đòn, và giữ nguyên nhãn nguồn của dữ liệu curio khi không nhập số chặn đòn nào.
- **Đo phát bắn mới**:
  - Thời gian kéo hoặc nạp: vận tốc của vật thể bắn ra sau 4–40 tick giữ chuột (`drawCurve`).
  - Hiệu chỉnh: Bow 20 tick, Crossbow 25 tick, Trident 10 tick, đúng code vanilla. Sát thương Bow 7–9, Trident 8.
  - Kết quả: 118 vũ khí bắn ở lợn 10.000 máu và lợn 1.000 máu. 73 món gây sát thương, 71 món có thời gian kéo/nạp, 45 món mọi phát đều 0 (đồ ném của Brutality, món cần năng lượng, súng của mod).
  - Điểm Ranged = sát thương mỗi phát ở mục tiêu 1.000 máu (cùng chuẩn cận chiến) × số phát mỗi giây.
  - Rainfall Serenity: 783 ở 1.000 máu, 592 ở 10.000 máu. Không tỉ lệ với máu mục tiêu, nên là sát thương thật.
  - Act XII Ranged: S5 A3 B2 C11 D7, 73 món ở hàng "?" kèm lý do riêng từng món (không gây sát thương trong bài thử / chưa đo tốc độ bắn / súng).
- **Curio**:
  - Charged Redstone Piece: nhát đầu 15, nhát sau 22.5. Đây là buff Amped; theo jar, handler của Lethality chỉ áp khi người chơi là thực thể trực tiếp gây đòn (cận chiến). Nay là curio riêng Melee, hạng A (`GHITBUFF`).
  - Ghi chú "Not counted" đổi thành câu đã xác nhận.
- **Kiểm**:
  - `tier-act`: điểm Ranged phải đúng bằng số đo; Bow phải 6–10 sát thương với 20 tick, Crossbow phải 25 tick.
  - `curio_class`: Charged Redstone Piece là Melee +50%.
  - 11 câu mới cho 4 ngôn ngữ; QA 0 lỗi cứng; 1403/1403 câu.
  - `bash build/check.sh` exit 0 trên cây cuối. Lượt trước đó có 1 lỗi a11y "no .mtabs a text to test on #mechanics" khi server và các bước nhập số chạy cùng lúc; chạy lại không còn, và `#mechanics` không được sửa.
  - Ảnh đã xem: `#gear/12/RA/w` (1440 và 375); trang Bow (9/phát, 20 tick, S từ Act 0–I tới III); Rainfall Serenity; Dynamite và Basic Pistol (dòng "?" kèm lý do).
- **Open**:
  - (1) Bài thử sát thương nhận vào trên server này ra 0 cho mọi loại đòn, kể cả khi không đeo gì. Một handler `LivingDamageEvent` nào đó đưa sát thương về 0. Đã dừng sau 2 lần thử (không phải do chế độ chơi), nên 69 số đo bị chặn trần chưa đo lại được; wiki vẫn bỏ chúng (`gTk`).
  - (2) Summon: chưa viết script đo minion.
  - (3) 45 món bắn ra 0 cần cách bắn riêng: đồ ném của Brutality, món cần năng lượng, súng.
  - (4) Các mục open cũ.

## 2026-11-17 (tiếp 6): đo lại toàn bộ trên người thử đã sửa; Ranged 76, bảng "Own attack" cho Mage, giáp 313/313; tài liệu tổng hợp
- **Ý chủ wiki**:
  - "tìm cách xếp hạng đúng tất cả vũ khí và giáp" → chọn chạy cả 3 phần: đo lại, Ranged còn lại, Summon;
  - 41 món Mage không cộng gì cho phép → "một bảng riêng với tên gọi hợp lý";
  - "tổng hợp, sắp xếp logic" → chỉ cần tài liệu (`docs/TIER_LIST.md`), không làm mod;
  - "làm" → làm tiếp mục 7 của tài liệu.
- **Thêm hai lỗi của bài đo, đã sửa** (`lgw_measure.js`):
  - Difficulty Enhancement (`SetupGuard`) huỷ mọi đòn vào người chơi cho tới khi chọn độ khó; tìm ra bằng `hurtTrace` (lần theo từng listener). Script nay tự chọn độ khó, không modifier.
  - Con lợn đóng vai kẻ đánh có 5% chí mạng Apothic (8 → 12, bị trần 10 cắt) → 69–84 số đo "nhận thêm 25%" ngẫu nhiên. Nay chí mạng của nó bằng 0; số đo bị chặn trần còn 8.
- **Đo lại** trên server 6.6.6cf:
  - lượt chính: 3518 thuộc tính, 1048 vũ khí, 314 bộ giáp, khoảng 6 phút;
  - lượt phụ: 1321 curio cộng 13 vũ khí theo mục tiêu;
  - lượt bắn ở 1.000 máu: 74 món Ranged còn lại, 102 món Mage (đòn riêng), 8 curio chặn đòn, 16 vũ khí quay mặt.
  - Bài bắn nay nạp sẵn đạn (`ammoLoaded`), nạp năng lượng Forge, thêm hai con lợn thấp cho đồ ném, và đọc thời gian hồi item.
- **Kết quả**:
  - Melee: 977/1010 khớp lần cũ; 7 món lần cũ bị thổi ×1.5 (người thử đang rơi).
  - Ranged 76/144 có tier (trước 71).
  - Bảng "Own attack" (`#gear/…/MA/w/attack`, pool `x`): 7 món có tier.
  - Giáp: Hazmat và Scuba của Mekanism có số (giáp 0, code và số đo cùng nói 0).
  - Chặn đòn: Ace of Iron 0/10 (cũ 3/10); Opal Necklace, Ethereal Eclipse Emblem, Shinobi Sash mỗi món 1/10.
  - Lethality với mục tiêu 0 giáp: không tăng gì. Warpslice Scabbard và Portable Quantum Thingamabob mất +70%/+100% cũ.
  - Chthonic Shell Casing: ×1.3 khi xa trên 3 khối, đọc trong jar (`GHITCODE`).
  - Charged Redstone Piece: buff Amped lấy theo nhát thứ hai (`hit2`).
- **Summon dừng sau 2 cách**:
  - `use()`: không có minion nào xuất hiện.
  - Nhấp vào khối sàn (`useOn`, đúng cách gậy Summonity triệu hồi): 6/23 món làm zombie mất 7.5–15 máu, nhưng không đếm được minion nào, và một cây roi cũng gây sát thương. Số không tin được nên không nhập. 24 món giữ trạng thái "chưa xếp".
- **Sửa nhỏ**:
  - mẫu chữ: "fall damage" không còn bị đọc là "all damage"; "từ xa" chỉ khi là sát thương gây ra; "tầm gần < 3 m" là cận chiến;
  - `import_third.py` dùng Bow làm món chuẩn để quyết định giữ hay bỏ một lượt;
  - nút nhóm của Mage đếm theo bảng chính dù đang mở "Own attack".
- **Tài liệu**: `docs/TIER_LIST.md` (tiếng Việt) gom nguyên tắc, công thức, cách đo, sự thật đã kiểm trong jar, trạng thái và các bước còn lại.
- **Kiểm**:
  - `checks/gear.js` và `checks/curio_class.js` 0 lỗi; thêm kiểm cho Summon, bảng "Own attack" và số đếm nút nhóm.
  - QA 0 lỗi cứng; 1410/1410 câu.
  - Ảnh đã xem: `#gear/12/MA/w/attack` 1440 và 375; `#gear/12/SU/w`; ghi chú của Chthonic Shell Casing.
  - `check.sh`: ghi trong commit.
- **Open**: mục 7 và 8 của `docs/TIER_LIST.md` (Summon, 68 món Ranged, lethality theo giáp của Keeper, combo của Better Combat, kỹ năng chủ động, hệ số k).

## 2026-11-17 (tiếp 7): Summon có số: minion đo lại sau khi tìm ra lỗi; bảng "Whips" riêng
- **Ý chủ wiki**: "tìm cách thu được tất cả dữ liệu còn lại". Đợt này làm Summon trước (24 món, 0 có tier), Ranged sau.
- **Ba lỗi của bài đo minion, đã sửa** (`lgw_measure.js`, hàm `minions`):
  - Minion của Summonity tìm chủ bằng `server.getPlayerList().getPlayer(uuid)`; FakePlayer không có trong danh sách đó nên minion tự xoá ở tick đầu (thấy ở tick 0, mất ở tick 5). Script nay đưa người thử vào map UUID của `PlayerList` (không vào danh sách người chơi, nơi được tick và gửi gói tin) trong lúc đo, rồi gỡ ra.
  - Bộ đếm cũ dùng `getUUID` (tên này không gọi được trên FakePlayer, nên mọi khoá đều rỗng) và `near()` bỏ qua thực thể không lưu được: nay đếm theo số thứ tự thực thể trong level (`getId`).
  - Zombie mục tiêu: lơ lửng cao 3 khối (minion đi bộ không với tới) → nay đứng trên sàn đá phẳng; máu đặt trước khi vào thế giới bị pack co lại (1.000 → 25) → nay đặt sau, 100.000 máu; cháy nắng 1,25 máu/giây dưới mọi món → nay giữ giờ nửa đêm. Máu đọc mỗi 10 tick trong 300 tick; tốc độ tính từ đòn đầu tiên (không tính đường minion đi tới).
- **Roi**: đòn quất của roi Summonity tìm chủ bằng `level.getEntity(id)`, FakePlayer không có trong level nên không đo được. Số lấy từ file của pack `config/summonity-common.toml` [whips.*] (`gear_stats.json` `summonity_whips`); đọc trong jar: hồi chiêu = cooldownTicks với người chơi không có đồ tăng tốc roi, sát thương = damage × thuộc tính `whip_damage` (mặc định 1). Roi Better Combat của Goety Revelation: nhát chém đo được × tốc độ đánh.
- **Kết quả** (Act XII):
  - 12 staff Summonity có DPS minion: Stardust Dragon 219/s, Magic Mirror 22.9, Imp 16.2, Sculk Mite 14.3, Shulkling 11.2, Crystal Scepter 9.0, Cherry Blossom 7.8, Spider 7.2, Gnome 6.1, Conductive 5.8, Parrot 4.2, Sanguine 4.0.
  - Không gây sát thương (đúng như code): Fairy Staff (3 tiên, hỗ trợ), Necro và Nameless Staff của Goety (phóng focus được lắp vào), Blood Staff của Iron's, các cây roi.
  - Bảng "Whips" mới trong tab Summon (pool `h`, như "Own attack" của Mage): Soul Whip 37.9/s, Spectre Whip, Venomous Spider Whip, Magma 27.8, Hemorrhage 24 … Constellation 11.2.
- **Trang**: tab Summon xếp 12 staff theo DPS minion (S: Stardust Dragon, Magic Mirror, Imp, Sculk Mite, Shulkling); 12 món còn lại ở hàng "?" với lý do riêng (roi: "xếp ở bảng Whips"; staff không gây sát thương: "phóng focus, staff phép, triệu hồi hỗ trợ"). Nút "Whips" mở bảng riêng, có câu giải thích ở chân trang. 5 câu mới, đủ vi/ru/pt/es.
- **Invariant mới** (`checks/gear.js`, tier-act): bảng Whips chỉ chứa roi và đúng điểm `gWh`; Soul Whip = 24.6 mỗi 13 tick; trang Whips hiện đúng thứ tự; món không triệu hồi gì thì không được có sát thương (bắt lỗi cháy nắng). Thử đỏ (sửa trong trang: cd của Soul Whip 14, Amethyst Whip mất 18.75 máu mà không có minion): 2 lỗi đúng như mong đợi. `equip-groups` coi "whip" của Summon là bảng riêng như "attack" của Mage.
- **Kiểm**: `check.sh` exit 0 (invariants 0 hỏng, a11y 0, script 0); ảnh đã xem: `#gear/12/SU/w`, `#gear/12/SU/w/whip` (1440 và 375), trang Soul Whip, Necro Staff, Imp Staff.
- **Dở dang, ghi rõ**: `lgw_measure.js` đã có phần sửa bài bắn Ranged (đạn ở ô 9 trở đi thay vì tay phụ: súng Terramity chỉ bắn khi tay phụ trống; ném của Brutality qua `handleCooldownAndSound`; bắn liên tục 40 tick cho món không có hồi chiêu; đường cong sát thương theo thời gian giữ cho tia và đạn lạ) và `import_third.py` đọc các trường mới. Bài thử đầu cho thấy súng Terramity bắn được (18–23), Raygun 9.4/giây, nhưng mũi tên bị vũ khí đè mất (đã sửa, chưa chạy lại). Chưa nhập số Ranged nào từ phần này.
- **Open**: 68 món Ranged (đang làm tiếp); lethality theo giáp Keeper; combo Better Combat; Fairy Staff và staff Goety không có số vì không tự gây sát thương.

## 2026-11-17 (tiếp 8): Ranged thêm 49 món có số; súng tính cả nạp đạn
- **Ý chủ wiki**: tiếp "thu tất cả dữ liệu còn lại" (Summon đã xong ở tiếp 7).
- **Năm lỗi của bài bắn, đã sửa** (`lgw_measure.js`):
  - Súng Terramity chỉ bắn khi tay phụ trống (procedure chuột phải kiểm `getOffhandItem` là air), mà bài đo để 64 mũi tên ở tay phụ. Nay đạn ở túi; lần đầu đặt vào ô 0 thì bị vũ khí đè (Bow đọc 0), nên để từ ô 9: mũi tên, khoai tây, phi tiêu Mowzie, đạn bạc Soulslike, thanh thép IE, đá Undergarden, các loại đạn Terramity.
  - Đồ ném Brutality ném bằng chuột trái (gói tin → `handleCooldownAndSound`), `use()` không làm gì: nay gọi thẳng hàm đó; hồi chiêu đọc từ game (20 ÷ tốc độ đánh; Vampire Knives 5).
  - Đường cong kéo cung gọi `use()` 17 lần: với súng là 17 phát thật, rơi trễ vào phát đo đầu (Burst Rifle 493 rồi 39, 39). Nay chỉ vẽ cho món có `getUseDuration` > 0.
  - Vũ khí không có hồi chiêu được dùng lại mỗi 4 tick (nhịp lặp của chuột phải giữ), không phải mỗi tick.
  - Đạn nạp sẵn 999 viên làm súng có băng bắn không cần nạp (Basic Pistol 72/giây). Nay thêm bước nạp thật: tháo hết đạn, ngồi + chuột phải, đếm tick hồi; đọc trong code: Basic Pistol băng 5, nạp 75 tick → 19/giây.
- **Cách đọc thêm** (`import_third.py`): giữ chuột theo thời gian thật 10/20/40/60 tick cho mọi món kéo; tăng 1.5 lần rồi 1.3 lần thì là tia hoặc gatling, tốc độ lấy từ đoạn 20→60 tick (Raygun 10.5/giây, Gatling 17.5); Bow không bị tính vậy (đường cong 3, 7, 8, 12 vì chí mạng ngẫu nhiên). Phát đầu cao hơn 3 lần các phát sau thì bỏ; súng có các phát lệch nhau quá 3 lần hoặc trúng 1/3 không xếp. Bản ghi bắn ở 1.000 máu không bị lượt 1k cũ đè.
- **Kết quả** (Act XII): Ranged 121 món có số (42 đạt ngưỡng tier), chưa xếp 68 → 23. S: Rainfall Serenity, Meka-Gun 250.6/giây (dùng mỗi 4 tick: 501 trong 2 giây), Pouch O' Photons, Arcane Bow, Bless of Helios, Webstring, Advanced Burst Rifle 61.1. Bow 8 mỗi phát ở 20 tick, Crossbow nạp 25 tick (chuẩn hiệu chỉnh vẫn đúng).
- **Còn chưa xếp, có lý do riêng trên trang**: cung Animus, Too Many Bows (3), L2 Archery (2), Meka-Bow, Infinity Launcher, Matter Cannon, Tesla Cannon, Crankbow, Autoloader Crossbow, shotgun Nether Expansion (2), Providence, Rocket Launcher, Sticky Bomb (nổ bằng lệnh), Beach Ball; Blunderbuss và Pump Action Shotgun (lần nạp không đưa viên nào vào); Railgun và Sawed Off Shotgun Terramity (các phát lệch nhau). Đã thử 2 cách chung cho nhóm không bắn ra (mũi tên ở tay phụ, rồi ở túi) nên dừng; mỗi món cần cách riêng của mod.
- **Lethality**: chưa làm, cần chủ wiki chọn mô hình (`docs/TIER_LIST.md` mục 7.3: giáp Keeper 12 → 450, độ cứng tới 460).
- **Combo Better Combat**: chưa làm (đo lại 1.048 vũ khí, sai số hiện tại tối đa khoảng 10%).
- **Trang**: ghi chú dưới bảng phát bắn nói món được đo thế nào (giữ chuột, dùng mỗi 4 tick, ném bằng nhát vung, băng đạn và thời gian nạp, nạp không đọc được); lý do mới "các phát lệch nhau"; 8 câu mới, đủ vi/ru/pt/es.
- **Invariant mới** (`checks/gear.js`, tier-act): Basic/Advanced Pistol, Vampire Knives, Raygun có tốc độ bắn; Vampire Knives 5 tick; Raygun là tia còn Bow thì không; các phát của Burst Rifle và Conductite không lệch quá 3 lần. Thử đỏ: Bow gắn cờ tia và Vampire Knives 20 tick (3 lỗi đúng); sửa tạm dữ liệu Burst Rifle về 493, 39, 39 (1 lỗi đúng), rồi khôi phục.
- **Kiểm**: `check.sh` exit 0 (invariants 0 hỏng, script 0, a11y 0); ảnh đã xem: `#gear/12/RA/w`, trang Basic Pistol (1440 và 375, phần đo trong game), đọc chữ trên trang Raygun, Vampire Knives, Meka-Gun, Blunderbuss, Railgun.

## 2026-11-18: Build planner: công tắc Starter ring + Gambler; tab Effects gọn hơn
- **Ý chủ wiki**: góp ý từ người dùng (toggle Ring / không Ring; starter build không bao giờ chọn đồ RNG, không có dice) và "cải thiện UI tab Effects".
- **Planner** (`app.js`, `style.game.css`):
  - Hàng "Ring worn: None / Curses / Virtues / Both" (`BS.g`, nằm trong share link dạng `|^C`, `|^V`, `|^CV`). 46 curio nói thẳng trong text của chúng là cần Ring of the Seven Curses (26) hoặc Virtues (20) (cùng regex `RQRX`).
  - Món cần ring chưa chọn: mờ trong slot và trong danh sách chọn, có nhãn "needs Ring of the Seven …", và một dòng cảnh báo dưới thanh công cụ. Mọi Starter build bỏ món cần ring chưa chọn.
  - Nút Starter build "Gambler": chọn món có chữ dice/coin/gambl/"N% chance"/random/luck level (`RNGRX`), ưu tiên dice/coin rồi món cộng Luck; trang Stat totals ghi số món RNG và tổng Luck. Không tính giá trị kỳ vọng: chưa có số đo cho từng món.
  - Hai Ring cùng slot "Ring"; ghi chú nói "Both" chiếm cả 2 slot Ring. Chưa kiểm trong game rằng đeo cả hai cùng lúc là được; ghi theo ý góp ý.
- **Effects**: cạnh màu + nhãn cho loại (Beneficial xanh, Harmful đỏ, Neutral xám), id kỹ thuật chuyển vào tooltip, ô trống ghi rõ lý do, "Given by" hiện 4 chip rồi "N more" (trước là 8).
- **Kiểm**: `checks/planner_ring.js` mới (ringless không có món cần ring; Curses không có món Virtues; link đọc lại đúng; Gambler có ≥4 dice/coin; dimming). Ảnh đã xem: `#build/12`, `#mechanics/effects`, `#mechanics/effects/poison` (1440 và 375). `check.sh`: xem commit.
- **Open**: giá trị kỳ vọng của món RNG (cần số đo từng món); xem mục 2026-11-18 (tiếp) bên dưới.

## 2026-11-18 (tiếp): giá trị kỳ vọng RNG, Ring tự vào slot; hiểu lại yêu cầu "Effects"
- **Làm thêm**: Ring tự vào slot Ring khi bật công tắc và tự gỡ khi tắt (Starter build giữ đúng ring đã chọn); trang Stat totals của planner ghi giá trị kỳ vọng của 4 món mà text của chúng nêu cả tỉ lệ lẫn mức tăng (Lucky Dice, Fateful Coin, Nullifying Dice, Devil's Dice), tính theo Luck của build, ghi là ước lượng (mỗi điểm Luck tính một cấp). Fuzzy, Loaded, Slicer's Dice không có số trong text nên không có dòng.
- **Hiểu nhầm đã sửa**: "cải thiện tab Effects" ở lượt trước tôi làm thành màu và thu gọn bảng Effects, rồi thêm sắp xếp cột. Chủ wiki nói ý là **xem lại logic xếp hạng: dice và Luck chưa được xếp tier**. Phần sắp xếp cột đã gỡ (không ai yêu cầu). Phần màu cho Type và "Given by" 4 chip giữ lại.
- **Tìm được về xếp hạng** (chưa sửa, chờ duyệt): 14 món dice/Luck (Lucky Dice, Fateful Coin, Fuzzy Dice, Nullifying Dice, Devil's Dice, Loaded Dice, Slicer's Dice, Weighted Die, Die of Revival, Poker Chip Bracelets, Ring of Luck, Gambler's Chain, Lucky Emerald Ring, Lucky Insoles) đều có trong `CM` (đã đo) nhưng không có tier: bài đo (người thử trần, đánh một con heo) không thấy hiệu ứng của chúng vì là xác suất hoặc thuộc tính Luck. Chúng giữ độ hiếm đọc từ text (`d.pe`, nhãn "estimate"). Cơ chế có sẵn để thêm hiệu ứng đọc từ code vào điểm là `GHITCODE` trong `gear.js`.
- **Chưa có nguồn cho số**: quy tắc "mỗi điểm Luck +2% damage, +2.5% attack speed, +2% dodge (dodge tối đa 15%)" chỉ nằm trong bảng viết tay ở `app.js` (Scroll of Blessing), không có trong file pack hay export trong repo; phải đọc từ file pack trước khi dùng để xếp hạng.
- **Kiểm**: `check.sh` exit 0 (0 invariant hỏng, 0 lỗi QA dịch, a11y 0, script 0). Thêm bản dịch vi, ru, pt, es cho các chuỗi mới (ru, pt, es dùng dấu phẩy thập phân, es có khoảng trắng trước %).
- **Open**: xếp tier cho 14 món dice/Luck (cần nguồn số Luck và mô hình giá trị kỳ vọng; đổi điểm trong `gear.js` làm tier các curio khác dịch, nên cần chủ wiki duyệt); bản dịch ru/pt/es của các chuỗi mới chưa có người bản ngữ duyệt.

## 2026-11-18 (tiếp 2): dice có tier từ giá trị kỳ vọng trong text
- **Ý chủ wiki**: "làm" sau khi tôi nêu: 14 món dice/Luck không có tier vì bài đo không thấy hiệu ứng xác suất.
- **Đã làm** (`gear.js`: `GHITCODE`, `GTKCODE`, `gEvNote`): ba món mà text của chính chúng cho cả tỉ lệ lẫn mức tăng được tính theo giá trị kỳ vọng ở Luck 0, ghi trên trang là "đọc từ text, không đo":
  - Lucky Dice: 20% True Crit ×1.66 → +13.2% sát thương.
  - Fateful Coin: 50% Coin Crit ×1.5 → +25% gây ra; mob cùng tỉ lệ lên bạn → ×1.25 nhận vào (thay số đo ×1.5 của người thử, vốn là một lần crit chứ không phải kỳ vọng).
  - Nullifying Dice: 10% sát thương bị hủy → ×0.9 nhận vào.
- **Kết quả**: `curio_tiers.json` 253 → 255 (Lucky Dice, Nullifying Dice thêm vào; không curio nào khác đổi tier). Trang curio hiện dòng tier và mức cộng; trước đó trang Lucky Dice chỉ nói "changed nothing the test can see" (nhánh thoát sớm của `gCurioMs`, đã sửa).
- **Chưa xếp, có lý do**: Fuzzy Dice, Loaded Dice, Slicer's Dice (text không có tỉ lệ hay mức tăng), Devil's Dice (kỹ năng chủ động, buff/debuff ngẫu nhiên), Weighted Die, Die of Revival, Poker Chip Bracelets, và các món Luck thuần (Ring of Luck, Gambler's Chain, Lucky Emerald Ring…). Quy tắc "mỗi điểm Luck +2% damage…" chỉ có trong bảng viết tay của `app.js`, chưa có nguồn từ file pack, nên không dùng.
- **Cần để mắt**: trang Fateful Coin hiện hạng A (Act 0–I, Mage +10%) dù nhận thêm 25% sát thương; đó là kết quả của mô hình điểm hiện có (trọng số sống sót theo role), chưa ai xem lại. Số tier ở Luck 0, nên chỉ thấp hơn thực tế khi build có Luck.
- **Kiểm**: `checks/chance_curios.js` mới; ảnh đã xem: trang Lucky Dice 1440; `check.sh` exit 0 (invariants 0, QA dịch 0 hard, a11y 0, script 0). Bản dịch vi, ru, pt, es cho 3 ghi chú mới.
- **Open**: 11 món dice/Luck còn lại; nguồn số Luck; chủ wiki xem lại hạng A của Fateful Coin.

## 2026-11-18 (tiếp 3): xếp hạng mọi curio, đợt 1 (đã đo)
- **Ý chủ wiki**: "xếp tất cả các curio, tìm logic phù hợp"; duyệt hướng 3 tầng (đo, kỳ vọng từ text, bổ trợ tách riêng) và chia đợt. Kế hoạch: `docs/plans/2026-11-18-rank-all-curios.md`.
- **Số liệu trước khi làm** (đếm 2026-11-18): 1321 curio; 255 có tier; 692 bài đo không thấy gì; 64 bị giữ vì điều kiện; 94 đo được có lợi nhưng dưới ngưỡng mọi tier; 17 Looting Charm.
- **Đợt 1** (`patches/curio_tiers.js`, `gear.js` `gPlain`): món đo được có lợi, dưới ngưỡng, và text chỉ gồm số thuộc tính → hạng Common. **22 món** (255 → 277). 72 món còn lại trong 94 có cơ chế bài đo không thấy (Ankh Aegis: đo thấy +5 giáp nhưng giá trị chính là miễn nhiễm 9 hiệu ứng); lần thử đầu hạ cả 94 xuống Common, thấy sai ở trang Ankh Aegis nên đã thu hẹp.
- **Kiểm**: `checks/curio_tiers.js` mới (món có lợi và text thuần số phải có tier; Common không dành cho món có cơ chế ẩn; không đồng thời có tier đo và nhãn estimate). Ảnh đã xem: trang Ankh Aegis (trước khi thu hẹp). `check.sh` exit 0.
- **Open**: tầng 2 (ước lượng từ text cho 692 món bài đo không thấy và 72 món trên; mỗi giả định ghi rõ), tầng 3 (món bổ trợ xếp riêng), 64 món bị giữ vì điều kiện, 17 Looting Charm. Hạng A của Fateful Coin chờ chủ wiki xem.

## 2026-11-18 (tiếp 4): tầng 2, kết quả thật của việc thử đọc text
- **Ý chủ wiki**: "làm, đảm bảo logic".
- **Đã thử**: bộ đọc text nghiêm ngặt (mọi mệnh đề phải là một chỉ số mô hình biết) trên 1.027 curio chưa có tier đo: đọc trọn được 7 món. 6 món Brutality trong đó **đã được đo từ trước** (thuộc tính crit nằm trong `curio_measure.json`), nên lúc đầu tôi nói sai là bài đo không thấy chúng; bộ đọc riêng của tôi (`gTextAt`) thừa và đã gỡ. Phần còn lại quá khác nhau (miễn nhiễm, kỹ năng chủ động, di chuyển, loot, phép và minion, điều kiện) để gán số không bịa.
- **Quyết định**: không bịa số cho hàng nghìn món. Thay vào đó:
  - `gPlain` không còn coi "crit chance" là "xác suất của một việc": 5 món chỉ cộng crit/lifesteal nay có hạng Common theo số đo (282 curio có tier, trước là 277).
  - Mọi curio còn xếp theo text nói lý do bằng loại nội dung (`gUnrKind`, hiện ở dòng Power của trang curio): miễn nhiễm, kỹ năng chủ động, xác suất không rõ mức, loot/đào/Luck, di chuyển, phép hoặc minion, điều kiện. Dịch vi, ru, pt, es (8 câu).
- **Kiểm**: `checks/curio_tiers.js` (mọi món còn là estimate đều có lý do; 3 món crit thuần số có tier); đọc lại HTML của 4 trang (Ankh Aegis, Ibuprofen Capsules, Lightning Boots, Superstitious Hat); `check.sh` exit 0.
- **Open**: tầng 3 (món bổ trợ xếp riêng) và ước lượng cho từng món đơn lẻ: mỗi cái cần số từ file pack (Luck, tốc độ, thời gian hiệu lực). 64 món bị giữ vì điều kiện; 17 Looting Charm.

## 2026-11-18 (tiếp 5): xếp hạng miễn nhiễm theo độ mạnh và số lượng effect chặn được
- **Ý chủ wiki**: "món miễn nhiễm xếp theo effect nhiễm được mạnh như nào và nhiều thế nào"; cho phép đọc file pack. Không có file pack trong repo nên không đọc được; export hiệu ứng không có độ mạnh (Weakness amount 0, Wither không có), nên độ mạnh là **thang thứ tự 1 đến 3, ước lượng**, nằm trong `build/patches/effect_threat.json` (có `why` cho từng mục, chủ wiki sửa được).
- **Cách tính** (`app.js`: `immTok`, `immOf`, `immRank`): với mỗi curio, các thứ khác nhau mà text nói nó miễn nhiễm, cộng trọng số; "reduced X" nửa điểm, "most" ba phần tư, "all effects" mọi hiệu ứng trạng thái trong bảng (22 điểm), "N harmful effects" N lần trọng số trung bình; hạng S đến D so với món thứ 5, như các bảng khác. 114 curio được xếp.
- **Hiển thị**: khối "Immunity" trên trang curio (hạng k trên m, bậc, từng effect kèm điểm và lý do, phần không tính); bảng "Immunity ranking" cuối tab Effects. Vẫn chỉ tính phần chặn: hiệu ứng khác của món không được tính, trang nói rõ. Dịch vi, ru, pt, es.
- **Hạn chế đã biết**: voidflame, hex, acid là hiệu ứng mod, tính 2 (kích cỡ không đọc được, ghi trên trang). Chưa đọc "7 s of lava immunity" theo thời gian (tính như miễn nhiễm lava). Món có nhiều hiệu ứng khác ngoài miễn nhiễm (Heart of Creation: bay, bất tử) chỉ được tính phần miễn nhiễm.
- **Kiểm**: `checks/immunity.js` (bảng trọng số hợp lệ, không trùng alias; thứ tự, hạng và bậc đơn điệu; Ankh Aegis (9 effect) hơn Ankh Tablet (8) hơn Necrotoxic Shell; Wither hơn Hunger; "all effects" không thấp hơn 9 effect có tên; món không miễn nhiễm không bị xếp; khối trên trang có hạng và effect). Ảnh đã xem: trang Ankh Aegis, cuối tab Effects. `check.sh` exit 0.
- **Open**: món di chuyển và loot chưa xếp (chủ wiki chưa chọn tiêu chí); ước lượng cho từng món đơn lẻ; 64 món bị giữ vì điều kiện; 17 Looting Charm; hạng A Fateful Coin.

## 2026-11-18 (tiếp 6): xếp hạng di chuyển và loot theo %
- **Ý chủ wiki**: "lấy theo tiêu chí % và hợp lí là dc".
- **Cách tính** (`app.js`: `utilOf`, `utilRank`, `utilHtml`): di chuyển = tổng "+N% movement/sprint/walk/run speed" (và "+N% of base walking speed" của Dr. Binty); loot = "N% more XP", "double XP / barter rewards" (+100%). Mệnh đề cần điều kiện (mỗi lần hạ, trên cát, đứng yên, "grants … for 5 s", ô giáp trống) được liệt kê, không tính; tổng ≤ 0 không xếp (Dumbbell -5%). 28 món di chuyển, 3 món loot. Hạng S đến D so với món thứ 5 (món tốt nhất nếu dưới 5 món).
- **Không xếp, có lý do ghi trên trang Stats**: bay, nhảy, độ cao bước, cấp Looting và Fortune, Luck (không phải phần trăm; chưa có nguồn từ file pack để đổi cấp ra %). Loot chỉ có 3 món vì phần lớn text nêu cấp chứ không nêu %.
- **Hiển thị**: khối "Movement and loot ranking" trên trang curio; hai bảng ở cuối tab Mechanics → Stats (chưa có link trong thanh điều hướng của tab). Dịch vi, ru, pt, es.
- **Kiểm**: `checks/util_rank.js` (Feyweight +100, Pegasus Boots +10, Dr. Binty 25; Baby, Black Belt, Dumbbell không bị tính; Dune Treads chỉ +5; +25% XP, "double XP" +100%; thứ tự, hạng, bậc đơn điệu; Superstitious Hat không bị xếp). Lần chạy đầu Black Belt bị tính nhầm (+20% chỉ trong 5 s sau khi né); đã sửa. Ảnh đã xem: cuối tab Stats, trang Dune Treads. `check.sh` exit 0.
- **Open**: 64 món bị giữ vì điều kiện; 17 Looting Charm; ước lượng cho từng món đơn lẻ còn lại (kỹ năng chủ động, hiệu ứng phép/minion, điều kiện); hạng A Fateful Coin; trọng số miễn nhiễm chờ chủ wiki xem.

## 2026-11-18 (tiếp 7): xếp mọi curio, phần còn lại; bảng "Where every curio stands"
- **Ý chủ wiki**: "không làm Looting Charm, tìm mọi cách sắp xếp đủ, hợp lí tất cả curio".
- **Phát hiện thẳng**: trong 894 curio còn lại sau các đợt trước, chỉ 88 có con số % đọc được trong text; khoảng 800 món không nêu số nào (PDA, Bundle, Key, đồ đổi giao diện, kỹ năng bấm phím, phép cast nhanh gấp đôi). Gán số cho chúng là bịa, nên tôi không làm.
- **Đã làm**: (1) **Stated percent ranking** (`statOf`, `statRank`, `statHtml`): bốn nhóm Offence 69, Defence 5, Spells 2, Summons 7, điểm = tổng các % ghi trong text; bonus có điều kiện tính theo tỉ lệ trong `patches/effect_uptime.json` (giả định, sửa được); món text có nêu cái giá hay giới hạn bị loại (Divine Immolation, Venerated Locket); tầm và thời gian của minion không tính. Khối hiển thị trên trang curio và bảng cuối tab Stats. (2) **Bảng "Where every curio stands"** cộng đủ 1.304 curio (trừ 17 Looting Charm): đo trong game 282, miễn nhiễm 107, di chuyển và loot 21, % ghi trong text 68, còn lại 826 xếp theo nội dung text (có điều kiện hoặc hiệu ứng 237, không nêu số 231, di chuyển 95, phép hoặc minion 77, kỹ năng chủ động 63, loot/đào/Luck 57, xác suất không rõ mức 53, miễn nhiễm chưa đọc 13). (3) `gUnrKind` có thêm loại "text không nêu số nào".
- **Lỗi bắt được**: lần đầu `check.sh` đỏ vì tôi dùng lớp CSS `hb-tab` của bảng "One hit" cho các bảng mới (invariant đếm hàng trong mọi `.hb-tab`); đã đổi tên lớp. Hai lần trước đó bộ đọc đếm trùng crit damage và trùng tên hằng `SPS` với code có sẵn (trang hỏng ngay lúc tải); đã sửa.
- **Kiểm**: `checks/stated_rank.js` mới (bảng uptime hợp lệ; Crown of Tyranny 75; Bruteskin Belt 70 không đếm trùng; món có cái giá không bị xếp; món đã có tier đo không xếp lần hai; thứ tự, hạng, bậc đơn điệu; tầm minion không tính; bảng độ phủ cộng đúng bằng tổng số curio). Ảnh đã xem: bảng độ phủ. `check.sh` exit 0.
- **Open**: 826 món chưa có số; muốn xếp phải đo thêm trong game (kích hoạt từng kỹ năng, hiệu ứng phép, điều kiện) bằng `lgw_measure.js`, cần chạy pack, không có trong repo; cấp Looting và Fortune chưa quy ra %; hạng A Fateful Coin; trọng số miễn nhiễm và tỉ lệ uptime chờ chủ wiki xem.

## 2026-11-18 (tiếp 8): có pack, đo được: lấy mẫu curio xác suất
- **Ý chủ wiki**: gửi link Drive `serverpack-slim-6.6.6cf.zip` (878 MB) và bảo "làm mọi cách để đo được".
- **Đã làm**: tải và chạy server (383 mod, Forge 47.4.20) theo quy trình sẵn có trong `docs/TIER_LIST.md §5`; thêm bài đo lấy mẫu `lgw_measure_chance` (§5.4), bộ nhập `import_chance.py`, `patches/curio_chance.json`, nối vào điểm (`gear.js`: `gCC`, `gHsOwned`, `gChanceNote`) thay cho số tôi tự tính từ text lúc trước (`GHITCODE`/`GTKCODE`/`gEvNote` đã gỡ).
- **Số đo thật sửa số suy đoán**: Fateful Coin nhận vào ×1.54 (không phải ×1.25 như tôi giả định); điểm Luck không đổi gì, chỉ hiệu ứng Luck (xác nhận quy tắc "mỗi cấp Luck" trong text, nhưng là cấp hiệu ứng); Slicer's Dice thật ra ×1.18.
- **Lỗi của chính tôi bị bắt**: invariant cũ `curio_class.js` báo Divine Immolation bị cộng đôi crit (số lấy mẫu cộng thêm vào crit đã tính từ thuộc tính); đã thêm `gHsOwned`. Lần chạy build + `check.sh` cùng lúc với server 8 GB làm worker bị kill (exit 137); đã tắt server rồi chạy lại.
- **Kiểm**: `checks/chance_curios.js` viết lại theo số đo (Lucky Dice ≈ ×1.13, Fateful Coin gây nhiều và nhận nhiều, Nullifying Dice giảm sát thương nhận, hiệu ứng Luck làm tăng Lucky Dice, trang ghi "Sampled in game"). Ảnh đã xem: ghi chú của Slicer's Dice và Fateful Coin. `check.sh` exit 0.
- **Open**: 84 curio xác suất vẫn không đo được bằng bài này; điều kiện (máu thấp, ban đêm, dưới nước, đang cháy), kỹ năng chủ động (phím V, chuột phải), hiệu ứng phép và minion chưa có bài đo; bản dịch ru/pt/es chưa có người bản ngữ duyệt; hạng của Fateful Coin nay dựa trên số đo.

## 2026-11-18 (tiếp 9): đo theo điều kiện (327 curio, 7 trạng thái)
- **Ý chủ wiki**: "làm" (đo tiếp nhóm điều kiện); sau đó hỏi "có vấn đề gì à" khi tôi báo đang chờ.
- **Sự cố thật, ghi để khỏi lặp**: (1) lượt đo một mạch 330 curio làm server hết heap Java sau khoảng 100 curio, script chỉ ghi ở cuối nên mất sạch, mất khoảng 2 giờ; (2) bộ lọc theo dõi của tôi dùng `pgrep -f forgeserver` không khớp tiến trình, báo nhầm "SERVER STOPPED"; (3) hai lần container bị thu hồi khi tôi kết thúc lượt để "chờ", làm chết tiến trình đo (container bị thu hồi khi không hoạt động). Cách làm đúng: đo theo lô nhỏ (mỗi lô một server, lưu từng lô, bỏ qua lô đã xong khi chạy lại) và ở lại trong lượt, chờ bằng vòng lặp ngắn.
- **Số đo**: 327 curio × 7 trạng thái, 0 lỗi; 46 curio đổi sát thương; 37 trong số đó là điều kiện người thử tự thỏa nên chỉ hiển thị; 9 được tính. Lần nhập đầu cho Rage Glove ×4.7, Hand of Creation ×4.7 và đưa chúng lên S: sai vì người thử chém liên tục (stack đầy), đứng yên, ở nửa máu; đã đổi sang "hiển thị, không tính".
- **Hai lỗi logic do invariant bắt** (viết trước khi có số đo): cờ "thỏa sẵn" phải theo từng chiều và từng loại sát thương (Earth Promise); tổng tỉ lệ các trạng thái chồng nhau có thể vượt mức lớn nhất của một trạng thái (Ruby Ring ×1.073 > ×1.067), nay bị chặn. Ngoài ra ghi chú trang in "qua undefined nhát chém" cho dữ liệu điều kiện (không có số nhát), 10 trang; đã sửa.
- **Kiểm**: `checks/conditions.js` (7 tỉ lệ hợp lệ; trạng thái hợp lệ; hiệu ứng được tính không vượt mức lớn nhất; Stillness Scarf và Berserk Charm không được tính; trang ghi "By condition"). `check.sh` exit 0, "page text 0 problems".
- **Open**: kỹ năng chủ động (phím V, chuột phải) và hiệu ứng phép/minion chưa có bài đo; trạng thái "nhiều đòn liên tiếp" (stack) và "đứng yên" chưa có bài đo riêng nên các curio đó chỉ hiển thị; tỉ lệ thời gian trong `effect_uptime.json` chờ chủ wiki xem; bản dịch ru/pt/es chưa có người bản ngữ duyệt.

## 2026-11-18 (tiếp 10): Changes ngày 18/11, quy tắc mới cho trang Changes; merge
- **Ý chủ wiki**: "merge, rồi cập nhật change"; và một quy tắc cho bây giờ và sau này: ngày trong Changes là ngày chủ wiki nói cập nhật; nội dung là tổng hợp mọi tính năng mới so với wiki cũ, không phải những gì Claude đã làm.
- **Merge**: các nhánh làm việc đã vào `main` bằng đẩy fast-forward trong suốt phiên (`main` bằng `claude/youthful-davinci-su36ba` tại `57ae857` trước lần này); không có nhánh nào chưa gộp.
- **Quy tắc** (đã thêm vào `CLAUDE.md`, mục "Changes page"): ngày = ngày chủ wiki nói; một ngày là tổng hợp mọi tính năng mới so với bản wiki mà ngày trước của trang mô tả, như người đọc thấy; không có quy trình, đợt đo, công cụ, lỗi tìm và sửa dọc đường; một tính năng thêm rồi đổi trong cùng một quãng là một mục; chỉ có Added, Changed, Fixed; con số đọc từ site đã build; mỗi mục là một câu `T()` có bản dịch vi, ru, pt, es.
- **Ngày 18/11** (7 mục Added, 4 mục Changed, không có Fixed): thư viện Spells (708 phép, 637 clip); ring trong Build planner; build Gambler; lấy mẫu trong game; xếp hạng miễn nhiễm; xếp hạng di chuyển, loot và theo phần trăm; bảng "Where every curio stands"; Mechanics thành bốn trang; Effects đủ 973 hiệu ứng; xếp hạng Equipment dùng số đo cho Ranged và Summon; 288 curio có bậc. Số đếm đã kiểm trên site build: 708 phép (Iron's 305, Goety 209, Ars Nouveau 168, Brutality 26), 637 clip trong `build/clips/approved.json`, 973 hiệu ứng trong 83 mod, 288 curio có bậc.
- **Footer**: "Last checked" đổi thành 18 Nov 2026 ở mọi ngôn ngữ (invariant `text.js` bắt buộc không cũ hơn ngày Changes mới nhất); thật vậy, curio được lấy mẫu trên pack 6.6.6cf ngày 18/11.
- **Kiểm**: `check.sh` exit 0; ảnh đã xem: `#changes` 1440. Lần đầu QA dịch có 19 lỗi cứng vì "Mechanics" và "Act" phải dịch theo glossary; đã sửa, các tên tab khớp với giao diện.
- **Open**: tôi chưa kiểm số clip hiển thị trên site đã deploy (bản build cục bộ không có thư mục clip); bản dịch ru/pt/es của mục mới chưa có người bản ngữ duyệt.

## 2026-11-18 (tiếp 11): trang Effects: dữ liệu đúng hơn, danh sách mở trên hiệu ứng lấy được
- **Ý chủ wiki**: "bổ sung, chỉnh sửa UI và dữ liệu cho trang effect một cách toàn diện, hiện còn khó hiểu và nhiều thiếu sót"; duyệt cả gói ("làm tất cả") và gửi lại link pack `serverpack-slim-6.6.6cf.zip`.
- **Lỗi dữ liệu tìm thấy (đo trên bản build trước)**: cả 67 thuộc tính hiện dạng id dính liền ("minecraftgenericluck") vì `effects.py` tra tên thuộc tính bằng id đăng ký, còn khóa lang là descriptionId (mỗi mod một kiểu); Strength và Weakness hiện "+0 per level" (giá trị nằm trong `AttackDamageMobEffect`, modifier đăng ký là 0); 33 hiệu ứng vanilla không có mô tả; Exposed và Familiar Face trống; cột "Given by" liệt kê cả curio *chặn* hiệu ứng (Ankh Aegis dưới Darkness vì "Immune to Darkness"); 766/973 dòng không có gì cho ra, lẫn ngang hàng với hiệu ứng quan trọng; dấu † không có chú thích.
- **Nguồn**: jar của 6.6.6cf (lang) + `client.jar` 1.20.1 của Mojang (tên thuộc tính vanilla); danh sách hiệu ứng, loại, màu, modifier vẫn là của game (`game_registry.json`, không đổi). `effects.py --lang` mới: chỉ đọc lại tên, mô tả, tên thuộc tính (không cần `jawa`; `pip install jawa` bị từ chối trong phiên này, nên không chạy lại bản quét bytecode). Khóa hiệu ứng nay xếp theo namespace của chính khóa: Apothic Attributes viết mô tả cho 9 hiệu ứng vanilla. 57/67 thuộc tính có tên từ jar; 10 còn lại (Forge, l2damagetracker, ranged_weapon, confluence, caelus: lang nằm trong jar lồng) đọc từ phần cuối id ("Step Height Addition"). Familiar Face đọc từ bytecode `EmeraldEvents` (giảm giá 20/30/40/50% cho 1–4 món giáp Emerald); Exposed từ lang của Linggango (+20% sát thương nhận). Mô tả vanilla là hành vi code 1.20.1, chỉ số đã có ở modifier thì không lặp; Resistance theo bảng rescale của Linggango Fixes (đã có ở Stats).
- **Giao diện** (giữ kiểu GUI Minecraft): danh sách mở trên "Effects you can get (208)", có lựa chọn "All effects (973)"; thanh nhảy "Effect list / Immunity ranking"; chú giải loại, "per level", †; curio chỉ chặn hiệu ứng ghi "blocks it", xếp sau và không tính là cách lấy (94 chip, đã đọc cả hai chiều: không có curio cho hiệu ứng nào bị đánh dấu nhầm); tên hiệu ứng trên trang item mở `#mechanics/effects/<tên>`: lọc đúng tên, dòng đó lên đầu và được tô; trên điện thoại (≤640 px) mỗi dòng thành thẻ, không cuộn ngang. "Luck"/"Bad Luck" không tự gắn link trong text item (chữ đó thường là thuộc tính).
- **Dịch**: 12 câu giao diện + 27 mô tả viết tay sang vi/ru/pt/es (`merge.py`, trạng thái llm). Mô tả của các mod khác vẫn tiếng Anh như trước (không thuộc domain nào).
- **Kiểm**: invariant mới trong `checks/effects.js`: mở trên "Effects you can get", mỗi dòng trong đó có ít nhất một thứ cho ra không phải "blocks it", chip "blocks it" phải có từ chặn trong text, không curio "immune to Darkness" nào đứng trong danh sách cho Darkness, tên thuộc tính không là id dính liền, không modifier "+0", mọi dòng vanilla có mô tả, `#mechanics/effects/Speed` mở trên Speed và tô. Ảnh đã xem: 1440 (đầu trang, bảng, Speed, All effects + "strength"), 375 (thẻ), vi 1440. Hai lần `check.sh` đầu đỏ, đã sửa: (1) tính "Given by" cho cả 973 dòng một lúc tạo long task 258 ms (giới hạn 200): spell được lập chỉ mục theo hiệu ứng, text curio thử `includes` trước regex, còn khoảng 120 ms; (2) `qa.py --strict` 9 lỗi cứng trong bản dịch mới (Warden phải là "Kẻ cai ngục"/"Sentinela" theo glossary, dấu phẩy thập phân ru/pt/es, "20 %" tiếng Tây Ban Nha). Trường `src` trong `effects.json` chỉ thêm `+lang` khi tên (không phải mô tả) có trong lang.
- **Open**: khoảng 470 hiệu ứng của mod không có mô tả trong bất kỳ file lang nào của jar (đã quét mọi khóa nhắc tên chúng); chỉ có thể viết tay từ code từng mod. 10 thuộc tính lấy tên từ id vì lang nằm trong jar lồng (jar-in-jar) mà script không mở. Bản dịch mới chưa có người bản ngữ duyệt.

## 2026-11-18 (tiếp 12): Effects: 55 mô tả đọc từ mã, tên thuộc tính trong jar lồng, Changes
- **Ý chủ wiki**: "làm tất cả" (các mục còn mở của tiếp 11: mô tả hiệu ứng mod, 10 tên thuộc tính, mục Changes).
- **Mô tả từ mã**: 65 trong 208 hiệu ứng "lấy được" không có mô tả trong bất kỳ file lang nào. `digest.py` (scratchpad, không commit) gom bytecode của từng hiệu ứng: lớp của nó, các hàm tĩnh nó gọi (procedure MCreator), trường đăng ký và mọi hàm trong jar đọc trường đó. Hai lượt agent Sonnet viết nháp kèm dòng bytecode làm chứng. Tôi tự kiểm các điểm dựa vào trí nhớ: tên SRG `f_19596_/f_19606_/f_19616_/f_19617_` đối chiếu `<clinit>` của `MobEffects` trong jar srg; Amped/Vulnerable/Mirroring đối chiếu tham số `execute` trong `on…(LivingHurtEvent)`. **Bắt được một nháp sai**: Mirroring làm *kẻ đánh* nhận lại một nửa sát thương nó gây ra (`source.getEntity()`), không phải người bị đánh. Retribution (`(bonus+1) − 0.75^cấp`), Honey (0.05/tick = 1 máu/giây), Walking Blizzard (cấp II: đòn về 0, 40 tick bất tử, hạ xuống cấp I 600 tick) đã kiểm. Bug của chính digest: bỏ các hàm ≤4 dòng, mất `isDurationEffectTick` trả `true`; đã kiểm riêng, chỉ `arcane_overdrive` có tick không bao giờ chạy (mô tả của nó dựa vào event, không vào tick). 55 mô tả vào `patches/effect_desc.json` (có `src`); `wiki_data.py` chỉ điền khi mod không có text và gắn nhãn "read from the mod's code" trên trang, kèm một dòng chú giải.
- **Không viết** (10): grace, mashed, scored, hemorrhage (phần xử lý bị cắt hoặc không rõ ai nhận), fading (không gì đọc nó), soul_lock (nhánh không chắc), divergency, misprogrammed, lifesteal (chỉ là cờ, phần xử lý không rõ), electric_shock (chỉ thấy tia lửa). Mệnh đề 5000 sát thương của Divine Flight bị bỏ vì điều kiện chưa giải mã được.
- **Tên thuộc tính**: `read_assets` mở thêm jar lồng (`META-INF/jarjar`, chỉ lang, chỉ cho namespace không jar ngoài nào có); `--lang` nhận thêm jar thư viện (Forge universal). 62/67 có tên từ jar; 5 còn lại (caelus, ranged_weapon ×2, confluence, step_height_addition của Forge có khóa `forge.step_height` không suy ra được từ id) không có khóa lang khớp trong pack, kể cả jar lồng → giữ tên đọc từ id.
- **Changes**: mục "Effects" của ngày 18/11 viết lại thành một mục mô tả trang như người đọc thấy bây giờ (quy tắc: tính năng thêm rồi đổi trong cùng đợt là một mục; ngày 18/11 vẫn là hôm nay). Bản dịch mới dùng tên tab của giao diện ("Hiệu ứng", "Эффекты", "Efeitos", "Efectos"); bản cũ để "Effects" tiếng Anh.
- **Kiểm**: invariant mới trong `checks/effects.js`: mỗi mục `effect_desc.json` có text và nguồn, hiện trên dòng của nó kèm nhãn. Ảnh đã xem: lọc "terramity" ở 1440 và 375, `#changes` 1440.
- **Open**: 10 hiệu ứng lấy được ở trên vẫn không có mô tả; khoảng 400 hiệu ứng không thứ gì trong wiki cho ra (ẩn sau "All effects") chưa đọc mã, vì giá trị cho người đọc thấp. Mô tả đọc từ mã giữ tiếng Anh ở mọi ngôn ngữ, như mô tả gốc của mod. Bản dịch chưa có người bản ngữ duyệt.

## 2026-11-18 (tiếp 13): đo mọi hiệu ứng trong game; thuốc và đồ ăn cho ra hiệu ứng
- **Ý chủ wiki**: "tìm cách lấy đầy đủ tất cả status, effect" rồi "làm" (cả 3 bước tôi đề xuất: nguồn ra, đo tác dụng, đọc mã khi cần).
- **Cách làm**: chế độ mới `lgw_measure_fx` trong `pack_audit/kubejs/server_scripts/lgw_measure.js` (section 5), chạy trên server 6.6.6cf (`docs/TIER_LIST.md` §5). Mỗi hiệu ứng, cấp I và II: trên một con lợn riêng (1.000 máu tối đa, để 500; lô 50 con cách nhau 16 khối, mỗi lô có một con trần làm mốc; 100 tick thời gian thật của world): máu đổi, sát thương nhận từ đòn 10 (lệnh `/damage`), hấp thụ, độ cao, lửa, đóng băng, mọi thuộc tính, hiệu ứng có trên nó; trên người chơi thử (FakePlayer mới cho mỗi hiệu ứng, crit tắt, 3 đòn tay không lấy nhỏ nhất): thuộc tính, hiệu ứng nhận thêm, đòn đánh. Xuất thêm mọi thuốc (registry potion) và mọi đồ ăn (`Item.getFoodProperties`) cùng hiệu ứng của chúng. `measure/import_fx.py` → `patches/effect_measure.json`, `effect_sources.json`; trang có dòng "Measured in game" và chip thuốc/đồ ăn trong "Given by".
- **Hiệu chỉnh trước khi tin** (giờ là invariant trong `checks/effects.js`): Speed +20/+40%, Slowness −15/−30%, Poison −0,8/−1,6 máu/giây, Regeneration +0,4/+0,8, Resistance của Linggango 20%/24%, Strength +3/+6, Weakness −4, Instant Damage 6/12, Absorption 4/8, Levitation lên 4,3/8,7 khối, Vulnerable +33%, Amped ×1,5.
- **Lỗi của bài đo đã gặp và sửa (ghi để khỏi lặp)**: (1) `spawn-animals=false` làm vanilla xóa mọi con lợn mỗi tick (NOTES đã từng ghi; nay ghi vào TIER_LIST §5.1); (2) pack đặt lại máu của mob khi vào world, nên đặt 500 máu sau 2 tick; (3) hiệu ứng tức thời với thời lượng dài bắn mỗi tick → cho 1 tick; (4) mob NoAI không có vật lý → bật AI cho lợn để thấy Levitation; (5) `pig.hurt` không gọi được từ Rhino → `/damage <uuid>`; (6) crit 5% của Apothic làm đòn ×1,5 ngẫu nhiên → crit 0, lấy nhỏ nhất của 3; (7) driver đọc "Done" của lần chạy trước → đợi `latest.log` mới; (8) sau `goetydelight:crimson_memories` mọi đòn của người thử là 1000 cho 549 hiệu ứng → người thử mới cho mỗi hiệu ứng; (9) "Day of …" của Enigmatic Dice tác động mọi sinh vật trong world → đo riêng từng cái (`fxSolo`); (10) aura chạm lợn bên cạnh → lợn mang hiệu ứng lạ bị bỏ số liệu lợn (`nb`); (11) thứ hiệu ứng trước để lại (mây, đạn, triệu hồi) cho người thử kế tiếp 7 lời nguyền → dọn thực thể trước mỗi người thử, cấp II chạy ngược thứ tự, chỉ giữ số đo mà cả hai cấp cùng thấy cùng chiều. Cờ "bay được" của FakePlayer bỏ hẳn (Slowness cũng đọc ra bay); đòn ≥ 999 bỏ (24 hiệu ứng làm mất con lợn đích).
- **Làm sập server**: `born_in_chaos_v1:stone_persistence` (mixin `somake$blockStonePersistenceResistance` của mod khác bị lỗi inject khi lớp được nạp) và `simplymore:ravenous` (mã ép sinh vật mang nó thành `Player`; trong game chỉ người chơi nhận nó). Trang ghi "crashed the test server when it ticked on a pig", không gọi là lỗi của pack.
- **Kết quả**: 971 hiệu ứng đo được, 2 làm sập; 430 có ít nhất một số đo qua được mọi bộ lọc, phần còn lại "no change the test can see" (tác động lên đòn đánh kiểu riêng, phép, khối, màn hình…). Thuốc và đồ ăn cho 173 hiệu ứng (208 dòng thuốc, 617 dòng đồ ăn); "Effects you can get" từ 208 lên 342 (đọc trên trang đã build). Changes 18/11: mục Effects viết lại theo trang bây giờ.
- **Kiểm**: `checks/effects.js` (mọi hiệu ứng có số đo, các số hiệu chỉnh, không quá 5 hiệu ứng đọc ra giết một đòn, Speed có Potion of Swiftness và dòng đo trên trang). Ảnh đã xem: 1440 (đầu bảng, lọc "linggango"), 375. `check.sh` đỏ hai lần rồi xanh: long task 201 ms (thêm thuốc/đồ ăn) → tính "Given by" theo lát 40 ms giữa các frame, tên hiệu ứng tra bằng Map (còn 55–75 ms); lát tính tiếp sau khi người đọc rời trang ghi vào bảng đã mất (i18n.js bắt) → dừng khi bảng không còn trong trang.
- **Open**: tên thuốc của mod lấy theo khóa `item.minecraft.potion.effect.<tên>`; thuốc nào không có khóa đó hiện "Potion: <id>". Một thuốc có trong registry chưa chắc pha được (không đọc công thức pha). Số đo trên FakePlayer: hiệu ứng chỉ chạy với người chơi thật (màn hình, phím) không thấy được.

## 2026-11-22: đếm lượt truy cập bằng GoatCounter
- **Ý chủ wiki**: muốn xem lưu lượng truy cập của site tĩnh.
- **Cách làm**: GitHub Pages không có thống kê lượt xem (Insights → Traffic của repo chỉ đếm lượt xem repo trên github.com). Thêm GoatCounter (miễn phí cho site phi thương mại, không cookie, không lưu dữ liệu cá nhân, nên không cần banner cookie) trong `build/build.py`, chỉ vào `index.html` của site; file offline không có (assert). Trang là hash route, nên đường dẫn đếm gồm cả hash (`/#home`, `/#g12`) và mỗi lần đổi hash đếm thêm một lượt. Bảng thống kê: https://unofficial-lingango-wiki.goatcounter.com (mã `unofficial-lingango-wiki`, hằng `GC` trong `build.py`; mã `linggango-wiki` ghi lúc đầu chủ wiki không đăng ký).
- **Kiểm**: Playwright mở site dưới host giả `wiki.test` (GoatCounter bỏ qua localhost), chặn request tới goatcounter.com: thấy `HIT /#home` rồi `HIT /#changes`; ảnh `#changes` 1440 không đổi. `check.sh` xanh.
- **Ô đếm trên Changes** (chủ wiki yêu cầu "ô tính lượng truy cập"): dòng "Page views so far" dưới lede của `#changes`, số trong khe inset (`v5.css .visits`). `app.js changesPage` lấy `https://<mã>.goatcounter.com/counter/TOTAL.json` (mã từ `<html data-gc>`, chỉ bản site có), lỗi gì cũng để dòng ẩn. Không có số "đang online": GoatCounter chỉ cho tổng và cache tới 4 giờ. JSON này có `Access-Control-Allow-Origin: *` (đọc `handlers/vcounter.go` của GoatCounter). Hai câu mới dịch vi/ru/pt/es (`s: llm`). Không thêm mục Changes vì chủ wiki chưa bảo cập nhật Changes.
- **Kiểm ô đếm**: Playwright, host giả, trả `{"count":"12,345"}` giả: dòng hiện ở 1440 và 375, không tràn. `check.sh` xanh.
- **Open**: lúc commit, `counter/TOTAL.json` vẫn trả 403 "Need to enable the ‘allow using the visitor counter’ setting" dù chủ wiki nói đã bật: cần bấm Save trong Settings; tới lúc đó dòng ẩn. Người dùng chặn tracker không được đếm.

## 2026-11-23: Build planner: Starter build chọn theo mô hình đo, không theo độ hiếm
- **Ý chủ wiki**: "các suggest ở builder đang bị chê khá nhiều… đạt độ chính xác 4.5/5"; duyệt hướng: chấm bằng mô hình đo + thước đo 5 tiêu chí.
- **Lỗi cũ** (`bPreset` cũ, chạy Melee Act 12): Must-Have +1e6 điểm bất kể role → 5 Looting Charm cùng lúc, Tattered Belt (−25% máu) ở mọi build; xếp theo độ hiếm (d.r) chứ không theo mức tăng ở Act đã chọn → Divine Immolation (−99% máu), Crown of Tyranny (đo ra −25%), Tearstone Ring (chỉ dưới 25% máu); không tính trùng/ladder (Band of Power + bản thường, 3 Ruby Ring); Charming Insignia (đổi tên).
- **Đã làm**:
  - `gear.js gPart`/`gBuildVal`: điểm cả build trên đúng mô hình của `gCurioScore` (cộng thuộc tính đo được, nhân sát thương nhận theo loại, nhân % máu, ladder theo hệ số); một món một mình cho đúng `log(gCurioScore)` (2.642 phép so, 0 lệch).
  - `app.js bPreset`: Melee/Ranged/Mage/Summon/Health/Tank chọn tham lam (lazy greedy) theo mức tăng của cả build ở Act đã chọn + 5% sức mạnh riêng (để build chạm trần mô hình vẫn lấy món mạnh); một vòng đổi chỗ (swap ≥0,5%); sau đó món bài đo không thấy, đúng role theo text, hạng cao trước. Món thêm slot chỉ lấy khi build tốt hơn với nó. Không bao giờ: món có điều kiện (`gCtx`), món đo ra hại role, cái giá text nêu mà bài đo không thấy (`BDRAW`: +độ khó, mất đồ khi chết, debuff khi xa spawn, mất máu mỗi giây, −9x% máu), Looting thứ hai (giữ món xa nhất), bản sao không stack, bản thứ ba. Movement/Utility/Gambler không có mô hình đo: giữ theo text, cùng các luật trên. Mất 30–440 ms một lần bấm.
- **Thước đo** (`build/checks/planner_preset.js`, 5 điểm): không bẫy; không thừa; ≥85% slot có món cho role được lấp; 4/5 món đo mạnh nhất (đeo được cùng nhau) có mặt; không món vô dụng và không swap nào thêm ≥2%. Đây là thước đo tự đặt trên mô hình của wiki, không phải kiểm chứng trong game (cộng đồng chưa có tier list để đối chiếu).
- **Kết quả** (13 Act × 9 preset = 117): bản cũ **1,49/5**, bản mới **4,95/5**, thấp nhất 4. Các điểm 4 đã xem từng cái: Chthonic Cursemark, Wilted Ideals (nhận ×2 sát thương / −máu: cả build yếu đi khi đeo, x0,80 và x0,77), Halo of The-End ở Melee Act 12 (thay vào slot Head nào cũng yếu đi; chỉ "lợi" khi bỏ Oddeyes Glasses, tức mất 2 slot Head).
- **Kiểm**: check chạy 4 Act (0, 4, 8, 12) trong `check.js`, 8 s, 4,92/5; `planner_ring.js` vẫn qua; ảnh `#build` sau preset Melee Act 12 (1440, 375) và Mage Act 6 (1440). `check.sh`: xem commit.
- **Open**: (1) Movement/Utility chưa có số đo nên vẫn xếp theo text; (2) ~1.000 curio chưa đo chỉ lấp slot còn trống theo hạng text; (3) Ball n' Chain ("much slower movement") vẫn được chọn vì bài đo chỉ thấy giáp, chưa có luật cho tốc độ; (4) chưa thêm mục Changes (chủ wiki chưa yêu cầu cập nhật Changes).

## 2026-11-23 (tiếp): Starter build, rút kinh nghiệm từ guide cộng đồng
- **Ý chủ wiki**: gửi hai guide best-in-slot của người chơi và một ảnh túi curio trong game (trận Iron Colossus); sau đó nói rõ "nguồn cộng đồng chỉ để tham khảo, rút kinh nghiệm rồi tiếp tục nghiên cứu cách cải thiện".
- **Đã thử rồi bỏ** (không commit): cho món cộng đồng trọng số và đặt món BiS trước. Thước đo tụt còn 3,22 rồi lên lại 4,74, nhưng như thế là ép theo guide chứ không phải hiểu thêm; gỡ theo ý chủ wiki.
- **Giữ làm bộ đối chiếu**: `build/patches/community_picks.json` (118 món, id đã khớp với wiki; tên guide viết khác như Jordans → Air Jordan Earrings, Wonder of You → Wonder of U; "Fuzzy Twin Necklace" không tìm được nên bỏ). Không ship cho người đọc; `checks/planner_preset.js` chỉ in mức khớp khi chạy với `PRESET_DUMP`.
- **Mức khớp với guide** (món BiS cùng role, có ở Act đó, chưa bị món thay thế vượt): bản cũ 17% (181/1.075), bản mới 27% (287/1.075).
- **Bài học, mỗi cái kèm lý do có kiểm**:
  - Guide khuyên "Band of Power + Band of Power+ + Dragonband ALWAYS", nhưng cả ba (cùng Sharpening Stone, Magma Stone, Swag Glasses, Gold Medal, Eyepatch #1) nằm chung ladder "Power" của `linggango_tweaks`: món thứ hai giữ 50%, thứ ba 25%, từ thứ tư tắt (`SK.f` = [0,5; 0,25]). Có thể guide viết trước khi pack thêm luật này.
  - Món phòng thủ (Colossal Ward/Shield, Shieldweave Cape, Ankh Aegis, Prismatic Scarf) bị bỏ từ giữa game vì build chạm sàn sát thương 13% (Linggango Tweaks `damage_floor`; đo ở Act 12 Melee: lượng nhận vào 0,074 của đòn, dưới sàn 0,13). Luật thật của pack, không sửa.
  - **Lỗi mô hình đã sửa** (`gear.js gEHP`, `gCurioAt`): dodge của Brutality và của Apothic (`attributeslib`) là hai chỉ số roll riêng (trang Mechanics → Dodge; NOTES 2026-10-28 dòng attributefix), trước bị cộng chung dưới một trần 50%. Giờ Brutality ≤50%, Apothic ≤40% (`apo_dodge`), gộp 1−(1−a)(1−b). Tier trang Curios không đổi (288, unchanged); `gBuildVal` vẫn khớp `gCurioScore` (2.642/2.642).
  - **Lỗi luật đã sửa** (`app.js bCtx`): điều kiện chỉ loại một curio khi nó chi phối cái curio cho; Pendant of Convergence ("+2 attack damage…; explodes below 30% health"), Knight's Pendant giờ được xét theo số đo.
  - Mô hình mù, chưa sửa vì cần nguồn số hoặc chủ wiki duyệt: hồi máu (Axolotl Cream 78 lần thiếu, lifesteal chỉ tính 0,5 cho Melee), phản đòn/miễn nhiễm (Wonder of U 48), cứu mạng (Life Necklace 54, Die of Revival), crit theo xác suất ghi trong text (Poker Chip Bracelets: 15% ×1,66 → khoảng +10%, cùng cách đã làm cho Lucky Dice; đổi tier nên cần duyệt).
- **Mâu thuẫn nguồn, chưa giải**: trần dodge Brutality là 50% (trang Mechanics) hay 1,5 (NOTES 2026-10-28, attributefix)? Repo không có `config/attributefix.json` của pack. Ảnh hưởng lớn: build Melee Act 6 đã ở 53% dodge, nên các anklet dodge đang bị tính là vô ích.
- **Kiểm**: thước đo 4,95/5 (117 build), bản cũ chấm cùng luật 2,08/5; `check.sh`: xem commit.
- **Open**: file `config/attributefix.json` của pack (chủ wiki gửi được) để chốt trần dodge; mô hình hồi máu/cứu mạng; Poker Chip Bracelets theo giá trị kỳ vọng.

## 2026-11-23 (tiếp 2): Starter build tính Luck, giáp của Keeper; rà các curio Brutality
- **Ý chủ wiki**: "làm" (Poker Chip Bracelets theo xác suất) và "các relic Brutality đã được xem xét đến chưa".
- **Đính chính mục trên**: Poker Chip Bracelets *đã được đo trong game* (`curio_chance.json`: 300 đòn, 8% Chip Crit, ×1,05). Con số "khoảng +10%" tính từ text là sai hướng: số đo thắng text. Không đổi gì cho nó.
- **Luck** (`gear.js gPart`/`gBuildVal`, `gLkAt`): 25 curio xác suất đã được đo lại với Luck 1 và 3 (`lk` trong `curio_chance.json`) mà mô hình chưa dùng. Giờ Luck của build (tổng thuộc tính `luck` đo được, trừ Luck của chính món đó vì lúc đo nó đã đeo) chọn số đo, nội suy giữa các mức, giữ ở mức 3 (không ngoại suy). Lucky Dice ×1,123 → ×1,329 khi có Gambler's Ring; Slicer's Dice ×1,18 → ×1,48; Nullifying Dice (Tank) ×1,11 → ×1,32. Món cộng Luck là ứng viên dù một mình = 0, nhưng chỉ được lấy khi thật sự tăng build (lần đầu Scroll of Blessing lọt vào Summon/Health/Tank, đã sửa).
- **Giáp mục tiêu** (`gArmorHit`, `gNextArmor`): bài đo đánh heo 0 giáp nên Lethality (6 món) và Armor Penetration (5 món) luôn đo ra 0. Giờ tính với giáp của Keeper kế tiếp (`BST` effective, override của pack: 7, 12, 20, 18, 50, 30, 100, 120, 130, 340, 400, 450, 450 theo Act) bằng công thức Lethality Guard + Apothic đã đọc từ jar (NOTES 2026-10-28). Chỉ Melee và Ranged (phép bỏ qua giáp). Warpslice Scabbard 0% → +38,7% (Act VI), Daemonium Sewing Kit 0% → +21%, Knight's Pendant 26,7% → 54,9%. The Needle (penetration của Goety Revelation) vẫn 0, đúng như jar: không chạy trên đòn người chơi. **Chỉ Builder dùng**; tier trang Curios chưa đổi (cần chủ wiki duyệt nếu muốn đưa sang).
- **Brutality**: 188 curio, đều có số đo. Trong Starter build: 30 → 36 món. 109 món bài đo không thấy gì, chủ yếu: hệ Rage (15 món; có số đo `rage_gain/rage_time/max_rage` nhưng repo chưa có công thức Rage từ jar), math charms (10 món, cần Scientific Calculator), các Sin (6), mana/phép (13). Không có món Brutality nào dùng hệ "Relic levels" (đó là mod Relics).
- **Kiểm**: thước đo 4,97/5 (117 build); 3 invariant mới trong `checks/planner_preset.js` (Luck khớp số đo ×1,329 / ×1,123; Warpslice >20% Melee, 0 cho Mage, The Needle 0; dodge 30%+30% → 51%); tier trang Curios không đổi (288, unchanged); `check.sh`: xem commit.
- **Open**: công thức Rage (đọc jar Brutality); đưa hệ số giáp sang tier trang Curios (cần duyệt); trần dodge Brutality (cần `config/attributefix.json`); hồi máu/cứu mạng.

## 2026-11-23 (tiếp 3): giáp của Keeper vào tier trang Curios
- **Ý chủ wiki**: "làm" (đưa hệ số giáp của Keeper sang tier trang Curios).
- **Đã làm** (`gear.js`): `gArm` nhân vào `gCurioScore` và `gCurioGain` (Melee, Ranged; vũ khí không đổi), nên trang Curios, Equipment → Curios và Builder dùng chung một con số; `gBuildVal` một món lại khớp `gCurioScore` (2.642/2.642).
- **Kết quả** (`curio_tiers.json` 288 → 294): Warpslice Scabbard chưa có → Mythic, Daemonium Sewing Kit → Epic, Daemonium Whetstone và Portable Quantum Thingamabob → Uncommon, Microblade Band và Wire Cutters → Common, Stygian Chain Common → Epic. Không món nào khác đổi tier.
- **Trang curio**: dòng "On a typical … build it adds …" thêm câu "Its Lethality and Armor Penetration are counted against {n} armor, the next Keeper's; the test target had none." (vi, ru, pt, es; "Keeper" giữ nguyên theo glossary). Ảnh đã xem: Warpslice Scabbard (1440, en và vi).
- **Kiểm**: invariant mới (Warpslice, Sewing Kit có tier); QA dịch 0 hard; `check.sh`: xem commit.

## 2026-12-09: cập nhật dữ liệu lên pack 6.6.9 (đợt 1: đọc từ jar, kubejs, config và một lượt dump trong game)
- **Ý chủ wiki**: gửi server pack mới (Drive, `config/linggango/changelog.md` ghi 6.6.9; wiki đang ở 6.6.6cf, tức lệch 6.6.7–6.6.9), bảo "cập nhật wiki lên bản mới nhất"; duyệt hướng 2 đợt (đợt 1 không đo lại curio/vũ khí trong game).
- **Pack**: 355 jar, Forge 47.4.20, Java 21; giải nén ở `/home/user/pack/server`, work dir `/home/user/W` (ngoài repo, mất khi container bị thu hồi). Gói là bản "server", không có zip client: không có `client_scripts/lang.js` (tên đổi của pack: dùng lại `renames.json` cũ), không có resource pack (icon mới lấy từ texture trong jar và client jar vanilla).
- **Đã làm** (tất cả chạy lại bằng đúng script có sẵn, không viết luồng mới):
  - Gear: quét bytecode rộng (`gear/wide`) → `gear_table.json` 2.136 → 2.188 món (58 mới: Cataclysm, Remnants Of A Cruel World, Somake…; 61 món quét hụt nhưng vẫn còn trong pack được giữ từ bảng cũ, 6 món `celestial_core:guardian_ocean_*` hết trong pack nên bỏ). Bộ giáp 333 → 343. Mất đồng bộ: các súng Terramity bị quét hụt, nên số của chúng đến từ bản dump trong game (dưới đây).
  - Thuộc tính trong game: server 6.6.9 chạy `dump_gear_all` (2.862 món có modifier) và `dump_gear` (tag của Act) → `gear_runtime.json`. Bỏ 9 món `aces_spell_utils:example_*` (ví dụ của thư viện, không có recipe/loot; chung tên thuộc tính với gtbcs_spell_lib nên làm vỡ luật `KEEP_SHARED`).
  - `gear_fix.json`: bỏ hai mục `merge` đã thừa (`immersive_armors:robe`, `bloodmagic:living`) vì bảng mới đã có bộ nguyên.
  - Phép và hiệu ứng: `lgw_registry` trong game → `game_registry.json` (hiệu ứng 973 → 1.007, phép 314 → 353, Goety focus 211 → 216); chạy lại `spells.py`, `spell_systems.py`, `spell_power.py`, `effects.py`. Phép Fireball đổi thật: sát thương 10/30 → 13,14/45,75, bán kính 3/7 → 3/10 (invariant sửa theo).
  - 38 hiệu ứng mới được đo trong game (`lgw_measure_fx` chỉ cho 38 id đó, 27 có số) và gộp vào `effect_measure.json` cũ (973 hiệu ứng cũ không đo lại); `effect_sources.json` viết lại hoàn toàn (175 hiệu ứng có nguồn).
  - Boss phụ: chạy lại chuỗi `side_bosses`. Ice Hermit (RevelationFix nằm trong jarjar của GoetyRevelation, cần giải ra thư mục jar) và Apollyon nay có trần sát thương một đòn 50 và 35 (đúng changelog 6.6.9: Apollyon 150 → 35). Cataclysm, Goety (Apostle, Vizier, Ender Keeper…): config đã đặt mọi trần ở mức tối đa 1.000.000, `stats.py` coi đó là "không trần" nên cột "Most damage per hit" biến mất cho họ (trước đây 20–50.000). The Obliterator máu 6.750 → 8.250; Redstone Monstrosity sát thương 21 → 25.
  - `entitybalance.json`: 14 boss Armageddon chỉ đổi tốc độ di chuyển (không hiển thị trên trang). `summons.json`: chỉ Elvenite Paladin đổi.
  - Hệ quả của phép bị gỡ: `ars_n_spells` (8 phép) và `goetydelight:malevolent_shrine_focus` hết trong pack → bỏ khỏi `clips/approved.json`; `traveloptics:violent_skreech` hết → bỏ khỏi `noclip.json`. 52 phép mới chưa có clip → `noclip.json` ghi "New in pack 6.6.9: no clip has been recorded for this spell yet." (clip quay bằng game có client, không làm được trong phiên này).
  - Nhỏ: `gear_names.json` thêm `roacw`; 53 icon mới (trong `gear_icons.json`); hai món GeckoLib `traveloptics:*_level_one` vào `NOICON`; màu cho hai trường phép mới `ritual`, `exo` (`SCOL`, màu tự chọn); 6 tên thuộc tính mới (Summon Health, Nature Heal, Additional Critical Damage, Magic Projectile Damage, Elemental Permeability, Spell Damage) dịch vi/ru/pt/es.
- **Kiểm**: `check.js` bản in đủ danh sách invariant: 83 → 0; ảnh đã xem: `#gear` (Act 0–I) và trang Curios, 1440. `check.sh` xanh (exit 0) trên cây làm việc trước commit.
- **Open** (đợt 2 và những thứ chưa làm được, mỗi thứ có lý do):
  1. **Mọi số đo trong game của curio, vũ khí, giáp, bắn thử, chặn đòn, xác suất, điều kiện vẫn là số của 6.6.6cf** (`curio_measure.json`, `gear_measure.json`, `curio_chance.json`, `curio_cond.json`…). Changelog 6.6.9 đổi súng (sát thương ×2,5 cố định, 14 khẩu buff, bắn nhanh hơn), Life Link 50% → 25%, Obsidian armor, Fortify về như 6.6.6: tier và Starter build chưa phản ánh. Cần chạy lại `lgw_measure*` (nhiều giờ, theo lô nhỏ, mỗi lô một server).
  2. 973 hiệu ứng cũ chưa đo lại (Fortify đổi theo changelog).
  3. `gear_gated.json` (khóa gear theo Keeper) chưa dựng lại: tay viết, và thử dựng lại từ `kubejs/.../gated/*.json` ra 210 món lệch (có AE2 do `ae2_gated.json` giữ riêng); chưa rõ nguồn gốc nên để nguyên. `gear_gate.json` cũng vậy. Các món Fluxnetworks, Roacw mới chưa có khóa.
  4. FTB Quests mã hóa (LGQ1): `boss_graph.json` và các chương quest chưa cập nhật (script cần SNBT thường); changelog nói quest đã sửa chữ, bỏ Powah và Biomancy.
  5. `goety.json` (nghi lễ) không chạy lại được: `goety.py` cần `gated_items.json` mà repo không có script nào sinh ra. Goety 2.5.58 → 2.5.60 và Goety Awaken 26.11.1 chưa vào trang nghi lễ.
  6. `gear_fx.json` (hiệu ứng khi đánh/đeo đọc từ bytecode) chưa chạy lại (cần bản đồ SRG → Mojang); `drops.py`, `side_bosses/loot_chance.py`, `curio_recipes.py` chưa chạy lại.
  7. Icon 53 món mới vẽ không có resource pack của pack (không có client zip): có thể khác hình trong game. 13 id không ra icon (ghi trong `NOICON` hai món, còn lại không phải gear).
  8. Cataclysm và Goety có trần sát thương 1.000.000 trong config mod; có thể pack đã chuyển trần sang cơ chế khác (`linggango_tweaks` hay `l2hostility`) mà tôi chưa tìm thấy: trang không còn cột trần cho các boss này.
  9. Trang Changes chưa cập nhật (chờ chủ wiki nói ngày); 3 bản (6.6.7–6.6.9) cần gom thành một ngày hoặc nhiều ngày theo ý chủ wiki.

## 2026-12-09 (tiếp): bỏ Starter build trong Build planner; thêm các phần còn thiếu của đợt 1
- **Ý chủ wiki**: "thêm icon, bỏ hẳn phần recommend build trong builder, và thêm các thứ còn thiếu".
- **Bỏ Starter build** (đúng yêu cầu, đổi giao diện do chủ wiki duyệt): hàng nút "Starter build: Melee … Gambler", `bPreset` và các hằng chỉ nó dùng (`LOOTRX`, `bDraw`, `bCtx`, `bRng`, `RNGRX`). Giữ: hàng "Ring worn" (một tính năng khác), chọn Act, Copy link, Clear, các dòng giá trị kỳ vọng của Gambler. Hệ quả bắt buộc: `checks/planner_preset.js` (thước đo 5 điểm của chính tính năng đã bỏ) và `patches/community_picks.json` (bộ đối chiếu chỉ nó dùng) bị xóa khỏi cây (git giữ lịch sử, đây là hai file duy nhất tôi xóa); `checks/planner_ring.js`, `checks/i18n.js`, `a11y_check.js` bỏ các bước gọi preset (nay bấm `[data-pick]` rồi `[data-add]`). Ảnh đã xem: `#build` 1440 và 375.
- **Icon**: chỉ còn 2 món thiếu icon (`traveloptics:lament_of_the_moon_level_one`, `reckoning_of_the_eternal_hunger_level_one`). Không vẽ: header của geo model ghi "others are NOT allowed to use this model" (T.O Magic 'n Extras), trái quy tắc giấy phép của repo (CLAUDE.md, build/README.md). Lý do ghi trong `NOICON`.
- **Khóa theo Keeper (6.6.7+)**: changelog: "AE2 and all its addons … are never locked now. Classic Locks still locks em" và "Boss locks loosened". Pack có hai bộ tag: `gated/` (mặc định, lỏng) và `gated_classic/` (tùy chọn Classic Locks trên màn hình độ khó). `gear_gated.json` dựng lại từ `gated/` (1.471 → 1.277 món). Trang Mechanics → AE2: câu mở đầu và ghi chú đổi ("từ 6.6.7 không phần nào bị khóa"), bảng "Opens at" nay là bảng Classic Locks dựng từ `gated_classic/` (`ae2_gated.json`, `ae2.json`); 4 bản dịch của 2 câu mới. AE2 15.4.11 → 15.4.12 (đọc từ jar).
- **Goety rituals**: `goety.py` dựng lại được (bảng `gated_items.json` tạm lấy từ `gear_gated.json` mặc định): 710 → 756 nghi lễ. Lỗi bắt được: jar mới tên `GoetyAwaken-26.11.1.jar` (hoa/thường) làm glob `goetyawaken-*.jar` bỏ sót 153 nghi lễ; đã sửa glob.
- **gear_fx.json** chạy lại (bản đồ SRG → Mojang dựng từ `joined.tsrg` của MCPConfig 1.20.1 và `server.txt` của Mojang; không commit): 170 dòng thêm, 34 bớt. `curio_recipes.py` chạy lại: 70 lưới.
- **Chưa làm**: quest (file mã hóa), đo lại trong game (đợt 2), icon theo resource pack, các câu dịch còn thiếu của `names`/`boss`/`st` (status.sh: ~50 tên, 27–39 chuỗi boss, 9–23 chuỗi st mỗi ngôn ngữ; chữ Anh hiện thay cho chỗ thiếu), trang Changes.
- **Sửa thêm khi `check.sh` đỏ** (`check.js` bản in đủ danh sách): (1) Avarice Ring: recipe của pack 6.6.9 có Tau Oil ở hai góc trên, invariant sửa theo. (2) Molten Quiver: 6.6.9 đổi `curio_dedupe.js` (More Artifacts → Confluence) và `moreartifacts/recipes.js` chế `confluence:molten_quiver`; nên Terra Curio Molten Quiver thành curio chế được (`curio_fix.json`), bản More Artifacts bị xóa khỏi danh sách curio và vào danh sách "unobtainable" (sửa tay trong `data.js`, vì danh sách này không có script sinh). (3) `check.sh` từng đỏ vì nháy đơn trong chuỗi của `checks/icons.js` (đã sửa) và vì a11y/i18n dùng nút preset (nay bấm `.bopi` rồi `[data-add]`).
- Molten Quiver (tiếp): slot đặt Accessory (invariant `curios.js` data-curios-13 bắt buộc cho Terra Curio) và bỏ mục `moreartifacts:molten_quiver` khỏi `curio_chance.json` (item đã bị gỡ; Confluence Molten Quiver chưa được đo xác suất). `check.sh` xanh (EXIT 0, invariants 0 broken).

## 2026-12-09: bản dịch còn thiếu, trang Changes, gear_gate, Molten Quiver
- Dịch (vi, ru, pt, es): 51 tên (`names`), 24 `st`, 15 `gear`, 43 `boss`, 1 `relic` (tên riêng/mod giữ nguyên bằng `=`; tên trường phái phép giữ tiếng Anh như các mục cũ). `status.sh` sau build: todo 0 ở mọi domain, trừ 2 mảnh lore của `st` ở vi/es ("the eye to observe you…", "or simply unwilling…"): đó là một đoạn bị xuống dòng, cả đoạn đã có bản dịch trong `vocab`, nên không phải chuỗi thiếu thật.
- Changes: thêm ngày 2026-12-09 (pack 6.6.9: 2243 gear, 763 spell, 1007 effect đọc từ site đã build; khóa 6.6.7+; Molten Quiver; bỏ Starter build) + dịch 4 ngôn ngữ.
- `gear_gate.json`: không dựng lại được từ nguồn (viết tay). Kiểm với recipe 6.6.9 (`rec.json`): 49 mục đều còn item và vật liệu; 36 khớp quy tắc "Act của vật liệu = Act sớm nhất của gear chế từ nó", 13 lệch (4 dungeon_steel 5 vs 6, chorus_cannon 5 vs 6, 8 món có vật liệu dùng ở gear Act 0) — giữ nguyên số tay, vì quy tắc gốc không rõ.
- Molten Quiver xác suất: chạy `lgw_measure_chance` hai lần trên server 6.6.9 cho `confluence:molten_quiver`; cả hai lần "bare tester" cũng ra damage 0 (cả 300 cú vung đều 0), tức là bộ đo cận chiến không đánh trúng heo trên pack này. Đồng thời curio này là cung tên (20% không tốn mũi tên) nên đo cận chiến không đo được nó. Chưa có số xác suất; còn mở.
- Chưa làm được: quest (file mã hóa), icon từ resource pack (cần zip client).
