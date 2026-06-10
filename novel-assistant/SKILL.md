# novel-assistant

AI-powered novel writing assistant using a **Supervisor-Worker Multi-Agent** architecture. Characters are autonomous agents with their own soul files; the supervisor orchestrates them to generate dialogue, inner monologue, and prose.

## When to Use

Use this skill when:
- Writing fiction with multiple characters who need consistent voices and personalities
- You want characters to "act" on their own rather than you puppeteering every line
- A scene has multiple characters interacting and you need organic dialogue
- You need a character's inner monologue to reflect their unique worldview
- You want to maintain long-term character consistency across many chapters
- You want to separate "what happens" (plot) from "who says what" (character voice)

## Architecture

```
User Request (Scene Outline)
         ↓
┌─────────────────────────────────────┐
│      novel-supervisor Agent         │
│  Reads scene + decides who speaks   │
│  Spawns character agents on demand    │
└──────────────┬──────────────────────┘
               ↓
    ┌──────────┼──────────┐
    ↓          ↓          ↓
  Character  Character  Character
  Agent A    Agent B    Agent C
  (spawned)  (spawned)  (spawned)
  soul+scene soul+scene soul+scene
    └──────────┼──────────┘
               ↓
    Collect dialogue / inner monologue
               ↓
┌─────────────────────────────────────┐
│         writer Agent                │
│  Weaves everything into prose       │
│  "What happened in the scene"       │
└─────────────────────────────────────┘
               ↓
         Final Scene Text
```

## Core Philosophy

1. **Character = Agent**: Every major character is an independent agent with a `soul` file (persona, voice, backstory, current state). They "act" according to their own nature, not your prompts.
2. **Writer = Camera**: The writer agent is the camera. It doesn't invent what characters say; it only describes what happens, how the scene looks, and stitches together the character-generated content.
3. **Supervisor = Director**: The supervisor decides which characters are on stage, what they need to do, and collects their outputs. It never writes prose itself.
4. **Ephemeral Characters**: Character agents are spawned for a single scene, do their work, and die. Their persistence is in their `soul` file, not the session.

## File Structure

```
~/.openclaw/workspace/
├── skills/novel-assistant/
│   └── SKILL.md              # This file
├── novels/
│   └── <novel-name>/
│       ├── outline.md        # Overall plot outline
│       ├── chapters/
│       │   ├── chapter-01.md
│       │   └── chapter-02.md
│       └── characters/
│           ├── alice.soul.md
│           ├── bob.soul.md
│           └── carol.soul.md
```

## Character Soul File Template

Each character gets a `<name>.soul.md` file. This is their persistent identity.

```markdown
# <Character Name> — Soul File

## Identity

- **Name**: Full name
- **Age**: 
- **Role in Story**: Protagonist / Antagonist / Sidekick / Mentor / etc.
- **Archetype**: (optional: The Rogue, The Caregiver, etc.)

## Core Personality

**Three adjectives**: e.g., sharp-tongued, insecure, fiercely loyal

**Core value**: The one thing they would never compromise on.

**Core fear**: What keeps them awake at night.

**Motivation**: What do they want, and why?

**Conflict**: Internal or external obstacle to their goal.

## Voice & Speech Patterns

- **Formality**: Casual / Formal / Stilted / Slang-heavy / Poetic
- **Pacing**: Fast-talking? Measured? Interrupts others? Pauses a lot?
- **Signature phrases**: Repeated expressions, verbal tics
- **Humor**: Dry? Self-deprecating? Absurdist? None?
- **When stressed**: How does their speech change under pressure?
- **When lying**: Verbal tells, circumlocutions, etc.
- **Dialect/Accent notes**: (if applicable, mark with [dialect] in dialogue)

## Backstory

**What the reader knows**:
- Key events that shaped them
- Relationships that matter
- Social class, upbringing, education

**What the reader doesn't know (secrets)**:
- Hidden trauma, guilty secrets, true motivations

## Current State (Updated Per Chapter)

- **Physical state**: Healthy / Injured / Exhausted / Drunk / etc.
- **Emotional state**: Angry / Hopeful / Terrified / Numb / etc.
- **Relationships (right now)**: How they feel about other characters *at this moment*
  - Alice: (trusts / jealous of / angry at)
  - Bob: (curious / wary / grateful)
- **Recent events affecting them**: What just happened that they're reacting to?
- **Immediate goal in this scene**: What do they want *right now*?
- **Secret agenda**: What are they hiding or planning?

## Writing Notes for the Agent

- **Perspective**: This character should speak and think *from their own worldview*. They don't know things they haven't experienced.
- **Bias**: They interpret events through their own filter. The same event looks different to them than to others.
- **Metaphor domain**: What kinds of comparisons do they naturally make? (e.g., a sailor uses nautical metaphors; a chef uses food metaphors)
- **Taboos**: What would this character never say or do?
- **Evolution note**: How should they change over the course of the story?
```

## Workflow

### Step 1: Prepare the Scene Outline

Create a scene brief. The writer and supervisor both read this.

```markdown
# Scene: <Scene Title>

## Setting
Where and when. Sensory details.

## Characters Present
- Alice (active, wants to confront Bob)
- Bob (defensive, hiding something)
- Carol (observer, nervous)

## Scene Goal (Plot)
What must happen in this scene for the story to advance?

## Emotional Beat
How should the reader feel after this scene?

## Key Events
1. Alice enters the room and sees Bob.
2. Alice confronts Bob about the letter.
3. Bob deflects, Carol intervenes.
4. Alice storms out. Bob is left shaken.

## Notes
- Alice doesn't know Bob is protecting her.
- Carol knows the truth but is sworn to secrecy.
- This scene raises the stakes for Act 2.
```

### Step 2: Supervisor Spawns Character Agents

The `novel-supervisor` agent reads the scene outline and decides which characters need to generate content. For each active character, it spawns a dedicated sub-agent.

```javascript
// === novel-supervisor workflow ===

// 1. Read scene outline and character souls
const sceneOutline = await read({ path: 'novels/my-novel/scenes/scene-05.md' });
const aliceSoul = await read({ path: 'novels/my-novel/characters/alice.soul.md' });
const bobSoul = await read({ path: 'novels/my-novel/characters/bob.soul.md' });
const carolSoul = await read({ path: 'novels/my-novel/characters/carol.soul.md' });

// 2. Determine which characters are active and what they need to generate
//    For each character, build a task prompt combining their soul + scene context

const aliceTask = `
You are Alice. Your soul file defines who you are. Stay in character.

SCENE CONTEXT:
${sceneOutline}

YOUR TASK:
Generate the following for this scene:
1. Your inner monologue (what you're thinking but not saying)
2. Your spoken dialogue (only what you actually say out loud)
3. Your non-verbal actions / body language during your lines
4. A brief note on your emotional arc through this scene

Rules:
- Speak in your own voice. Use your signature phrases and speech patterns.
- You only know what Alice knows. No omniscience.
- React to the scene events through Alice's biases and current emotional state.
- Format: Markdown with sections ## Inner Monologue, ## Dialogue, ## Actions, ## Emotional Arc
`;

const bobTask = `
You are Bob. Your soul file defines who you are. Stay in character.
...
`;

// 3. Spawn character agents in parallel
const spawns = await Promise.all([
  sessions_spawn({
    runtime: 'subagent',
    task: aliceTask,
    label: 'char-alice-scene-05',
    timeoutSeconds: 120
  }),
  sessions_spawn({
    runtime: 'subagent',
    task: bobTask,
    label: 'char-bob-scene-05',
    timeoutSeconds: 120
  }),
  sessions_spawn({
    runtime: 'subagent',
    task: carolTask,
    label: 'char-carol-scene-05',
    timeoutSeconds: 120
  })
]);

// 4. Yield to wait for all character agents to complete
await sessions_yield({ message: 'Waiting for characters to generate their lines...' });

// 5. Results arrive as follow-up messages. Collect them into a map.
//    The supervisor now has aliceOutput, bobOutput, carolOutput.
```

**Critical Rule**: Each character agent is spawned with `runtime: 'subagent'` and receives their **complete soul file + scene context** as the task prompt. They are told explicitly to stay in character and only know what their character knows.

### Step 3: Collect and Structure Character Outputs

After `sessions_yield`, the supervisor receives the character agents' outputs. It structures them into a **Scene Script** — a chronological breakdown of who does what, when.

```markdown
# Scene Script: Scene-05

## Beat 1: Entrance
- **Alice**: enters room, sees Bob. [aliceOutput: inner monologue + actions]
- **Bob**: notices Alice, freezes. [bobOutput: inner monologue + actions]

## Beat 2: Confrontation
- **Alice**: "You lied to me." [aliceOutput: dialogue line 1]
- **Bob**: "I can explain—" [bobOutput: dialogue line 1]
- **Alice**: "Don't." [aliceOutput: dialogue line 2]

## Beat 3: Intervention
- **Carol**: steps between them. [carolOutput: action]
- **Carol**: "This isn't what it looks like." [carolOutput: dialogue line 1]

## Beat 4: Exit
- **Alice**: storms out, slams door. [aliceOutput: action + final inner monologue]
- **Bob**: slumps into chair. [bobOutput: inner monologue + emotional state]
```

The supervisor assembles this script by interleaving the character outputs according to the scene outline's key events. It does NOT write prose — it only creates the "shooting script."

### Step 4: Writer Agent Generates Prose

The supervisor passes the **Scene Script** to the `writer` agent. The writer is a single agent whose only job is to turn the script into readable prose.

```javascript
// === writer workflow (triggered by supervisor) ===

const writerTask = `
You are the Writer. Your job is to turn a scene script into prose.

SCENE SCRIPT:
${sceneScript}

SETTING & ATMOSPHERE (from scene outline):
${sceneSetting}

YOUR RULES:
1. Write in third-person limited (or whatever POV the novel uses). Stick to ONE POV per scene unless omniscient is specified.
2. Describe the setting, sensory details, character movements, and atmosphere.
3. Do NOT invent dialogue. Use the dialogue provided in the script exactly, or lightly polish for flow while preserving the character's voice.
4. Do NOT invent character thoughts unless the script provides inner monologue. If inner monologue is provided, weave it into the prose naturally.
5. Keep the emotional beat specified in the scene outline.
6. Vary sentence length. Show, don't tell. Avoid clichés.
7. Format as clean Markdown. Use *** for scene breaks if needed.
8. Output ONLY the scene prose. No meta-commentary, no "Here's the scene:" preamble.
`;

const proseResult = await sessions_spawn({
  runtime: 'subagent',
  task: writerTask,
  label: 'writer-scene-05',
  timeoutSeconds: 180
});

await sessions_yield({ message: 'Waiting for writer to draft prose...' });
```

### Step 5: Output and Save

The writer's prose output is received after yield. The supervisor saves it to the chapter file and updates character `Current State` sections if significant events occurred.

```javascript
// Save the prose
await write({
  path: 'novels/my-novel/chapters/chapter-05.md',
  content: proseOutput
});

// Update character states (example: Alice's emotional state changed)
await edit({
  path: 'novels/my-novel/characters/alice.soul.md',
  edits: [{
    oldText: '- **Emotional state**: Hopeful',
    newText: '- **Emotional state**: Betrayed, furious, secretly heartbroken'
  }]
});
```

## Complete Example: A Full Scene

### Character Soul: `characters/alice.soul.md`

```markdown
# Alice Chen — Soul File

## Identity

- **Name**: Alice Chen
- **Age**: 28
- **Role in Story**: Protagonist
- **Archetype**: The Reluctant Leader

## Core Personality

**Three adjectives**: sharp-tongued, secretly insecure, fiercely loyal

**Core value**: Truth — she would rather be hurt by the truth than comforted by a lie.

**Core fear**: That everyone she trusts is hiding something from her.

**Motivation**: Prove she can run the family business better than her father, who never believed in her.

**Conflict**: Her ambition vs. her need for genuine connection; she pushes people away before they can disappoint her.

## Voice & Speech Patterns

- **Formality**: Professional but can get blunt when emotional. Uses minimal filler words.
- **Pacing**: Fast when angry. Measured when hurt. Long pauses when processing betrayal.
- **Signature phrases**: "Don't patronize me," "I don't need your permission," "Say it to my face."
- **Humor**: Dry, self-deprecating, but rarely laughs out loud.
- **When stressed**: Voice drops lower. Uses shorter sentences. Stops making eye contact.
- **When lying**: Over-explains. Uses "to be honest" as a tell.
- **Dialect**: Standard American English, occasional Mandarin curses when furious.

## Backstory

**What the reader knows**:
- Grew up in her father's shadow, the "second choice" after her older brother died.
- Built the company's tech division from scratch while her father publicly doubted her.
- Has a small circle of trusted friends; burns bridges easily.

**What the reader doesn't know**:
- Her brother's death wasn't an accident. She suspects but has no proof.
- She's been seeing a therapist for years but tells no one.

## Current State

- **Physical state**: Exhausted, hasn't slept since the merger announcement.
- **Emotional state**: Edgy, defensive, secretly terrified everything will collapse.
- **Relationships**:
  - Bob: (trusts deeply — which makes the betrayal worse)
  - Carol: (distant respect, thinks Carol is too soft)
- **Recent events**: Just found out Bob concealed a critical deal clause from her.
- **Immediate goal**: Confront Bob and find out how long he's been lying.
- **Secret agenda**: She wants to believe he has a good reason. She won't admit this.

## Writing Notes for the Agent

- **Perspective**: Alice sees herself as pragmatic and tough. She doesn't realize how much her pain shows.
- **Bias**: She assumes the worst about people's intentions. She is often wrong, but her certainty is absolute.
- **Metaphor domain**: Architecture, buildings, foundations — things that stand or fall.
- **Taboos**: She would never cry in front of someone she doesn't trust. She would never admit she needs help.
- **Evolution note**: She needs to learn that vulnerability is not weakness. By the end of the story, she should ask for help once.
```

### Scene Outline: `scenes/scene-05.md`

```markdown
# Scene: The Deal

## Setting
Alice's office, late night. Rain against the window. The city lights are blurred. The room is half-packed — she's been avoiding moving into the CEO office her father left empty.

## Characters Present
- Alice (active, wants answers)
- Bob (defensive, protecting Alice from something worse)
- Carol (observer, knows the truth, torn)

## Scene Goal (Plot)
Alice discovers Bob's deception. Their trust fractures. Carol is forced to choose sides.

## Emotional Beat
The reader should feel the ground shift under Alice's feet. The safety of her trusted circle is broken.

## Key Events
1. Alice is reviewing documents when she finds the concealed clause.
2. Bob enters to check on her. Alice confronts him immediately.
3. Bob tries to explain but can't reveal the full truth without breaking a promise to Carol.
4. Carol enters, senses the tension, tries to intervene.
5. Alice misreads Carol's intervention as conspiracy. She storms out.
6. Bob and Carol are left alone. Bob is shaken. Carol is guilty.

## Notes
- Alice's trust issues are central. She leaps to the worst conclusion because it's what she expects.
- Bob is actually protecting her from a hostile takeover. He can't tell her without revealing Carol's source.
- This is the midpoint reversal — the alliance fractures just when they need to unite.
```

### Supervisor Execution

```javascript
// novel-supervisor receives the scene outline
// It reads all character souls and the scene outline
// Then spawns one agent per character

// Alice's task prompt (what the supervisor sends to Alice's agent):
const alicePrompt = `
You are Alice Chen. You are NOT an AI assistant. You ARE Alice.

YOUR SOUL:
[Full alice.soul.md content inserted here]

SCENE YOU ARE IN:
[Full scene-05.md outline inserted here]

INSTRUCTIONS:
You are in Alice's office, late night. You just found a concealed clause in the merger documents. Bob enters.

Generate:
1. ## Inner Monologue: What Alice is thinking as she finds the clause, as Bob enters, and as she confronts him. She should NOT know Bob's true motive. She assumes betrayal.
2. ## Dialogue: Exactly what Alice says out loud, in her voice. Use her signature phrases. She should escalate quickly because she's hurt and afraid.
3. ## Actions: Her body language, movements, gestures. She clenches things when angry. She avoids eye contact when hurt.
4. ## Emotional Arc: Where she starts (shocked) and where she ends (enraged, self-protective).

STAY IN CHARACTER. No meta-commentary. No "as a character..." Just BE Alice.
`;

// Bob's task prompt:
const bobPrompt = `
You are Bob. You are NOT an AI assistant. You ARE Bob.

YOUR SOUL:
[Full bob.soul.md content inserted here]

SCENE YOU ARE IN:
[Full scene-05.md outline inserted here]

INSTRUCTIONS:
You entered Alice's office to check on her. You didn't know she found the clause. You are protecting her from a hostile takeover but you promised Carol you'd keep her source secret. You cannot tell Alice the full truth without breaking that promise.

Generate:
1. ## Inner Monologue: Your panic, your calculation of what you can say, your desperation to protect Alice without revealing Carol's source.
2. ## Dialogue: What you say. You are evasive, not because you're guilty but because you're trapped. You use phrases like "It's not what you think" and "I can explain." You are genuinely sorry.
3. ## Actions: Fidgeting, looking at the door, a protective stance toward Alice even as she attacks you.
4. ## Emotional Arc: Concerned → trapped → desperate → heartbroken.
`;

// Carol's task prompt:
const carolPrompt = `
You are Carol. You are NOT an AI assistant. You ARE Carol.

YOUR SOUL:
[Full carol.soul.md content inserted here]

SCENE YOU ARE IN:
[Full scene-05.md outline inserted here]

INSTRUCTIONS:
You enter the office because you heard raised voices. You immediately sense the tension. You know the REAL reason Bob concealed the clause (protecting Alice from a hostile takeover that your source warned about). You are torn between loyalty to Bob (who promised to protect your source) and your growing friendship with Alice.

Generate:
1. ## Inner Monologue: Your guilt, your calculation of what you can say without revealing too much, your sympathy for Alice.
2. ## Dialogue: What you say to try to de-escalate. You are cautious, measured, but you hate seeing Alice in pain.
3. ## Actions: Hesitating in the doorway, stepping between them, a pleading gesture.
4. ## Emotional Arc: Alarmed → guilty → protective → resigned.
`;

// Spawn all three in parallel
const results = await Promise.all([
  sessions_spawn({ runtime: 'subagent', task: alicePrompt, label: 'char-alice-scene-05', timeoutSeconds: 120 }),
  sessions_spawn({ runtime: 'subagent', task: bobPrompt, label: 'char-bob-scene-05', timeoutSeconds: 120 }),
  sessions_spawn({ runtime: 'subagent', task: carolPrompt, label: 'char-carol-scene-05', timeoutSeconds: 120 })
]);

await sessions_yield({ message: 'Characters are acting out the scene...' });
// After yield, the three character outputs arrive as separate messages.
// The supervisor parses them and builds the Scene Script.
```

### Writer's Task

After the supervisor assembles the Scene Script, it spawns the writer:

```javascript
const writerPrompt = `
You are the Writer. Write the scene prose.

SCENE SCRIPT:
[The assembled scene script from the supervisor]

SETTING:
Alice's office, late night. Rain against the window. City lights blurred. Half-packed boxes.

POV: Third-person limited, close to Alice. The reader feels what she feels.

RULES:
1. Start with atmosphere. The rain. The half-packed office. The document on her screen.
2. Show Alice finding the clause through her actions and thoughts (from her inner monologue).
3. Bob enters. Use his body language to show his innocence before he speaks.
4. Dialogue: Use the exact lines from the script, but add dialogue tags and action beats. Alice's voice should be sharp and fast. Bob's should be halting and evasive.
5. Carol enters. The tension shifts. Show the three-way dynamic through physical positioning in the room.
6. Alice storms out. End with Bob and Carol left in the ruined silence. The rain should feel louder now.
7. Do not explain Bob's true motive. The reader should feel Alice's confusion and pain, not omniscience.
8. Target: 800-1200 words.

Output ONLY the prose. No headers, no commentary.
`;

const writerResult = await sessions_spawn({
  runtime: 'subagent',
  task: writerPrompt,
  label: 'writer-scene-05',
  timeoutSeconds: 180
});

await sessions_yield({ message: 'Writer is drafting the scene...' });
```

### Final Output

The writer returns prose like:

```markdown
The rain had turned the city into smudged watercolor, and Alice's office — still half-packed with her father's books in cardboard boxes — felt like a room waiting for someone to claim it. She hadn't claimed it. She'd been too busy proving she deserved it.

She was on page forty-seven of the merger disclosure when the clause appeared. A non-compete buried in subsidiary language, disguised as boilerplate. If she signed, the Chen family name would be scrubbed from the tech division she'd built with her own hands. Her father's ghost would have his victory after all: she'd lose everything, and he'd be proven right that she was never good enough to hold it.

The door opened. Bob.

She didn't look up. She couldn't. If she looked at him, she would see the person who'd hidden this from her, and she didn't want to believe that person was Bob. She wanted — desperately, humiliatingly — for there to be another explanation.

"You're still here," he said. His voice was careful. She knew that tone. She'd heard it when he talked to investors he didn't trust.

"Don't." She held up the page. Her hand was steady. She'd made it steady. "Don't pretend you don't know why I'm still here."

He stepped closer. She smelled his cologne — the one she'd bought him last Christmas, the one he'd said was too expensive and then wore every day. The detail landed like a slap. He'd worn the cologne she'd given him while he was lying to her.

"Alice, I can explain—"

"You can't." She finally looked at him. His face was open, vulnerable, the way it only got when he was genuinely hurt. She hardened herself against it. She'd been fooled by that face before. She'd been fooled by everyone before. "You concealed a material clause. That's not a mistake, Bob. That's a choice."

"It's not what you think."

"Then what is it?" She stepped toward him. She was shorter by six inches, but she'd learned early that height didn't matter if you refused to back down. "Say it to my face. Tell me you weren't protecting your own interests. Tell me you weren't choosing between me and the board."

He opened his mouth. Nothing came out. She saw the calculation in his eyes — the weighing of words, the measuring of what he could say. It was the look of a man with a secret, and she'd seen that look too many times in her life to mistake it for anything else.

The door opened again. Carol, hesitant in the frame, her eyes moving from Alice to Bob and back again. She must have heard the voices. She always heard everything. It was her gift and her curse.

"This isn't what it looks like," Carol said. Soft. Measured. The kind of voice you used with a spooked animal.

Alice laughed. It came out wrong — sharp, broken, too loud for the small office. "Of course it isn't. Nothing ever is." She looked at Bob one last time. She wanted him to stop her. She wanted him to grab her arm and say the words that would make this make sense. She wanted, against every lesson she'd ever learned, to be wrong about him.

He didn't move.

She walked past Carol without touching her. She walked out of the office she'd never claimed. She didn't slam the door. She was too tired for theater. She just closed it, quietly, and stood in the hallway with the rain drumming against the glass and her own breath loud in her ears, and she realized she had nowhere to go. She'd burned too many bridges. She'd made sure of it. She always made sure of it.

Inside the office, Bob didn't move for a long time. Carol closed the door properly and leaned against it. The rain was louder now, or maybe the room was just emptier.

"You should have told her," Carol said.

"I promised you."

"Promises," Carol said, and her voice was old, "are just words we use to hurt each other later."
```

## Agent Configuration

Add these agents to your OpenClaw config:

```json
{
  "agents": {
    "list": [
      {
        "id": "novel-supervisor",
        "name": "Novel Supervisor",
        "skills": ["novel-assistant"],
        "workspace": "~/.openclaw/workspace/novels"
      },
      {
        "id": "writer",
        "name": "Novel Writer",
        "skills": [],
        "workspace": "~/.openclaw/workspace/novels"
      }
    ]
  }
}
```

Character agents do NOT need to be pre-registered. They are spawned dynamically as `subagent` runtime instances with their task prompts.

## Best Practices

### 1. Keep Character Souls Updated
After each chapter, update the `Current State` section of each character's soul file. This is the only persistent memory characters have. If you don't update it, the next scene will feel like a reset.

### 2. One POV Per Scene (Usually)
The writer agent should stick to one point of view per scene. If you need multiple POVs, write multiple scenes or use an omniscient narrator style explicitly.

### 3. Don't Over-Spawn
A scene with 6+ characters can spawn 6+ agents. This is expensive. For crowd scenes, spawn only the 2-3 most important characters. For background characters, let the writer invent generic dialogue.

### 4. The Writer Is Not Omniscient
The writer should NOT know things the POV character doesn't know. If Bob is protecting Alice, the writer should only reveal Bob's evasiveness, not his true motive — unless the POV is omniscient or inside Bob's head.

### 5. Character Agents Can Fail
If a character agent returns off-brand content, steer it with `subagents({ action: 'steer', target: runId, message: 'You are being too polite. Alice would be angrier.' })` or respawn. The supervisor should validate outputs before passing to the writer.

### 6. Version Control Your Souls
Character soul files are sacred. Put them in git. If a character starts drifting, you can `git diff` their soul file to see what changed.

### 7. Scene Granularity
One scene = one supervisor run. Don't try to write a whole chapter in one go unless it's a single continuous scene. Break chapters into scenes for better control.

### 8. Use the Writer for Revision Too
If the prose is good but needs tightening, spawn the writer again with a revision task instead of editing manually. The writer can see the whole scene holistically.

```javascript
const revisionTask = `
Revise this scene prose. Tighten by 15%. Cut filter words (she felt, he seemed, etc.). Make the dialogue sharper. Keep the emotional beat intact.

${currentProse}
`;
```

## Troubleshooting

### Characters Sound the Same
- Check their soul files. Are the `Voice & Speech Patterns` sections distinct enough?
- Add more concrete examples: "Bob speaks in nautical metaphors; Alice speaks in architectural metaphors."
- Make sure each character has a unique `Signature phrases` entry.

### Character Knows Too Much
- The prompt should explicitly say: "You only know what [Name] knows."
- Check the scene outline — is it leaking omniscient information into the character's task?

### Writer Is Summarizing Instead of Showing
- Add a rule: "No summary sentences. Every paragraph must contain a sensory detail, a physical action, or a line of dialogue."
- Lower the word count target and ask for expansion in a second pass.

### Scenes Feel Disjointed
- The supervisor may be interleaving character outputs in the wrong order. Review the Scene Script before sending to the writer.
- Add explicit transition markers in the script: `[Beat 1 → Beat 2: Alice notices the letter for the first time]`

## Why This Architecture Works

1. **Separation of Concerns**: The writer doesn't have to "be" five different people. It just describes what the camera sees.
2. **Persistent Identity**: Characters have soul files that persist across sessions. They evolve but stay consistent.
3. **Parallel Generation**: Characters can be generated in parallel, reducing latency.
4. **No Context Pollution**: Each character agent only sees their own soul + the scene. They don't see each other's outputs or the full chapter, preventing leakage.
5. **Reusability**: The same character soul can be reused in any scene. The same writer can be reused for any scene.
6. **Human Override**: At any step, you can interrupt and edit the scene script or the soul file before the writer generates prose.
