# scorm-packager

An Agent Skill that turns HTML learning content into SCORM packages an LMS accepts, adds completion, score, and answer tracking, and proves the package works before you upload it.

Works with Claude Code, Claude.ai, Codex, Cursor, Gemini CLI, and any agent that supports the [`SKILL.md` format](https://agentskills.io). Uses only the Python 3 standard library.

## What it does

- **Package** a folder or a single HTML file as **SCORM 1.2** or **SCORM 2004 (4th Edition)**. The zip has its files at the root, a manifest listing every file, and an identifier made from the title (pass `--id` to keep two courses with the same title apart).
- **Track** what the learner did with a small runtime (`ScormRT`) that the skill can inject: completion, score, passed or failed against a mastery score, per-question answers, bookmarks, and resumable state. The runtime:
  - is the same code for 1.2 and 2004;
  - never declares a global `API`;
  - guards every frame hop, so a cross-origin LMS frame cannot break it;
  - renders before the LMS handshake;
  - reports scores as 0-100 percentages, so mastery checks and LMS grades come out right;
  - fits answers to each interaction type's format, so strict LMSs do not drop them.
- **Check** a folder or any existing SCORM zip, including exports from other authoring tools. It catches:
  - a manifest nested inside a folder, and identifiers copied from templates;
  - missing files, and references whose letter case differs from the file;
  - root-absolute paths and assets loaded from a CDN;
  - globals that would replace a host's API object;
  - packages that launch but are never tracked.
- **Preview** in a local test LMS that exposes the matching API, logs every call with its error code, and supports relaunch and resume, so you can confirm tracking before uploading.

## Tested in

The packages and the runtime were tested end to end in these LMSs in December 2026. The tests covered upload, launch, completion, score, passed or failed against a mastery score, and per-question answers.

| LMS | SCORM 1.2 | SCORM 2004 | Notes |
| --- | --- | --- | --- |
| [SCORM Cloud](https://cloud.scorm.com) | Verified | Verified | Every answer accepted with no data model errors. |
| [Moodle](https://moodle.org) 5.x | Verified | Verified | Grade, status, and answers in the activity reports. |
| [TalentLMS](https://www.talentlms.com) | Verified | Not supported by TalentLMS | Score and passed or failed status in learner progress. TalentLMS only accepts SCORM 1.2. |
| [Mini Course Generator](https://minicoursegenerator.com) | Verified | | Score, status, and each answer with its question text in the learner's answer sheet. |

Platform quirks found during testing are in [`references/lms-notes.md`](skills/scorm-packager/references/lms-notes.md).

## Install

```bash
npx skills add minicoursegenerator/scorm-packager
```

Or copy [`skills/scorm-packager`](skills/scorm-packager) into your agent's skills folder (for Claude Code: `~/.claude/skills/`). For Claude.ai, zip that folder and upload it under Settings > Capabilities > Skills.

## Use

Ask your agent:

> Package this quiz folder as SCORM 1.2 for our LMS, passing score 80%.

> Why does this SCORM zip show a blank screen in Moodle?

> Turn this HTML simulation into a SCORM 2004 package that records each decision.

Or run the script yourself:

```bash
python3 skills/scorm-packager/scripts/scorm.py package examples/fire-safety-quiz --runtime --completion manual --mastery 80
python3 skills/scorm-packager/scripts/scorm.py preview fire-safety-basics-scorm12.zip
python3 skills/scorm-packager/scripts/scorm.py check some-export.zip
```

## Contents

| Path | Purpose |
| --- | --- |
| [`skills/scorm-packager/SKILL.md`](skills/scorm-packager/SKILL.md) | Agent instructions: decisions, workflow, verification, hand-off. |
| [`scripts/scorm.py`](skills/scorm-packager/scripts/scorm.py) | `package`, `check`, and `preview` commands. |
| [`assets/scorm-runtime.js`](skills/scorm-packager/assets/scorm-runtime.js) | The `ScormRT` tracking runtime for SCORM 1.2 and 2004. |
| [`assets/test-player.html`](skills/scorm-packager/assets/test-player.html) | The local test LMS used by `preview`. |
| [`references/tracking.md`](skills/scorm-packager/references/tracking.md) | `ScormRT` API and patterns for quizzes, slides, and scenarios. |
| [`references/lms-notes.md`](skills/scorm-packager/references/lms-notes.md) | Symptoms and causes, version choice, platform notes. |
| [`examples/fire-safety-quiz`](examples/fire-safety-quiz) | A two-question quiz to try the workflow on. |

## Related

- [Skills for Course Creators](https://github.com/minicoursegenerator/skills-for-course-creators): a curated catalog of agent skills for educators, L&D teams, and course creators.
- [edu-role-play](https://github.com/minicoursegenerator/edu-role-play): interactive AI role-play training activities as self-contained HTML.
- [product-tour](https://github.com/minicoursegenerator/product-tour): turn screenshots into a click-through product tour with guided and scored test modes, packaged with this skill's runtime.
- [Mini Course Generator](https://minicoursegenerator.com): build, share, and track interactive mini-courses, including SCORM content.

## License

MIT
