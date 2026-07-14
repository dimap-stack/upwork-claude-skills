# Rule engine

INTERNAL. This file is the severity ranking. It decides what to reward, what to penalize, and in what order. The numbers here are internal weights for ordering findings only. Do not quote them to the user. Do not print any point value. Surface direction and the fix instead. The only stats you may state to the user are in `references/safe-numbers.md`.

The weights come from GigRadar within team research. The safe claims gate treats these exact decimals as approximate, so they never ship as precise figures. They rank severity here and nothing more.

## The five levers that lift (reward these, missing one is a missed lift)

Ranked by internal lift. Grade a draft up when these are present, flag them when they are missing.

1. Longer cover letter, 300 to 499 words. Lift +1.83. The strongest and most portable lift. For most teams a long letter beats a medium one.
2. Offers a video or a Loom. Lift +1.08. Biggest on cheap jobs, up to +4.39 on 1 to 4 connect posts.
3. Opens with a question the client can answer in a line. Lift +0.75. It starts a conversation, not a pitch.
4. Uses the client's first name. Lift +0.40. The smallest of the five, but real, and it costs nothing.
5. Strong first three sentences, the first 240 characters the client actually sees. Internal severity: high. A long letter that opens with a 1 to 5 word line like "Hi there," is roughly a 4 point self inflicted loss. Treat a wasted opener as one of the heaviest drags, not a small one.

Internal ceiling: stack all five and the honest ceiling is about +5 to +6 points of reply rate. Never exceed it. Never promise any number to the user. Bigger promises do not survive the data.

## Excluded levers (do not teach these)

- Autobidder or template bidder as a reply lift. DROPPED. Auto versus manual shows no robust reply difference once you control for the team. Do not reward or penalize a draft for looking automated. You may still teach template structure as a way to keep quality at scale, but not as a reply lift.
- Any language lift, such as a greeting in the client's language raising replies. DROPPED. It is confounded by which country the client is in. Instead teach: write in the language the client wrote in, and match their tone. No number, no lift claim.

## The phrases that drag (penalize these, ranked worst first)

Present in the draft means a drag. Rank findings by this order. The teachable version, with the mechanism and the fix for each, is in `references/phrase-kill-list.md`. Do not quote these weights.

Generic filler (heaviest):
- "I have experience with" drag 4.45
- "tailored to your needs" drag 3.49
- "would you be open" drag 1.41

Stock openers, closers, and template tells:
- a briefcase or similar emoji drag 4.49 (also breaks the no emoji rule)
- "hi there" drag 1.54
- "BTW" drag 1.24
- "best regards" drag 0.92
- "dear hiring manager", "hello, my name is", copying the job title back: same class, flag them

Links in the opener:
- a Calendly link drag 3.17
- a portfolio wall up top: same class, flag it

Bare tech name drops up top (context dependent, see below):
- "LangChain" drag 2.96, "Klaviyo" drag 2.78, "Firebase" drag 2.21, "Webflow" drag 1.98, "AWS" drag 1.90, "React" drag 1.57, "Vue" drag 1.53, "MVP" drag 1.52, "wireframes" drag 1.39, "full stack developer" drag 1.31, "Figma" drag 1.30, "roadmap" drag 1.14, "stack" drag 1.16, "SaaS" drag 0.93
- "scalable" drag 1.68

Not a blocklist. If the job asks for React, say React. What drags is the pattern, leading with your tool stack instead of the client's result. Name a tool only where it proves their outcome, never as the headline.

## Conditional patterns (never prescribe universally)

- A discount. Drags the reply when it is in the opener. It is the single strongest move toward a hire once it comes after the client replies. Move any discount out of the opener and into the close.
- A "top 1% talent" claim. Only if the freelancer is actually Expert Vetted. Otherwise it backfires.
- A video link. Only if there is a real asset worth watching. No asset, no link.

## Reply is not hire (grade for the reply the draft is trying to win)

- A Loom and a question opener win the reply. They open the chat, they do not win the hire by themselves. Reward them in a draft whose job is the reply.
- A scoped plan with a clear deliverable, plus a discount anchor, wins the hire. That belongs after the reply, not in the cover letter.
- The longer 300 to 499 word letter helps both.

## First paragraph, matched to length (Insight 55)

- Short letter, under 100 words: first paragraph 16 to 30 words.
- Long letter, 300 words or more: first paragraph 100 words or more, an executive summary of what you would do.
- Worst pattern, flag it hard: a long letter that opens with a one line "Hi there,".

## Length by category (starting point, not a hard rule)

- Web, mobile, software: 400 to 499 words.
- Sales and marketing: 250 to 299 words.
- Design: 250 to 299 words.
- IT and networking: 100 to 149 words.
- Data science: under 50 words.

The long side is the proven lift. The ultra short win holds only for data science, so do not carry it into a dev or design bid. Never recommend a 700 plus word letter; past that it is noise.

## Context, not writing quality (use with care, do not grade the writing on these)

- Timing. Reply rate is highest in the first minutes after a post and falls as the job ages. Weekend jobs reply more. This is descriptive proof of why to bid fresh, not a writing lever. Do not tell the user to hit a specific minute mark.
- Match score. A higher scanner match score is associated with a lower reply, because the best matched jobs are the most crowded. State it that way if it comes up. It is inverse. It is bid strategy, not writing quality.
- Connects. Around 16 to 20 per job is the sweet spot. Not a writing lever.

## Ordering rule for findings

Lead with the heaviest items. Roughly: a wasted first paragraph on a long letter, generic filler, and a stock or emoji opener are the heaviest drags. A missing longer length and a missing Loom are the heaviest missed lifts. A bare tech name up top is medium. A missing first name is light. Order the fixes this way so the user fixes the biggest leak first.
