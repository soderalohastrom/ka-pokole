# Ka Pōkole 🌺

**Ka Pōkole** (Hawaiian: "the short version") — Voice-first storytelling app.

You ramble. AI makes it a story.

## Concept

Everyone has at least one insane story. The kind you tell at a bar at 1am. Most people can't write it — they ramble, backtrack, lose the thread. The story deserves better than how they tell it.

Ka Pōkole takes your raw, messy, beautiful voice dump and shapes it into a tight, punchy anecdote.

## The Toggle: Pōkole / Lōʻihi

- **Pōkole (Short — 30 seconds):** You give a fragment. The LLM *expands and infers* the emotional landscape. Fills in what you didn't say. "I gave this app 30 seconds and it understood me."
- **Lōʻihi (Long — 3 minutes):** You give everything. Every tangent, every sidebar. The LLM *extracts and distills*, finding the real story buried in the rambling.

Both modes produce the same tight output format — a "True Story" card.

## Core Features

- **Voice-first (STT)** — mobile, off the cuff, stream of consciousness
- **Anonymous** — no profile, no real name. Anonymity unlocks truth.
- **LLM-powered story shaping** — expand fragments OR distill floods
- **Uniform output** — every story comes out the same "weight"
- **Community reading** — browse other people's True Stories

## Tech Stack

- Next.js (App Router)
- Speech-to-Text (browser Web Speech API or Whisper)
- LLM integration (Anthropic Claude)
- Tailwind CSS
- SQLite for story storage

## Philosophy

> The human provides the truth and the emotion. The LLM provides the craft. Neither could make the story alone.

*Ka Pōkole a me ka Lōʻihi — The short and the long of it.* 🌺
