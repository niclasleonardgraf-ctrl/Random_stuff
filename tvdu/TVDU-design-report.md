# TVDU — Design report for the main session (2026-12-02)

One file: **Part 1** is the report (decisions, code impact, priorities, open questions); **Appendix A** and **Appendix B** are the full design specs it refers to.

# Part 1 — Report

From the design session on branch `claude/funny-shannon-g3bjaf` (cloud session, 2026-12-02), read-only on TVDU master `5d6fd93` (D1–D439, next free D440). **No code was changed and nothing was run in a game.** This report collects everything the user decided in that session, what it amends, what it means for the first mod (D436), and the questions still open. Fold it into `PROGRESS.md` and `docs/DECISIONS.md`.

### What this file holds

| Part | Status | What it holds |
|---|---|---|
| **Part 1** (this report) | Newest | Decisions to record, amendments, priorities, open questions |
| **Appendix A**: Your Supernatural Journey spec | **The user's chosen direction** | The Journey (chapters, Log, Knowledge), hunters who remember you, the Original hybrid's army, world consequences, storylines as the only road to the advanced kinds, choices with ★ |
| **Appendix B**: Long-term goals spec | **Considered** by the user ("can be taken in consideration") | Age and maturity milestones, sire-line tree, pack life, trust with canon characters, 14 choices with ★ |

Where Part 1 and the appendices differ, **Part 1 is newer**. Save the appendices as `docs/design/supernatural-journey-spec.md` and `docs/design/long-term-goals-spec.md` if you want them as separate design docs.

---

### 1. The user's decisions to record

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

Also from the session (direction, not yet decisions): the user wants **hunters who remember you** and the **Original hybrid's army** (Appendix A §2–§3), and **burning houses and districts with real consequences** (spec §4).

---

### 2. The progression map (D450, D451): what to build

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

### 3. What this changes in decided rules and in the code

#### 3.1 D448 (everyone human) touches built code: **first-mod relevant**
- `werewolves/rules/GeneRules.java` (≈ line 73) gives the werewolf gene at first join with `WerewolfConfig.GENE_CHANCE`. Under D448 the gene is no longer handed out at join; it comes from a storyline.
- Without a storyline that grants the gene, **werewolves (and therefore hybrids and Original hybrids) become unreachable in survival**. The werewolf entry storyline is therefore a **blocker for the first mod**, as long as D448 holds.
- Canon says werewolfism is inherited, never caught *(L05 rule 1)*. ★ Recommendation that keeps canon: the storyline **reveals** that the player is of a werewolf bloodline (they learn who their real family was), and only then can the canon trigger (D124, causing a human death) wake it. In-fiction the player always carried it; in-game the storyline decides it. Same pattern later for witch and siphoner bloodlines and Potentials.
- D57/D105/D106/D107 shares and caps: superseded as join-time draws. The caps on siphoners (3) and Potentials (5) can stay as caps on how many players may hold them at once (open question Q5).
- The tests and dev commands that set or test the gene (`WerewolfCommands` `setGene`, werewolf GameTests) need to follow the new source.

#### 3.2 Storylines as the only road (D445) touches built code
- **Hybrids:** the hybrid chain is built (`HybridRules`, `KlausBloodVialItem`, `DoppelgangerBloodVialItem`, `SireBondRules`) and works without a storyline (D69, D97). ★ ST-103: the hybrid storyline opens by itself the moment the canon method starts, so force and theft still count as steps (D442), but nobody becomes a hybrid outside the chapter.
- **Originals:** D438 makes player Originals admin-made in the first mod. ★ ST-105: build **The Way of the Original** for the first mod. That is the survival path blocker #1 of `first-mod-completion-gaps.md` asks for (canon: Esther's re-cast spell, the white oak stake, completion on a witch's blood, *TVD 3x20*).
- **Original hybrid as a player** (in D436 scope, no method yet): Appendix A §5.4 proposes Klaus's own canon route:
  1. a werewolf-bloodline player becomes an Original;
  2. a witch binds the wolf side with a moonstone soaked in their blood *(TO 5x05)*;
  3. the sacrifice at a full moon frees it: a werewolf, a vampire, then the human doppelgänger, with a witch channelling the moon through the moonstone *(TVD 2x19–2x21; L05 §8)*.

#### 3.3 Other amendments
- **D9** (tribrid NPC-only) amended by D449; **D107** (one birthright) is moot under D448, and the tribrid needs a player to hold several kinds' progressions.
- **D43** is untouched: the gates are on storyline steps, not on powers.
- The Appendix A's §1.2 bullet "Hidden birthrights stay hidden" and its ST-104 (tribrid ★ "keep NPC only") are **superseded** by D448 and D449.

---

### 4. Priorities under D436 (finish the first mod first)

#### 4.1 First mod (completes the five kinds)
1. **Everyone starts human (D448)** and **the werewolf bloodline storyline**: without it, werewolves, hybrids and Original hybrids can't be reached in survival.
2. **Your Supernatural Journey**: the rename (D441), the map with previews (D450, D451; draft art now, final art in the polish phase D33), Log, Knowledge, the chapter engine as data.
3. **The roads for the five kinds:** vampire basics, werewolf basics, the hybrid storyline (ST-103), **The Way of the Original** (ST-105), the Original hybrid storyline (§3.2).
4. **Shared basic stories** for humans and every supernatural (D448 overlap): Appendix A §1.6 has drafts.
5. **True-death rules:** chapters kept, strength lost (D446), the Log per WC-105.

#### 4.2 After those, still first-mod scope if the user agrees
- Hunters who remember you (Appendix A §2): a new NPC, but the counter the human side is missing.
- The Original hybrid's army (Appendix A §3; NPC werewolves per AR-101).

#### 4.3 Later (paused by D436)
- Witch, siphoner, heretic and Potential storylines (with the witches and hunters updates).
- Upgraded Original ("the Beast"; Lucien's serum, *TO 3x17, 3x21–3x22*), in 1.2.
- World consequences: fire, ruins, rebuilding, region heat (Appendix A §4).
- **The tribrid storyline (D449), built last.**

#### 4.4 The tribrid road (for later; invention, to design with a lore pass)
Canon has no player method: Hope is born a witch and a werewolf, and her vampire side comes from *Legacies*. One candidate that follows the user's "needs many other progressions first", for the user to approve later:
1. finish the **Witch** path and the **Werewolf** path (both bloodlines revealed and awakened);
2. earn the trust of the Mikaelsons (Hope arrives as an NPC in 1.2);
3. die with **Hope's blood** in your system (canon: her blood makes hybrids, *TO 5x01*) in a ritual that lets the magic survive, as heretics keep theirs *(TVD 6x22, 7x03)*.

---

### 5. Open questions for the user (★ = Claude's recommendation)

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
| — | Still open from Appendix A | WC-104 (burning players' builds; ★ NPC villages only), WC-105 (Log on true death; ★ archive as "Past life"), ST-101…106, JY-101…108, HN-101…107, AR-101…105, WC-101…103: see the spec's choices table |

---

### 6. Hot-file requests (for main)
- `docs/DECISIONS.md`: record D440–D451 (or the final numbers) with the quotes above; mark D54, D57, D104–D107 superseded by D448, D9 amended by D449, and D438 and D69/D97 pending ST-105/ST-103.
- `PROGRESS.md`: add the first-mod items of §4.1; the werewolf bloodline storyline counts as a blocker while D448 holds.
- `docs/design/first-mod-completion-gaps.md`: blocker #1 (Originals) and §5 (player Original hybrid) now have proposed storyline routes; W1 ("gene share") is replaced by Q2.
- `core/src/main/resources/assets/tvdu/lang/en_us.json`: `journal.tvdu.title` → "Your Supernatural Journey" (D441).


---

# Appendix A — Your Supernatural Journey spec


Status: **proposal for the user, the lead designer** (D50). Written 2026-12-02 from master `5d6fd93` (D1–D439), read-only: nothing here was run in a game. It designs three things the user asked for: a **chapter system with storylines** titled **"Your Supernatural Journey"**, **hunters who remember you** (a nemesis system), and **the Original hybrid's army**. Companion to Appendix B (age milestones, lines and packs, trust with canon characters), which this spec uses. **Later decisions in Part 1 of this file (D448–D451: everyone spawns human, the tribrid as a late storyline, the progression map, story previews) supersede this spec where they differ.** Every open point is a **USER TO DECIDE** with a ★ recommendation, collected in §8.

### How to read this
- **[Dn]**: a binding decision in `docs/DECISIONS.md`. **[Canon]** claims cite episodes and trace to the lore bible (L01 = `01-tvd-storyline-s1-s4.md`, L04 = `04-vampires.md`, L05 = `05-werewolves-hybrids-tribrids.md`, L10 = `10-places-families-chronology.md`). **[Adaptation]**: a gameplay invention, the user's call.
- IDs: **JY-1xx** the Journey, **HN-1xx** hunters, **AR-1xx** the army.

---

### 0. The user's three rules for all of this (to record as D440–D442)

Stated by the user on 2026-12-02 (verbatim: *"It's still Minecraft do we can't change anything beating Ender dragon and stuff doesn't intervene. The storylines and log books and stuff should have the title "your supernatural journey". And you should still be free to do anything. Meaning killing and attacking whoever you want so you could be at war with every character etc. without doing a specific storyline"*):

| Proposed | Rule |
|---|---|
| **D440** | **Vanilla Minecraft stays untouched.** The Ender Dragon, the Nether, the End, vanilla advancements, villager trading and every other vanilla goal work exactly as in vanilla. The Journey never requires, blocks, changes or rewards vanilla progress, and vanilla progress never unlocks Journey content. Both run side by side. |
| **D441** | **The title is "Your Supernatural Journey".** The storylines, the quest log and the log book carry this title. The K screen (today titled "Journal", lang key `journal.tvdu.title`) becomes **Your Supernatural Journey**. |
| **D442** | **Total freedom; storylines never restrict.** Any player may attack and kill anyone (canon characters, NPCs, players) at any time, with or without a storyline, and may be at war with every character at once. No storyline ever refuses, prevents or punishes an attack because of a quest. The world reacts (trust, hunters, rumours), and the Journey records it and offers chapters that follow from it. Being everyone's enemy is a valid journey. |

What still applies (these are physics and server rules, not storyline rules): canon methods for canon-unique deaths [D4] (only white oak truly kills an Original, [D72]); vanilla PvP and spawn protection on other players [D87]; canon NPCs return after their delay [D56]; no griefing tools against players' builds [D433].

---

### 1. Your Supernatural Journey (the chapter system)

#### 1.1 What the player sees
One screen on **K** [D117], titled **Your Supernatural Journey**, with three parts:

| Part | What it holds |
|---|---|
| **Chapters** | The storylines: chapters with their steps, open and done; living tasks (§1.5) |
| **Log** | What happened to you, in the order it happened: entries written in a diary voice *(adaptation)*, e.g. *"Night 12. A body by the mill, drained. They're calling it an animal attack."* |
| **Knowledge** | The existing Journal pages: your state, powers, keys, lore and hints [D116] |

The log is **private**: no other player sees it [D45]. Nothing in it names another player's species unless the player learned it through an in-world cue.

#### 1.2 How chapters flow
- Each player has a **journey per path**: Human, Vampire, Werewolf, Hybrid, Original, Original hybrid. A chapter is a short story of 2–5 steps. Finishing a chapter unlocks the next ones; chapters can branch.
- **Discovering things opens chapters.** Seeing a feeding, finding a drained body, tasting vervain, a first full moon, meeting Klaus: each can open a chapter on its own, whether or not the player was following anything.
- **Changing species** closes the open chapters of the old path as *Unfinished* (kept in the Log) and opens Chapter 1 of the new path. Chapters about people (Klaus, Elena, a hunter) carry over.
- **Everyone starts human** [D448]: there are no hidden birthrights. Bloodlines (werewolf, witch, siphoner) are revealed by storylines, never assigned at join.
- **Nothing is required** [D55, D442]. Ignoring every chapter is a valid way to play.

#### 1.3 Freedom in practice (D442)
Chapters **react** to violence instead of preventing it:

| What the player does | What the Journey does |
|---|---|
| Kills the character who gave the chapter | The chapter pauses with a Log entry ("Klaus is dead, for now") and continues when they return [D56], with their trust crashed (Appendix B C, LT-114). Or it branches into a darker version **[JY-104]** |
| Kills the target of someone else's chapter | That chapter adapts ("Someone got to him first") |
| Attacks Klaus | Open: Klaus's chapters turn hostile; his sired hybrids are already driven at attackers by the built sire-bond code (`SireBondRules`) |
| Wars with every canon character | The **outlaw line** opens (§1.6): chapters about surviving as everyone's enemy |
| Kills many villagers | Hunters swear revenge (§2); the Log records the names |

There are no messages like "you can't do that during a quest". The only refusals are the existing physical ones (a contest lost, a threshold, a canon method missing), and they never mention a quest.

#### 1.4 Two kinds of content

| Kind | What it is | Why |
|---|---|---|
| **Written chapters** | Hand-written, canon-grounded stories in data files | The structure and the big moments; new chapters in every update [D58] |
| **Living tasks** | Generated from what is happening in the world: a hunter after you (§2), a hybrid who broke away (§3), a witness who saw you feed, a pack member truly dead, Elena hiding from you | They never run out. This is what carries hundreds of hours |

#### 1.5 Rewards
From D55: skills, allies, favours, trust (Appendix B C), Knowledge pages, sometimes a rare item. **No vanilla rewards** (no vanilla XP, diamonds or enchantments, D440), **no stat boosts** [D25], **no currency** [D122].

#### 1.6 First chapters for the first mod (proposal, all [Adaptation] built on canon)
Only things that exist in the code or are decided are used, so this fits D436.

| Path | Chapter | Steps (each opens when the last is done, or by discovery) | Canon / built |
|---|---|---|---|
| Human | **Something in the woods** | Find a body (a corpse) or witness a feeding · learn the town's story ("animal attack") · find vervain | *TVD 1x01–1x04*; corpses (`CorpseRules`), vervain patches [D141] |
| Human | **Behind closed doors** | Make a home (a bed and doors) · learn that some guests must be invited | Invitation rule [D79, D437] |
| Human | **The stranger** | A vampire offers you blood or takes yours · choose: keep away, ask to be turned, or fight | Turning [D21–D23] |
| Vampire | **Transition** | Wake · drink human blood before the day ends | Built (M2d) |
| Vampire | **The sun** | Survive a day · find the hedge witch · earn a daylight ring | Built [D122] |
| Vampire | **The hunger** | Feed and stop before the death line · go a week without a kill · or don't, and the ripper line opens | D423 gauge; Appendix B A4 |
| Vampire | **Blood of my blood** | Turn someone; see them on your line page | Lineage [D72, D74] |
| Werewolf | **The curse** | It wakes · the first full moon (chains, cellar, or run) · survive the change | Built (M3b) [D124, D125, D134] |
| Werewolf | **The pack** | Find another wolf · found or join a pack · run together on a full moon | `PackRules` [D70] |
| Werewolf | **Klaus** | Klaus finds you · his offer (become a hybrid) · accept, refuse, or fight | Hybrid chain [D69, D97] |
| Hybrid | **Gratitude** | Feel the bond near Klaus · change until it stops hurting · break free | Built (`SireBondRules`) |
| Original / Original hybrid | **A thousand years** | Your line page · the white oak threat · protect your line | Line death [D72]; player Originals are admin-made [D438] |
| Original hybrid | **The first of my kind** | Make your first hybrid → §3 | §3 |
| Anyone | **Outlaw** (opens on violence) | Marked by a hunter (§2) · enemy of Klaus · nobody's friend · survive a month | §2; trust |

#### 1.7 Choices for the Journey
- **[JY-101] How much of what's next is visible?** ★ *Only the next step, plus locked titles of the chapters it leads to* · *Only the next step* · *The whole tree*
- **[JY-102] Can a chapter fail?** ★ *Yes, and failure branches* (a victim dies because you were too slow → a chapter about that) · *Never; steps wait forever*
- **[JY-103] A main storyline?** (the pending M3f-122) ★ *Not in the first mod; ask with drafts later* · *Plan one now*
- **[JY-104] When the chapter's character is killed:** ★ *Pause until they return, trust crashed* · *Branch into a darker version* · *Both: pause, then a darker version*
- **[JY-105] Hints in the world?** ★ *None; the Journey and the Log only* · *A subtle cue near a chapter's place* · *Markers*
- **[JY-106] The Log's voice:** ★ *Short diary entries in the first person* · *Plain facts*
- **[JY-107] Playing chapters together** (M3f-116): ★ *Together or alone* · *Alone only*
- **[JY-108] Notices when a chapter opens:** ★ *A quiet line and a page-turn sound* · *A toast in the corner* · *Silent; check the Journey*

---

### 2. Hunters who remember you (the nemesis system)

#### 2.1 Canon basis
The Founders' Council secretly hunts vampires with vervain, the compass, wooden bullets and fire *(TVD 1x04–1x22; L01)*; in 1864 it ran the vampire roundup with Honoria Fell's vervain elixir, the compass and muzzles *(TVD 1x13; L01, L10)*. Hunters come and go through the series: Logan Fell *(1x05)*, Pastor Young *(4x01)*, Connor Jordan *(4x02)*, Vaughn *(4x13)* *(L10)*. Hunters here are ordinary humans driven by grief and revenge [Adaptation]; the Five are separate (M3d).

#### 2.2 How a hunter is born [Adaptation]
- Villagers get a **name and a household** (the people who share a home). When a player kills or turns a villager, **a relative or a witness may swear revenge** (chance in config; higher when they saw it happen). The Log records it the moment it happens, if the player could know: *"Her brother saw. He knows my face."*
- A hunter is a **named villager-based NPC** with its own saved memory, and hunts one player.

#### 2.3 What a hunter remembers (saved per hunter)
Name and household · the player they hunt · why (the victim's name, the place, the night) · what they have learned about that player from in-world cues only (burned in the sun → a vampire; changed on the full moon → a wolf; never from data the player hides, D45) · gear · scars (they survived you) · how many times you have met · where you were last seen.

#### 2.4 They learn from losing (the core)
After every encounter the hunter adapts **one counter** to how they lost. They use only items that exist (vervain, wolfsbane flasks, stakes and splinters, fire, vanilla crossbows):

| You beat them by | Next time they |
|---|---|
| Compulsion | Come on vervain (compulsion fails, as for any vervained human) |
| Blurring away | Ambush where you feed or sleep instead of chasing |
| Fighting at night | Come at noon, if they know the sun hurts you |
| Your strength up close | Keep their distance with a crossbow and stakes |
| A werewolf's change | Come between moons, with wolfsbane |
| Your pack or your hybrids | Bring others: a few armed villagers (the roundup, *TVD 1x13*) |

#### 2.5 How an encounter goes
They find you near where you were last seen, never by tracking your position across the map. They speak before they strike (*"Remember the mill?"*), spoken lines like the Klaus stand-in's (`NpcSpeech`). A hunter shouting "Vampire!" is an in-world cue that nearby players may hear, which is allowed by D45. They hunt the player, never the player's buildings [D433]. **[HN-104]** sets whether they enter homes.

#### 2.6 How it ends
- **Kill them**: their household may produce the next avenger, so violence breeds more violence (capped, §2.7).
- **Compel them to forget**: it works only while they're off vervain, and the Log notes they might remember one day.
- **Turn them**: now you have a vengeful progeny on your line page.
- **Make peace** (a deed for their family, Appendix B C) **[HN-105]**.
- **They kill you**: a true death if the method is canon [D21].

Every ending becomes a Log entry and closes the living task *"Marked by <name>"*.

#### 2.7 Limits
At most a few active hunters per player (config) **[HN-101]**; none in protected areas [D87]; none on Peaceful difficulty; they don't follow into the Nether or the End **[HN-106]**.

#### 2.8 Choices for hunters
- **[HN-101] Active hunters per player:** ★ *3* · *1* · *5*
- **[HN-102] Who swears revenge:** ★ *A relative or a witness, by chance (more if they saw it)* · *Relatives only* · *Every kill*
- **[HN-103] How much they learn:** ★ *One counter per encounter, as in §2.4* · *Only gear grows* · *Everything at once after the first meeting*
- **[HN-104] Homes:** ★ *They wait outside a player's home, at the door, at dawn* · *They come in*
- **[HN-105] Making peace:** ★ *Possible through a deed* · *Never: only death or forgetting ends it*
- **[HN-106] Other dimensions:** ★ *They stay in the Overworld* · *They follow*
- **[HN-107] Logout bodies** [D111]: ★ *Hunters ignore them* · *A hunter who finds yours may stake it*

---

### 3. The Original hybrid's army (Klaus as a player)

#### 3.1 Canon basis
Klaus turns werewolves into hybrids. On ordinary blood they bleed from the eyes, turn rabid and die *(TVD 3x02; L05 §9.2)*; only the doppelgänger's blood completes them *(L05 §9.1)*. His hybrids obey out of gratitude for ending the full-moon pain *(TVD 3x06, 3x12; L05 §9.5)*. The bond breaks by changing until it stops hurting *(TVD 3x12, 3x19, 4x07)*. Hybrids are "werewolves first" and need an alpha; without one they challenge each other *(TVD 4x08; L05 §10.10)*. The failed hybrid, the doppelgänger blood vial, the sire bond (protect Klaus, stand down near Elena) and bond breaking are **already built** (`HybridRules`, `DoppelgangerBloodVialItem`, `SireBondRules`).

#### 3.2 Who joins the army
- **Player werewolves** turned by the player Original hybrid's blood and completed on doppelgänger blood [D4, D69]. They are bound by the existing sire bond.
- **NPC hybrids** turned from NPC werewolves. **There are no NPC werewolves on master yet** (the pack camps of D142 are world content paused by D436). **[AR-101]** decides whether a minimal source of NPC werewolves counts as completing the Original hybrid kind.

#### 3.3 Orders [Adaptation]
For NPC hybrids, given by a gesture and a short order screen (like compulsion's, D59): **follow · guard this place · guard this person · hunt** (a named player or NPC, within vanilla PvP rules [D87]) **· stand down · go free**. Built bond behaviour stays: they protect their sire and stand down near the doppelgänger.

#### 3.4 Keeping an army together [Adaptation, canon-grounded]
- **Each hybrid costs a doppelgänger blood vial.** Elena's blood is rationed [D101], so her safety and her trust (Appendix B C2) become the army's lifeline. That makes Elena a strategic target for everyone else.
- **The alpha rule** **[AR-103]**: hybrids left without their sire nearby for long grow restless and fight each other for rank *(TVD 4x08)*.
- **The bond can break** *(TVD 3x12, 4x03: Hayley talked Tyler through it)*: another player can **teach your hybrids to break free** by leading them through the changes **[AR-104]**. A freed hybrid answers to no one, and may join a pack or turn on you. Stealing an army becomes an SMP story.
- **Line death** [D72]: if the Original hybrid is truly killed with white oak, every hybrid of the line dies after the warning.

#### 3.5 Counters
White oak on the sire (the whole army dies) · hunters who come in numbers (§2.4) · wolfsbane · cutting off the doppelgänger blood · freeing the hybrids.

#### 3.6 Journey chapters
**The first of my kind** (make a hybrid; see a failure) → **An army** (five loyal hybrids) → **Loyalty** (a hybrid breaks free; get them back or let them go) → **The Alpha** (hold the army through a challenge).

#### 3.7 Choices for the army
- **[AR-101] NPC werewolves in the first mod:** ★ *A few lone NPC werewolves in the wild, as the minimal source to complete the Original hybrid kind (no camps)* · *Player hybrids only until the pack camps come* · *Pack camps now (needs an exception to D436)*
- **[AR-102] Army size:** ★ *Up to 8 NPC hybrids (config)* · *4* · *16*
- **[AR-103] Restless without their sire:** ★ *Yes: after a long absence they challenge each other* · *No*
- **[AR-104] Others can free your hybrids:** ★ *Yes, by leading them through changes* · *Only the hybrid itself, slowly* · *No*
- **[AR-105] Orders on player hybrids:** ★ *Only the built pull (protect, stand down); no orders that move a player* · *Players obey "follow" and "guard" too*

---

### 4. World consequences: memory, damage, time

The user asked for real consequences, including burning down houses and districts, and asked what happens after a respawn (*"if you die you just respawn and then? The city still is burned down? … will it rebuild will they keep hunting you if yes till when?"*). Answers so far, to record:

| Proposed | Rule |
|---|---|
| **D443** | **Mystic Falls and New Orleans always rebuild after damage, because they are unique** (the user: *"Mystix falls and New Orleans get rebuilt cos there unique"*). Every player must still be able to find and use them [D65]. Applies when those sites are built (paused by D436). |
| **D444** (pending WC-105) | **What a true death resets** (§4.3): the user proposed *"Log gets reset on true death … unless you are a human"*; Claude recommends archiving it as a "Past life" instead of deleting it. |

#### 4.1 One model for every consequence
So that the mod doesn't grow a separate rule for each act, every consequence is one of three things:

| Part | Question it answers | Uses |
|---|---|---|
| **Memory** | Who knows what you did? | Witnesses, rumours, hunters (§2), NPC trust (Appendix B C), region heat (§4.6) |
| **Damage** | What is broken in the world? | Burned houses and districts, dead villagers, an emptied village |
| **Time** | How does it heal or fade? | Rebuilding (§4.4), heat sinking, a hunter's trail going cold (§4.5) |

Fire, killings, hunters and rumours are not separate systems; each writes to Memory and Damage, and Time works on both.

#### 4.2 Consequences belong to the person, not the body

| What happens | The world's reaction |
|---|---|
| A **human** dies | Normal Minecraft respawn: the same person. Everything continues (Log, chapters, hunters, heat). Dying is never a free way to wipe your crimes. |
| A supernatural's **death that is not a true death** | The same person; everything continues. |
| A supernatural's **true death** (respawn as human, D21) | **The world believes you're dead**: Memory is cleared for you (§4.3). **Damage stays**: what you burned is still burned. A new life in a world that still carries the old one's scars. |

#### 4.3 What a true death resets (supernaturals only)

| | On a true death |
|---|---|
| **Log** | ★ Archived as a closed, read-only **"Past life"** chapter; a new Log starts **[WC-105]** |
| **Chapters** | **Stay unlocked, with their progress** [D446]. You keep access, but you are human and weak again: chapters for another species wait until you are that species again, and hard steps wait until you are strong enough (§5) |
| **Knowledge pages** | Kept: a player can't be made to forget what they know |
| **Hunters' grudges, rumours, NPC trust, region heat tied to you** | Cleared: "He's dead. It's over." |
| **Age, maturity, power** | As decided: lost [D21]; Casual keeps half [D110] |
| **Burned buildings, dead villagers, scars** | Stay; they heal only with Time (§4.4) |

#### 4.4 Fire, ruins and rebuilding
1. **The fire.** Houses and districts burn; villagers in them die. Each victim gets a name in the Log, and survivors flee to the nearest village carrying the rumour. Fire kills vampires too *(TVD 1x14; L04)*, so burning a town as a vampire is a gamble.
2. **Ruins (first days).** Ash and burned houses stay; the village is empty or afraid, invites no one in and offers no trades.
3. **Rebuilding [WC-101].** Survivors return and rebuild house by house from a memory of what stood there (the village's layout is recorded when it generates), with scaffolding you can watch go up.
4. **The dead stay dead.** New families move in later; the village is never quite the same. A burned field or a memorial may remain.
5. **Unique sites** (Mystic Falls, New Orleans) **always rebuild** [D443]. Places that are canon ruins already (Fell's Church, whose ruins still stand in the present, *TVD 1x09–1x14*) stay ruins.

#### 4.5 When does a hunter stop?
A grudge ends only by:
- **The hunter's death.** Their household may send one more avenger, but the chain is capped **[WC-102]**.
- **Your true death** (§4.3).
- **Peace** through a deed (HN-105).
- **Forgetting by compulsion**, while they're off vervain.
- **A cold trail [WC-103]**: stay out of their region long enough and the grudge goes cold. It's **not forgotten**: come back, be seen, and it can wake again.

#### 4.6 Region heat (a wanted level)
Each region keeps a fear level built from killings, fire and witnesses. High heat brings vervain in the water [D78], locked doors, no invitations and more hunters. It **sinks slowly** unless fed, so a player can come back from a dark period.

#### 4.7 Other players' builds [WC-104]
D433 forbids griefing tools against other players' builds. Burning NPC villages and districts fits; burning player houses would be griefing on most servers, so it is the user's call.

#### 4.8 Fit with D436
Decide the hunters' end rules (§4.5) now, since the hunters need them; build fire, ruins, rebuilding and region heat after the first mod. The true-death resets (§4.3) can come with the Journey, since true death already exists.

---

### 5. Becoming stronger: storylines, strength and species

The user, 2026-12-02 (verbatim): *"Only through ur storylines you can become rlly stronger like becoming an original, enhanced or upgraded original, hybrid, heretic or tribrid. Otherwise you can't rlly do that. So when you die as Supernatural you have access to the unlocked storylines yes but you lost ur levels you and days (ages). But In order to do these further storylines you need to be strong enough so if you were like doing storylines for long time you became very strong then you died you probably can't continue on ur storylines cos you are too weak. Also some storylines are simply not accessible while being human. Some only work form werewovoles or vampires or witches. Ofc being hybrid it gives you access to werewolf and vampire and heretics get witch and vampire etc."*

| Proposed | Rule |
|---|---|
| **D445** | **The advanced kinds are reached only through storylines**: Original (in TVDU the "Alaric-like" Enhanced Original, D71), Upgraded Original, hybrid, Original hybrid, heretic (and tribrid, see ST-104). Each storyline is built from the kind's canon method [D4]. The basic kinds stay open without a storyline: anyone can be turned into a vampire, a werewolf gene can wake, a witch bloodline can awaken. |
| **D446** | **A true death keeps your storylines but not your strength.** Unlocked chapters and their progress stay; age, maturity, experience and power are lost as decided [D21, D110]. Hard steps need strength, so a strong player who dies usually can't continue until they have grown strong again. |
| **D447** | **Storylines belong to species.** Some chapters are only for humans, some only for vampires, werewolves or witches. A crossed kind gets the chapters of each kind it is made of (§5.3). |

#### 5.1 Amends, conflicts and what this solves
- **Solves** the first mod's blocker #1 (`first-mod-completion-gaps.md`: "Originals have no survival path"): the storyline **is** the survival path.
- **Amends D438** (player Originals admin-made in the first mod) → **[ST-105]**.
- **Amends D69/D97** (hybrid bloods "by any in-world means", hybrid-making from day one). The built hybrid chain works today without a storyline → **[ST-103]** keeps both rules true: the storyline opens by itself when the canon method starts, so force and theft still count as steps (D442), but nobody becomes a hybrid outside the chapter.
- **Amends D9** (tribrids NPC-only): the user decided the tribrid is reachable as one of the very last storylines, later, not a priority [D449]. Canon gives no player method (Hope is born one; her vampire side is *Legacies*), so the route is an invention to design later (Part 1 §4.4).
- **Fits D43** (no unlock ladder for powers): gates here belong to storyline steps, not to powers.

#### 5.2 How "strong enough" works **[ST-101]**
★ Mostly **the challenge itself is the gate**, not a number: a step asks you to win a contest against an old vampire, hold your own when Klaus tests you, or survive a full moon in the wild. A weak player can try, and usually loses. This matches the power model and contests [D26, D83], and refusals explain themselves without numbers [D84]. Only where canon implies it does a step also name a plain requirement ("only a wolf who has changed many times could survive this").

#### 5.3 Which chapters each kind can play

| Kind | Chapters it can play |
|---|---|
| Human | Human (later also Hunter) |
| Vampire | Vampire |
| Werewolf | Werewolf |
| Witch | Witch (with the witches update) |
| Hybrid | Vampire + Werewolf + Hybrid |
| Original (Enhanced) | Vampire + Original |
| Original hybrid | Vampire + Werewolf + Hybrid + Original |
| Upgraded Original | Vampire + Original + Upgraded (1.2) |
| Heretic | Vampire + Witch + Heretic (with the witches update) |
| Tribrid | Vampire + Werewolf + Witch + Tribrid (D449, later) |

Human-only chapters are closed while you are supernatural; after a true death you are human again and they open again.

#### 5.4 The transformation storylines (canon methods, D4)

| Kind | Canon method the chapters follow | Built? | When |
|---|---|---|---|
| **Hybrid** | A triggered werewolf dies with Klaus's blood in their system and completes on the human doppelgänger's blood; on any other blood they bleed from the eyes and die *(TVD 3x01–3x05; L05 §9.1–9.2)* | Yes (`HybridRules`) | First mod |
| **Original** (Enhanced, Alaric) | Esther's re-cast spell (Elena's blood in the bowl); killed with the white oak stake; completed on a witch's blood *(TVD 3x20; L04)* | No; D71/D438 | First mod per ST-105 |
| **Original hybrid** (proposal, Klaus's own path) | A player **carrying the werewolf gene** becomes an Original through the spell. The wolf side is bound by a witch with a moonstone soaked in their blood *(TO 5x05)*. It is freed by the sacrifice at a full moon: a werewolf, a vampire, then the human doppelgänger, with a witch channelling the moon through the moonstone *(TVD 2x19–2x21; L05 §8)*. The player then changes, weak during the change *(TVD 2x21)* | No; this replaces the open "canon method" item for player Original hybrids (`first-mod-completion-gaps.md` §5) | First mod (D436 scope) |
| **Heretic** | A siphoner dies with vampire blood and completes the transition *(TVD 6x18, 6x22, 7x03)* | No | Witches update |
| **Upgraded Original** | A vampire drinks Lucien's serum and dies *(TO 3x17, 3x21–3x22)* | No | 1.2 |
| **Tribrid** | Canon: by birth only (Hope). TVDU: one of the last, hardest storylines, needing the witch and werewolf paths first [D449]; route invented later (Part 1 §4.4) | No | Last |

The Original hybrid storyline is a good endgame: it needs a hidden werewolf birthright, a long Original chapter, a witch, the moonstone, the doppelgänger and three sacrifices at a full moon. Other players can stop it during the change, which is the canon weak point *(TVD 2x19, 2x21)*.

#### 5.5 After a true death **[ST-102]**
You keep the chapters and their progress [D446]. A transformation you had finished (you were an Original, then truly died) is not undone in the record, but you are human now. ★ To become that kind again you **repeat only its final steps** (the ritual itself) once you are strong enough and the right species again; the earlier steps stay done. World caps still apply (player Originals are capped per world [D81]).

#### 5.6 Choices
- **[ST-101] How strength gates a step:** ★ *The challenge itself, a plain requirement only where canon implies one* · *A minimum age or maturity on every hard step* · *Both on every step*
- **[ST-102] Becoming a kind again after a true death:** ★ *Repeat only the final steps* · *Repeat the whole storyline* · *Never again in that world*
- **[ST-103] Hybrids and the storyline (D69/D97):** ★ *The storyline opens by itself when the canon method starts; force and theft count as steps* · *Klaus's blood can only be had inside the storyline*
- **[ST-104] Tribrids:** decided by the user: a late, very hard storyline [D449]; the route is designed later.
- **[ST-105] Originals in the first mod (D438: admin-made):** ★ *Build the Original storyline for the first mod; it is the survival path blocker #1 needs* · *Keep admin-made until the witches update*
- **[ST-106] Players turned by a player sire** (a player Original hybrid's army, §3): ★ *Being turned opens the hybrid storyline at its "Sired" chapter* · *Only the NPC Klaus's storyline makes hybrids*

---

### 6. Fit with D436 (finish the first mod first)

| Part | First mod | Later |
|---|---|---|
| D441 title, the Journey screen, Log, Knowledge | ✔ (the Journal exists; first-join blocker #6 in `first-mod-completion-gaps.md`) | |
| Chapter engine and the §1.6 chapters | ✔ (they make every becoming path discoverable without commands) | Chapters with new NPCs and places (M3f) |
| Living tasks from systems that exist (witness, line, pack, bond) | ✔ | |
| Transformation storylines (§5): hybrid, Original, Original hybrid | ✔ (they are the survival paths for three of the five kinds) | Heretic, Upgraded Original |
| Hunters (§2) | User's call: a new NPC, but it is the counter that the human side of the five kinds is missing | |
| The army (§3) | ✔ for player hybrids and orders; NPC hybrids per AR-101 | Pack camps |

---

### 7. Claude decides (engineering, D50)
Shown for transparency; the user can still object.
- **Chapters are data** (JSON in the mod's data folder, like vanilla advancements but in TVDU's own system, D440): steps, triggers, conditions (path, species, birthright woken), rewards, unlocks. Writing a chapter is content work, not code.
- **Triggers** come from events that already exist: `FeedTargetEvent`, `VampireActEvent`, `WerewolfActEvent`, `ChangeRewardEvent`, `TrueFaceEvent`, `LineDeathEvent`, witness events, items obtained, places reached, moon phases. The engine lives in core; species mods only post events (no cross-imports).
- **Progress and the Log** are saved per player on the server; only the owner's own entries are sent to their client (no client-side secrets).
- **Hunters**: saved data per hunter; only the hunted player's near area is searched; strict caps per player and per server; no block breaking.
- **Army**: saved data per hybrid; orders validated server-side (range, line of sight, rate limits); performance budget per army.
- GameTests for: a chapter opening by discovery, species change closing a path, a killed character pausing a chapter, hunter birth and adaptation, the army's orders, bond breaking by another player, and line death taking the army.

---

### 8. All choices (★ = recommendation)

| ID | Question | ★ |
|---|---|---|
| JY-101 | Visibility of what's next | Next step + locked titles of what it leads to |
| JY-102 | Can chapters fail | Yes, failure branches |
| JY-103 | Main storyline | Not in the first mod; drafts later |
| JY-104 | Chapter's character killed | Pause until they return, trust crashed |
| JY-105 | Hints in the world | None |
| JY-106 | Log voice | First-person diary |
| JY-107 | Together | Together or alone |
| JY-108 | Chapter notices | Quiet line + page-turn sound |
| HN-101 | Active hunters per player | 3 |
| HN-102 | Who swears revenge | Relative or witness, by chance |
| HN-103 | Learning | One counter per encounter |
| HN-104 | Homes | Wait outside at dawn |
| HN-105 | Peace | Possible through a deed |
| HN-106 | Dimensions | Overworld only |
| HN-107 | Logout bodies | Ignored |
| AR-101 | NPC werewolves now | A few lone NPC werewolves |
| AR-102 | Army size | 8 |
| AR-103 | Restless without sire | Yes |
| AR-104 | Others can free them | Yes, through changes |
| AR-105 | Orders on player hybrids | Built pull only |
| WC-101 | Ordinary villages rebuild in | About a week (· a few days · never) |
| WC-102 | Avengers after a hunter dies | At most 2 generations (· 1 · no limit) |
| WC-103 | A hunter's trail goes cold | After about 2 real weeks away; not forgotten (· never · after a fixed time, then forgotten) |
| WC-104 | Burning other players' builds | NPC villages only; vanilla fire as the server allows (· a server setting, off by default · always) |
| WC-105 | The Log on a true death | Archived as a "Past life" (· deleted, the user's first idea) |
| ST-101 | How strength gates a step | The challenge itself; a plain requirement only where canon implies one |
| ST-102 | Becoming a kind again after a true death | Repeat only the final steps |
| ST-103 | Hybrids and the storyline (D69/D97) | The storyline opens when the canon method starts |
| ST-104 | Tribrids (D9) | Decided: late storyline [D449] |
| ST-105 | Originals in the first mod (D438) | Build the Original storyline now |
| ST-106 | Players turned by a player sire | Opens the hybrid storyline at "Sired" |


---

# Appendix B — Long-term goals spec (considered)


Status: **proposal for the user, the lead designer** (D50). Written 2026-12-02 from master `5d6fd93` (D1–D439), read-only: nothing here was run in a game. The user picked three ideas from a brainstorm for "a game people play for hundreds of hours": **(2) the long climb of age and maturity, (4) bloodlines, packs and families, (5) trust with canon characters**. This spec turns them into designs that respect the binding decisions. Every open point is a **USER TO DECIDE [LT-1xx]** with a ★ recommendation, collected in §5.

### How to read this
- **[Dn]**: a binding decision in `docs/DECISIONS.md`. Nothing here re-opens one.
- **[Canon]** claims cite episodes and trace to the lore bible: **L04** = `docs/lore/04-vampires.md`, **L05** = `docs/lore/05-werewolves-hybrids-tribrids.md`, **L01** = `docs/lore/01-tvd-storyline-s1-s4.md`. [T] = transcript-verified in the lore file, [wiki] = wiki only.
- **[Adaptation]**: a gameplay invention. Each one is the user's call.
- **Fits D436?** Each part says whether it can go into the first mod (it completes or deepens one of the five kinds that already exist) or waits until after the first mod (a new system, new NPCs or world content, all paused by D436).

---

### 0. Summary

Players stay for hundreds of hours when there is always a next goal they care about, and when reaching it changes how they are seen by other people. TVDU already has the raw material: vampires age one year per Minecraft day online [D42], wolves mature with every change [D136], sire lines exist with a lineage page [D72, D74], packs have alphas and challenge duels [D70], and Klaus, Elena and the hedge witch already live in the world. What is missing is **making that growth visible, named and social**.

| System | One line | Fits D436? |
|---|---|---|
| **A. The long climb** | Named milestones along the age and maturity curves you already have, each with a Journal page and a moment; the few canon learned skills at their ages; a control track (Stefan's path vs the ripper's) | Milestones and the hybrid bond goal: **now**. Learned skills: with M3f-130. Control track: **user's call** |
| **B. Bloodlines, packs and families** | Your sire line as a family tree you grow and protect; packs with canon rank, turning together, a merge ritual and lake funerals; later, player families with a crest, a home and an oath | Line tree and pack life: **now**. Player families: **after the first mod** |
| **C. Trust with canon characters** | Each canon NPC remembers how each player treated them; trust opens better terms, help and teachers, and betrayal makes enemies | Klaus, Elena and the hedge witch: **now**. The full roster and teachers: **with M3f** |

#### Rules this spec keeps
1. **No unlock ladder and no stat jumps** [D43, D136]. Milestones are names, Journal pages, moments and the few canon learned skills. Strength keeps coming only from the power model [D26].
2. **No vanilla boosts** [D25]: nothing here grants a potion effect or a flat stat bonus.
3. **No currency** [D122]: trust and favours are earned by deeds and items, never bought.
4. **Secrecy** [D45]: nothing here shows anyone's species to others. Line pages and pack pages are private to their members; trust shows only to the player concerned.
5. **Growth counts only online** [D114]; harmful timers keep running offline, as decided.
6. **Realism first** [D433]; refusals and standings are put into words, never numbers [D84].

#### What already exists (from the code on master)

| Piece | Where | What it already does |
|---|---|---|
| Age tier names | `VampirePowerModel.tier()` | Newborn < 5 years, Young < 20, Mature < 145, Old < 500, Ancient 500+ (names only, D43) |
| Lineage | `core/api/lineage/Lineage.java`, `SirelineData`, `LineDeathRules` | Who made whom, line death after an Original's white-oak death [D72] |
| Line page | `VampireBook` (sire node) | The sire view of status, never positions [D74] |
| Packs | `werewolves/data/PackData`, `rules/PackRules` | Alpha, members in joining order, founding day, gesture to found or join, challenge duels with a grace period |
| Hybrid sire bond | `hybrids/rules/SireBondRules` | Protect Klaus, stand down near Elena, lines at ¼, ½ and ¾ of the way to breaking the bond (`BOND_BREAK_CHANGES`) |
| Klaus stand-in | `hybrids/entity/KlausStandIn` | Talks in chat lines (`NpcSpeech`), sells rationed vials for items [D101, D122, D132] |
| Elena, hedge witch | `hybrids/entity/Doppelganger`, `vampires/entity/HedgeWitch` | The doppelgänger's blood [D96]; daylight rings for the lapis ring plus vervain [D122] |
| Journal | `core/client/journal/*`, a book per species | Pages unlock as you live or witness events [D116] |

---

### A. The long climb

#### A1. Why it works for hundreds of hours
One vampire year per Minecraft day online [D42] means **three years per hour of play**. The curve already in the code turns into these play times:

| Age | Online play time | Canon anchor |
|---|---|---|
| 5 years (Young) | ~1.7 h | — |
| 20 years (Mature) | ~7 h | — |
| 100 years (a century) | ~33 h | — |
| 145 years (Old) | ~48 h | The code's existing cut |
| 350 years | ~117 h | Lexi, "350 years old": "I'm older and that means stronger" *(TVD 1x08; L04 §4.1)* [T] |
| 500 years (Ancient) | ~167 h | Rose, 500: "I'm older than you and stronger" *(TVD 2x08, 2x09; L04 §4.1)* [T] |
| 900 years | ~300 h | Sage, 900 years old *(TVD 3x17; L04 §4.4)* [T, per report] |

So the existing curve already spans the hundreds of hours. Players don't feel it yet because nothing marks the way.

#### A2. Milestones [Adaptation]
At each milestone (list: **[LT-101]**):
- **A Journal page for the era** [D116]: what this age means in canon terms ("You are older now than Lexi was when she said older means stronger"), what changed on the curve, in words only [D84], and a hint toward the next milestone, so the Journal stays one step ahead.
- **A short moment**: a private, diegetic cue when the milestone is crossed (a heartbeat-quiet beat, the senses sharpening for a second). It's private, so it never reveals the species to anyone nearby [D45].
- **Canon learned skills at their ages** (A3), and nothing else; what a milestone gives: **[LT-102]**.
- **Comparison with canon vampires** on the page ("about Stefan's age", "older than Rose") gives a feeling of standing without numbers.

**Werewolves.** Maturity grows with every completed change [D136] and the change shortens from ~2–3 minutes to ~10 seconds [D125]. Milestones: the first change; the first change that no longer reaches a feral takeover; the first change completed in under a minute; full maturity; running at full speed (~120 km/h, D129). Each gets a Journal page in the werewolf book.

**Hybrids.** The bond-breaking count already exists (`BOND_BREAK_CHANGES`, canon: Bill teaches it, Tyler turns about 100 times, *TVD 3x12, 3x19, 4x07; L01 rule 22* [count: wiki]). Make it a **visible long goal**: a Journal page that names the goal ("Change until it no longer hurts. Then there is nothing left to be grateful for.") and shows progress in words at the existing ¼, ½ and ¾ lines. Breaking free is a milestone with its own moment. This is one of the strongest canon long-term goals in the mod and it is already built; it only needs to be visible.

**Originals and Original hybrids.** They start at ~1000 effective years (code: RO4.5), so their climb is their **line** (§B1), not their age.

#### A3. Learned skills at their ages (concrete proposal for M3f-130)
Canon treats these as learned skills, easier on weaker or sleeping minds and stronger with age *(L04 §4.4)* [wiki]. D43 allows age gates only for such skills.

| Skill | Canon | Proposed gate **[LT-103]** |
|---|---|---|
| Dream entry | Damon in Stefan's sleeping head *(TVD 1x04)*, controlling Rose's dying dream *(TVD 2x12)*; Katherine *(TVD 2x04)*; Sage *(TVD 3x17)* [T] | 145 years |
| Memory read by touch | Sage, 900, reads Rebekah's memories *(TVD 3x17)* [T, per report]; Roman *(TO 5x06)* | 350 years |
| Waking illusion | Rebekah traps Damon in a waking daydream *(TVD 3x18)* [T] | 500 years |

Needs M3f-130's answer; with D436 these wait unless the user counts them as "missing parts of the vampire kind".

#### A4. Control: Stefan's path and the ripper's [Adaptation, canon-grounded] **[LT-104]**
Bloodlust that can briefly take over already exists [D41] (`RageRules`). Canon shows control as something **learned and taught**, separate from strength:
- Stefan lives on animal blood to keep control *(TVD 1x06)* [T], teaches Caroline to hunt animals *(TVD 2x03)* [T], and tries small daily doses of human blood to build tolerance *(TVD 2x05)*.
- Klaus teaches Cami to listen to the heartbeat: "It will tell you when to stop" *(TO 3x11; L04)*.
- A ripper feeds until he blacks out and tears victims apart, then feels remorse *(TVD 3x01; L04 §3.4)*.

**Proposal:** a hidden **control** track. Feeding that stops before the victim's death line (the D423 gauge already shows that line), living on animal blood, and resisting a takeover raise control. Savage kills while feeding lower it. Control only changes **how often and how hard bloodlust takes over** (D41). It never changes strength (D26). At the bottom sits the ripper: takeovers come more often and a kill in a takeover is savage. That gives two real long-term identities, the Stefan who mastered it and the ripper, both canon. Journal pages describe where the player stands, in words.

#### A5. True death and the climb **[LT-105]**
True death resets age (respawn as human [D21]; Casual keeps half [D110]). That loss is what makes a 300-hour vampire precious. Proposal: the milestones reached stay in the Journal as a **"before" page** (a record of how far the last life got), while all power is lost as decided.

---

### B. Bloodlines, packs and families

#### B1. The sire line as a family you grow and protect [vampires, hybrids; fits D436]
**Canon:** every vampire descends from an Original *(TVD 3x18–3x21; L04 §9)*; if the Original is killed, the whole line dies within about an hour *(TVD 3x18)* [T]. Marcel: "Every vampire that's ever been sired is an extension of you and your family" *(TO 2x02)* [T]. Kol's line "must stretch to the moon by now" *(TVD 4x12)* [T]. Klaus calls Lucien "my first sired" *(TO 3x05)* [T]; Marcel calls Klaus "my mentor, my savior, my sire" *(TVD 4x20)* [T].

**Proposal** (builds on `Lineage` and the D74 line page):
- **A tree view**: the line page grows into a tree of generations: your sire above, your progeny below, their progeny below them, back up to the Original at the root (an NPC such as the Klaus stand-in, or a player Original). It shows status only, never positions [D74].
- **Line milestones**: your first sired, your third generation, a line of ten living vampires, the oldest living member of your line. Each gets a Journal page.
- **Protect the root.** Line death [D72] already makes the root Original everyone's weak point. The tree shows the root's status (alive, daggered, desiccated, truly dead) to every member. On an SMP this becomes a natural group goal: a whole line guarding one player Original, and other lines hunting for white oak.
- **The sire as teacher** **[LT-106]**: canon sires teach their progeny (Stefan and Caroline, Klaus and Cami, above). Proposal: a progeny who feeds near their sire gains control (A4) faster. Control only; no stat effect.
- **Vampire sire bonds** stay with M3f-128 (canon: "one in a million", *TVD 4x08*).

#### B2. Packs as a way of life [werewolves, hybrids; fits D436]
`PackData` and `PackRules` already give a pack an alpha, members and challenge duels [D70]. Canon gives packs much more (*L05 §10.9–10.10*, all [T]):

| Canon | Proposal |
|---|---|
| **How someone becomes alpha**: by blood (Hayley, last of the Labonair line, *TO 2x08*); by stepping up when the alpha falls (Jackson, *TO 2x20*); by force, kept only by being the strongest (*TO 2x16*) | Today: duels. Add **stepping up**: if the alpha is truly dead or gone for long, the oldest member may claim the lead (the code already tracks `alphaSeen`). **Blood claim**: a player who is distant kin of a canon pack bloodline [D104] has standing to challenge from their first day |
| **The challenge and the submission**: Tyler grips Kim's heart and orders her to submit or die; she kneels, and the other hybrids kneel one by one *(TVD 4x08)* | **[LT-108]**: a won duel ends with the winner's choice: let the loser submit (kneel; they stay in the pack) or finish them. Each other member present kneels in turn: a pack moment |
| **Pecking order**: Crescents spar outside the cabins only to settle rank below the alpha *(TO 1x17)* | Friendly sparring settles an order below the alpha, shown on the pack page (words: "second", "new blood") |
| **Turning together**: Ray Sutton's pack gathers in one place for the full moon *(TVD 3x01)*; "you don't go through it alone" *(TVD 4x03; TO 2x16)* | **[LT-107]**: changing near your pack on a full moon eases feral takeovers [D67], the way chains and wolfsbane already do. That makes the full moon every 8 nights [D68] a pack ritual |
| **Merging packs**: each alpha pours grain into a bowl, cuts a palm and bleeds into it, renounces alpha status and kneels; the alphas sign a Pledge of Fealty *(TO 2x13)* | **[LT-109]**: a canon merge ritual for two player packs, and the way to the Unification [D70], the pack's capstone (with its truth rite, *TO 2x11*) |
| **Lake funerals** for fallen alphas *(TO 2x14, 3x10)* | A pack funeral: a fallen member's body sent out on water. The pack page keeps a memorial line. That's social glue, not a mechanic |
| **Protection**: the pack guards its own *(TO 1x07, 2x15, 2x21)*; Jules's pack hunts for Mason *(TVD 2x11–2x14)* | The pack page shows each member's status (alive, downed, truly dead) like the D74 line page, so a pack knows when one of its own is in trouble |

#### B3. Player families [Adaptation; after the first mod] **[LT-110]**
Canon is built around families: the Salvatores, the Mikaelsons and their vow "Always and Forever" *(TO 1x01, episode title)*, and the founding families *(TVD 1x04)*. A player-made family is the one social structure that can hold players of **every** species together, which suits a world where species are secret [D45].
- **Founding**: two or more players swear an oath at a shared home. A family has a name, a crest (a banner pattern) and a family home whose threshold invitations are shared by all members [D79].
- **Family records**: a Journal book of the family, with members, generations of sired kin, homes and deeds. A family that lasts long enough in one town can become one of its **founding families** (ties to the Founders' Council, M3d).
- **Secrecy**: belonging to a family says nothing about species; members still learn each other's nature only from in-world cues.
- It's a new system, so under D436 it waits until after the first mod.

---

### C. Trust with canon characters

#### C1. How trust works [Adaptation]
- Each canon character keeps a **standing with each player**. The person is shared by the whole server (M3a-103 ★), and the standing is personal.
- **Raised by deeds** [D122]: bringing what they need, protecting them or those they care about, keeping their secrets, doing the favours they ask (D55, M3f-113).
- **Lowered by harm**: attacking them, harming people they protect, stealing from them, and acts they **witness** (the witness events already exist).
- **Shown in words, never numbers** **[LT-111]** [D84]: on the player's own Journal page for that person ("Klaus finds you useful", "Elena is afraid of you") and in how the NPC speaks to them (`NpcSpeech` already has lines spoken only to the listener).
- **Memory across returns** **[LT-114]**: canon NPCs who are killed come back [D56]. Proposal: they remember who killed them.
- **Decay** **[LT-112]**: ★ none; standing changes only by deeds, and betrayals fade only slowly.

#### C2. The first three relationships [fits D436: the NPCs exist]

| Character | Low standing | High standing | Canon anchor |
|---|---|---|---|
| **Klaus** (stand-in) | Strictest ration; refuses to trade; a hostile encounter after a betrayal (M3f-109) | Looser ration of his blood [D101, D132]; may agree to make a willing werewolf his hybrid (D69 allows "any in-world means"); for his sired hybrids the bond's protect order already exists | He rations his blood [D101]; his hybrids' loyalty is gratitude *(TVD 3x12; L05 §9.5)* |
| **Elena** (doppelgänger) | Hides, runs, calls for help | Gives her blood willingly instead of it being taken (adaptation) | Her blood completes hybrids [D69, D96] |
| **Hedge witch** | Refuses rings; may undo a ring she made if you turn on her (M3c-119 ★) | Spells rings faster, or for a lower item price | Casters can undo rings *(TVD 2x03)* |

These three already sit on the first-vampire and hybrid paths (Elena → Klaus → Klaus's blood), so trust gives those paths more than one way through: by force, theft, or earning it.

#### C3. Teachers [with the M3f roster] **[LT-113]**
Canon characters who taught: Stefan (control on animal blood, *TVD 2x03*), Klaus (feeding by the heartbeat, *TO 3x11*), Lexi (teaching Stefan to feel, *TVD 2x15* flashback), Damon and Sage (dreams, *TVD 1x04, 2x12, 3x17*), Hayley (talking a wolf through the change, *TVD 4x03*), Mary Dumas (pack rites, *TO 2x13*). Proposal: high trust with a teacher opens their lesson: control (A4), a learned skill (A3), or a pack rite (B2).

---

### D. What fits the first mod (D436)

| Part | Now (deepens an existing kind) | After the first mod |
|---|---|---|
| A2 milestones and Journal pages (vampire, werewolf, hybrid) | ✔ | |
| A2 hybrid bond-breaking as a visible goal | ✔ (already built, only shown) | |
| A3 learned skills | | ✔ with M3f-130 |
| A4 control track | User's call: it touches only the existing bloodlust [D41] | |
| A5 "before" page after a true death | ✔ | |
| B1 line tree, line milestones, root status | ✔ | |
| B1 sire as teacher | ✔ if A4 is now | |
| B2 stepping up, submission, sparring order, turning together, member status | ✔ | |
| B2 merge ritual and Unification [D70] | ✔ (D70 is a decided werewolf feature) | |
| B2 lake funerals | | ✔ (presentation) |
| B3 player families | | ✔ |
| C1 trust engine + C2 Klaus, Elena, hedge witch | ✔ | |
| C3 teachers | | ✔ with the M3f roster |

---

### 5. Design choices for the user

★ marks the recommendation; the user can always pick none of these and describe their own design [D50]. "Blocks" says what cannot be built before the answer.

| ID | Question | Options (★ first) | Blocks |
|---|---|---|---|
| **LT-101** | Which ages are milestones? | ★ **Canon anchors**: 1 day, 5, 20, 100, 145, 350, 500, 900 years · *The five existing tier names only* · *Every 100 years* | A2 |
| **LT-102** | What does a milestone give? | ★ **A Journal page, a short private moment, and the learned skills at their gates** · *A Journal page only* · *Also a title shown on the player's own Journal cover* | A2 |
| **LT-103** | Ages for the learned skills (M3f-130) | ★ **Dreams 145, memory by touch 350, waking illusion 500** · *All three at 500* · *No age: a teacher only* | A3 |
| **LT-104** | A control track (Stefan's path vs the ripper's)? | ★ **Yes: practice changes how often bloodlust takes over; the ripper is the bottom** · *Control grows with age only* · *Leave it out* | A4, B1 teacher |
| **LT-105** | What survives a true death? | ★ **A "before" page in the Journal; all power lost as decided** · *Nothing* | A5 |
| **LT-106** | Does a sire teach their progeny? | ★ **Feeding near your sire builds control faster** · *No: the tree is information only* | B1 |
| **LT-107** | Does turning near your pack help? | ★ **Yes: it eases feral takeovers, like chains and wolfsbane** · *Social only* | B2 |
| **LT-108** | What happens after a won pack duel? | ★ **The winner chooses: submission (kneel, stay) or the kill** · *The loser simply yields* | B2 |
| **LT-109** | How do two packs merge? | ★ **The canon ritual: grain and blood in a bowl, renounce, kneel (TO 2x13)** · *A simple gesture between alphas* | B2 |
| **LT-110** | Player families: when? | ★ **After the first mod** · *Now* · *Never* | B3 |
| **LT-111** | How is trust shown? | ★ **In words on the player's own Journal page and in the NPC's tone** · *A visible bar* · *Hidden entirely* | C1 |
| **LT-112** | Does trust decay? | ★ **No: deeds only; betrayals fade slowly** · *It decays while you are away* | C1 |
| **LT-113** | Teachers and age gates | ★ **A teacher's lesson and the age gate are both needed** · *A teacher lowers the age gate* · *Age only, no teachers* | C3, A3 |
| **LT-114** | Does a returning NPC remember its killer? | ★ **Yes: trust crashes and stays low across returns** · *The slate is wiped on return* | C1 |

#### Claude decides (engineering, D50)
Shown for transparency; the user can still object.
- Trust is stored server-side per NPC identity and player (saved data in the species mod that owns the NPC; a core API only when a second mod needs it, as in §12 of the game design). It is sent only to the player concerned (no client-side secrets).
- Milestones are computed from the existing age curve and maturity data; no new saved counters except "milestones reached" and the control track.
- The line tree reads `Lineage`/`SirelineData`; the pack page reads `PackData`. No species mod imports another's classes.
- Every rule gets GameTests (milestone crossing, line tree with a dead root, duel submission, merge ritual, trust raise/drop/return), and the Journal pages are seen live.
