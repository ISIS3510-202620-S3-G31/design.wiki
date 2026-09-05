# MS3 — Defining the app: insights, users and solution

Team 31 · Section 3 · Sprint 1 · August 2026
Members: Felipe Gaitán · Laura Martínez · Yefran Céspedes · Gabriel Guevara · Laura Avelino · David Forero

---

## 1. Problem and decision

The problem we chose is **emotional awareness and regulation**: people notice that
something is emotionally off, but they cannot name it; and when they can name it, they
do not have a way to act on it that fits how they already behave. The consequence is not
dramatic, which is exactly why it persists — an automatic "I'm fine", thirty minutes on
the phone, short relief, and guilt afterwards.

The problem was selected in MS2, out of the four candidate problems on our board and on
the evidence of the interviews. What MS3 had to resolve was not *which problem*, but
**which solution**. Everything below is the process that took us from that open question
to a decision.

---

## 2. Brainstorming process

### 2.1 Divergence

Two brainstorming sessions were held, deliberately in different formats.

**Session 1 — virtual brainwriting.** Each of the six members first reviewed the
situations, journey maps and interviews, and wrote ideas individually and in silence.
This kept the group from anchoring on whichever idea was spoken first. The ideas were
then shared in a fixed order (Felipe → Laura Martínez → Yefran → Gabriel → Laura Avelino
→ David Forero → back to Felipe), with the virtual board organized into one colour-coded
column per author. Finally came a clarification round in which only short questions were
allowed: nothing was evaluated and nothing was discarded. The "Yes, and…" rule was
applied explicitly, because replacing "but" with "and" kept members from cutting each
other's ideas off and kept the round divergent. The result was more than 20 ideas across
the six authors.

<img width="920" alt="Virtual brainwriting board, one colour-coded column per author" src="https://github.com/user-attachments/assets/0a84f96e-28f4-4205-9a58-bfb019cc6604" />

*Session 1 — the divergent virtual brainwriting phase, one column per author.*

**Session 2 — in-person whiteboard.** The format was looser on purpose: free association
out loud, writing directly on the board, and clustering with arrows as connections
appeared, so that one member's idea could branch into someone else's. It produced around
thirty additional ideas and, more importantly, **the connections between them** — which
is what made the Toolbox visible as a container rather than as one more idea competing
with the rest.

<img width="1000" alt="In-person whiteboard, session 2" src="https://github.com/user-attachments/assets/856d192f-2366-46ad-b974-e51fb46adc43" />

*Session 2 — in-person whiteboard (1 of 3).*

<img width="1000" alt="In-person whiteboard, session 2" src="https://github.com/user-attachments/assets/914d1f6b-57bb-4268-b265-2d34d907da7d" />

*Session 2 — in-person whiteboard (2 of 3).*

<img width="1000" alt="In-person whiteboard session, clustered ideas with arrows" src="https://github.com/user-attachments/assets/0123aec1-8524-4720-ac85-79409d2e36c6" />

*Session 2 — in-person whiteboard (3 of 3): ideas clustered with arrows; "Caja de herramientas" (Toolbox) appears on the
left, connected to meditation, breathing and music.*

The breadth of the output is the clearest evidence that divergence worked. Proposals
ranged from neural-sensor headbands, non-verbal-language cameras and emotional-prediction
models to acupuncture, meetings with philosophers, an emotional GPS, brown noise, anonymous
vents, puppy videos and a therapeutic potato — all aimed at the same problem from
completely different angles.

### 2.2 Convergence

Convergence was a separate step, and it was not a vote on preferences. We ranked the
board against four criteria, in this order:

1. **Fit with the evidence.** Does the idea serve a behaviour we actually observed in the
   interviews, or a behaviour we imagine our users have?
2. **Coverage across users.** Does it work for more than one of our user groups, including
   the one who refuses to talk about emotions?
3. **Feasibility as a native mobile app** within the course constraints.
4. **Ethical acceptability** for an emotionally vulnerable user.

Criterion 2 is what decided it. Applied to the board, most single-feature ideas served
exactly one profile and lost the others. **The Toolbox (Caja de herramientas) was the only
proposal that survived criterion 2 without weakening the rest**, because it does not
compete with the other ideas on the board — it contains them. Most of what we generated
during divergence is not an alternative to the Toolbox, it is a candidate tool inside it.


| Interview pain point | Evidence | Toolbox tool that resolves it |
| -- | -- | -- |
| Silence protects the other person, not the self | Nico held back a second time telling a friend how he felt because he didn't want to "molestar quejándome de lo mismo"; Mariana's map records the same reflex, holding back so as not to add weight to people already carrying enough. | Anonymous vents — removes the other person from the equation entirely, so there is no one to protect.|
| The phone occupies the moment but does nothing for it | MA, asked what role the phone played while upset, answered flatly, "que podía hacer el celular por mí"; Sebastián's own transcript shows him opening a YouTube video specifically to stop talking to himself before sleep, not to process anything. | Bounded distraction — accepts that distraction is what the phone is already used for, and gives it a deliberate exit instead of competing with it.|
| Naming the emotion is the actual blocker, not lack of vocabulary | Sebastián, who describes himself as unusually good at recalling detail, could not reconstruct why a specific evening felt "raro" when asked directly; Ari only arrives at an answer after physically sitting still or lying down to "indagar" in himself. | Emotion journal with optional prompts, and short tracker entries — neither demands an immediate diagnosis, which is exactly the step Sebastián and Ari both stall on.|
| Reflection already happens, but only inside another activity | Ari reflects while walking or staring at the ceiling; Nico's handwritten notebook exists purely to stop ruminating and organize thoughts, not to produce a record. | Breathing/grounding and ambient sound — designed to sit inside an activity the user already does, rather than asking for a dedicated "reflection session".|
| No trace survives the week | Nico admits he never rereads his own notebook — "me da cringe... es solo para desahogarme" — and MA says she'd have to reconstruct her week from her camera roll if asked. | Tracker — logging is incidental to using the tool, so the record exists whether or not the user ever intends to keep one.|
| Disclosure has been socially costly before | MA chose to stay silent with her father after a disagreement specifically "porque no quería seguir peleando" — the same social cost insight 8 describes. | Anonymous vents — the "no witness" condition insight 8 requires is a structural property of the tool, not a promise.|


#### Ideas we deliberately discarded

Convergence also meant discarding, and several ideas were rejected for reasons that go
beyond feasibility:

- **Emotional prediction with an ML model, emotional recognition filters, voice analysis**
  (*Modelo ML* · *Predicción emocional* · *Filtro de reconocimiento emocional* · *Voz*).
  Telling users what they feel before they have said it inverts the goal: our users need
  to build their own capacity to name emotions, not to outsource it. It also requires
  continuous sensitive data we have no ethical way to justify collecting.
- **Surveillance-style monitoring** (*Palantir* · *Vigilancia*). Same reason, plus it
  breaks the only condition that makes disclosure possible for Valentina: no social cost.
- **Hypnosis, manipulation** (*Hipnosis* · *Manipulación*). We are not clinicians, and the
  app must never present itself as therapy.
- **Betting and points-as-money mechanics** (*Apuestas* · *Gambling*). Attaching
  compulsive mechanics to an emotional-regulation product works against the outcome we
  want.
- **Hardware-dependent ideas** (neural-sensor headbands, non-verbal-language cameras).
  Out of scope for a native mobile app, and they would exclude every user who does not own
  the device.

---

## 3. Insights from the interviews

These are the findings that constrain the design. They come from the six interviews
documented in MS2, and each one is stated with its count so it can be challenged.

| # | Insight | Evidence | Design consequence |
|---|---|---|---|
| 1 | **Silence protects the other person; it is not a missing channel** | 4 of 6 stay quiet so as not to burden someone · only 1 of 6 stays quiet for lack of a confidant | "A space to vent" solves the problem of 1 in 6. It is the easiest trap in this project |
| 2 | **Today the phone plays no role in the emotional moment** | Distraction: 2 of 6 · Nothing at all: 2 of 6 · Disconnects on purpose: 1 · Only 1 used the phone usefully, to apologise | The phone is present but useless in that moment. The app has to earn a role that does not exist yet |
| 3 | **Distraction works** | Relief lasts ~30 min · one bus ride · 3–4 songs · up to 1–4 hours | We compete with something that already relieves. If a tool asks for more than a minute, it loses |
| 4 | **Naming the emotion is precisely what they cannot do** | "I can't pin down the cause" · "I don't go deep" · "I ramble" · one participant gave three mixed emotions for a single week | No blank "how do you feel?" field, and no single label per day |
| 5 | **Reflection and conversation need a vehicle** | Reflection happens while cycling, riding the bus, with a pet · conversation happens over coffee or in the car, always "very spontaneous" | Hook into a moment that already exists instead of creating a new one |
| 6 | **Nobody keeps any trace of their emotional week** | Reconstructed from memory: 2 · from their timetable: 1 · from academic load: 1 · from nothing at all: 1 ("I couldn't get it from anywhere") | The record has to be a **by-product**, not a task |
| 7 | **Generic comfort does not help; recognition and alternatives do** | Did not help: "cheer up, you're about to graduate" · Did help: a mother "proposing alternatives", a friend who "showed he understood how I felt" | If the app responds, it should **recognise** or **offer a way out** — never cheer up |
| 8 | **Answering honestly had a social cost once, and was not repeated** | One participant answered "so-so", the other person got worried, and they "felt vulnerable" | Honesty is socially punished. The evidence asks for a space **without a witness** |

**Device and connectivity context** (technical, not emotional): 5 of 6 participants use
Android and 5 of 6 carry mobile data with no backup Wi-Fi. When the network drops, 2 of 6
abandon the task permanently instead of retrying. This is the evidence behind the two
quality attributes we commit to in section 7.

---

## 4. Empathy maps

Six empathy maps were produced, one per team member, following the Thinks / Sees /
Feels / Does structure.

### Laura

<img width="932" alt="Empathy map — Laura" src="https://github.com/user-attachments/assets/28c0a99a-bf60-46e7-894a-59d653353641" />

[Open in Mural](https://app.mural.co/t/uniandes2256/m/uniandes2256/1787327028963/9b1e29d38dcd4b5cf5bd87be2bf6aaeec1e29bf5)

Laura is a university student who is aware of her emotions but keeps them private. She
thinks it is easier to avoid emotions than to confront them, that others have it worse,
and that no one would understand her anyway. She sees superficial conversations, people
always rushing, and a general lack of empathy, and views therapy as too expensive to be an
option. She feels sad, lonely, and afraid that others do not really care what she thinks,
and she scrolls TikTok until she falls asleep. Her only regulation strategy is picking
music that matches her mood.

### Sebastián

<img width="1094" alt="Empathy map — Sebastián" src="https://github.com/user-attachments/assets/e01f8662-beea-4adf-bfcc-2c3d3032a152" />

[Open in Mural](https://app.mural.co/t/laura2727/m/laura2727/1787278176744/4fcc285ea53553d86308b7c7b765dfa1d7eaeeb1?sender=u92fad56fae579dbc8d355805)

Sebastián avoids emotions on principle. He thinks avoidance is more practical than
confrontation and that talking would not help. He sees emotions as irrelevant and assumes
no one could understand him better than he does. He feels uncomfortable discussing
emotions with anyone, including himself, and believes sharing would burden others. He
redirects into productive tasks, withholds personal matters and never reaches out —
though he does want to get closer to people.

### Mariana

<img width="631" alt="Empathy map — Mariana" src="https://github.com/user-attachments/assets/b3e271f8-224f-4300-8bbb-bb7fcdd6e24c" />

[Open in Mural](https://app.mural.co/t/davideliasforerocobos4062/m/davideliasforerocobos4062/1787283529889/72dd7c110b79c0883761215b6a5baf06911c5a70)

Mariana is permanently exhausted and cannot pinpoint why. She thinks that if she could
name the cause she would know how to fix it, and treats the exhaustion as a baseline
rather than the result of any one day. She sees a semester with no breaks and everyone
around her already carrying enough. She feels overwhelmed, frustrated at not finding a
single cause, and guilty about the time she spends on her phone. She answers "nothing" or
"I'm tired" automatically, distracts herself for about thirty minutes to stop
overthinking, and holds back so as not to burden anyone.

### Yolanda

<img width="990" alt="Empathy map — Yolanda" src="https://github.com/user-attachments/assets/d8dbfd7b-3cc7-4c09-b407-78917fd602a1" />

[Open in Mural](https://app.mural.co/t/moviles2848/m/moviles2848/1787283421729/17ef063eac21c4462dc6b2d2cb5275180b492fcc)

Yolanda is a university student who is actively trying to understand her own emotions.
She thinks emotional growth is possible with reflection and effort, but that difficult
situations turn into anger before she understands what is actually happening, and she
wonders why seemingly small situations affect her so deeply; she suspects there may be
unresolved emotional wounds behind her reactions. She sees people hiding their real
emotions behind simple answers such as "I'm fine", conversations about emotions that stay
superficial, and others redirecting the conversation back to their own experience instead
of helping her understand hers — and she notices that the same situation keeps affecting
her mood hours or even days later. She feels overwhelmed and confused when trying to name
what she is experiencing, frustrated when she cannot understand why something affected her
so strongly, guilty about situations where she believes she could have acted differently,
validated when someone genuinely listens, and hopeful about improving her emotional
awareness. She writes long messages or personal reflections after an interpersonal
conflict to organize her thoughts, talks to a trusted person when she needs help
understanding what happened, prays when she feels overwhelmed, listens to music outdoors
to calm down, delays responding to people while she is still angry, and reflects on
emotionally difficult situations once or twice a month.

### Juliana

<img width="702" alt="Empathy map — Juliana" src="https://github.com/user-attachments/assets/a99ed643-13b5-4d6d-88c7-867eab6d15d5" />

[Open in Mural](https://app.mural.co/t/felipeg1794/m/felipeg1794/1787288089775/b031c46340767dfc37dff52fe57b4793920f3749)

Juliana is a working professional who keeps her emotions out of the workplace. She thinks
therapy could help but that stigma holds her back, and that showing emotion openly is not
acceptable at work. She sees a culture where composure is the norm, no one following up
when someone seems off, and vague mental-health content on TikTok — plus her own
screen-time report showing hours of nightly scrolling. She feels lonely after answering
"normal" and moving on, and unsure whether what she feels is even worth bringing up. She
answers "good" by default, avoids raising her mood with coworkers or family, and watches
videos in bed until she falls asleep, two to three times a week.

### Sabrina

<img width="757" alt="Empathy map — Sabrina" src="https://github.com/user-attachments/assets/5e98e743-e694-459f-9b13-894e284f4572" />

[Open in Mural](https://app.mural.co/t/a96390/m/a96390/1787288321160/761c1f9ae8689319265421931571efb0a181c736)

Sabrina is emotionally open with people she trusts, but drained by everyone else. She
thinks the emotional burden is too much sometimes, that seeing a psychologist is
complicated and expensive, and she wonders whether she should just swallow her feelings;
she wishes she were not alone in critical moments. She sees people arriving drained after
work, others struggling with emotional intelligence, and no time or money for
appointments; her best friend is going through a breakup. She feels anxious disclosing
her feelings, safe and content after a good venting session with people she trusts, and
bad about the time she spends doomscrolling. She writes down her feelings to regulate
herself, gives mediocre answers to people outside her trusted circle, laughs to cover
things up, and spends whole days in bed when there are no plans.

---

## 5. From empathy maps to personas

A persona is a **category of user**, not a participant. Turning six maps into six
personas would have been a transcription, not an analysis, so the maps were grouped
first.

### The criterion

The grouping criterion is the one the MS3 material sets: categorise by **interests,
feelings, thoughts, desires and needs**, and check with the question *"what do these
people have in common? Do they share needs, motivations and desires?"*.

Applied to our six maps, the axis that separates them is **what each one is missing in
order to express what they feel**. Grouping by context, by dominant emotion or by author
does not meet the criterion — those are demographics, not needs.

### The grouping (2 + 3 + 1)

| Persona | Built from | Shared need |
|---|---|---|
| **Mariana** — "knows something is wrong, cannot tell what" | Empathy maps **Yolanda** + **Mariana** | To identify and narrow down what they feel. Neither can name it; both want the *why*, not a space to vent, and both want the understanding **in order to act** |
| **Valentina** — "wants to say it, and it costs her" | Empathy maps **Juliana** + **Sabrina** + **Laura** | A channel available in the moment and at no social cost. All three have professional help effectively blocked — by stigma, by cost, by a three-month wait — and all three keep what they feel private rather than saying it, defaulting to "normal", "good", or to nothing at all |
| **Sebastián** — "does not believe talking helps" | Empathy map **Sebastián**, alone | None. He is the only one who shares no need with anyone: he asks for no channel, no understanding, and does not recognise the problem |

Sebastián stays alone on purpose. Merging him into either group would mean inventing a
need his map does not have — exactly what the criterion forbids. His value is that he is
the **edge case**: he sets the hard constraints. Whatever we design for Mariana and
Valentina has to work without asking him to talk or to name anything. He leaves exactly
one door open — he wants to get closer to people at university — and his motivation is
belonging, not introspection.

### Groupings we considered and rejected

| Grouping | Why it fails |
|---|---|
| By context: students (5) vs. working professional (1) | Demographics, not need. It also splits Juliana from Sabrina and Laura, who are the three who genuinely share one |
| Binary: expresses (Yolanda, Sabrina) vs. does not express (the rest) | Produces two groups, not three, and puts together two people who need different things: one wants to *understand*, the other wants *to be heard* |
| By dominant emotion (anger / exhaustion / loneliness) | The emotions overlap across all six maps and do not produce actionable segments — you do not design "for anger" |
| By declared frequency | Only three of six maps have frequency data (almost daily · two to three times a week · once or twice a month). Useful to decide which persona is primary, not to group |
| One persona per map (six) | Fails the requirement of three, and contradicts the method: a persona is a category, not a participant |

---

## 6. Personas

> Ages, surnames and living arrangements are marked as **(assumed)**: they were not
> collected in the interviews and were added to give the persona a body. They are design
> assumptions, not findings.

### 6.1 Mariana — "knows something is wrong, cannot tell what"

<img width="1000" alt="Persona — Mariana" src="https://github.com/user-attachments/assets/cdd70d80-06f3-45c2-93c7-656a2d9c36f5" />

[Download PersonaMariana.drawio](https://github.com/user-attachments/files/31323488/PersonaMariana.drawio)

> **Where the motivations come from.** The *Desires and motivations* and *Why?* fields
> below are traced back to the two maps this persona is built from: **Mariana**, drawn from
> the P1 interview written up in [MS2](./MS2), and **Yolanda**, in the empathy maps
> section of this page. No motivation was kept that neither source supports.

**Basic info and demographics.** Mariana Restrepo *(surname assumed)*, 20 *(assumed)*,
undergraduate engineering student in Bogotá with a full course load, living with her
family *(assumed)*. Defining quote: *"I can't pin down the cause, and that's why I don't
know what to do about it."*

**Goals.** (1) Understand why a specific situation affected her, so she can act on it.
(2) React calmly in difficult moments instead of letting anger arrive first.

**Needs and expectations.** She needs to narrow several causes down to one, not a space
to vent; and to notice what she feels *while* it happens, not hours later.

**Desires and motivations.** She wants to stop carrying an exhaustion she treats as
permanent: the **Mariana** map records it as a baseline rather than the result of any one
day, and the interview behind that map describes a third-semester student who came
straight out of an intersemestral course with no holidays and jokes that she is
permanently tired. She wants to tell someone without turning her situation into their
burden — the same map has her holding back for exactly that reason. And she believes
emotional growth is possible with reflection and effort, which the **Yolanda** map states
directly.

**Why?** Because a good day can still end badly and leave her with nothing to point at. In
the interview behind the **Mariana** map, a cancelled class opened a six-hour gap in the
middle of her day and she still arrived home bored and with no energy; asked for the cause,
she could only call it *"a mix of many things"* she was unable to pin down. With no single
cause there is nothing to fix, so the feeling is never resolved. And because, in the
**Yolanda** map, the anger arrives before she understands what happened: she delays
answering people while she is still angry, and is left afterwards with guilt over a
situation she believes she could have acted differently in.

**Pain points.** No single label fits her day — overwhelmed, worried and hopeful at once.
The same situation keeps affecting her mood hours or days later. She answers "nothing" or
"I'm tired" automatically and nobody ever questions it. She holds back so as not to add
weight to people already carrying enough. She ends up on her phone in every idle moment,
feels relief for about thirty minutes, then guilt. And the two together: **she says that
talking to someone is what helps, and reaches for her phone instead of calling anyone** —
the distraction occupies the place of the conversation, so the conversation never happens.

**Environment.** Comfortable with mobile apps and uses her phone as her default device.
Checks her own screen time but does not act on it. Writes long personal reflections after
a conflict. Looks up emotional well-being content every few weeks. Android smartphone on
mobile data only, no backup Wi-Fi; a laptop for coursework *(assumed)*.

### 6.2 Sebastián — "does not believe talking helps"

<img width="1000" alt="Persona — Sebastián" src="https://github.com/user-attachments/assets/4c16f7c7-03a1-4ee5-abef-a5e2d57c2ddc" />

[Download PersonaSebastian.drawio](https://github.com/user-attachments/files/31323506/PersonaSebastian.drawio)

> This persona **asks for nothing**. His value is not being the target user, it is setting
> the limit: what we design for Mariana and Valentina must not require him to speak or to
> name what he feels.

**Basic info and demographics.** Sebastián Arenas *(surname assumed)*, 20 *(assumed)*,
undergraduate engineering student who moved to Bogotá to study and is living away from
his family for the first time. Defining quote: *"I just have to get used to it and move
forward."*

**Goals.** (1) Keep functioning and stay productive when something is emotionally off.
(2) Get closer to people at university and take part in campus life.

**Needs and expectations.** He needs to move forward without being asked to explain
himself, and a reason to be around people that is not about talking about feelings.

**Desires and motivations.** He prefers doing something productive over sitting with the
feeling, and protects others by keeping his problems away from them. He wants to belong —
this is the only door he leaves open.

**Why?** Because he assumes nobody can know more about his situation than he does, so
talking adds nothing; and because leaving home hurt more than he admitted at the time,
something he noticed only semesters later.

**Pain points.** His one attempt at professional help — university counselling — left him
feeling unsupported. A semester gets significantly heavier whenever something affects him
emotionally. He finds it hard to talk about emotions even with himself. He believes
sharing his problems would be inconsiderate. And the two together: **when something hurts
he starts a task instead of stopping to look at what happened**, so "adapt and keep going"
is not an attitude but a concrete behaviour — working is his way of not looking, and
nothing ever gets resolved.

**Environment.** Uses his phone for tasks, not for self-reflection. Would not open an app
that asks him to name what he feels. Leaves no written record of anything personal.
Responds to structure and short interactions rather than open prompts *(assumed)*. Android
smartphone *(assumed)*; laptop for coursework.

### 6.3 Valentina — "wants to say it, and it costs her"

<img width="1000" alt="Persona — Valentina" src="https://github.com/user-attachments/assets/9eda7d91-7278-4880-a9b9-9b5542c4ff6b" />

[Download ValentinaPersona.drawio](https://github.com/user-attachments/files/31323522/ValentinaPersona.drawio)

> **Context decision:** the two maps behind this persona live in different contexts (a
> working professional and a university student). We resolved it as a **final-year student
> who already works part-time**, which keeps the workplace composure norm from one map and
> the university life of the other without inventing anything. We record it here as a
> design decision, not as a finding.

**Basic info and demographics.** Valentina Ospina *(surname assumed)*, 22 *(assumed)*, in
her final semesters of engineering while working a part-time internship in Bogotá, living
with a partner *(assumed)*. Defining quote: *"I answer 'good' and move on. Then I feel
lonely."*

**Goals.** (1) Have somewhere to unload what she feels, at the moment she feels it.
(2) Keep being the person her friends lean on without running out of battery.

**Needs and expectations.** She needs an outlet that costs her nothing socially — no one
worrying, no one labelling her — and a way to recognise her own limit before she goes
silent on everyone.

**Desires and motivations.** She wants to say what she really feels without others
worrying too much, and she wants help now, not in three months when her appointment comes
up. She feels genuinely happy when people trust her with their feelings.

**Why?** Because professional help is blocked for her: stigma on one side, cost and a
three-month wait on the other. And because she gives support she never receives, until it
drains her and she cancels everything.

**Pain points.** She almost never finds someone available to listen when it actually
matters. She fears that speaking up often will make people see her as "always
struggling". She ignores calls from people close to her when she feels drained. She is
frustrated when she cannot help her friends. And the two together: **she isolates herself
when she is empty and fills the gap with screen time**, watching videos in bed most nights
knowing it does not help, which leaves her just as empty the next day.

**Environment.** Heavy, fluent phone user; social media is where she both escapes and
compares. Writes things down to regulate herself. Over-prepares before any appointment.
Finds mental-health content online surface-level and vague. Android smartphone
*(assumed)*; work laptop used during her shift.

---

## 7. Solution description

**Emotional Toolbox — a set of tools to challenge yourself, experiment, feel, and simply
flow with the process.**

### Why a toolbox and not a single feature

The interviews showed that emotional regulation is not one behaviour, it is many, and they
are not interchangeable. One participant plays music for hours, another writes in a
notebook, another reflects while cycling, another prefers speaking directly to the person
involved, and one of them does nothing at all because he does not believe talking helps.

A single-feature app — one journal, one chatbot, one mood tracker — works for whoever
happens to match that feature and is uninstalled by everyone else. A toolbox does not ask
users to change their strategy: it gives the strategy they already have a place to live,
and keeps the other tools one tap away for the day their own stops working.

### What is in the toolbox (first version)

| Tool | What it does | Idea on the board | Persona it serves |
|---|---|---|---|
| Emotion journal | Free writing after something happens, with optional prompts when the user does not know where to start | *Journal para escribir las emociones* · *Narrativa propia* | Mariana, Valentina |
| Emotion tracker | Very short logging of state, repeated over days, so patterns become visible without the user having to diagnose anything | *Tracker de emociones* | Mariana |
| Ambient sound and music | Brown noise and ambient music, selectable by the state the user is in | *Brown noise* · *Música ambiental* | All three |
| Breathing and grounding | Short guided exercises that need no words and no typing | *Métodos para respirar* · *Meditación* · *Yoga* | Sebastián |
| Anonymous vents | Post a short vent anonymously and receive reactions, with no identity attached and no thread to maintain | *Secretos* · *Vents anónimos* · *Reacciones* | Valentina |
| Bounded distraction | Light content with an explicit exit, so the pause ends on purpose instead of turning into two hours | *Videos de perritos* · *Emotional puzzles* | Mariana, Valentina |
| Challenges | Small self-directed challenges with progress, for users who engage with doing rather than with reflecting | *Habit tracker* · *Final bosses* · *Control workout* | Sebastián |
| Night guardrails | Optional limits on the apps the user reaches for in bed, set by the user, never imposed | *Bloqueos de apps* | All three |

The toolbox is open by design: adding a tool must not require redesigning the app. That
constraint is what makes the concept survive the fact that we do not yet know which tools
actually work for our users. The ideas we chose **not** to include, and why, are in
section 2.2.

### How it serves each persona

**Mariana** needs to narrow several causes down to one. The journal plus the tracker do
the narrowing for her over time: she does not have to diagnose her day, she only has to
record it, and the pattern emerges across days instead of being demanded in the moment.
This is insight 6 applied directly — the record has to be a by-product, not a task.

**Sebastián** will not talk and does not want to name anything. Every tool he is offered
works without words: breathing, sound, challenges, progress. Nothing in his path asks him
to explain himself, which is the condition his empathy map sets. The only door he leaves
open is belonging, so his entry point is the doing, not the disclosing.

**Valentina** needs an outlet at the moment she feels it, at no social cost. Anonymous
vents give her that without anyone worrying, labelling her, or following up — insight 8,
a space without a witness. The tracker gives her the second thing she needs: recognising
her own limit before she goes silent on everyone.

### Value proposition

For people who cannot name what they feel or cannot say it out loud, the Emotional
Toolbox is a mobile companion that meets them with the regulation strategy they already
use, and lends them a different one when it stops working — with no diagnosis, no
audience, and no obligation to talk.

### Quality attributes

The two course quality attributes are not decorations here, they are conditions for the
app to work at all:

- **Performance.** The user opens this app while already in a bad state, and it competes
  with a distraction that already relieves them in under a minute (insight 3). A tool that
  takes several seconds to become usable will not be used a second time.
- **Eventual connectivity.** The moments our users described — the bus home, bed at night,
  a hallway between classes — are exactly the moments with the worst connection, and 5 of
  6 participants carry mobile data with no backup Wi-Fi. Two of six abandon a task
  permanently when the network drops rather than retrying. Writing a vent or logging a
  state must be saved locally and synchronised later.

### Revenue model (preliminary)

Freemium: the core tools are free and permanently usable offline; a paid tier adds
extended history and additional tool packs. Two constraints we set on ourselves and want
on the record: **no advertising** and **no selling or sharing of user data**. An app whose
revenue depends on keeping an emotionally vulnerable user on screen would contradict its
own purpose.

---

## 8. Assumptions and open questions

We prefer to state these rather than let them pass as findings:

1. **Ages, surnames and living arrangements were not collected.** They are marked as
   assumed in section 6.
2. **Traceability is uneven.** Only one of the six empathy maps cites the interview and
   timestamp each observation came from. We are collecting the sources for the other five.
3. **Nobody was observed.** Everything is self-reported over WhatsApp, so the durations
   ("thirty minutes", "one to four hours") are the participants' estimates, not measurements.
4. **Consent.** Two participants gave explicit consent to be quoted. We are requesting it
   in writing from the rest before any direct quotation is published here.

---

## 9. Participation

### 9.1 Contributions

| Member | Contribution to MS3 | Evidence |
|---|---|---|
| Felipe Gaitán | Empathy map (Juliana) · brainstorming sessions 1 and 2 | [Mural](https://app.mural.co/t/felipeg1794/m/felipeg1794/1787288089775/b031c46340767dfc37dff52fe57b4793920f3749) |
| Laura Martínez | Empathy map (Yolanda) · brainstorming sessions 1 and 2 | [Mural](https://app.mural.co/t/moviles2848/m/moviles2848/1787283421729/17ef063eac21c4462dc6b2d2cb5275180b492fcc) |
| Yefran Céspedes | Empathy map (Laura) · brainstorming sessions 1 and 2 | [Mural](https://app.mural.co/t/uniandes2256/m/uniandes2256/1787327028963/9b1e29d38dcd4b5cf5bd87be2bf6aaeec1e29bf5) |
| Gabriel Guevara | Empathy map (Sabrina) · brainstorming sessions 1 and 2 | [Mural](https://app.mural.co/t/a96390/m/a96390/1787288321160/761c1f9ae8689319265421931571efb0a181c736) |
| Laura Avelino | Empathy map (Sebastián) · proposed the problem · brainstorming sessions 1 and 2 | [Mural](https://app.mural.co/t/laura2727/m/laura2727/1787278176744/4fcc285ea53553d86308b7c7b765dfa1d7eaeeb1) |
| David Forero | Empathy map (Mariana) · grouping analysis from empathy maps to personas · the three persona diagrams · brainstorming sessions 1 and 2 | [Mural](https://app.mural.co/t/davideliasforerocobos4062/m/davideliasforerocobos4062/1787283529889/72dd7c110b79c0883761215b6a5baf06911c5a70) |

### 9.2 Issues tracking this deliverable

| Issue | What it tracks | Assigned to |
|---|---|---|
| [#12 — Explicación del brainstorm y subir evidencias](https://github.com/ISIS3510-202620-S3-G31/design/issues/12) | Documenting how divergence and convergence were run, and uploading the evidence (sections 2.1 and 2.2) | All six members |
| [#13 — Explicación de la solución elegida](https://github.com/ISIS3510-202620-S3-G31/design/issues/13) | Explaining what the Toolbox is, what it contains and why it was chosen (section 7) | All six members |
| [#14 — Corrección de las situaciones What–How–Why (MS2)](https://github.com/ISIS3510-202620-S3-G31/design/issues/11) | Completing the fourth situation in every interview and unifying the section into a single table format including the "Who" dimension | All six members |

### 9.3 Brainstorming sessions

Both sessions are documented in section 2.1. The recordings are the evidence of how each
one was run and who took part.

| Session | Format | Recording |
|---|---|---|
| Session 1 | Virtual brainwriting, one colour-coded column per author | [Recording](https://youtu.be/CMT9LtgwTuM) |
| Session 2 | In-person whiteboard, free association with clustering | [Recording](https://youtu.be/9UFpP53JC7o) |