# Evals

Run on 2026-12-05 against real requests in real (private) projects, so only the method and the numbers are here.

## Method

- **Requests.** Six requests exactly as they were typed, typos included:
  - a "cursor hint" to open a locker with sound and animation;
  - a news page that "looks horrible", to fix on a branch;
  - "my phone battery got drained by this app";
  - "are you sure we have not broken our meeting-notes sync?";
  - research how to know when a background worker silently stops;
  - a daily job to check our Stripe customers.
- **Hold-outs.** Three requests never used while writing the skill: a news-intake skill, spam on a contact form, and a phone falling on a character's face in an AI-video ad.
- **Runs.** Each of the six ran twice. One extra run had Emil's skills switched off. Two more tested step 3: one said "go", one asked for a change.
- **The bar.** It was written before any run:
  - the key idea for each request, e.g. *reconciliation* for "are you sure the sync isn't broken";
  - the constraints the user gave;
  - the checks below.
- **Scripted checks** read each run's transcript:
  - exactly 5 terms;
  - a rewrite of 3 to 6 lines;
  - the Go line last;
  - the word count;
  - every link was opened in that run;
  - no file written before go;
  - no secret file read;
  - no project name in a web search;
  - motion terms appear word for word in Emil's glossary.
- **Blind judges.** One per request. Each saw every version's reply with the labels shuffled, scored the replies against the bar and ranked them.

## Results

| | this `/reframe` (18 replies) | earlier short draft (6) | pstack `reframe` (6) |
|---|---|---|---|
| key idea named | 14/18 | 4/6 | 6/6 |
| user's constraints kept | 18/18 | 6/6 | 3/6 |
| every term correct and tied to the user's words | 13/18 | 6/6 | 1/6 |
| adds no scope the user didn't ask for | 11/18 | 4/6 | 0/6 |
| padding terms per reply | 1.0 | 1.3 | 5.3 |
| head-to-head with the earlier draft | won 9 of 15 | | |
| mean rank (1 = best) | 2.3 | 2.5 | 4.2 |
| length | median 284 words | 261 | about 2,000 |
| time per reply | about 2.5–5 min | about 4 min | 9–14 min |

pstack's long version always found the key idea. It lost on length and on scope: its rewrites became build plans the user hadn't asked for. Judges ranked it last or near last for every request. Against the earlier short draft, this version is about level: better on key ideas, worse on term accuracy, and a little longer. It met its pre-set bar on 12 of 14 lines and missed two: length and hold-outs (below).

**Scripted checks (18 runs):**
- every link was opened;
- no secret file contents were read;
- no project names went into web searches;
- every user constraint was kept;
- motion terms came word for word from Emil's glossary;
- with his skills off, every motion term carried a checked link.

**Step 3:**
- **Change:** asked for "weekly on Monday, post it to my Slack DM", it showed the new rewrite and waited.
- **Go:** tested on a throwaway copy of a website repo, with no remote; the test itself forbade pushing and deploying. It followed its own rewrite ("on a new branch, three directions first"): it made the branch, committed one page of 3 rendered directions with a recommendation (the commit was not asked for), then stopped and asked "a, b or c?". Main stayed untouched. It took about 15 minutes.

## Known gaps

- **Length:** 7 of 18 replies went over the 300-word cap (up to 332), even with the count step.
- **Hold-outs:** the key idea appeared in 2 of 3. The phone-fall project turned out to be AI video, not code animation, and that run named no cause.
- **Term meanings:** five terms were wrong or loosely tied. For example, "lede" was defined as the line under a headline, which newsrooms call a *dek*.
- **Added "pick from 3 options" step:** four replies added one where the user didn't ask for options. The eval workspace had a memory note saying the user likes 3 options, and it was in context for every run. Most of the runs that added the step opened that note, so it is the likely cause, but this is not proven. The next eval should run from a clean folder.
