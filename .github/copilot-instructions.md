## Repository overview

- This is a small static HTML/CSS repository for the Odin Project exercise under `website/html-boilerplate/`.
- The current entry point is `website/html-boilerplate/index.html`. It is a single self-contained document; CSS is inline in the `<style>` block and there is no JavaScript or build step.
- The navigation in `index.html` links to `page-one.html`, `page-two.html`, and `page-three.html`. Those files are not currently present.
- Repository documentation is limited to `README.md`, which contains the project name and a brief Odin greeting.

## Build, test, and lint

- No package manager, dependency manifest, build tool, test runner, or linter is configured.
- There is no repository-provided build or test command.
- Preview the page by opening `website/html-boilerplate/index.html` directly in a browser, or use a local static-file server if one is already available in the development environment.
- Playwright MCP is registered for browser-based preview, interaction, layout, and accessibility checks.
- Before finishing HTML changes, check the browser layout at desktop and mobile widths and verify keyboard focus/hover behavior.

## Architecture and page conventions

- Keep the site as plain HTML unless the task explicitly introduces a framework or separate assets.
- Preserve the semantic page structure: a single `<main>` contains the heading, introductory text, and a `<nav>` labeled for project pages.
- CSS uses custom properties on `:root` for the dark palette and component variables under `index.html`; reuse these variables rather than duplicating color values.
- Layout is CSS-based: the page uses a centered CSS Grid shell, `clamp()` typography and spacing, a three-column `.nav-grid`, and a single-column mobile layout below `700px`.
- Interactive navigation uses `.nav-button`. Its hover and `:focus-visible` states are both styled, with visible focus outlines and animated arrows.
- The existing reduced-motion media query disables animations and transitions. Preserve or add equivalent handling for new motion.
- HTML indentation currently uses four spaces. Keep attribute and nested-element formatting consistent with the surrounding file.
