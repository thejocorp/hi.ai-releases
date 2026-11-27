# hi.ai

### From `"Hello, World!"` to `hi.ai`

*Built for AI professionals and newcomers ready to use AI like a pro.*

**Go from Prompt Engineering to Harness Engineering, all within a single app.**

## Install

**Linux and macOS.** Open a terminal (on a Mac: the Terminal app, in Applications, Utilities) and paste:

```sh
curl -fsSL https://github.com/thejocorp/hi.ai-releases/releases/latest/download/install.sh | sh
```

**Windows.** Open PowerShell from the Start menu and paste:

```powershell
irm https://github.com/thejocorp/hi.ai-releases/releases/latest/download/install.ps1 | iex
```

## The app

<img src="docs/hero.svg" width="880" alt="The hi.ai picture in six designs in turn. The line fn main() {println!(&quot;hello world&quot;);} is retyped until it prints hi.ai, then two agents work side by side in their own terminals: one builds a change, the other reviews it, the tests pass and the change is merged.">

### Cockpit

CLI agents side by side, each in its own terminal.

<img src="docs/screens/cockpit-clip.gif" width="880" alt="In the Cockpit, opencode runs in one terminal. Split adds a second terminal beside it, where the check prints 3 passed.">

<img src="docs/screens/cockpit-dark.png" width="880" alt="The Cockpit with two terminals in the project tidewatch: a shell on the left where git log and the check printed 3 passed, opencode on the right reporting the same two commands. Below them: Compact, Side question, Ask, Interrupt, Lesson for AGENTS.md and Review session.">

### Plan & Board

Every task gets its own git worktree. Review the diff, run the checks, then merge.

<img src="docs/screens/board-dark.png" width="880" alt="The board of the project tidewatch in five columns: Backlog, Context ready, Running, Review and Done. Two terminal sessions run, one card waits in Review with its check passed and Merge ready, and one is merged into Done.">

### Graph Canvas

One prompt runs through several steps. You see what goes into each step and what comes out.

<img src="docs/screens/canvas-dark.png" width="880" alt="The Graph Canvas runs one task through Builder, Critic, Gate and Answer. The gate needs a score of 8 and sends the first round back; the second round passes. The steps list on the right shows each round with its time and score.">

### Brain & Context

Shared project notes, kept in git. Every note shows its token count at three sizes: one line, overview and full text.

<img src="docs/screens/brain-dark.png" width="880" alt="The Brain page with six notes of the project tidewatch. Each row has the note's one line and three token counts, L0, L1 and L2. Four notes are marked written, two derived, and the saving card reads 70% fewer tokens to find the right note.">

### Skills & Hooks

Rules per project that a hook or git enforces, not advice the agent may skip.

<img src="docs/screens/rules-dark.png" width="880" alt="The Skills and Hooks page for the project tidewatch. Block reading .env files, Check every commit for keys and private words, and Tests pass before the agent stops are on; Format every file the agent edits is off. Each rule says who enforces it.">

### Setup

A guided first run. The dragon in the title bar turns on Dragon mode, which hides every guide.

<img src="docs/screens/setup-dark.png" width="880" alt="The first screen of Setup: the nine steps, then one question with three answers: Express, Manual, or Skip for now.">

### How it runs

hi.ai runs on your computer and listens on 127.0.0.1 only.

<img src="docs/how.svg" width="880" alt="The hi-ai server and the window talk over 127.0.0.1 only, both on your computer. The server starts your agents as their own programs, one terminal each. It reads their session logs for the tokens of every turn, writes hooks after your yes, makes one git worktree per task, and keeps notes in git. The agents' own traffic is all that leaves the computer.">
