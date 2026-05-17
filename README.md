# WeChat Mini Program Codex Skills

This repository contains Codex skills adapted from a WorkBuddy Mini Program developer expert.

## Included Skills

- `skills/wechat-miniprogram`: native WeChat Mini Program development, including WXML, WXSS, wx APIs, login, sharing, subscription messages, WeChat Pay, cloud development, package-size checks, privacy, and review constraints.
- `skills/tdesign-miniprogram`: Tencent TDesign Mini Program UI components, including component imports, forms, buttons, dialogs, cells, tabs, theme customization, and dark mode.

## Install

Copy the skill folders into your Codex skills directory:

```powershell
Copy-Item -Recurse .\skills\wechat-miniprogram $env:USERPROFILE\.codex\skills\
Copy-Item -Recurse .\skills\tdesign-miniprogram $env:USERPROFILE\.codex\skills\
```

Restart Codex or open a new Codex session so the skills are discovered.

## Example Prompts

```text
Use $wechat-miniprogram to review this Mini Program feature and implement it with native WXML, WXSS, and wx APIs.
```

```text
Use $tdesign-miniprogram to build this Mini Program page with TDesign components.
```
