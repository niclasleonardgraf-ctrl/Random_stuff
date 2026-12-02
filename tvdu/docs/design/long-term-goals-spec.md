# TVDU — Long-term goals: the long climb, bloodlines and packs, trust with canon characters (proposal)

Status: **proposal for the user, the lead designer** (D50). Written 2026-12-02 from master `5d6fd93` (D1–D439), read-only: nothing here was run in a game. The user picked three ideas from a brainstorm for "a game people play for hundreds of hours": **(2) the long climb of age and maturity, (4) bloodlines, packs and families, (5) trust with canon characters**. This spec turns them into designs that respect the binding decisions. Every open point is a **USER TO DECIDE [LT-1xx]** with a ★ recommendation, collected in §5.

## How to read this
- **[Dn]**: a binding decision in `docs/DECISIONS.md`. Nothing here re-opens one.
- **[Canon]** claims cite episodes and trace to the lore bible: **L04** = `docs/lore/04-vampires.md`, **L05** = `docs/lore/05-werewolves-hybrids-tribrids.md`, **L01** = `docs/lore/01-tvd-storyline-s1-s4.md`. [T] = transcript-verified in the lore file, [wiki] = wiki only.
- **[Adaptation]**: a gameplay invention. Each one is the user's call.
- **Fits D436?** Each part says whether it can go into the first mod (it completes or deepens one of the five kinds that already exist) or waits until after the first mod (a new system, new NPCs or world content, all paused by D436).

---

## 0. Summary

Players stay for hundreds of hours when there is always a next goal they care about, and when reaching it changes how they are seen by other people. TVDU already has the raw material: vampires age one year per Minecraft day online [D42], wolves mature with every change [D136], sire lines exist with a lineage page [D72, D74], packs have alphas and challenge duels [D70], and Klaus, Elena and the hedge witch already live in the world. What is missing is **making that growth visible, named and social**.

| System | One line | Fits D436? |
|---|---|---|
| **A. The long climb** | Named milestones along the age and maturity curves you already have, each with a Journal page and a moment; the few canon learned skills at their ages; a control track (Stefan's path vs the ripper's) | Milestones and the hybrid bond goal: **now**. Learned skills: with M3f-130. Control track: **user's call** |
| **B. Bloodlines, packs and families** | Your sire line as a family tree you grow and protect; packs with canon rank, turning together, a merge ritual and lake funerals; later, player families with a crest, a home and an oath | Line tree and pack life: **now**. Player families: **after the first mod** |
| **C. Trust with canon characters** | Each canon NPC remembers how each player treated them; trust opens better terms, help and teachers, and betrayal makes enemies | Klaus, Elena and the hedge witch: **now**. The full roster and teachers: **with M3f** |

### Rules this spec keeps
1. **No unlock ladder and no stat jumps** [D43, D136]. Milestones are names, Journal pages, moments and the few canon learned skills. Strength keeps coming only from the power model [D26].
2. **No vanilla boosts** [D25]: nothing here grants a potion effect or a flat stat bonus.
3. **No currency** [D122]: trust and favours are earned by deeds and items, never bought.
4. **Secrecy** [D45]: nothing here shows anyone's species to others. Line pages and pack pages are private to their members; trust shows only to the player concerned.
5. **Growth counts only online** [D114]; harmful timers keep running offline, as decided.
6. **Realism first** [D433]; refusals and standings are put into words, never numbers [D84].

### What already exists (from the code on master)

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

## A. The long climb

### A1. Why it works for hundreds of hours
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

### A2. Milestones [Adaptation]
At each milestone (list: **[LT-101]**):
- **A Journal page for the era** [D116]: what this age means in canon terms ("You are older now than Lexi was when she said older means stronger"), what changed on the curve, in words only [D84], and a hint toward the next milestone, so the Journal stays one step ahead.
- **A short moment**: a private, diegetic cue when the milestone is crossed (a heartbeat-quiet beat, the senses sharpening for a second). It's private, so it never reveals the species to anyone nearby [D45].
- **Canon learned skills at their ages** (A3), and nothing else; what a milestone gives: **[LT-102]**.
- **Comparison with canon vampires** on the page ("about Stefan's age", "older than Rose") gives a feeling of standing without numbers.

**Werewolves.** Maturity grows with every completed change [D136] and the change shortens from ~2–3 minutes to ~10 seconds [D125]. Milestones: the first change; the first change that no longer reaches a feral takeover; the first change completed in under a minute; full maturity; running at full speed (~120 km/h, D129). Each gets a Journal page in the werewolf book.

**Hybrids.** The bond-breaking count already exists (`BOND_BREAK_CHANGES`, canon: Bill teaches it, Tyler turns about 100 times, *TVD 3x12, 3x19, 4x07; L01 rule 22* [count: wiki]). Make it a **visible long goal**: a Journal page that names the goal ("Change until it no longer hurts. Then there is nothing left to be grateful for.") and shows progress in words at the existing ¼, ½ and ¾ lines. Breaking free is a milestone with its own moment. This is one of the strongest canon long-term goals in the mod and it is already built; it only needs to be visible.

**Originals and Original hybrids.** They start at ~1000 effective years (code: RO4.5), so their climb is their **line** (§B1), not their age.

### A3. Learned skills at their ages (concrete proposal for M3f-130)
Canon treats these as learned skills, easier on weaker or sleeping minds and stronger with age *(L04 §4.4)* [wiki]. D43 allows age gates only for such skills.

| Skill | Canon | Proposed gate **[LT-103]** |
|---|---|---|
| Dream entry | Damon in Stefan's sleeping head *(TVD 1x04)*, controlling Rose's dying dream *(TVD 2x12)*; Katherine *(TVD 2x04)*; Sage *(TVD 3x17)* [T] | 145 years |
| Memory read by touch | Sage, 900, reads Rebekah's memories *(TVD 3x17)* [T, per report]; Roman *(TO 5x06)* | 350 years |
| Waking illusion | Rebekah traps Damon in a waking daydream *(TVD 3x18)* [T] | 500 years |

Needs M3f-130's answer; with D436 these wait unless the user counts them as "missing parts of the vampire kind".

### A4. Control: Stefan's path and the ripper's [Adaptation, canon-grounded] **[LT-104]**
Bloodlust that can briefly take over already exists [D41] (`RageRules`). Canon shows control as something **learned and taught**, separate from strength:
- Stefan lives on animal blood to keep control *(TVD 1x06)* [T], teaches Caroline to hunt animals *(TVD 2x03)* [T], and tries small daily doses of human blood to build tolerance *(TVD 2x05)*.
- Klaus teaches Cami to listen to the heartbeat: "It will tell you when to stop" *(TO 3x11; L04)*.
- A ripper feeds until he blacks out and tears victims apart, then feels remorse *(TVD 3x01; L04 §3.4)*.

**Proposal:** a hidden **control** track. Feeding that stops before the victim's death line (the D423 gauge already shows that line), living on animal blood, and resisting a takeover raise control. Savage kills while feeding lower it. Control only changes **how often and how hard bloodlust takes over** (D41). It never changes strength (D26). At the bottom sits the ripper: takeovers come more often and a kill in a takeover is savage. That gives two real long-term identities, the Stefan who mastered it and the ripper, both canon. Journal pages describe where the player stands, in words.

### A5. True death and the climb **[LT-105]**
True death resets age (respawn as human [D21]; Casual keeps half [D110]). That loss is what makes a 300-hour vampire precious. Proposal: the milestones reached stay in the Journal as a **"before" page** (a record of how far the last life got), while all power is lost as decided.

---

## B. Bloodlines, packs and families

### B1. The sire line as a family you grow and protect [vampires, hybrids; fits D436]
**Canon:** every vampire descends from an Original *(TVD 3x18–3x21; L04 §9)*; if the Original is killed, the whole line dies within about an hour *(TVD 3x18)* [T]. Marcel: "Every vampire that's ever been sired is an extension of you and your family" *(TO 2x02)* [T]. Kol's line "must stretch to the moon by now" *(TVD 4x12)* [T]. Klaus calls Lucien "my first sired" *(TO 3x05)* [T]; Marcel calls Klaus "my mentor, my savior, my sire" *(TVD 4x20)* [T].

**Proposal** (builds on `Lineage` and the D74 line page):
- **A tree view**: the line page grows into a tree of generations: your sire above, your progeny below, their progeny below them, back up to the Original at the root (an NPC such as the Klaus stand-in, or a player Original). It shows status only, never positions [D74].
- **Line milestones**: your first sired, your third generation, a line of ten living vampires, the oldest living member of your line. Each gets a Journal page.
- **Protect the root.** Line death [D72] already makes the root Original everyone's weak point. The tree shows the root's status (alive, daggered, desiccated, truly dead) to every member. On an SMP this becomes a natural group goal: a whole line guarding one player Original, and other lines hunting for white oak.
- **The sire as teacher** **[LT-106]**: canon sires teach their progeny (Stefan and Caroline, Klaus and Cami, above). Proposal: a progeny who feeds near their sire gains control (A4) faster. Control only; no stat effect.
- **Vampire sire bonds** stay with M3f-128 (canon: "one in a million", *TVD 4x08*).

### B2. Packs as a way of life [werewolves, hybrids; fits D436]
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

### B3. Player families [Adaptation; after the first mod] **[LT-110]**
Canon is built around families: the Salvatores, the Mikaelsons and their vow "Always and Forever" *(TO 1x01, episode title)*, and the founding families *(TVD 1x04)*. A player-made family is the one social structure that can hold players of **every** species together, which suits a world where species are secret [D45].
- **Founding**: two or more players swear an oath at a shared home. A family has a name, a crest (a banner pattern) and a family home whose threshold invitations are shared by all members [D79].
- **Family records**: a Journal book of the family, with members, generations of sired kin, homes and deeds. A family that lasts long enough in one town can become one of its **founding families** (ties to the Founders' Council, M3d).
- **Secrecy**: belonging to a family says nothing about species; members still learn each other's nature only from in-world cues.
- It's a new system, so under D436 it waits until after the first mod.

---

## C. Trust with canon characters

### C1. How trust works [Adaptation]
- Each canon character keeps a **standing with each player**. The person is shared by the whole server (M3a-103 ★), and the standing is personal.
- **Raised by deeds** [D122]: bringing what they need, protecting them or those they care about, keeping their secrets, doing the favours they ask (D55, M3f-113).
- **Lowered by harm**: attacking them, harming people they protect, stealing from them, and acts they **witness** (the witness events already exist).
- **Shown in words, never numbers** **[LT-111]** [D84]: on the player's own Journal page for that person ("Klaus finds you useful", "Elena is afraid of you") and in how the NPC speaks to them (`NpcSpeech` already has lines spoken only to the listener).
- **Memory across returns** **[LT-114]**: canon NPCs who are killed come back [D56]. Proposal: they remember who killed them.
- **Decay** **[LT-112]**: ★ none; standing changes only by deeds, and betrayals fade only slowly.

### C2. The first three relationships [fits D436: the NPCs exist]

| Character | Low standing | High standing | Canon anchor |
|---|---|---|---|
| **Klaus** (stand-in) | Strictest ration; refuses to trade; a hostile encounter after a betrayal (M3f-109) | Looser ration of his blood [D101, D132]; may agree to make a willing werewolf his hybrid (D69 allows "any in-world means"); for his sired hybrids the bond's protect order already exists | He rations his blood [D101]; his hybrids' loyalty is gratitude *(TVD 3x12; L05 §9.5)* |
| **Elena** (doppelgänger) | Hides, runs, calls for help | Gives her blood willingly instead of it being taken (adaptation) | Her blood completes hybrids [D69, D96] |
| **Hedge witch** | Refuses rings; may undo a ring she made if you turn on her (M3c-119 ★) | Spells rings faster, or for a lower item price | Casters can undo rings *(TVD 2x03)* |

These three already sit on the first-vampire and hybrid paths (Elena → Klaus → Klaus's blood), so trust gives those paths more than one way through: by force, theft, or earning it.

### C3. Teachers [with the M3f roster] **[LT-113]**
Canon characters who taught: Stefan (control on animal blood, *TVD 2x03*), Klaus (feeding by the heartbeat, *TO 3x11*), Lexi (teaching Stefan to feel, *TVD 2x15* flashback), Damon and Sage (dreams, *TVD 1x04, 2x12, 3x17*), Hayley (talking a wolf through the change, *TVD 4x03*), Mary Dumas (pack rites, *TO 2x13*). Proposal: high trust with a teacher opens their lesson: control (A4), a learned skill (A3), or a pack rite (B2).

---

## D. What fits the first mod (D436)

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

## 5. Design choices for the user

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

### Claude decides (engineering, D50)
Shown for transparency; the user can still object.
- Trust is stored server-side per NPC identity and player (saved data in the species mod that owns the NPC; a core API only when a second mod needs it, as in §12 of the game design). It is sent only to the player concerned (no client-side secrets).
- Milestones are computed from the existing age curve and maturity data; no new saved counters except "milestones reached" and the control track.
- The line tree reads `Lineage`/`SirelineData`; the pack page reads `PackData`. No species mod imports another's classes.
- Every rule gets GameTests (milestone crossing, line tree with a dead root, duel submission, merge ritual, trust raise/drop/return), and the Journal pages are seen live.
