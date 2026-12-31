<p align="center">
  <img src="assets/banner.svg" alt="Naga Films shot director: one shot, one change" width="100%">
</p>

<p align="center">
  A small agent skill that turns a rough idea into a clear prompt for AI video and image models.<br>
  Text only: nothing to install or compile.
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#a-worked-example">Example</a> ·
  <a href="SKILL.md">The skill</a>
</p>

---

**Read the test:** [the same idea as a vague and a directed prompt, with all four clips](https://www.naga-films.com/blog/en/shot-director-skill).

## Why

"A cool cinematic video of a mysterious door" gives a model nothing to aim at, and gives you nothing to check. This skill narrows the idea to **one visible change**, then describes what leads to it and what follows.

## Quick start

**1. Get the skill.** Clone it into your skills folder:

```sh
git clone https://github.com/Nagacash/naga-films-shot-director ~/.claude/skills/naga-shot-director
```

**2. Ask for a shot.** Start a new session and say:

```text
Direct this shot: someone comes home late and a light turns on.
```

No agent? Paste the text of [`SKILL.md`](SKILL.md) into any chat assistant, then describe your idea.

## How it works

```mermaid
flowchart LR
  A[Find the shot] --> B[Block three beats] --> C[Frame it] --> D[Write the prompt] --> E[Still first] --> F[Check]
  F -- change one thing --> D
```

### 1. Find the shot

The assistant asks only for what is missing: what happens, who or what is in it, where and when, and what it is for. An idea with several actions becomes several shots.

**Why:** a model handles one clear action far better than a whole story.

### 2. Block three beats

| Beat | What you decide |
|---|---|
| **Before** | The still picture just before anything happens |
| **The change** | The one action, what causes it and how fast |
| **After** | What is different, and time to notice it |

**Why:** if the ending is already visible at the start, the change has no effect.

### 3. Frame it

Pick one shot size (wide, medium or close), one angle, at most one camera move, and a named light source.

**Why:** two camera moves in one short clip usually fight each other.

### 4. Write the prompt

Plain sentences in a fixed order: framing, subject and place, before, change, after, light, look. If the model makes sound, name the one sound that belongs to the change.

**Why:** a fixed order makes it easy to edit one part without breaking the rest.

### 5. Make a still first

When the subject has to look right, generate a picture of the "before" moment, approve it, then animate it.

**Why:** a still costs far less than a video.

### 6. Check and change one thing

1. Is the change visible?
2. Does the subject stay the same from start to end?
3. Does the camera do what you asked?
4. Is there time to see the result?

Fix **one** thing and run again.

**Why:** change three things at once and you will not know which one helped.

## A worked example

**Rough idea:** *someone comes home late and a light turns on.*

| Step | Decision |
|---|---|
| Shot | A key turns, and a lamp comes on behind the door |
| Before | A hand rests on the key in a dark hallway |
| Change | The key turns once |
| After | Warm light fills the frosted glass |
| Frame | Close shot, eye level, camera locked off |

**Prompt:**

> Locked-off close shot. A brass key in an old wooden door, night, narrow hallway. The hand on the key holds still, then turns it once. A warm lamp behind the frosted glass comes on. Cool blue hallway light, warm light from the glass. 35 mm film look.

## Generate it

- **Website:** [naga-films.com](https://www.naga-films.com/?utm_source=shot-director)
- **From Claude or ChatGPT:** add the connector `https://mcp.naga-films.com/mcp`. The price is shown with `estimate_cost`, and nothing should be generated until you say yes, because generating spends your credits.

## Credit and licence

The approach was inspired by the direction guides in [Bloodshot](https://github.com/anomalyco/bloodshot) by Anomaly. This skill is written separately and is not affiliated with or endorsed by them. Their notice is in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

[MIT](LICENSE) © Naga Films
