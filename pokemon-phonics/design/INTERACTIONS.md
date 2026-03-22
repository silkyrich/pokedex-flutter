# Pokemon Phonics - Interaction Design

## Design Principles for 5-8 Year Olds

1. **Big targets** - minimum 60pt tap zones, ideally 80pt for primary actions
2. **No reading required to navigate** - icons, colours, and spatial memory over text menus
3. **Immediate feedback** - every tap produces a visual + haptic response
4. **Forgiving input** - no precision required, generous hit boxes
5. **No failure states** - wrong answers get encouragement, not punishment
6. **Short sessions** - 5-minute episodes, natural stopping points
7. **Audio support** - tap any word to hear it spoken (iOS TTS)

## PokeAPI as Content Source

### What We Get (per Pokemon)

| Field | Example (Charmander) | Use in App |
|-------|---------------------|------------|
| name | charmander | Core phonics word |
| genera | Lizard Pokemon | Category label |
| flavor_text | "The flame on its tail shows the strength of its life force." | Reading passages |
| color | red | Visual theming |
| shape | upright | Silhouette generation |
| habitat | mountain | Story context |
| cries (audio) | .ogg URL | Reward sound effect |
| evolution_chain | Charmander → Charmeleon → Charizard | Progression unlock |
| types | fire | Categorisation |
| stats | HP 39, Attack 52... | Number reading practice |

### Flavor Text as Reading Material

PokeAPI provides 15-20 English flavor text entries per Pokemon across game versions. These are naturally at a suitable reading level:

> "The flame at the tip of its tail makes a sound as it burns. You can only hear it in quiet places."

This is perfect: short sentences, concrete imagery, words a Pokemon fan wants to read. Each Pokemon entry gives us multiple passages to choose from, selecting for reading level.

### Content Strategy

**Tier 1: PokeAPI flavor text** (available now, 1000+ Pokemon x 15+ entries each)
- Primary reading material for "Pokedex Mode"
- Select best entries per Pokemon for target reading level
- Clean up formatting (remove ALL CAPS, normalise punctuation)

**Tier 2: Adapted anime episodes** (requires SRT processing)
- Longer narrative content for "Story Mode"
- Higher effort to produce but more engaging
- Phase 2 content

This means we can ship a complete app with Tier 1 content alone.

## Core Interactions

### 1. Word Tap → Syllable Reveal

The primary interaction. Child reads a passage. Any word can be tapped.

```
Before tap:
┌─────────────────────────────────────┐
│ The flame on its tail shows the     │
│ strength of its life force.         │
└─────────────────────────────────────┘

Child taps "strength":
┌─────────────────────────────────────┐
│ The flame on its tail shows the     │
│ [STRENGTH] of its life force.       │
│                                     │
│    ┌──────┐  ┌──────┐              │
│    │ str  │──│ ength│              │
│    │ 🔊   │  │  🔊  │              │
│    └──────┘  └──────┘              │
│                                     │
│        🔊 "strength"               │
└─────────────────────────────────────┘
```

- Word enlarges and highlights
- Syllable tiles appear below with dividers
- Each syllable tile is tappable → plays that syllable sound (iOS TTS)
- Full word button plays the complete word
- Haptic tap feedback on each interaction
- Tap elsewhere to dismiss and continue reading

### 2. Syllable Snap (Gym Mode - solo)

Word appears. Child taps between letters to mark syllable boundaries.

```
┌─────────────────────────────────────┐
│         Where do the breaks go?     │
│                                     │
│    C H A R M A N D E R             │
│     ^ ^ ^ ^ ^ ^ ^ ^ ^              │
│    (tap the gaps!)                  │
│                                     │
│    ┌────────────────────┐           │
│    │  ⭐ ⭐ ⭐ (3 breaks) │           │
│    └────────────────────┘           │
└─────────────────────────────────────┘

Child taps after R and after N:
┌─────────────────────────────────────┐
│         Where do the breaks go?     │
│                                     │
│    C H A R | M A N | D E R         │
│                                     │
│    ✅ CHAR  ✅ MAN  ✅ DER          │
│                                     │
│    🎉 You got it!                  │
│    🔊 "Char - man - der"           │
└─────────────────────────────────────┘
```

- Stars hint at how many breaks to find
- Correct breaks animate into separate tiles
- Wrong breaks get a gentle wobble + "try again"
- On success: celebratory animation + cry audio plays

### 3. Sound Match (Gym Mode - solo)

"Which Pokemon starts with the same sound as..."

```
┌─────────────────────────────────────┐
│  Which starts with the same         │
│  sound as TREE? 🔊                  │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │ TROPIUS  │  │ GEODUDE  │        │
│  │ (grass)  │  │ (rock)   │        │
│  └──────────┘  └──────────┘        │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │ MACHOP   │  │ BULBASAUR│        │
│  └──────────┘  └──────────┘        │
│                                     │
└─────────────────────────────────────┘
```

- 4 Pokemon choices, one correct
- Type colour coding on cards (visual hint, not the answer)
- Wrong answer: card dims, gentle shake
- Right answer: card grows, Pokemon cry plays, confetti

### 4. Word Builder (Gym Mode - solo)

Drag syllable tiles into correct order.

```
┌─────────────────────────────────────┐
│        Build the Pokemon name!      │
│                                     │
│    ┌─────┐ ┌─────┐ ┌─────┐        │
│    │     │ │     │ │     │  ← drop │
│    └─────┘ └─────┘ └─────┘    zones│
│                                     │
│    Tiles (scrambled):               │
│    ┌─────┐ ┌─────┐ ┌─────┐        │
│    │ chu │ │ ka  │ │ Pi  │        │
│    └─────┘ └─────┘ └─────┘        │
│                                     │
│    Hint: ⚡ Electric type           │
└─────────────────────────────────────┘
```

- Drag and drop (with snap-to-slot for imprecise fingers)
- Also support tap-to-place (tap tile, tap slot) as alternative
- Capital letter on first syllable is a subtle hint
- Type icon as secondary hint
- Completion triggers Pokemon cry + entry added to Pokedex

### 5. Story Reading (Story Mode - with parent)

Page-by-page reading with parent confirmation.

```
┌─────────────────────────────────────┐
│  Episode 1: Charmander's Tail  📖  │
│                                     │
│  "Ash found a Charmander sitting    │
│  alone on a rock. Its tail flame    │
│  was very small."                   │
│                                     │
│  [any word tappable for syllables]  │
│                                     │
│         ┌──────────┐                │
│         │ 😊 Got it │  ← parent tap │
│         └──────────┘                │
│         ┌──────────┐                │
│         │ 🔄 Again │                │
│         └──────────┘                │
│                                     │
│  ◀ Page 2 of 6 ▶                   │
└─────────────────────────────────────┘
```

- Clean reading view, minimal chrome
- Any word tappable for syllable breakdown (same as interaction 1)
- Parent controls at bottom: "Got it" advances, "Again" replays
- Page progress dots
- End of episode: Pokemon "caught" + Pokedex entry unlocked

## Navigation Structure

```
┌─────────────────────┐
│     HOME SCREEN     │
│                     │
│  ┌─────┐ ┌─────┐   │
│  │📖   │ │🏋️   │   │
│  │Story│ │ Gym │   │
│  └─────┘ └─────┘   │
│                     │
│  ┌─────┐ ┌─────┐   │
│  │⚡   │ │📱   │   │
│  │Quick│ │Dex  │   │
│  └─────┘ └─────┘   │
│                     │
│  ⭐ Level 3         │
│  Pokemon: 12/151    │
└─────────────────────┘
```

- 4 big buttons, icon-driven
- Current level and collection count visible
- No text-heavy menus
- Settings accessible via parent-only gesture (e.g., long press corner)

## Reward & Progression

### Pokedex Collection
- Each Pokemon "caught" by completing its reading content
- Pokedex entry shows: name, type, flavor text they read, syllable breakdown
- Visual progress: filled vs empty Pokeball slots

### Gym Badges
- 8 badges matching phonics skill areas:
  1. CVC Badge (simple words)
  2. Blend Badge (bl, cr, str...)
  3. Digraph Badge (ch, sh, th...)
  4. Long Vowel Badge
  5. R-Controlled Badge
  6. Multi-Syllable Badge
  7. Silent E Badge
  8. Champion Badge (mixed skills)

### Daily Streaks
- Simple flame counter (thematic!)
- "Your reading flame has burned for 5 days!"
- Gentle - missing a day doesn't reset, just pauses

## Audio Design

| Event | Sound |
|-------|-------|
| Tap a word | Soft pop + haptic |
| Tap a syllable | TTS speaks syllable + light haptic |
| Correct answer | Chime + Pokemon cry (from PokeAPI) |
| Wrong answer | Soft wobble sound (not punishing) |
| Complete episode | Pokeball catch sound + fanfare |
| Earn badge | Level-up jingle |

iOS TTS (AVSpeechSynthesizer) for all word/syllable audio.
Pokemon cries from PokeAPI audio URLs as reward sounds.

## Accessibility

- VoiceOver support throughout
- Dynamic Type for all text
- High contrast mode
- Reduced Motion support (disable animations)
- No colour-only information (shapes + colours for types)
- Switch Control compatible (all interactions via tap, no mandatory drag)
