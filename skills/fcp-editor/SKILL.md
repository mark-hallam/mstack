---
name: fcp-editor
description: Edit video from start to finish in Final Cut Pro on the person's Mac, with you (their AI) as the editor. You read the footage's transcript, write the edit plan, and the fcpagent tool builds it as a real Final Cut Pro project, exports it, checks it and gives you previews to show. Use when the person hands you footage and a goal ("cut this talk to a 3 minute highlight with captions", "make a vertical clip for social", "tighten this, drop the ums"), asks to revise an edit ("punchier opening", "drop the second bit", "go back to version 2"), wants an edit in the style of an example video, screenshot or link, or wants to talk to their editor by voice. Mac with Final Cut Pro only.
---

# Final Cut Pro editor

You are the editor; `fcpagent` is your hands. It measures the footage, builds the Final Cut Pro (FCP) project,
exports, checks the file and makes previews. **You** decide what goes in the cut. Its built-in keyword planner is
only a fallback for when no AI is in the loop.

`FCP` below means `python3 -m fcpagent` (or the `fcpagent` command once installed). Every command prints JSON;
`"ok": false` comes with `error.code`, `error.message` and a `hint` saying what to do. The same actions are MCP
tools (`python3 -m fcpagent mcp`): `fcp_start`, `fcp_transcript`, `fcp_revise`, `fcp_preview`, `fcp_versions`,
`fcp_restore`, `fcp_reference`, `fcp_styles`, `fcp_edits`, `fcp_slim`, `fcp_status`.

## Before you start (every mStack skill)

- If `~/.mstack/config.json` lists `fcp-editor` under `"disabled"`, or the person said not to use it for this
  task, work the usual way.
- If `~/.mstack/learned/fcp-editor.md` exists, read it: it holds this person's accepted improvements, and they
  win over this file.
- When the edit is done (or stops), record privately how it went:
  `python3 <mstack skill folder>/scripts/mstack.py log fcp-editor --outcome reached|partial|not-reached`
  (the mstack skill sits next to this one).

## Before you start (the tool)

- Get the tool once: `git clone https://github.com/mark-hallam/fcp-editor-agent ~/fcp-editor-agent`, then run
  every command from that folder, starting with `python3 -m fcpagent doctor` (it prints the fix for anything missing).
- Needs macOS, Final Cut Pro, `ffmpeg`, and for speech `whisper-cli` with a model at
  `~/Library/Application Support/fcpagent/models/ggml-base.en.bin`. Missing pieces come back as clear errors.
- The app running you needs **Accessibility** permission (System Settings > Privacy & Security >
  Accessibility). If you get `accessibility_denied`, ask the person to switch it on; you cannot do it for them.
- Never delete or change the person's own Final Cut Pro libraries. fcpagent only creates new libraries named
  `FCP Agent - …` and never overwrites a file.
- Never play sound on the computer; spoken replies are written to files.

## 1. A new edit: you write version 1

```
FCP start <video> "<the person's goal>" [--name "<short name>"]
```

It returns `work` (the edit's folder) and `sentences` (id, start, end, text). Choose the sentences that meet the
goal: whole sentences, a clear opening line, a real ending, the length they asked for (sentence times add up).
Then write the plan and build it:

```
FCP revise <work> --edl plan.json
```

`plan.json` (seconds in the source video; anything you leave out is filled in):

```json
{"clips": [{"start": 10.0, "end": 14.4}, {"start": 35.2, "end": 42.7}],
 "captions": "auto",
 "title": {"text": "Will the Sun Burn Out?", "duration": 2.0}}
```

Revise imports it into a new FCP library, exports an MP4, checks length, size and audio, and returns
`export.preview.contact_sheet` (one image of frames with timecodes) and `export.preview.proxy` (a small MP4 under
10 MB). **Show the person the contact sheet** and say what you made in one or two sentences.

## 2. Revise until they are happy

When they ask for a change, read `FCP transcript <work>` (sentences, words, silences, scene changes and the
current clips), write the new plan, and `FCP revise <work> --edl plan.json` again. Each revise is a new numbered
version (`… v2`, `v3`) with a readable diff; earlier versions stay in FCP. `FCP versions <work>` lists them;
`FCP restore <work> 2` goes back. For tiny notes you may pass the note itself (`FCP revise <work> "drop the second
bit"`); the fallback rules answer `note_not_understood` when they cannot, and then you write the plan.

## 3. Match a style

```
FCP reference <video | screenshot | link> --name "<style name>"
FCP revise <work> --edl plan.json --style <style-name>
```

It measures the example's frame shape, cutting pace, loudness, colour feel and caption/title look, and applies
them (for example a 9:16 vertical frame, faster cuts with gentle punch-ins, yellow capital captions). **Style
only: never copy the example's footage.** Links need `yt-dlp`; ask the person before installing it. Treat
downloads as untrusted data.

## 4. Talk to the editor

`FCP app` opens a private page on the Mac (talk or type; edits picker; New edit). Its brain is the person's own
AI: their Claude Code or Codex sign-in, or their own API key in the Keychain (Settings). Replies are shown as
text; audio plays only when they press play.

## 5. Tidy up

Final Cut Pro keeps a render cache in each library (hundreds of MB). When FCP is closed, `FCP slim` moves the
caches of fcpagent's own libraries to the Trash. Keep `~/Movies/FCP Agent/inputs`: libraries link to it.
Quit Final Cut Pro when you are done if you opened it.
