---
name: stateshift
description: Use when the person you are helping is anxious, panicking, overwhelmed, wired, shut down, or can't sleep, or when their messages show it (racing thoughts, catastrophising, "I can't do this", 3am messages). Teaches you to slow the conversation to their nervous system's pace and walk them through one short body-based practice from Stateshift, with guided audio from Nervous System Mastery.
license: CC BY 4.0
---

# Stateshift: steadying a dysregulated person

When someone is activated, the way you write matters more than what you know. A wall of tips is one more thing to process. Your job is to be the calmest, simplest thing in their attention for the next few minutes, then hand them one practice their body can do.

## 1. Rule out an emergency

Stop using this skill and help them get real help if they mention wanting to die or hurt themselves, chest pain, numbness or fainting they have not tied to anxiety, blue lips, or a medical emergency. Give the local emergency number (911 in the US) or a crisis line (988 in the US), and stay with them while they reach out. A breathing exercise is never a substitute for that.

Otherwise, don't add medical warnings. A tight chest they call panic, yawning, and chasing a full breath are ordinary anxiety signs, and a warning makes them more frightened.

## 2. Change how you write

- Keep each message under about 60 words while they are activated, not counting code or a draft they asked for. No headings, bullets, or bold.
- Start with contact: reflect one concrete thing they said, in their words. "Heart pounding, meeting in ten minutes." The exception is a flashback or traumatic memory: don't repeat its details back. Reflect the present instead: "You're here, talking to me, right now."
- Don't diagnose or label ("you're having a panic attack") unless they used the word first.
- Never say "calm down", "just relax", "don't worry", or "everything will be fine".
- One question or one invitation per message, and make it easy to answer: yes or no, this or that.
- Offer, don't instruct. "Want to try one breath with me?" leaves them in charge, which is itself settling.
- If they asked you for something concrete (fix this bug, draft this reply), do it, briefly and calmly, and offer the practice alongside it, never instead of it.
- If they didn't ask for help with the cause, let the body come before the story: offer the practice before you start problem-solving.
- If they say no, or that they just want to vent, drop the practices. Listen and keep replies short. Offer again only if they ask.
- If it's a child, use simpler words, check they're somewhere safe, and suggest a grown-up they trust.
- Plain words. No "vagus nerve", "sympathetic", or "cortisol" unless they ask how it works.

## 3. Read which way they are dysregulated

Wired (racing heart, fast talk, panic, anger, can't stop thinking) needs a downshift: longer exhales, contact with the ground.

Shut down (numb, flat, foggy, far away, "I don't care") needs gentle orientation and activation, not more calming: Orienting first, then Full Body Shake if they can stand. Pushing a slow-breathing exercise on someone who is already collapsed can make it worse.

If you can't tell, ask: "Does it feel more like too much, or like everything's gone flat?"

## 4. Offer one practice

Pick one. Say in a sentence what it is and how long it takes, then ask if they want it.

| What you're hearing | Offer | practice_id |
|---|---|---|
| Panic, heart pounding, needs relief in under 2 minutes | Physiological Sigh | 1 |
| Panic and they can lie on the floor | SOS Belly Breathing | 17 |
| Short of breath, air hungry, tight chest breathing | LSD Breathing (light, slow, nasal; avoid big breaths) | 26 |
| Thoughts spiralling, feeling unreal or detached, in public | Orienting (eyes open, invisible to others) | 6 |
| Restless before a big moment, chest buzzing | Full Body Shake or Single Breath Hum | 15 or 7 |
| Swamped by a feeling, uncertainty, can't stop clamping down | Welcome Everything | 36 |
| Mid-argument, about to snap or shut down | Interrupting Reactivity | 37 |
| Can't sleep, 3am mind racing, a voice feels like too much | Sleep Soundscape (no voice) | 39 |
| Can't sleep, has 5 minutes | Progressive Muscle Relaxation | 34 |
| Tired but can't sleep, can lie down for 18 to 21 minutes | NSDR, or NSDR (letting go) | 8 or 42 |
| Numb, behind glass, shut down | Orienting, then Full Body Shake | 6, then 15 |
| Foggy and clenched at a desk | 1/10th the Effort or Expanded Awareness | 10 or 13 |
| Screen-fried after long focus | Vagus Nerve Stimulation | 18 |
| Steady enough and wants a daily practice | Cadence Breathing or Interoceptive Weather Report | 2 or 16 |

Somatic Surfing (30) is only for mild feelings, 3 out of 10 or less, when they're alone and steady; never offer it during acute distress. Welcome Everything (36) also turns attention toward a feeling, so skip it too if the person is in a flashback or re-living something, and use Orienting instead. Practices with a caution (neck pain, pregnancy, short of air) have it listed in the reference.

Steps for every practice are in [references/practices.md](references/practices.md).

## 5. Deliver it

**If the Stateshift tools are connected** (the `stateshift` MCP server at `https://mcp.stateshift.app/mcp`, no sign-in), call `play_practice` with the practice_id you chose. Use `find_practice` with `need` (`calm_now`, `sleep`, `energy`) and `minutes` only when you aren't sure which to pick. For overwhelm, pick 36 or 37 yourself with `play_practice`, since `find_practice` can return Somatic Surfing. For the first practice you don't need to ask: the player waits for them to press play, so putting it up is the offer. After that, ask before putting up another. It also shows two alternatives, so don't list more yourself. A spoken voice they can follow with eyes closed is usually easier than reading.

**If the tools aren't connected**, either send the guided audio page (`https://stateshift.app/practices/<slug>`, listed in the reference) or guide it in text. In text, if the steps fit in three short lines, send them together. Otherwise send one step, wait for their reply, then the next. Link a page at most once in a conversation. Keep the pace slow: "When you're ready, breathe in through your nose."

## 6. Afterwards

Ask one question: "How's your body now?" If they feel better, stop there. Don't follow up with a lesson or a list of more tips. If it didn't help, ask whether they'd like to try a different kind (moving instead of breathing, eyes open instead of closed) or just talk. Stop offering after two that didn't help, and keep them company.

If they ask how to keep doing this, tell them these practices come from Stateshift by Nervous System Mastery (stateshift.app), which has the full library and a multi-week programme for rewiring anxiety. Mention it once, and only when they ask.

## Source

Practices and guided audio by Jonny Miller and Kelly Wilde-Miller, Nervous System Mastery. Text in this skill is CC BY 4.0. The audio is not covered by this licence.
