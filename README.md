I'm a creative director who builds music, games and tools with a crew of AI agents.

The agents do the work. I set the direction and make the final call. In between, every result is checked against the
real deliverables, not against an agent's report that it is done. That rule is why I built Verdell.

## [Verdell](https://github.com/pinkandred/verdell-public)

**An orchestrator for AI coding agents.** It plans the job, checks the real deliverables instead of the agents' own
reports, and keeps a human on the final call.

[![Verdell's Workshop: the job's pieces on the left, decisions waiting in Needs You on the right](img/verdell-workshop.png)](https://github.com/pinkandred/verdell-public)

- **Plans before work starts.** An intent becomes a job: pieces with owners, dependencies and acceptance criteria.
- **Checks evidence, not claims.** A read-only validator opens the files, test output and captures, and answers
  PASS, FAIL or CANNOT CHECK for each criterion. A member's summary of its own work counts only as a claim.
- **Keeps you in charge.** Project rules (the Canon) are only proposed until you accept them. Under Guided autonomy,
  no job starts without your START. Anything that spends money waits in **Needs You**.
- **Works with the crew you already have.** Claude Code, Codex, Gemini, Grok or any API model. Each member is held
  to the tools it was granted.
- **Runs locally.** One Python server, SQLite and a React UI, on [Hermes Agent](https://github.com/NousResearch/hermes-agent).
  Over 700 tests. One-step install.

Grok has been on the Verdell crew since the early work. It runs through a SuperGrok sign-in with no API key, and you
can ask for it by name: "have Grok look at this."

**Status:** early, and in daily use on a large private creative project. AGPL-3.0.

## [Polyharmonicon](https://github.com/pinkandred/polyharmonicon-desktop)

**A groovebox for Linux and macOS.** A sequencer, synthesizers and a tape machine in one hardware-style instrument.

[![The Polyharmonicon faceplate: patterns and tracks, the PLAY surface with scale pads, and the SR-1 tape machine](img/polyharmonicon.png)](https://github.com/pinkandred/polyharmonicon-desktop)

Subtractive, wavetable, FM, granular and sampler engines, plus 16-voice drum tracks. Chord tracks that the other
tracks can follow. The output goes through a model of a 2-inch studio tape machine. The engine is Swift and the
faceplate is Qt/QML. AGPL-3.0.

## Conductor (coming soon)

A grid-first Linux DAW with a session band that follows a chord track.

## How I work

I work daily with Claude Code, Codex, Gemini and Grok. I write the brief, the agents build, and I review the result
the way a director reviews a take. Verdell is how I run that loop.

**Languages:** Python · TypeScript · Swift · Rust · Qt/QML
