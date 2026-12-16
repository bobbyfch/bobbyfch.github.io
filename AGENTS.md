# Pocket Arcade maintenance

- `main` is the routine development and production branch. No branches, pull requests or worktrees unless explicitly requested.
- Keep [README.md](README.md) and [catalogue](src/games/catalog.ts) aligned. Keep historical edits in Git rather than adding competing instructions.
- Preserve the existing Astro and Phaser implementation. Test keyboard, touch, pause, restart, reduced motion and load performance. Run `npm ci && npm run build` before committing.

## Deployment ownership

Cloudflare Workers Builds is the primary deployment: existing Worker `bobby-pocket-arcade`, domain `arcade.limaraya.com`, Node.js 24, repository root and branch `main`. Use `npm run build` for the build and `npx wrangler deploy` for the configured deployment. Do not run another production deploy manually while Workers Builds is connected. Preserve the existing GitHub Pages fallback; do not add parallel workflows or create another publisher.

## Interaction changes

Use Apple HIG for interaction semantics, with the web’s native conventions and the project’s existing tokens. Stay with existing controls and accessible primitives. An explicit product direction overrides this default.

- Map the entry point, success path, errors, loading, Back/Cancel/Undo/Retry, state ownership, persistence and focus restoration before changing a flow. Use a one-line check for small changes.
- Choose controls by function: link for destinations, button for actions, switch for immediate booleans, segmented control for a few modes, picker for many options, slider for continuous values, stepper for bounded counts, sidebar/tab for destinations, toolbar for contextual commands, sheet for a temporary task and alert for a critical decision.
- Favor one-column phone layouts, split views only when justified, and visible focus for keyboard or TV remote. Preserve orientation, safe areas, language and text scaling.
- Use semantic tokens. Translucent chrome is optional and needs a solid high-contrast/reduced-transparency fallback; avoid nested glass. Use only licensed assets.
- Verify the affected paths on applicable sizes, input methods, themes, high contrast, reduced motion, large text, keyboard and assistive technology, permissions, loading/offline states and meaningful recovery. Record PASS/FAIL/NOT TESTED; do not claim design or accessibility certification.

Use Material 3 Expressive, Fluent 2, Spectrum 2 or Primer only for a reasoned platform or task exception.

## Dependency security

Use Node LTS security patches, `npm ci`, `npm run security:deps` and `npm run build`. Keep the lockfile in sync, validate exact advisory ranges, and do not expose the development server by default. Never use unreviewed force upgrades or a new hosting service merely to run CI. Preserve verified deployment ownership and report untested live runtime behavior.
