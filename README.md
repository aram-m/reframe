# reframe

You know what you want but not what it's called. `/reframe` gives you the expert words for it, rewrites your request with them, and does the work when you say go.

Agents build the wrong thing from vague words. Five right words fix most of that.

```
/reframe i want to have some kinda cursor also hin on first screen will hint user to click on image to "open" the locker which will trigger the sound and start the animation which will feel about our current branding
```

A real reply from the evals:

> "Cursor" could mean a custom mouse pointer or an animated cursor that shows where to click; I'm taking the animated one, on a web page (the folder is empty).
> 
> **Words**
> 1. **Coach mark**: a hint drawn over the screen that points at the one thing to do. Your "cursor hint" on the first screen. [NN/g](https://www.nngroup.com/articles/mobile-instructional-overlay/)
> 2. **3D tilt / Flip**: Rotate in 3D space (rotateX / rotateY) to add depth. Your "open the locker": the door swings toward the viewer on its hinge.
> 3. **User activation**: browsers won't play sound until the user's first click or tap. Your click on the image unlocks the sound; it can't play on page load. [MDN](https://developer.mozilla.org/en-US/docs/Web/Security/User_activation)
> 4. **Orchestration**: Deliberately timing multiple animations so they feel like one coordinated motion. Your "trigger the sound and start the animation" lands as one beat.
> 5. **Idle animation**: Subtle motion that plays while an element is just sitting there, waiting to be interacted with. Here, the cursor clicking the locker in a slow loop.
> 
> **Rewritten**
> On the first screen, show a coach mark: an animated cursor on the locker image, whose idle animation is a slow click loop until the user clicks.
> That first click is the user activation, so the sound plays from it, never on page load.
> The click "opens" the locker with a 3D tilt / Flip of its door.
> The sound and the opening play as one orchestration that fits our current branding, using the image, sound and brand files you point me to.
> 
> **Go?** Say go and I'll do this, or change anything.

Three of the five words, *coach mark*, *user activation* (the sound can't play before a click) and the door swinging on its hinge, are things an agent gets wrong when it's only told "some kinda cursor hint".

## How it works

1. **Look.** It starts from your chat (what you were just working on is usually what "this" means; if the chat was compacted, it says so), then reads the files your request names and the project's README / CLAUDE.md, enough to name the thing in your project. About a minute, read-only, never `.env` or key files. If your request could mean two or three different jobs and nothing settles which, it lists them in one line each and asks which one before going on.
2. **Show.** Exactly 5 terms, ranked by how much each changes what gets built, each tied to your own words. Then your request rewritten with them in 3 to 6 lines, keeping every constraint you gave (branch, don't deploy, who decides). It aims for about 250 words; in the evals the median was 284. If you asked a question rather than for a change ("what else could we…", "which is better…"), the rewrite is your question sharpened, plus one line on something you didn't mention but should care about.
3. **Go.** Say go and it does the rewritten request, or answers the rewritten question without changing anything. Change anything and it shows a new rewrite and waits again. A deploy, push, payment or message to a client still needs its own OK.

It runs only when you type it (`/reframe`, or `/reframe:reframe` when installed as a plugin); Claude never starts it by itself.

## Install

Copy `skills/reframe/` to `~/.claude/skills/reframe/` and type `/reframe`.

Or as a Claude Code plugin (plugin skills are namespaced, so you type `/reframe:reframe`):

```
/plugin marketplace add aram-m/reframe
/plugin install reframe@reframe
```

**Recommended:** Emil Kowalski's skills, for motion and animation terms:

```
/plugin marketplace add emilkowalski/skills
/plugin install emil@emilkowalski
```

Without them, motion terms are treated like any other term: each needs a link that was opened and checked. Tested with Emil's skills copied into `~/.claude/skills/`; not yet tested with his plugin install.

## Built on

**[pstack `reframe`](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md)** by Lauren Tan ([poteto](https://x.com/poteto)), MIT. The core idea is hers: teach the operator the expert words for what they are building, borrow words from neighbouring fields that solved the same problem, rank terms by how much each would change what gets built, open every link and cut any you can't confirm, then rewrite the description.

**[Emil Kowalski's skills](https://github.com/emilkowalski/skills)**, MIT. For motion, `/reframe` takes terms word for word from his `animation-vocabulary` glossary ("quote the glossary verbatim… stay within this glossary") and checks choices against `emil-design-eng`. They are not bundled here; `/reframe` uses them when you have them installed.

## What this version adds

| | pstack `reframe` | this `/reframe` |
|---|---|---|
| Terms | 8 to 12, each with a real project, paper or system and a link | exactly 5, ranked the same way; a link for every term Emil's glossary doesn't cover |
| Neighbouring fields | 2 or 3 fields: what carries over, where the analogy breaks | a term may come from one; the field goes in brackets |
| Length | a full write-up (about 2,000 words in our tests) | about 250 words, 300 at most |
| Two possible readings | lists the 2 or 3 problems it could be, then teaches the likeliest | asks which one, unless the request, files or conversation settle it |
| Questions | treated like any description | rewritten as a sharper question, with one "also worth knowing" line; answered on **go** |
| After the rewrite | stops | waits for **go**, then does the rewritten request; a change gets a new rewrite |
| Motion terms | — | from Emil's glossary, word for word |
| Your project | starts from the operator's files | reads only the named files and README / CLAUDE.md, about a minute; never `.env` or keys |
| Privacy | — | never puts a project, client or company name in a web search or URL |
| Trigger | `/reframe` only | `/reframe` only |

## Evals

Blind judges compared it with pstack's original and an earlier short draft on 6 real requests (each run twice) plus 3 hold-outs:

- **Against pstack's original:** clearly better. The original always found the key idea, but its 2,000-word replies turned requests into build plans the user hadn't asked for. Judges ranked it last or near last every time.
- **Against the earlier short draft:** about level. It won 9 of 15 head-to-heads (mean rank 2.3 against 2.5). It found the key idea more often (14/18 against 4/6) but defined terms less accurately (13/18 against 6/6).
- **Every run:** every constraint the user gave was kept, every link was opened, and no secret file contents were read.

It missed two lines of its own pre-set bar: 7 of 18 replies ran past the 300-word cap (median 284), and the key idea appeared in 2 of 3 hold-outs. Details in [evals/RESULTS.md](evals/RESULTS.md).

The evaluated version also told the model to count its words with `wc -w` before replying. That step was removed afterwards: twice it wrote a file before **go**, and the cap still didn't hold. On 2026-12-14 three steps were added after six real uses, three of which the user had to redirect: starting from the chat, asking which reading when a request could mean two jobs, and the question mode. The current version has not been re-tested.

## License

MIT. See [LICENSE](LICENSE); `skills/reframe/SKILL.md` is adapted from pstack's `reframe` (MIT, Lauren Tan).
