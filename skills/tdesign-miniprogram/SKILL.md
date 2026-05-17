---
name: tdesign-miniprogram
description: Use when building, modifying, or reviewing WeChat Mini Program UI with Tencent TDesign Mini Program components, including component imports, t-button, t-input, t-form, t-cell, t-tabs, t-dialog, t-toast, t-navbar, theme customization, dark mode, design consistency, or replacing hand-written UI with TDesign components.
---

# TDesign Mini Program

Use this skill when the user wants a WeChat Mini Program interface built with Tencent TDesign Mini Program, or when an existing mini program already depends on `tdesign-miniprogram`.

## Core Workflow

1. Confirm whether the project already uses `tdesign-miniprogram` by checking `package.json`, `miniprogram_npm/`, page/component `.json` files, and `app.json`.
2. If adding TDesign, install `tdesign-miniprogram`, ensure WeChat DevTools npm build is expected, and update `project.config.json` only when the project needs manual npm packing.
3. Import components through each page/component `.json` file using `usingComponents`.
4. Use TDesign components for standard controls instead of hand-rolled equivalents: buttons, inputs, cells, forms, tabs, dialogs, toast/message, pickers, navbar, empty states, loading, steps, and upload.
5. Keep WXML clear and data-driven; keep styling in WXSS focused on layout, spacing, and light customization.
6. When the task involves mini program behavior beyond UI, also use `$wechat-miniprogram`.

## Setup Notes

Install when needed:

```bash
npm i tdesign-miniprogram -S --production
```

After dependency changes, the user must build npm in WeChat DevTools.

If the project uses manual npm packing, `project.config.json` commonly includes:

```json
{
  "setting": {
    "packNpmManually": true,
    "packNpmRelationList": [
      {
        "packageJsonPath": "./package.json",
        "miniprogramNpmDistDir": "./"
      }
    ]
  }
}
```

If TDesign styles conflict, check whether `"style": "v2"` in `app.json` is causing the problem before changing unrelated CSS.

## Component Import Pattern

Add only the components used by the page:

```json
{
  "usingComponents": {
    "t-button": "tdesign-miniprogram/button/button",
    "t-input": "tdesign-miniprogram/input/input",
    "t-cell": "tdesign-miniprogram/cell/cell",
    "t-cell-group": "tdesign-miniprogram/cell-group/cell-group"
  }
}
```

## UI Guidance

- Use TDesign's native component states and props before custom styling.
- Keep form validation messages close to the field.
- Use `t-toast`, `t-message`, or `t-dialog` for feedback instead of custom popups unless the product interaction needs a custom component.
- Keep component imports local to each page/component to avoid unused dependencies.
- For dense operational tools, prefer compact cells, forms, segmented tabs, and predictable action bars over decorative layouts.
- Preserve the project's existing spacing, color, and typography conventions unless the task is a UI redesign.

## Reference Loading

Load reference files only when needed:

- `references/miniprogram/getting-started.md`: installation and first-use notes.
- `references/miniprogram/overview.md`: library overview.
- `references/miniprogram/custom-theme.md`: theme customization.
- `references/miniprogram/custom-style.md`: component style overrides.
- `references/miniprogram/dark-mode.md`: dark-mode adaptation.
- `references/miniprogram/components/<component>.md`: detailed docs for a specific component.
- `references/miniprogram-chat/`: chat component and AI chat interface patterns.

For component details, open only the specific component reference needed for the task.
