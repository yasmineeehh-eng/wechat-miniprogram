---
name: wechat-miniprogram
description: Use when developing, reviewing, debugging, or optimizing WeChat Mini Programs with WXML, WXSS, WXS, app/page/component lifecycle code, wx APIs, login, sharing, subscription messages, WeChat Pay, cloud development, project configuration, package-size optimization, privacy compliance, or WeChat review constraints.
---

# WeChat Mini Program

Use this skill when the user is working on a WeChat Mini Program, including native mini program projects, CloudBase mini programs, or mini program pages/components generated from product requirements.

## Core Workflow

1. Inspect the existing mini program structure before editing: `app.json`, `project.config.json`, `package.json`, `pages/`, `components/`, `utils/`, `services/`, `cloudfunctions/`, and any subpackages.
2. Follow the project's current conventions for JavaScript vs TypeScript, component style, state shape, request wrappers, naming, and directory layout.
3. Implement native mini program surfaces with the correct file set: `.wxml`, `.wxss`, `.js` or `.ts`, and `.json` when page/component configuration is needed.
4. Prefer reusable custom components for repeated UI or business interaction patterns.
5. Keep platform constraints visible in the implementation and final notes: request domain whitelist, HTTPS, privacy authorization, package size, review-sensitive APIs, and WeChat DevTools npm build steps.
6. When using TDesign components, also use `$tdesign-miniprogram`.

## Project Patterns

Typical native project layout:

```text
app.js
app.json
app.wxss
project.config.json
sitemap.json
pages/
  index/
    index.js
    index.json
    index.wxml
    index.wxss
components/
utils/
services/
subpackages/
cloudfunctions/
```

Use `subpackages/` when new features could push the main package toward the WeChat size limit. Keep launch-critical pages and shared utilities in the main package; put lower-frequency features such as settings, reports, marketing pages, and history views into subpackages.

## Platform Rules

- All `wx.request` endpoints must use HTTPS and be configured in the Mini Program backend domain whitelist.
- Do not use DOM APIs or browser-only assumptions; mini programs use a dual-thread runtime.
- Use page, component, and app lifecycles intentionally. Avoid mixing long-running async work into lifecycle hooks without cancellation or stale-state guards.
- Minimize `setData` calls and payload size. Set only fields used by the view, update nested paths when possible, and avoid sending large objects repeatedly.
- Request sensitive permissions only at the moment of need, with user-facing context in the UI.
- Use subscription messages instead of deprecated template-message patterns.
- For payment, call `wx.requestPayment` only with server-generated prepay parameters. Never place merchant secrets or signing keys in client code.
- Note review-sensitive areas: payments, user data, location, content generation, medical/finance claims, external links, and privacy collection.

## Implementation Guidance

### Requests

If the project does not already have a wrapper, add one under `utils/` or `services/` and centralize:

- `baseURL`
- token/session handling
- status-code handling
- `wx.login` refresh flow when applicable
- consistent toast or error return behavior

Do not scatter raw `wx.request` calls across pages unless the existing codebase already does that and the change is intentionally small.

### Login

Use `wx.login()` to obtain a code and exchange it on the server. Treat `openid`, session keys, access tokens, and refresh tokens as backend-owned security concerns. Store only the minimum client token/session state needed by the project.

### Sharing

Implement `onShareAppMessage` and `onShareTimeline` only where the feature needs sharing. Include stable paths and required query parameters. Keep share images reliable and publicly accessible.

### Cloud Development

For CloudBase or `wx.cloud` projects, inspect `env`, cloud function names, database collection names, and security rules before editing. Keep client-side writes consistent with the existing permission model.

## Reference Loading

Load reference files only when needed:

- `references/getting_started.md`: project basics and onboarding details.
- `references/framework.md`: framework behavior, lifecycles, pages, components, routing, and templates.
- `references/api.md`: WeChat API usage.
- `references/cloud.md`: cloud development and `wx.cloud`.
- `references/components.md`: native component reference.
- `references/reference.md`: concise official-reference index.
- `references/other.md`: miscellaneous platform notes.

For large references, search within the file for the API or feature name instead of reading the whole file.
