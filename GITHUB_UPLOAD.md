# Putting v4.0.0-rc1 on GitHub

Repo: https://github.com/shahjalal132/Full-Length-Consistent-Character-Video-With-One-Prompt

This is the **Full-Length Consistent Character Talking Video** workflow (Consistent Character Talking Video Producer) v4.0.0-rc1: a release candidate for VideoExpress 4.0, tested on a pre-release server only. It replaces the earlier community version.

`SYSTEM_PROMPT.md` is the whole workflow: everything below its line is pasted into a chat or onto the community page, and it loads nothing else. Edit that one file to change the workflow.

## (a) The repo: file tree

```
Full-Length-Consistent-Character-Video-With-One-Prompt/
├── README.md               ← start here (what it does, quick start)
├── SYSTEM_PROMPT.md        ← the whole workflow, one standalone prompt
├── CHATGPT_SETUP.md        ← ChatGPT routes, Full access, Project loader
├── AGENTS.md               ← tells Codex: read the instructions, run nothing, browser only
├── CLAUDE.md               ← tells Claude Code: read the instructions, run nothing, browser only
├── CHANGELOG.md
├── GITHUB_UPLOAD.md        ← this file
├── .gitignore              ← keeps media files out of the repo
├── assets/
│   └── thumbnail/          ← 1200×630 png to be added
├── docs/
│   ├── community-entry.md  ← paste into the DualUp community page
│   └── troubleshooting.md  ← how to run it + symptom → fix
├── examples/
│   ├── README.md
│   └── stop-waiting-for-motivation.md
└── skills/
    └── consistent-character-talking-video/
        ├── SKILL.md
        └── references/
            ├── videoexpress-ui-map.md
            ├── script-character-and-prompts.md
            └── edit-trim-and-export.md
```

## (b) Upload steps

1. Review the diff against the current `main`.
2. Commit with a message that names the version (for example `v4.0.0-rc1: ...`) and push to `main`.
3. Test the system prompt in a fresh chat on production once it is live.
4. Add the thumbnail under `assets/thumbnail/` and fill the community page from `docs/community-entry.md`.
