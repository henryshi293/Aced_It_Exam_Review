# Exam review skill

An agent skill that plans and runs your exam review from your own course materials. It runs in Claude, Codex, Cursor, Gemini CLI, GitHub Copilot and other tools that read `SKILL.md` files. It finds where you lost marks on graded work, then builds the review around that.

I extracted it from a real finals review covering two very different courses, one mathematical and one in the humanities. The rules in it come from what went wrong and got fixed along the way.

## What it does

1. **Gathers** your syllabus, graded exams, problem sets and review sheets, and pins down the exam facts.
2. **Diagnoses** where you lost marks and which habits caused it.
3. **Plans** each day, with the topic, the source and the exact exercises.
4. **Writes exercises** aimed at your gaps, with a separate answer key that shows every step and the reason for it.
5. **Answers your questions**, checks your own working, and grows a cheat sheet from what you ask to keep.
6. **Sets mock exams** in the style of the real one, then collects your mistakes to retry.

## Install

### Claude app or claude.ai

1. Download [`exam-review.zip`](exam-review.zip).
2. Go to [claude.ai/plugins](https://claude.ai/plugins), click **Add**, then **Upload plugin**, and choose the zip.
   If your sidebar shows **Customize** instead, go to **Customize > Skills**, click **+**, then **Create skill**, then **Upload a skill**.
3. Turn the skill on in your skills list.

Code execution must be on in **Settings > Capabilities**. The menus are described in [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code

```
/plugin marketplace add henryshi293/exam-review-skill
/plugin install exam-review@exam-review-skill
```

### Codex, Cursor, Gemini CLI, GitHub Copilot and others

With [Node.js](https://nodejs.org) installed, run this and pick your tools from the list:

```
npx skills add henryshi293/exam-review-skill -g
```

To install for Codex only, add `-a codex`. This uses the open-source [skills](https://github.com/vercel-labs/skills) installer.

Or copy the folder yourself. Codex reads skills from `~/.agents/skills`:

```
git clone https://github.com/henryshi293/exam-review-skill
mkdir -p ~/.agents/skills
cp -r exam-review-skill/skills/exam-review ~/.agents/skills/
```

For a single project, copy it to `.agents/skills` inside that project instead. In Codex, type `$exam-review` to start it, or describe what you need.

## Use it

Attach your files, or open your tool in the folder they are in, and say what you need:

> My calculus and history finals are on April 18 and 20. Here are my syllabuses, graded midterms and problem sets. Make me a review plan and exercises for what I'm weak on.

Later, in the same chat:

> How did you get the answer for A9?

> Is this a valid proof? *(with a photo of your working)*

> Put that in the cheat sheet.

> Make a mock exam in the style of the course's practice questions, with new questions.

Graded exams help the most. Without them, the skill can still plan and write exercises, but it has nothing to diagnose.

## Good to know

- **Check the answers.** AI tools can be wrong. The skill tells them to recompute numerical answers and to say which ones it checked, but your instructor's notes come first.
- **Follow your course's rules.** This is for review, not for open quizzes, exams or graded assignments.
- **Keep course materials private.** Your instructor's questions and your graded papers aren't yours to publish.

## Change it

All the instructions are in [`skills/exam-review/SKILL.md`](skills/exam-review/SKILL.md), in plain English. After editing, rebuild the zip:

```
cd skills && zip -r ../exam-review.zip exam-review
```

## License

[MIT](LICENSE)
