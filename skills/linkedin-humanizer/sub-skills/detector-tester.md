# LinkedIn Detector Tester

Adapted from github.com/sergebulaev/linkedin-skills (MIT). The original runs a script that sends the text to detector APIs with the user's own keys. That script is not part of this plugin, and this sub-skill uses no key: the person pastes the draft into each detector's own web page and reads the score back.

Collects scores from several AI detectors and shows how badly they disagree. The point is not to find the "right" score. The point is to show there is no right score.

## Before you run it: your draft leaves your machine

Every detector is a hosted service, so pasting the draft into one gives that service the full text under its own terms and retention policy, not Uplika's. Drafting, scrubbing, auditing and profile-building in this plugin do not send the text anywhere, and publishing goes only to Uplika.

- **An unpublished post is not private once you test it.**
- **Do not test anything confidential**: unannounced launches, client names, numbers under embargo, anything covered by an NDA.
- It is worth asking whether you need it. The verdict this sub-skill exists to deliver is that the scores disagree and none of them mean much, which is a point you can take on trust rather than paying for with your draft.

## Why this exists

AI detectors get treated like medical tests. They are not. They are vibe checks with a percentage sign.

The receipts:

- **Stanford 2023** (Liang et al., Patterns / Cell Press): 7 AI detectors flagged **61.3% of TOEFL essays from non-native English speakers** as AI-generated. Same detectors flagged 5.1% of US-born 8th graders. The bias is against ESL writers, not against AI.
- **OpenAI shut down its own AI Text Classifier in July 2023** because it hit only **26% accuracy** on AI-written text. The company that builds the AI could not reliably detect the AI.
- **Vanderbilt University disabled Turnitin's AI detection** citing false-positive risk to students. Other R1 schools followed.
- **Newby v. Adelphi University (October 2025)**: a federal court ordered the university to expunge an AI-cheating violation from a student's record after the only "evidence" was a detector score.
- **Sergey's team test**: same article, three detectors, scores **82% / 100% / 50%**. That is a 50-point spread on identical text.

If accusations are coming, this skill produces the screenshot.

## When to use

- Someone accuses a post, essay, or proposal of being AI-written based on a single detector score
- Before defending a writer publicly, get the spread on record
- As a follow-up to Sergey's controversial detector post, paste any flagged text, run it, screenshot the divergence
- Internal QA on Co.Actor drafts before publishing to high-stakes audiences

## Input

Any text. 200+ words gives the most stable spread; under 100 words and detectors get even more random.

Optional: a label (e.g. "ESL student essay", "GPT-4 output", "1995 Carl Sagan column") for the output header.

## Output

```
Text: "<first 60 chars>..."
Length: 412 words

Detector scores (% AI probability):
  GPTZero         82
  Originality.ai  100
  ZeroGPT         50
  Sapling         34
  Copyleaks       91

Min: 34   Max: 100   Spread: 66

Verdict: USELESS, detectors disagree by more than 50 points.
Translation: nobody actually knows. The accusation is a coin flip.
```

## The three verdicts

| Spread (max - min) | Verdict | What it means |
|---|---|---|
| ≤ 15 points | **CONSENSUS** | Detectors agree. Still not proof, but at least they're not contradicting each other. |
| 16-30 points | **MIXED** | Some signal, but enough disagreement that no single score is defensible. |
| 31-50 points | **DIVERGENT** | The detectors are flipping a coin. |
| > 50 points | **USELESS** | The spread is bigger than half the scale. Whatever you decide, the opposite detector also "proves" it. |

## How to run

1. List the detectors from `../references/detector-list.md` and let the person choose which to try. Name each one's public web page; do not open or call them yourself.
2. The person pastes the same text into each and tells you the "% AI" score.
3. Compute min, max and spread, and give the verdict from the table above in the output format above. Say which detectors were tried and that the scores came from the person.

## Files

- `../references/detector-list.md`: detectors, their web pages, known accuracy issues, citations

## Related skills

- `linkedin-humanizer`: rewrites text after a high score (or before, defensively)
- `post-audit.md` (sibling), pre-publish check that catches AI tells without relying on detectors
