# ViLine for Mac: MCP server

ViLine is a video editor for Mac, iPhone, iPad and Android. The Mac app has a built-in MCP server, so Claude Code, Codex, Cursor and other MCP clients can edit your projects while you watch.

![Claude Code edits a project in ViLine for Mac: three clips, a title and a color correction on the timeline, and a Stop button](images/agent-at-work.png)

This repository holds the setup notes for the server. The app itself is not open source. It is free to download and puts no watermark on exported videos.

- Mac App Store: https://apps.apple.com/app/viline-mcp-video-editor/id6835181026
- Direct download: https://viline.info/
- How it works: https://viline.info/features/mcp-video-editing/

You need macOS 26 or later and a Mac with Apple silicon.

## What an agent can do

- See the list of projects, open the ones you allow, make a new project from a folder of clips.
- Render a frame as a picture and read the analysis of a clip: scenes, speech, text on screen.
- Cut, trim, split and arrange clips, change speed, crop and set transitions.
- Add text and captions, fix the words, change their style and animation.
- Correct color, apply filters and presets.
- Work with sound: volume, fades, noise reduction, music, text-to-speech, dubbing.
- Export the film to a folder you allow.

MCP Inspector lists 82 tools in ViLine 11.1. Clients that support MCP prompts also get ready recipes: a rough cut from a folder, titles and export, color and transitions.

## Connect

1. Open ViLine and choose **Agent > Connect Agent on This Mac...**
2. Pick your client and its access: full, view only, or the permissions you choose.
3. Copy what ViLine shows. Claude Code, Codex and Antigravity get a command for Terminal, Cursor and Claude Desktop get a snippet for their settings file. The token is shown once.
4. Ask the agent: `What projects are in ViLine?`

By default the client starts a small helper inside the app (stdio), and the helper opens ViLine when it is closed. Cursor connects over HTTP to `http://127.0.0.1:7429/mcp`; ViLine must be open then.

For Claude Code over HTTP the command looks like this:

```bash
claude mcp add -s user --transport http viline http://127.0.0.1:7429/mcp --header "Authorization: Bearer <token>"
```

## Try it

> Make a rough cut from the videos in my footage folder, add a title and export it.

> Look at the open project and tell me which cuts feel too long. Do not change anything.

> Trim the second clip to five seconds and show me its first frame.

## Access and limits

- The server listens only on this Mac. Every client has its own token, and you can revoke it in **Agent > Agent Settings...**
- ViLine asks before an agent opens a project. Files come only from the folders you add.
- While an agent works, the project is locked for your own edits. You can watch and stop it with Command-period.
- Edits and project files stay on the Mac. Analysis, dubbing, online captions, text-to-speech and music go through ViLine servers and use the daily limits of your ViLine account.
- What the agent reads goes to the company behind that agent: the description of the project, its texts and the frames it asks for.
- Checked in December 2026 with Claude Code and ViLine 11.1. Other clients may behave differently.

Questions: support@viline.info
