# Report for the main session: progression, storylines and "Your Supernatural Journey"

From the design session on branch `claude/funny-shannon-g3bjaf` (cloud session, 2026-12-02), read-only on TVDU master `5d6fd93` (D1–D439, next free D440). **No code was changed and nothing was run in a game.** This report collects everything the user decided in that session, what it amends, what it means for the first mod (D436), and the questions still open. It sits in `docs/handoff/` per `docs/handoff/README.md`; fold it into `PROGRESS.md` and `docs/DECISIONS.md`, then delete it.

## Files that come with this report (copy into TVDU)

| File | Status | What it holds |
|---|---|---|
| `docs/design/supernatural-journey-spec.md` | **The user's chosen direction** | The Journey (chapters, Log, Knowledge), hunters who remember you, the Original hybrid's army, world consequences, storylines as the only road to the advanced kinds, 37 choices with ★ |
| `docs/design/long-term-goals-spec.md` | **Considered** by the user ("can be taken in consideration") | Age and maturity milestones, sire-line tree, pack life, trust with canon characters, 14 choices with ★ |
| This report | — | Decisions to record, amendments, priorities, open questions |

Where this report and the journey spec differ, **this report is newer** (it adds D448–D451 below).

---

## 1. The user's decisions to record

The numbers are proposals; main assigns the final ones. Each quote is the user's verbatim message.

| Proposed | Decision | The user's words |
|---|---|---|
| **D440** | **Vanilla Minecraft stays untouched.** The Ender Dragon, Nether, End, vanilla advancements and trading work exactly as in vanilla; the Journey never requires, blocks, changes or rewards vanilla progress, and vanilla progress never unlocks Journey content. | "It's still Minecraft do we can't change anything beating Ender dragon and stuff doesn't intervene." |
| **D441** | **The title is "Your Supernatural Journey"** for the storylines, the quest log and the log book. The K screen (today `journal.tvdu.title` = "Journal") is renamed. | "The storylines and log books and stuff should have the title "your supernatural journey"." |
| **D442** | **Total freedom.** Anyone may attack and kill anyone (canon characters, NPCs, players) at any time, with or without a storyline, and be at war with every character. Storylines never refuse or punish an attack; the world reacts (trust, hunters, rumours) and the Journey records it. Physics and server rules still apply: canon methods [D4], vanilla PvP and spawn protection [D87], NPC return [D56]. | "you should still be free to do anything. Meaning killing and attacking whoever you want so you could be at war with every character etc. without doing a specific storyline" |
| **D443** | **Mystic Falls and New Orleans always rebuild after damage**, because they are unique. Ordinary villages rebuild over time (WC-101); canon ruins (Fell's Church) stay ruins. | "Ok so Mystix falls and New Orleans get rebuilt cos there unique." |
| **D444** | **A true death resets the Log, except for humans** (a human's death is a normal respawn of the same person). Claude recommends archiving the old Log as a read-only "Past life" instead of deleting it: **WC-105, still open**. | "Log gets reset on true death right? Unless you are a human is that good otherwise you suggest" |
| **D445** | **The advanced kinds are reached only through storylines:** Enhanced Original (the "Alaric-like" Original of D71), Upgraded Original, hybrid, Original hybrid, heretic and tribrid. Each storyline follows the kind's canon method [D4] where canon has one. | "Only through ur storylines you can become rlly stronger like becoming an original, enhanced or upgraded original, hybrid, heretic or tribrid. Otherwise you can't rlly do that." |
| **D446** | **A true death keeps your storylines but not your strength.** Unlocked chapters and their progress stay; age, maturity, experience and power are lost as decided [D21, D110]. Hard steps need strength, so a strong player who dies usually can't continue until they have grown strong again. | "when you die as Supernatural you have access to the unlocked storylines yes but you lost ur levels you and days (ages). But In order to do these further storylines you need to be strong enough …" |
| **D447** | **Storylines belong to species.** Some are human-only; some only for vampires, werewolves or witches. A crossed kind gets the storylines of each kind it is made of (hybrid: werewolf + vampire; heretic: witch + vampire; and so on). | "some storylines are simply not accessible while being human. Some only work form werewovoles or vampires or witches. Ofc being hybrid it gives you access to werewolf and vampire and heretics get witch and vampire etc." |
| **D448** | **Everyone spawns human; no hidden birthrights.** There is no random gene or bloodline at first join. Every species is reached through progression and storylines. Each species has its own progression tree of storylines; the trees overlap for basic tasks humans can do and basic TVD things every supernatural can do. **Supersedes D54, D57, D104–D107; changes what "carrier" means in D124** (§3.1). | "we said one is born with genes either human, witch, siphoner or werewolf curse that can be unlocked. Well I think we have to change that every player spawns as human and through progressions and storylines you can get to the point of becoming a specific specie each one having their own progression tree with storylines that overlap ofc for basic tasks that also humans can do or just basic tvd things every supernatural can do." |
| **D449** | **The tribrid is reachable by players as one of the very last storylines:** very hard, needs real dedication, and needs many other progressions completed first. **Later, not a priority now**; built as one long storyline progression, like the roads to the Original, Enhanced Original and Upgraded Original. **Amends D9** (tribrid NPC-only, Legacies excluded) and D107. Canon gives no player method (Hope is born one), so the route is an invention (§4.4). | "there should be a storyline one of the absolut last ones to become a tribrid tho it's really hard and needs real dedication to the game. It's a later progression system so no priority for now it can be built later with one long storylines progression as for others like becoming an original, enhance original or upgraded original." |
| **D450** | **The progression is a map.** The whole progression system with its storylines is shown as a real map-like system with a high-quality overview and good-looking presentation, built so the player wants to move on and complete more tasks and stories to unlock more (§2). | "The full progression system with the storylines in there should be a real map like system with a high quality overview and nice looking systems so it's rlly making the player Wanne move on complete more takes and stories to unlock more." |
| **D451** | **Every story has a quick preview** of roughly what it's about and what it may unlock: a hint at which direction it leads (e.g. toward a daylight ring), or that it opens a whole new named path (e.g. **"The Way of the Original"**, which eventually leads to becoming an Original). Players have to find out which stories lead to the storyline that offers the species they want (the tribrid, hybrids, …). | "for each story there should be quick preview of roughly what it's about and what it may unlock giving a hint in which direction it helps going. Like one storyline may unlock another where you can get a daylight ring. Or another one may unlock a full new path for example named: the way of the original. Which eventually leads to becoming an original. Players will have to find out stories where to get to a specific storyline …" |

Also from the session (direction, not yet decisions): the user wants **hunters who remember you** and the **Original hybrid's army** (journey spec §2–§3), and **burning houses and districts with real consequences** (spec §4).

---

## 2. The progression map (D450, D451): what to build

**Where:** inside Your Supernatural Journey (K, D117), as its main view. Next to it: **Log** (the player's story, private) and **Knowledge** (today's Journal pages).

**Look:** a hand-drawn, old-fashioned map on parchment, which fits D99's timeless setting. Original art only (CLAUDE.md rules).
- **Human ground** in the middle: where everyone starts (D448), with the shared basic stories every player and every supernatural can do.
- **Territories** around it: Vampire, Werewolf, Witch (and Hunter later).
- **Crossings where territories meet:** Hybrid between Werewolf and Vampire, Heretic between Witch and Vampire, the Original roads leading out of Vampire.
- **The Tribrid** at the far summit, reachable only after several territories (D449).
- **Named paths are roads** ("The Way of the Original"); **storylines are landmarks** along them.

**Each storyline on the map has:**
- A state: done · open · seen but locked · undiscovered (under fog).
- A badge for which kinds can play it (D447).
- A **preview card** (D451) on hover or click:
  - a one- or two-sentence teaser
  - **"May lead toward:"** direction hints ("a daylight ring", "The Way of the Original", "something older than the vampires")
  - what it needs, in words: kind, plus earlier stories (unknown ones as "???"), plus strength ("You are not yet strong enough", never numbers, D84)
  - what it rewards, in words

**Discovery:**
- Fog of war hides most of the map. Finishing a story reveals its neighbours as silhouettes with a one-line hint; in-world discoveries (a feeding seen, a body found, Klaus met) reveal stories on their own.
- Previews point a direction without giving the route away (D451: "players will have to find out").

**Feel (D408, D450):** pan and zoom, ink spreading across the parchment when a story unlocks, a page-turn sound, a quiet line when a story opens, no pop-ups during play. Per territory, "chapters found" can be shown for completionists (★ only for discovered stories, so the total stays a mystery).

**Engineering (Claude decides, D50):**
- Stories and paths are data files: nodes, edges, previews, requirements, rewards, map position and art key.
- Progress is saved server-side per player; each client receives only its own discovered part of the map (no client-side secrets).

---

## 3. What this changes in decided rules and in the code

### 3.1 D448 (everyone human) touches built code: **first-mod relevant**
- `werewolves/rules/GeneRules.java` (≈ line 73) gives the werewolf gene at first join with `WerewolfConfig.GENE_CHANCE`. Under D448 the gene is no longer handed out at join; it comes from a storyline.
- Without a storyline that grants the gene, **werewolves (and therefore hybrids and Original hybrids) become unreachable in survival**. The werewolf entry storyline is therefore a **blocker for the first mod**, as long as D448 holds.
- Canon says werewolfism is inherited, never caught *(L05 rule 1)*. ★ Recommendation that keeps canon: the storyline **reveals** that the player is of a werewolf bloodline (they learn who their real family was), and only then can the canon trigger (D124, causing a human death) wake it. In-fiction the player always carried it; in-game the storyline decides it. Same pattern later for witch and siphoner bloodlines and Potentials.
- D57/D105/D106/D107 shares and caps: superseded as join-time draws. The caps on siphoners (3) and Potentials (5) can stay as caps on how many players may hold them at once (open question Q5).
- The tests and dev commands that set or test the gene (`WerewolfCommands` `setGene`, werewolf GameTests) need to follow the new source.

### 3.2 Storylines as the only road (D445) touches built code
- **Hybrids:** the hybrid chain is built (`HybridRules`, `KlausBloodVialItem`, `DoppelgangerBloodVialItem`, `SireBondRules`) and works without a storyline (D69, D97). ★ ST-103: the hybrid storyline opens by itself the moment the canon method starts, so force and theft still count as steps (D442), but nobody becomes a hybrid outside the chapter.
- **Originals:** D438 makes player Originals admin-made in the first mod. ★ ST-105: build **The Way of the Original** for the first mod. That is the survival path blocker #1 of `first-mod-completion-gaps.md` asks for (canon: Esther's re-cast spell, the white oak stake, completion on a witch's blood, *TVD 3x20*).
- **Original hybrid as a player** (in D436 scope, no method yet): the journey spec §5.4 proposes Klaus's own canon route:
  1. a werewolf-bloodline player becomes an Original;
  2. a witch binds the wolf side with a moonstone soaked in their blood *(TO 5x05)*;
  3. the sacrifice at a full moon frees it: a werewolf, a vampire, then the human doppelgänger, with a witch channelling the moon through the moonstone *(TVD 2x19–2x21; L05 §8)*.

### 3.3 Other amendments
- **D9** (tribrid NPC-only) amended by D449; **D107** (one birthright) is moot under D448, and the tribrid needs a player to hold several kinds' progressions.
- **D43** is untouched: the gates are on storyline steps, not on powers.
- The journey spec's §1.2 bullet "Hidden birthrights stay hidden" and its ST-104 (tribrid ★ "keep NPC only") are **superseded** by D448 and D449.

---

## 4. Priorities under D436 (finish the first mod first)

### 4.1 First mod (completes the five kinds)
1. **Everyone starts human (D448)** and **the werewolf bloodline storyline**: without it, werewolves, hybrids and Original hybrids can't be reached in survival.
2. **Your Supernatural Journey**: the rename (D441), the map with previews (D450, D451; draft art now, final art in the polish phase D33), Log, Knowledge, the chapter engine as data.
3. **The roads for the five kinds:** vampire basics, werewolf basics, the hybrid storyline (ST-103), **The Way of the Original** (ST-105), the Original hybrid storyline (§3.2).
4. **Shared basic stories** for humans and every supernatural (D448 overlap): the journey spec §1.6 has drafts.
5. **True-death rules:** chapters kept, strength lost (D446), the Log per WC-105.

### 4.2 After those, still first-mod scope if the user agrees
- Hunters who remember you (journey spec §2): a new NPC, but the counter the human side is missing.
- The Original hybrid's army (journey spec §3; NPC werewolves per AR-101).

### 4.3 Later (paused by D436)
- Witch, siphoner, heretic and Potential storylines (with the witches and hunters updates).
- Upgraded Original ("the Beast"; Lucien's serum, *TO 3x17, 3x21–3x22*), in 1.2.
- World consequences: fire, ruins, rebuilding, region heat (journey spec §4).
- **The tribrid storyline (D449), built last.**

### 4.4 The tribrid road (for later; invention, to design with a lore pass)
Canon has no player method: Hope is born a witch and a werewolf, and her vampire side comes from *Legacies*. One candidate that follows the user's "needs many other progressions first", for the user to approve later:
1. finish the **Witch** path and the **Werewolf** path (both bloodlines revealed and awakened);
2. earn the trust of the Mikaelsons (Hope arrives as an NPC in 1.2);
3. die with **Hope's blood** in your system (canon: her blood makes hybrids, *TO 5x01*) in a ritual that lets the magic survive, as heretics keep theirs *(TVD 6x22, 7x03)*.

---

## 5. Open questions for the user (★ = Claude's recommendation)

| # | Question | Options |
|---|---|---|
| Q1 | Is a vampire still made by any vampire, without a storyline? | ★ **Yes**: turning stays open (D21–D23, the core of SMP) and turning opens the Vampire territory · *Only through a storyline* |
| Q2 | How does a player get the werewolf gene? | ★ **A storyline reveals their bloodline; the canon trigger (D124) then wakes it** · *A storyline grants it by ritual* |
| Q3 | Same for witch and siphoner bloodlines? | ★ **Yes, same pattern** (with the witches update) |
| Q4 | Can one player hold several bloodlines? (The tribrid needs witch + werewolf.) | ★ **Yes, through storylines** · *One at a time* |
| Q5 | Keep the caps of 3 siphoners and 5 Potentials at once? | ★ **Yes, as caps on holders** · *No caps* |
| Q6 | Path names | ★ **"The Way of the Original" (the user's), "The Way of the Beast" (Upgraded Original; TO's own name for it), "The Hybrid's Road", "The Heretic's Road", "The Last Bloodline" (tribrid)** · *the user names them* |
| Q7 | How much of the map is visible? | ★ **Done and open stories, plus neighbours as silhouettes with a hint; the rest under fog** · *The whole map, locked* · *Only what's done and open* |
| Q8 | Count of chapters per territory | ★ **Only discovered ones counted** · *Full totals* · *No counts* |
| Q9 | The tribrid road (§4.4) | ★ **Approve the direction now; design it with a lore pass when its turn comes** · *Another route* |
| — | Still open from the journey spec | WC-104 (burning players' builds; ★ NPC villages only), WC-105 (Log on true death; ★ archive as "Past life"), ST-101…106, JY-101…108, HN-101…107, AR-101…105, WC-101…103: see the spec's choices table |

---

## 6. Hot-file requests (for main)
- `docs/DECISIONS.md`: record D440–D451 (or the final numbers) with the quotes above; mark D54, D57, D104–D107 superseded by D448, D9 amended by D449, and D438 and D69/D97 pending ST-105/ST-103.
- `PROGRESS.md`: add the first-mod items of §4.1; the werewolf bloodline storyline counts as a blocker while D448 holds.
- `docs/design/first-mod-completion-gaps.md`: blocker #1 (Originals) and §5 (player Original hybrid) now have proposed storyline routes; W1 ("gene share") is replaced by Q2.
- `core/src/main/resources/assets/tvdu/lang/en_us.json`: `journal.tvdu.title` → "Your Supernatural Journey" (D441).
