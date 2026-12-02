# TVDU — Your Supernatural Journey, hunters who remember you, and Klaus's hybrid army (proposal)

Status: **proposal for the user, the lead designer** (D50). Written 2026-12-02 from master `5d6fd93` (D1–D439), read-only: nothing here was run in a game. It designs three things the user asked for: a **chapter system with storylines** titled **"Your Supernatural Journey"**, **hunters who remember you** (a nemesis system), and **the Original hybrid's army**. Companion to `long-term-goals-spec.md` (age milestones, lines and packs, trust with canon characters), which this spec uses. **Later decisions in `docs/handoff/claude-funny-shannon-g3bjaf.md` (D448–D451: everyone spawns human, the tribrid as a late storyline, the progression map, story previews) supersede this spec where they differ.** Every open point is a **USER TO DECIDE** with a ★ recommendation, collected in §8.

## How to read this
- **[Dn]**: a binding decision in `docs/DECISIONS.md`. **[Canon]** claims cite episodes and trace to the lore bible (L01 = `01-tvd-storyline-s1-s4.md`, L04 = `04-vampires.md`, L05 = `05-werewolves-hybrids-tribrids.md`, L10 = `10-places-families-chronology.md`). **[Adaptation]**: a gameplay invention, the user's call.
- IDs: **JY-1xx** the Journey, **HN-1xx** hunters, **AR-1xx** the army.

---

## 0. The user's three rules for all of this (to record as D440–D442)

Stated by the user on 2026-12-02 (verbatim: *"It's still Minecraft do we can't change anything beating Ender dragon and stuff doesn't intervene. The storylines and log books and stuff should have the title "your supernatural journey". And you should still be free to do anything. Meaning killing and attacking whoever you want so you could be at war with every character etc. without doing a specific storyline"*):

| Proposed | Rule |
|---|---|
| **D440** | **Vanilla Minecraft stays untouched.** The Ender Dragon, the Nether, the End, vanilla advancements, villager trading and every other vanilla goal work exactly as in vanilla. The Journey never requires, blocks, changes or rewards vanilla progress, and vanilla progress never unlocks Journey content. Both run side by side. |
| **D441** | **The title is "Your Supernatural Journey".** The storylines, the quest log and the log book carry this title. The K screen (today titled "Journal", lang key `journal.tvdu.title`) becomes **Your Supernatural Journey**. |
| **D442** | **Total freedom; storylines never restrict.** Any player may attack and kill anyone (canon characters, NPCs, players) at any time, with or without a storyline, and may be at war with every character at once. No storyline ever refuses, prevents or punishes an attack because of a quest. The world reacts (trust, hunters, rumours), and the Journey records it and offers chapters that follow from it. Being everyone's enemy is a valid journey. |

What still applies (these are physics and server rules, not storyline rules): canon methods for canon-unique deaths [D4] (only white oak truly kills an Original, [D72]); vanilla PvP and spawn protection on other players [D87]; canon NPCs return after their delay [D56]; no griefing tools against players' builds [D433].

---

## 1. Your Supernatural Journey (the chapter system)

### 1.1 What the player sees
One screen on **K** [D117], titled **Your Supernatural Journey**, with three parts:

| Part | What it holds |
|---|---|
| **Chapters** | The storylines: chapters with their steps, open and done; living tasks (§1.5) |
| **Log** | What happened to you, in the order it happened: entries written in a diary voice *(adaptation)*, e.g. *"Night 12. A body by the mill, drained. They're calling it an animal attack."* |
| **Knowledge** | The existing Journal pages: your state, powers, keys, lore and hints [D116] |

The log is **private**: no other player sees it [D45]. Nothing in it names another player's species unless the player learned it through an in-world cue.

### 1.2 How chapters flow
- Each player has a **journey per path**: Human, Vampire, Werewolf, Hybrid, Original, Original hybrid. A chapter is a short story of 2–5 steps. Finishing a chapter unlocks the next ones; chapters can branch.
- **Discovering things opens chapters.** Seeing a feeding, finding a drained body, tasting vervain, a first full moon, meeting Klaus: each can open a chapter on its own, whether or not the player was following anything.
- **Changing species** closes the open chapters of the old path as *Unfinished* (kept in the Log) and opens Chapter 1 of the new path. Chapters about people (Klaus, Elena, a hunter) carry over.
- **Everyone starts human** [D448]: there are no hidden birthrights. Bloodlines (werewolf, witch, siphoner) are revealed by storylines, never assigned at join.
- **Nothing is required** [D55, D442]. Ignoring every chapter is a valid way to play.

### 1.3 Freedom in practice (D442)
Chapters **react** to violence instead of preventing it:

| What the player does | What the Journey does |
|---|---|
| Kills the character who gave the chapter | The chapter pauses with a Log entry ("Klaus is dead, for now") and continues when they return [D56], with their trust crashed (long-term spec C, LT-114). Or it branches into a darker version **[JY-104]** |
| Kills the target of someone else's chapter | That chapter adapts ("Someone got to him first") |
| Attacks Klaus | Open: Klaus's chapters turn hostile; his sired hybrids are already driven at attackers by the built sire-bond code (`SireBondRules`) |
| Wars with every canon character | The **outlaw line** opens (§1.6): chapters about surviving as everyone's enemy |
| Kills many villagers | Hunters swear revenge (§2); the Log records the names |

There are no messages like "you can't do that during a quest". The only refusals are the existing physical ones (a contest lost, a threshold, a canon method missing), and they never mention a quest.

### 1.4 Two kinds of content

| Kind | What it is | Why |
|---|---|---|
| **Written chapters** | Hand-written, canon-grounded stories in data files | The structure and the big moments; new chapters in every update [D58] |
| **Living tasks** | Generated from what is happening in the world: a hunter after you (§2), a hybrid who broke away (§3), a witness who saw you feed, a pack member truly dead, Elena hiding from you | They never run out. This is what carries hundreds of hours |

### 1.5 Rewards
From D55: skills, allies, favours, trust (long-term spec C), Knowledge pages, sometimes a rare item. **No vanilla rewards** (no vanilla XP, diamonds or enchantments, D440), **no stat boosts** [D25], **no currency** [D122].

### 1.6 First chapters for the first mod (proposal, all [Adaptation] built on canon)
Only things that exist in the code or are decided are used, so this fits D436.

| Path | Chapter | Steps (each opens when the last is done, or by discovery) | Canon / built |
|---|---|---|---|
| Human | **Something in the woods** | Find a body (a corpse) or witness a feeding · learn the town's story ("animal attack") · find vervain | *TVD 1x01–1x04*; corpses (`CorpseRules`), vervain patches [D141] |
| Human | **Behind closed doors** | Make a home (a bed and doors) · learn that some guests must be invited | Invitation rule [D79, D437] |
| Human | **The stranger** | A vampire offers you blood or takes yours · choose: keep away, ask to be turned, or fight | Turning [D21–D23] |
| Vampire | **Transition** | Wake · drink human blood before the day ends | Built (M2d) |
| Vampire | **The sun** | Survive a day · find the hedge witch · earn a daylight ring | Built [D122] |
| Vampire | **The hunger** | Feed and stop before the death line · go a week without a kill · or don't, and the ripper line opens | D423 gauge; long-term spec A4 |
| Vampire | **Blood of my blood** | Turn someone; see them on your line page | Lineage [D72, D74] |
| Werewolf | **The curse** | It wakes · the first full moon (chains, cellar, or run) · survive the change | Built (M3b) [D124, D125, D134] |
| Werewolf | **The pack** | Find another wolf · found or join a pack · run together on a full moon | `PackRules` [D70] |
| Werewolf | **Klaus** | Klaus finds you · his offer (become a hybrid) · accept, refuse, or fight | Hybrid chain [D69, D97] |
| Hybrid | **Gratitude** | Feel the bond near Klaus · change until it stops hurting · break free | Built (`SireBondRules`) |
| Original / Original hybrid | **A thousand years** | Your line page · the white oak threat · protect your line | Line death [D72]; player Originals are admin-made [D438] |
| Original hybrid | **The first of my kind** | Make your first hybrid → §3 | §3 |
| Anyone | **Outlaw** (opens on violence) | Marked by a hunter (§2) · enemy of Klaus · nobody's friend · survive a month | §2; trust |

### 1.7 Choices for the Journey
- **[JY-101] How much of what's next is visible?** ★ *Only the next step, plus locked titles of the chapters it leads to* · *Only the next step* · *The whole tree*
- **[JY-102] Can a chapter fail?** ★ *Yes, and failure branches* (a victim dies because you were too slow → a chapter about that) · *Never; steps wait forever*
- **[JY-103] A main storyline?** (the pending M3f-122) ★ *Not in the first mod; ask with drafts later* · *Plan one now*
- **[JY-104] When the chapter's character is killed:** ★ *Pause until they return, trust crashed* · *Branch into a darker version* · *Both: pause, then a darker version*
- **[JY-105] Hints in the world?** ★ *None; the Journey and the Log only* · *A subtle cue near a chapter's place* · *Markers*
- **[JY-106] The Log's voice:** ★ *Short diary entries in the first person* · *Plain facts*
- **[JY-107] Playing chapters together** (M3f-116): ★ *Together or alone* · *Alone only*
- **[JY-108] Notices when a chapter opens:** ★ *A quiet line and a page-turn sound* · *A toast in the corner* · *Silent; check the Journey*

---

## 2. Hunters who remember you (the nemesis system)

### 2.1 Canon basis
The Founders' Council secretly hunts vampires with vervain, the compass, wooden bullets and fire *(TVD 1x04–1x22; L01)*; in 1864 it ran the vampire roundup with Honoria Fell's vervain elixir, the compass and muzzles *(TVD 1x13; L01, L10)*. Hunters come and go through the series: Logan Fell *(1x05)*, Pastor Young *(4x01)*, Connor Jordan *(4x02)*, Vaughn *(4x13)* *(L10)*. Hunters here are ordinary humans driven by grief and revenge [Adaptation]; the Five are separate (M3d).

### 2.2 How a hunter is born [Adaptation]
- Villagers get a **name and a household** (the people who share a home). When a player kills or turns a villager, **a relative or a witness may swear revenge** (chance in config; higher when they saw it happen). The Log records it the moment it happens, if the player could know: *"Her brother saw. He knows my face."*
- A hunter is a **named villager-based NPC** with its own saved memory, and hunts one player.

### 2.3 What a hunter remembers (saved per hunter)
Name and household · the player they hunt · why (the victim's name, the place, the night) · what they have learned about that player from in-world cues only (burned in the sun → a vampire; changed on the full moon → a wolf; never from data the player hides, D45) · gear · scars (they survived you) · how many times you have met · where you were last seen.

### 2.4 They learn from losing (the core)
After every encounter the hunter adapts **one counter** to how they lost. They use only items that exist (vervain, wolfsbane flasks, stakes and splinters, fire, vanilla crossbows):

| You beat them by | Next time they |
|---|---|
| Compulsion | Come on vervain (compulsion fails, as for any vervained human) |
| Blurring away | Ambush where you feed or sleep instead of chasing |
| Fighting at night | Come at noon, if they know the sun hurts you |
| Your strength up close | Keep their distance with a crossbow and stakes |
| A werewolf's change | Come between moons, with wolfsbane |
| Your pack or your hybrids | Bring others: a few armed villagers (the roundup, *TVD 1x13*) |

### 2.5 How an encounter goes
They find you near where you were last seen, never by tracking your position across the map. They speak before they strike (*"Remember the mill?"*), spoken lines like the Klaus stand-in's (`NpcSpeech`). A hunter shouting "Vampire!" is an in-world cue that nearby players may hear, which is allowed by D45. They hunt the player, never the player's buildings [D433]. **[HN-104]** sets whether they enter homes.

### 2.6 How it ends
- **Kill them**: their household may produce the next avenger, so violence breeds more violence (capped, §2.7).
- **Compel them to forget**: it works only while they're off vervain, and the Log notes they might remember one day.
- **Turn them**: now you have a vengeful progeny on your line page.
- **Make peace** (a deed for their family, long-term spec C) **[HN-105]**.
- **They kill you**: a true death if the method is canon [D21].

Every ending becomes a Log entry and closes the living task *"Marked by <name>"*.

### 2.7 Limits
At most a few active hunters per player (config) **[HN-101]**; none in protected areas [D87]; none on Peaceful difficulty; they don't follow into the Nether or the End **[HN-106]**.

### 2.8 Choices for hunters
- **[HN-101] Active hunters per player:** ★ *3* · *1* · *5*
- **[HN-102] Who swears revenge:** ★ *A relative or a witness, by chance (more if they saw it)* · *Relatives only* · *Every kill*
- **[HN-103] How much they learn:** ★ *One counter per encounter, as in §2.4* · *Only gear grows* · *Everything at once after the first meeting*
- **[HN-104] Homes:** ★ *They wait outside a player's home, at the door, at dawn* · *They come in*
- **[HN-105] Making peace:** ★ *Possible through a deed* · *Never: only death or forgetting ends it*
- **[HN-106] Other dimensions:** ★ *They stay in the Overworld* · *They follow*
- **[HN-107] Logout bodies** [D111]: ★ *Hunters ignore them* · *A hunter who finds yours may stake it*

---

## 3. The Original hybrid's army (Klaus as a player)

### 3.1 Canon basis
Klaus turns werewolves into hybrids. On ordinary blood they bleed from the eyes, turn rabid and die *(TVD 3x02; L05 §9.2)*; only the doppelgänger's blood completes them *(L05 §9.1)*. His hybrids obey out of gratitude for ending the full-moon pain *(TVD 3x06, 3x12; L05 §9.5)*. The bond breaks by changing until it stops hurting *(TVD 3x12, 3x19, 4x07)*. Hybrids are "werewolves first" and need an alpha; without one they challenge each other *(TVD 4x08; L05 §10.10)*. The failed hybrid, the doppelgänger blood vial, the sire bond (protect Klaus, stand down near Elena) and bond breaking are **already built** (`HybridRules`, `DoppelgangerBloodVialItem`, `SireBondRules`).

### 3.2 Who joins the army
- **Player werewolves** turned by the player Original hybrid's blood and completed on doppelgänger blood [D4, D69]. They are bound by the existing sire bond.
- **NPC hybrids** turned from NPC werewolves. **There are no NPC werewolves on master yet** (the pack camps of D142 are world content paused by D436). **[AR-101]** decides whether a minimal source of NPC werewolves counts as completing the Original hybrid kind.

### 3.3 Orders [Adaptation]
For NPC hybrids, given by a gesture and a short order screen (like compulsion's, D59): **follow · guard this place · guard this person · hunt** (a named player or NPC, within vanilla PvP rules [D87]) **· stand down · go free**. Built bond behaviour stays: they protect their sire and stand down near the doppelgänger.

### 3.4 Keeping an army together [Adaptation, canon-grounded]
- **Each hybrid costs a doppelgänger blood vial.** Elena's blood is rationed [D101], so her safety and her trust (long-term spec C2) become the army's lifeline. That makes Elena a strategic target for everyone else.
- **The alpha rule** **[AR-103]**: hybrids left without their sire nearby for long grow restless and fight each other for rank *(TVD 4x08)*.
- **The bond can break** *(TVD 3x12, 4x03: Hayley talked Tyler through it)*: another player can **teach your hybrids to break free** by leading them through the changes **[AR-104]**. A freed hybrid answers to no one, and may join a pack or turn on you. Stealing an army becomes an SMP story.
- **Line death** [D72]: if the Original hybrid is truly killed with white oak, every hybrid of the line dies after the warning.

### 3.5 Counters
White oak on the sire (the whole army dies) · hunters who come in numbers (§2.4) · wolfsbane · cutting off the doppelgänger blood · freeing the hybrids.

### 3.6 Journey chapters
**The first of my kind** (make a hybrid; see a failure) → **An army** (five loyal hybrids) → **Loyalty** (a hybrid breaks free; get them back or let them go) → **The Alpha** (hold the army through a challenge).

### 3.7 Choices for the army
- **[AR-101] NPC werewolves in the first mod:** ★ *A few lone NPC werewolves in the wild, as the minimal source to complete the Original hybrid kind (no camps)* · *Player hybrids only until the pack camps come* · *Pack camps now (needs an exception to D436)*
- **[AR-102] Army size:** ★ *Up to 8 NPC hybrids (config)* · *4* · *16*
- **[AR-103] Restless without their sire:** ★ *Yes: after a long absence they challenge each other* · *No*
- **[AR-104] Others can free your hybrids:** ★ *Yes, by leading them through changes* · *Only the hybrid itself, slowly* · *No*
- **[AR-105] Orders on player hybrids:** ★ *Only the built pull (protect, stand down); no orders that move a player* · *Players obey "follow" and "guard" too*

---

## 4. World consequences: memory, damage, time

The user asked for real consequences, including burning down houses and districts, and asked what happens after a respawn (*"if you die you just respawn and then? The city still is burned down? … will it rebuild will they keep hunting you if yes till when?"*). Answers so far, to record:

| Proposed | Rule |
|---|---|
| **D443** | **Mystic Falls and New Orleans always rebuild after damage, because they are unique** (the user: *"Mystix falls and New Orleans get rebuilt cos there unique"*). Every player must still be able to find and use them [D65]. Applies when those sites are built (paused by D436). |
| **D444** (pending WC-105) | **What a true death resets** (§4.3): the user proposed *"Log gets reset on true death … unless you are a human"*; Claude recommends archiving it as a "Past life" instead of deleting it. |

### 4.1 One model for every consequence
So that the mod doesn't grow a separate rule for each act, every consequence is one of three things:

| Part | Question it answers | Uses |
|---|---|---|
| **Memory** | Who knows what you did? | Witnesses, rumours, hunters (§2), NPC trust (long-term spec C), region heat (§4.6) |
| **Damage** | What is broken in the world? | Burned houses and districts, dead villagers, an emptied village |
| **Time** | How does it heal or fade? | Rebuilding (§4.4), heat sinking, a hunter's trail going cold (§4.5) |

Fire, killings, hunters and rumours are not separate systems; each writes to Memory and Damage, and Time works on both.

### 4.2 Consequences belong to the person, not the body

| What happens | The world's reaction |
|---|---|
| A **human** dies | Normal Minecraft respawn: the same person. Everything continues (Log, chapters, hunters, heat). Dying is never a free way to wipe your crimes. |
| A supernatural's **death that is not a true death** | The same person; everything continues. |
| A supernatural's **true death** (respawn as human, D21) | **The world believes you're dead**: Memory is cleared for you (§4.3). **Damage stays**: what you burned is still burned. A new life in a world that still carries the old one's scars. |

### 4.3 What a true death resets (supernaturals only)

| | On a true death |
|---|---|
| **Log** | ★ Archived as a closed, read-only **"Past life"** chapter; a new Log starts **[WC-105]** |
| **Chapters** | **Stay unlocked, with their progress** [D446]. You keep access, but you are human and weak again: chapters for another species wait until you are that species again, and hard steps wait until you are strong enough (§5) |
| **Knowledge pages** | Kept: a player can't be made to forget what they know |
| **Hunters' grudges, rumours, NPC trust, region heat tied to you** | Cleared: "He's dead. It's over." |
| **Age, maturity, power** | As decided: lost [D21]; Casual keeps half [D110] |
| **Burned buildings, dead villagers, scars** | Stay; they heal only with Time (§4.4) |

### 4.4 Fire, ruins and rebuilding
1. **The fire.** Houses and districts burn; villagers in them die. Each victim gets a name in the Log, and survivors flee to the nearest village carrying the rumour. Fire kills vampires too *(TVD 1x14; L04)*, so burning a town as a vampire is a gamble.
2. **Ruins (first days).** Ash and burned houses stay; the village is empty or afraid, invites no one in and offers no trades.
3. **Rebuilding [WC-101].** Survivors return and rebuild house by house from a memory of what stood there (the village's layout is recorded when it generates), with scaffolding you can watch go up.
4. **The dead stay dead.** New families move in later; the village is never quite the same. A burned field or a memorial may remain.
5. **Unique sites** (Mystic Falls, New Orleans) **always rebuild** [D443]. Places that are canon ruins already (Fell's Church, whose ruins still stand in the present, *TVD 1x09–1x14*) stay ruins.

### 4.5 When does a hunter stop?
A grudge ends only by:
- **The hunter's death.** Their household may send one more avenger, but the chain is capped **[WC-102]**.
- **Your true death** (§4.3).
- **Peace** through a deed (HN-105).
- **Forgetting by compulsion**, while they're off vervain.
- **A cold trail [WC-103]**: stay out of their region long enough and the grudge goes cold. It's **not forgotten**: come back, be seen, and it can wake again.

### 4.6 Region heat (a wanted level)
Each region keeps a fear level built from killings, fire and witnesses. High heat brings vervain in the water [D78], locked doors, no invitations and more hunters. It **sinks slowly** unless fed, so a player can come back from a dark period.

### 4.7 Other players' builds [WC-104]
D433 forbids griefing tools against other players' builds. Burning NPC villages and districts fits; burning player houses would be griefing on most servers, so it is the user's call.

### 4.8 Fit with D436
Decide the hunters' end rules (§4.5) now, since the hunters need them; build fire, ruins, rebuilding and region heat after the first mod. The true-death resets (§4.3) can come with the Journey, since true death already exists.

---

## 5. Becoming stronger: storylines, strength and species

The user, 2026-12-02 (verbatim): *"Only through ur storylines you can become rlly stronger like becoming an original, enhanced or upgraded original, hybrid, heretic or tribrid. Otherwise you can't rlly do that. So when you die as Supernatural you have access to the unlocked storylines yes but you lost ur levels you and days (ages). But In order to do these further storylines you need to be strong enough so if you were like doing storylines for long time you became very strong then you died you probably can't continue on ur storylines cos you are too weak. Also some storylines are simply not accessible while being human. Some only work form werewovoles or vampires or witches. Ofc being hybrid it gives you access to werewolf and vampire and heretics get witch and vampire etc."*

| Proposed | Rule |
|---|---|
| **D445** | **The advanced kinds are reached only through storylines**: Original (in TVDU the "Alaric-like" Enhanced Original, D71), Upgraded Original, hybrid, Original hybrid, heretic (and tribrid, see ST-104). Each storyline is built from the kind's canon method [D4]. The basic kinds stay open without a storyline: anyone can be turned into a vampire, a werewolf gene can wake, a witch bloodline can awaken. |
| **D446** | **A true death keeps your storylines but not your strength.** Unlocked chapters and their progress stay; age, maturity, experience and power are lost as decided [D21, D110]. Hard steps need strength, so a strong player who dies usually can't continue until they have grown strong again. |
| **D447** | **Storylines belong to species.** Some chapters are only for humans, some only for vampires, werewolves or witches. A crossed kind gets the chapters of each kind it is made of (§5.3). |

### 5.1 Amends, conflicts and what this solves
- **Solves** the first mod's blocker #1 (`first-mod-completion-gaps.md`: "Originals have no survival path"): the storyline **is** the survival path.
- **Amends D438** (player Originals admin-made in the first mod) → **[ST-105]**.
- **Amends D69/D97** (hybrid bloods "by any in-world means", hybrid-making from day one). The built hybrid chain works today without a storyline → **[ST-103]** keeps both rules true: the storyline opens by itself when the canon method starts, so force and theft still count as steps (D442), but nobody becomes a hybrid outside the chapter.
- **Amends D9** (tribrids NPC-only): the user decided the tribrid is reachable as one of the very last storylines, later, not a priority [D449]. Canon gives no player method (Hope is born one; her vampire side is *Legacies*), so the route is an invention to design later (handoff report §4.4).
- **Fits D43** (no unlock ladder for powers): gates here belong to storyline steps, not to powers.

### 5.2 How "strong enough" works **[ST-101]**
★ Mostly **the challenge itself is the gate**, not a number: a step asks you to win a contest against an old vampire, hold your own when Klaus tests you, or survive a full moon in the wild. A weak player can try, and usually loses. This matches the power model and contests [D26, D83], and refusals explain themselves without numbers [D84]. Only where canon implies it does a step also name a plain requirement ("only a wolf who has changed many times could survive this").

### 5.3 Which chapters each kind can play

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

### 5.4 The transformation storylines (canon methods, D4)

| Kind | Canon method the chapters follow | Built? | When |
|---|---|---|---|
| **Hybrid** | A triggered werewolf dies with Klaus's blood in their system and completes on the human doppelgänger's blood; on any other blood they bleed from the eyes and die *(TVD 3x01–3x05; L05 §9.1–9.2)* | Yes (`HybridRules`) | First mod |
| **Original** (Enhanced, Alaric) | Esther's re-cast spell (Elena's blood in the bowl); killed with the white oak stake; completed on a witch's blood *(TVD 3x20; L04)* | No; D71/D438 | First mod per ST-105 |
| **Original hybrid** (proposal, Klaus's own path) | A player **carrying the werewolf gene** becomes an Original through the spell. The wolf side is bound by a witch with a moonstone soaked in their blood *(TO 5x05)*. It is freed by the sacrifice at a full moon: a werewolf, a vampire, then the human doppelgänger, with a witch channelling the moon through the moonstone *(TVD 2x19–2x21; L05 §8)*. The player then changes, weak during the change *(TVD 2x21)* | No; this replaces the open "canon method" item for player Original hybrids (`first-mod-completion-gaps.md` §5) | First mod (D436 scope) |
| **Heretic** | A siphoner dies with vampire blood and completes the transition *(TVD 6x18, 6x22, 7x03)* | No | Witches update |
| **Upgraded Original** | A vampire drinks Lucien's serum and dies *(TO 3x17, 3x21–3x22)* | No | 1.2 |
| **Tribrid** | Canon: by birth only (Hope). TVDU: one of the last, hardest storylines, needing the witch and werewolf paths first [D449]; route invented later (handoff report §4.4) | No | Last |

The Original hybrid storyline is a good endgame: it needs a hidden werewolf birthright, a long Original chapter, a witch, the moonstone, the doppelgänger and three sacrifices at a full moon. Other players can stop it during the change, which is the canon weak point *(TVD 2x19, 2x21)*.

### 5.5 After a true death **[ST-102]**
You keep the chapters and their progress [D446]. A transformation you had finished (you were an Original, then truly died) is not undone in the record, but you are human now. ★ To become that kind again you **repeat only its final steps** (the ritual itself) once you are strong enough and the right species again; the earlier steps stay done. World caps still apply (player Originals are capped per world [D81]).

### 5.6 Choices
- **[ST-101] How strength gates a step:** ★ *The challenge itself, a plain requirement only where canon implies one* · *A minimum age or maturity on every hard step* · *Both on every step*
- **[ST-102] Becoming a kind again after a true death:** ★ *Repeat only the final steps* · *Repeat the whole storyline* · *Never again in that world*
- **[ST-103] Hybrids and the storyline (D69/D97):** ★ *The storyline opens by itself when the canon method starts; force and theft count as steps* · *Klaus's blood can only be had inside the storyline*
- **[ST-104] Tribrids:** decided by the user: a late, very hard storyline [D449]; the route is designed later.
- **[ST-105] Originals in the first mod (D438: admin-made):** ★ *Build the Original storyline for the first mod; it is the survival path blocker #1 needs* · *Keep admin-made until the witches update*
- **[ST-106] Players turned by a player sire** (a player Original hybrid's army, §3): ★ *Being turned opens the hybrid storyline at its "Sired" chapter* · *Only the NPC Klaus's storyline makes hybrids*

---

## 6. Fit with D436 (finish the first mod first)

| Part | First mod | Later |
|---|---|---|
| D441 title, the Journey screen, Log, Knowledge | ✔ (the Journal exists; first-join blocker #6 in `first-mod-completion-gaps.md`) | |
| Chapter engine and the §1.6 chapters | ✔ (they make every becoming path discoverable without commands) | Chapters with new NPCs and places (M3f) |
| Living tasks from systems that exist (witness, line, pack, bond) | ✔ | |
| Transformation storylines (§5): hybrid, Original, Original hybrid | ✔ (they are the survival paths for three of the five kinds) | Heretic, Upgraded Original |
| Hunters (§2) | User's call: a new NPC, but it is the counter that the human side of the five kinds is missing | |
| The army (§3) | ✔ for player hybrids and orders; NPC hybrids per AR-101 | Pack camps |

---

## 7. Claude decides (engineering, D50)
Shown for transparency; the user can still object.
- **Chapters are data** (JSON in the mod's data folder, like vanilla advancements but in TVDU's own system, D440): steps, triggers, conditions (path, species, birthright woken), rewards, unlocks. Writing a chapter is content work, not code.
- **Triggers** come from events that already exist: `FeedTargetEvent`, `VampireActEvent`, `WerewolfActEvent`, `ChangeRewardEvent`, `TrueFaceEvent`, `LineDeathEvent`, witness events, items obtained, places reached, moon phases. The engine lives in core; species mods only post events (no cross-imports).
- **Progress and the Log** are saved per player on the server; only the owner's own entries are sent to their client (no client-side secrets).
- **Hunters**: saved data per hunter; only the hunted player's near area is searched; strict caps per player and per server; no block breaking.
- **Army**: saved data per hybrid; orders validated server-side (range, line of sight, rate limits); performance budget per army.
- GameTests for: a chapter opening by discovery, species change closing a path, a killed character pausing a chapter, hunter birth and adaptation, the army's orders, bond breaking by another player, and line death taking the army.

---

## 8. All choices (★ = recommendation)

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
