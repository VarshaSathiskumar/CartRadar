# Brag plan: Know Your Vote CO

Source: https://github.com/alex-mines/know-your-vote (main, commit 960f4b0)
Format: landscape 1920x1080, 30 fps. Duration: 22 s. Tone: `polished`, with one dry joke from the project's own material (the ballot title). Music: none (see Audio). SFX: on. Voice: off.

## Planning rubric

1. **What is it?** A web app that helps Colorado voters understand their own 2026 ballot: a short survey, their real contests, sourced neutral research per contest, "How this fits you" against their answers, a chat, and a dashboard with PDF export.
2. **Who is it for?** Colorado voters filling out a mail ballot, who face long legal ballot titles.
3. **The problem, in the project's own words.** Amendment 87's ballot title is one 194-word question in capital letters ("SHALL STATE TAXES BE INCREASED $2.7 BILLION ANNUALLY...").
4. **The single best claim.** From EVAL.md: 96% of the chat's claims are supported by the contest's sources, against 39 to 43% for the same model answering without them.
5. **Real UI to show.** Welcome survey statement card ("Colorado should lower taxes, even if some state services get less money.", 1 of 23), the Ballot View ("Your ballot", Researched badge), the Detail View for Amendment 87 with "How this fits you" ("3 of 5 topics could be compared: 2 match, 1 differs.").
6. **Real copy to use.** "23 short questions. Agree, disagree or skip. There are no right answers." / "How this fits you" / "This information is collected from the sources listed. It is not a voting recommendation." / "We use your address once to find your districts. We do not save it."
7. **What makes it funny or memorable?** The ballot itself is the villain: a wall of capital letters. No jokes about candidates or parties.
8. **What must it never do?** Look partisan. No candidate faces, no party colours, no results, no "vote yes". The app's own rule is "never recommends a vote", and the video keeps it. The dashboard's lean chart is left out so the video does not appear to place anyone on the spectrum.
9. **Privacy.** Screens are rendered from the repo's own test fixtures (`shared/fixtures/profile.sample.json`, the component test fixtures) and a placeholder address; no real user data exists (the profile only lives in the browser).

## Creative angle

"Your ballot has 194 words in one question. Here's the version you can actually use." The hook is the real Amendment 87 ballot title as an unreadable wall, the reveal cuts it down to the product, and the proof is the measured 96% number.

## LOOK

Ground #fafaf7 (the app's `--bg`), ink #1c1c1a, muted #5c5c57, accent #1f4e8c (the app's own blue, the only accent), hairline #d6d6cf, slot #f1f1ec. Type: Inter 400/700/900 (the app renders in system-ui, which Inter stands in for). Screens sit in a plain browser frame, 1px #d6d6cf, 16 px radius, soft shadow. Civic, paper, calm. BANNED: red/blue partisan pairs, flags, stars and stripes, confetti, gradients on the ground.

## Storyboard

| # | Time | Beat | On screen | Text (hold) | Motion / transition | SFX |
|---|---|---|---|---|---|---|
| 1 | 0.0-3.2 | Hook | The full Amendment 87 ballot title, uppercase Inter 700 in muted ink, filling the frame and scrolling up slowly. A white card lands over it. | "One question on your ballot." (0.3-1.6) then "194 words." with the number counting up 0 → 194 (1.6-3.2) | Wall drifts up at constant speed; card arrives with blur-in; number counts on expo.out | soft key tick on the count, pop on "194" |
| 2 | 3.2-5.8 | Reveal | Ground floods to accent blue, wall blurs away. "Know Your Vote CO" in white, sub line. | "Know Your Vote CO" / "Your Colorado ballot, in plain English." (2.2 s) | Colour flood 0.4 s; title per letter 0.03 s apart; sub blurs in | whoosh-cinematic on the flood |
| 3 | 5.8-9.6 | Highlight 1: survey | Statement card screenshot in browser frame; an accent ring lands on "Agree". | Kicker "The survey" + "23 short questions. No right answers." | Frame rises in and settles; slight push toward the card; ring pops | click-soft on the ring |
| 4 | 9.6-14.2 | Highlight 2: fit | Ballot View screenshot, then whip to the Amendment 87 Detail View; camera pans to "How this fits you"; tally line highlighted. | Kicker "Your ballot" + "Just your contests." then kicker "Each contest" + "How it fits you. Never who to vote for." | Whip between screens; pan 0.8 s power2.inOut; highlight sweep under the tally | whoosh-short on the whip, pop on the highlight |
| 5 | 14.2-18.8 | Highlight 3: proof | Two bars on paper ground: "Chat with sources 96%" fills full accent, "Same model, no sources 39-43%" fills grey. | "Claims backed by the sources" + caption "25 questions, 9 contests, judged twice (EVAL.md)" | Bars fill 0.9 s expo.out, number counts with them | riser into impact on 96% |
| 6 | 18.8-22.0 | Outro | Paper ground, title and tagline, credit line. | "Know Your Vote CO" / "Neutral. Sourced. Yours." / "Colorado School of Mines, CSCI 498E/598E" (held 2.5 s) | Per-word blur-in, then dead still | none |

Sum: 3.2 + 2.6 + 3.8 + 4.6 + 4.6 + 3.2 = 22.0 s.

## Audio

SFX from the HyperFrames bundled set, each on a visible action, one lane, first transient one frame after the picture. No music: the brag plugin's bundled tracks are missing in this environment and HyperFrames music search needs a HeyGen sign-in, so the film ships with effects only. A music bed can be dropped in later as one `<audio>` on its own lane.

## Music cue guidance

Not applicable (no track). If a track is added: land the colour flood (3.2 s) and the 96% impact (about 15.3 s) on strong beats, end on a bar line under the outro.
