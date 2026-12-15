# YouTube agent skills

Vendored from [jakeschincariol/youtube-agent-skill](https://github.com/jakeschincariol/youtube-agent-skill)
at commit `a2feb2104981a375ffd4f87ee04f4f5344ac43c6` (MIT, see `LICENSE-youtube-agent-skill`).

Skills: `yt-script`, `yt-package`, `yt-seo`, `yt-chapters`, `yt-shorts`, `yt-edit`,
`yt-retention`, `yt-viral`, `yt-plan`, `yt-comment`, `yt-audit`.

The Python helpers use only the standard library, read the files you pass them,
and print results. They make no network calls, run no commands and write no files.
None of the skills upload or publish videos; uploading needs a separate step.

Voice profile: copy `.claude/youtube/voice.template.md` to `~/.claude/youtube/voice.md`
and fill it in. The skills read it if it exists.
