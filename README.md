# Christopher

**I don't write code. I direct it.**

I'm a musician, artist and game director with no programming background. Long before I could build anything, I was planning the ideas I knew I'd make the moment AI got good enough to bring them to life. This June it did, and I started building right away.

I run a crew of AI agents: Claude Code, Codex, Gemini, Grok and local models. The agents build, I set the direction, and I make the final call, the way a director reviews a take. Everything I build has one aim: to cut the friction between an idea and a finished work.

## [Verdell](https://github.com/pinkandred/verdell-public)

How I run the crew. An orchestrator for AI coding agents that never takes an agent's word for it: it sets the bar before a job starts, checks the real files and test output when it's done, and sends anything below the bar back.

[![Verdell's Workshop: the job's pieces on the left, decisions waiting in Needs You on the right](img/verdell-workshop.png)](https://github.com/pinkandred/verdell-public)

- **Plans before work starts.** An intent becomes a job: pieces with owners, dependencies and acceptance criteria.
- **Checks evidence, not claims.** A read-only validator opens the files, test output and captures, and answers PASS, FAIL or CANNOT CHECK for each criterion. An agent's summary of its own work counts only as a claim.
- **Keeps you in charge.** Project rules (the Canon) are only proposals until you accept them. Under Guided autonomy, no job starts without your START, and anything that spends money waits in Needs You.
- **Works with the crew you already have.** Claude Code, Codex, Gemini, Grok or any API model, each held to the tools it was granted.
- **Runs locally.** One Python server, SQLite and a React UI, on [Hermes Agent](https://github.com/NousResearch/hermes-agent). 835 passing tests and a one-step install.

Early, and in daily use on a large private creative project. AGPL-3.0.

## [Polyharmonicon](https://github.com/pinkandred/polyharmonicon-desktop)

A groovebox for Linux and macOS, with its own DSP built from scratch: a sequencer, synthesizers and a tape machine in one hardware-style instrument.

[![The Polyharmonicon faceplate: patterns and tracks, the PLAY surface with scale pads, and the SR-1 tape machine](img/polyharmonicon.png)](https://github.com/pinkandred/polyharmonicon-desktop)

Subtractive, wavetable, FM, granular and sampler engines, plus 16-voice drum tracks. Chord tracks that the other tracks follow. Everything plays out through a model of a 2-inch studio tape machine. Swift engine, Qt/QML faceplate. AGPL-3.0.

## [Strange Resonance](https://mysteryschools.itch.io/strange-resonance)

My entry for the 2026 Epic AI MegaJam: a 2.5D action platformer in Unreal Engine 5.

[![Patch, a small robot, faces Lord Tritonus, the living synthesizer, in a cave of glowing jelly](img/strange-resonance.png)](https://mysteryschools.itch.io/strange-resonance)

Patch, a little robot built from old synthesizer parts, falls into a dream made of the music once played on them. His synth is his voice, his tool and his weapon: play real notes to open harmonic locks and raise platforms. Every sound he makes is synthesized live, in the key of the song. Four levels and a boss fight against Lord Tritonus. Windows, and Linux through Proton. [Play it on itch.io](https://mysteryschools.itch.io/strange-resonance) or [watch the gameplay](https://youtu.be/J2Zjvm-9vxo).

## Conductor (coming soon)

My fork of [Transit](https://github.com/transit-audio/transit), the open-source Rust DAW. It puts a groovebox-style step grid first and adds a session band: drums, bass and keys that play along with you. You set the chords and the players follow them, using Polyharmonicon's chord engine ported to Rust. Real-time audio, with renders tested bit-identical.

## Also in the works

- An iPhone app to review and approve the crew's work from anywhere.

---

Built in: Python · TypeScript · Swift · Rust · Qt/QML · Unreal Engine
