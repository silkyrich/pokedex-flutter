# Pokemon Phonics - Design Document

**Platform**: iOS (iPhone + iPad), Native Swift
**Target**: Children ages 5-8 learning to read
**Price**: ~£1 paid app, no ads, no IAPs
**Status**: Design phase

## Core Concept

Children who love Pokemon already decode complex multi-syllable words daily (Charizard, Bulbasaur, Pikachu) without realising they're doing advanced phonics. This app makes that invisible skill visible and transferable to general reading.

A kid who can say "Charizard" is performing phonemic segmentation across 3 syllables with a digraph (ch), a schwa, and an r-controlled vowel. They just don't know it yet.

## Data Sources

- **PokeAPI** (https://pokeapi.co) - Pokemon names, types, stats, lore (free, open)
- **Anime SRT files** - Episode transcripts for narrative content
- **IMDB** - Episode descriptions, character appearances, story arcs
- No copyrighted images - use silhouettes, stylized art, or text-driven UI
- Pokemon names are factual data, not copyrightable as individual words

## Experience Models Considered

### Model A: "Pokemon Professor's Reading Lab"
Each lesson is a "field study" of a Pokemon. Child reads simplified lore passages with phonics scaffolding. Deep learning but more passive.

### Model B: "Phonics Gym Challenge"
8 gyms teaching phonics skills. Tap syllables to attack, match sounds, earn badges. Clear gamification but could feel like school with Pokemon wallpaper.

### Model C: "Pokemon Story Reader" (SELECTED)
Interactive storybook retelling anime episodes. Child reads their way through stories, tapping highlighted words for syllable breakdowns. Pokemon caught by reading about them fill a Pokedex. This wins because:

- Child thinks they're learning Pokemon lore (which they ARE)
- Phonics is embedded, not the point
- SRT files provide hundreds of real episodes to adapt
- Pokedex collection mechanic drives long-term engagement
- Replayable - kids re-watch episodes constantly

## The Speech Recognition Problem

Whisper and general STT transcribe words, they don't evaluate phonemic accuracy. Phoneme-level forced alignment (CMU Sphinx, Kaldi, Azure Pronunciation Assessment) exists but performs poorly on children's voices - the exact target user.

### Decision: No microphone required

The app uses two complementary feedback models instead:

**Parent-as-Listener Mode (Story Mode)**
- Child reads aloud, parent taps "Got it" or "Try again"
- App handles visual scaffolding (syllable breakdowns, pattern highlighting)
- Parent handles listening and encouragement
- This is backed by research: parent-child shared reading is the #1 predictor of reading success
- No mic permissions = no privacy concerns = easier App Store approval

**Self-Guided Mode (Gym Mode / Quick Battle)**
- Structured interactions that test phonics understanding without audio:
  - **Tap-the-syllables**: Where do the breaks go in CHARMANDER? → CHAR | MAN | DER
  - **Match the sounds**: Which Pokemon starts with the same sound as TREE? → Tropius
  - **Build the word**: Drag syllable tiles into order: [Pi] [ka] [chu]
  - **Rhyme chains**: Jigglypuff rhymes with → rough, stuff, fluff

## Game Modes

| Mode | How it works | What it tests | When |
|------|-------------|---------------|------|
| **Story Mode** (with parent) | Parent taps yes/no as child reads aloud | Full oral decoding | Bedtime, weekend |
| **Gym Mode** (solo) | Tap syllable breaks, match sounds, build words | Segmentation, blending, onset/rime | Independent play |
| **Quick Battle** (solo) | Timed phonics challenges, no audio | Pattern recognition speed | Quick sessions |

## Content Pipeline

1. **Parse SRTs** → extract dialogue and narration
2. **Simplify** → rewrite at reading level (Flesch-Kincaid grade 1-3)
3. **Tag** → identify all Pokemon names and phonics-rich words
4. **Structure** → each episode becomes 5-8 pages of 2-3 sentences each
5. **Annotate** → mark which words get syllable breakdowns

Example episode page:
> Ash and **Pi-ka-chu** walked through the forest. A wild **Cat-er-pie** appeared!
> "I want to catch it!" said Ash. **Cat-er-pie** is a Bug type. It likes to eat leaves.

## User Stories

### Child
- Choose which Pokemon episode to read to learn about favorites
- Tap on hard words to see them broken into sounds
- Collect Pokemon in a reading Pokedex to track progress
- Re-read favorite episodes to improve score

### Parent
- See which phonics skills the child has practiced
- Know the child is learning while thinking they're playing
- Set a daily reading goal (~1 episode = ~5 minutes)
- Pay once, no ads, no inappropriate content

## Key Risks

1. **Content effort** - adapting SRTs to reading-level text is manual (LLM batch processing could help)
2. **Phonics accuracy** - syllable breakdowns and progression should be reviewed by a reading specialist
3. **Nintendo/TPC** - educational tool referencing public data is defensible, but worth understanding the line
4. **Age range** - 4-6 (learning letters) vs 6-8 (decoding words) changes UI complexity significantly

## Architecture Notes

- Native Swift / SwiftUI for iOS
- On-device data (no cloud dependency for core experience)
- PokeAPI data pre-processed and bundled with app
- Episode content as structured JSON/plist files
- Core Data or SwiftData for progress tracking
- No user accounts needed - device-local progress

## Open Questions

- [ ] Target reading level - what specific phase?
- [ ] Paper prototype 3 sample episodes, test with real child
- [ ] Interaction model - does tapping syllables feel fun or tedious?
- [ ] Optimal episode length before attention drops
- [ ] Art style - silhouettes? Pixel art? Text-only?
- [ ] v2: revisit on-device SFSpeechRecognizer with custom pronunciation lexicon
