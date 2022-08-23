The following document provides a roadmap for improving and extending Skeleton going forward. Please be aware that nothing shown here is guaranteed. At any point items may be: added, edited, or even dropped entirely.

The goal is to foster discussion with the community, allow us to gather feedback, and help guide priority. We hope to use this to created milestones similar to [SvelteKit](https://github.com/sveltejs/kit/milestones):

- v1.0
- Post-v1.0
- Future/Whenever

## Let Your Voice Be Heard!

🔗 [Join the Discussion!](https://github.com/Brain-Bones/skeleton/discussions/79)

Join the discussion linked above if any of the following apply to you:

- If you are interested in seeing a proposed feature added.
- If there is major feature or improvement absent from this document.
- You would like to volunteer and contribute to any proposed task.

## Critical

These are the most pressing items and should be addressed as soon as possible.

### ~Accessibility (a11y)~ - READY TO TEST

[https://github.com/Brain-Bones/skeleton/issues/41](https://github.com/Brain-Bones/skeleton/issues/41)

The goal is to improve a11y for each and every existing component. The goal is to meet or exceed all available ARIA guidelines. This will be a rolling process that may be handled over the course of several updates.

### ~Decouple From SvelteKit~ - READY TO TEST

[https://github.com/Brain-Bones/skeleton/issues/68](https://github.com/Brain-Bones/skeleton/issues/68)

Test and identifying components that rely on SvelteKit-specific features, discuss solutions for modifying and/or replacing said features, then implement all proposed changes.

### ~Major SvelteKit Update~  - READY TO TEST

[https://github.com/Brain-Bones/skeleton/issues/96](https://github.com/Brain-Bones/skeleton/issues/96)

Rich Harris and the SvelteKit team have [provided a detailed discussion thread](https://github.com/sveltejs/kit/discussions/5748) covering notable upcoming breaking changes for the framework. Their goal is to reduce pain points prior to the v1.0 launch. Thankfully Skeleton should be minimally impacted, with only a handful of updates to the documentation website required. We should update asap to ensure we’re prepared for the future.

- `load api` - should only affect async data table component doc example
- `routing` - will affect the all doc routes, but changes seem reasonable

## General

These are miscellaneous improvements to the Skeleton project as a whole.

- Scheduled Releases - regular/scheduled releases. Most likely every 1-2 weeks
- README - add banner graphic, improve and extend info
- `/libs` Structure - organize public/doc components, utils, themes, etc.
- Sponsorship - continue to add additional sponsor and donation services
- I18n/RTL Support - far reaching and best aimed for post-v1.0

## Documentation

Improvements targeting the documentation website:

- ~SEO - improve natural search traffic (meta head elements, etc)~ - via [#99](https://github.com/Brain-Bones/skeleton/issues/99)
- ~Compare to X - detail how Skeleton compares to other UI libraries ([example](https://vitest.dev/guide/comparisons.html))~ via [#143](https://github.com/Brain-Bones/skeleton/issues/143)
- Detail Hero - name, import snippet, Github links for comp/docs ([see page top](https://mantine.dev/core/button/))
- Table of Contents - make it easier to navigate individual doc pages ([see page right](https://mantine.dev/core/button/))
- Support for Tailwind alternatives ([windi](https://windicss.org/) | unocss)
- Site Search - via [Angolia](https://www.algolia.com/) or any free/cheap alternative
- Design Refresh - minor design update to improve navigation and UX
- Tutorials / Videos - these age quickly so best when things are stable; post-v1.0
- Blog - allows for long-form content (headless: Dev.to, Ghost, etc)

## Themes

Improvements and extensions to themes.

- ~Provide via Package - allow for direct import from NPM package (add to /lib)~ - via [136](https://github.com/Brain-Bones/skeleton/issues/136)
- ~Modular Stylesheets - separate/shareable Tailwind stylesheets for Typography, Forms, etc.~ - via [136](https://github.com/Brain-Bones/skeleton/issues/136)
- Theme Previews - allow users to preview themes immediately ([example](https://github.com/saadeghi/theme-change))
- More Curated Presets - add more presets; generated with [theme generator](https://skeleton.brainandbonesllc.com/guides/themes)

## Improvements

Improvements to existing components and utilities.

- ~Hover Styles - default to hover brightness 110% (brighter) instead of 90% (darker)~ - via [124](https://github.com/Brain-Bones/skeleton/issues/124)
- ~SVG Icons - abstract all SVG icons to `/lib/icons.ts`~ via [121](https://github.com/Brain-Bones/skeleton/issues/121)
- ~Alerts - a minor design update to match Skeleton homepage alert~ - via [141](https://github.com/Brain-Bones/skeleton/issues/141)
- Vitest Config - review options to improve the Vitest config, especially for [jsdom](https://vitest.dev/guide/features.html#mocking)
- Tailwind Config - review options to reduce onboarding steps ([issue](https://github.com/tailwindlabs/tailwindcss/discussions/7720))
- Conic Gradient - nearly complete, just needs to support color prop values
- Dialogs/Toasts - visually display queued notifications
- Code Block - implement the “copy button” component
- Animations - improve animations and transitions for all relevant components

## Components

Implement additional components to the library.

- Copy Button ([example](https://mantine.dev/core/copy-button/)) - copies any provided data/text to clipboard
- File Button ([example](https://mantine.dev/core/file-button/)) - open file picker with a button
- Keys ([example](https://mantine.dev/core/kbd/)) - visual reference for keyboard shortcuts
- Swapper ([example](https://daisyui.com/components/swap/)) - toggles between two `<slot>` contents
- Skeleton/Placeholder ([example](https://bootstrap-vue.org/docs/components/skeleton)) - text load state placeholders
- App Bar ([example](https://mui.com/material-ui/react-app-bar/)) - top bar for page header
- App Shells ([example](https://mantine.dev/core/app-shell/)) - supports multiple responsive layouts
- Color Picker ([example](https://mantine.dev/core/color-picker/)) - color mixer; import/export hex, rgba, hsl, etc.
- Countdown ([example](https://dribbble.com/shots/14483761-Timer)) - visualize amount/time remaining

## Utilities

Implement additional utility features to the library. Utilities are features that may go beyond the scope of components.

> NOTE: may separate each of these to dedicated NPM packages (ala Mantine).

> Contributors: please review with core maintainers before proceeding.

- Autocomplete ([example](https://mantine.dev/core/autocomplete/)) - provide typeahead suggestions for inputs, etc.
- Transitions ([css](https://svelte.dev/tutorial/custom-css-transitions), [js](https://svelte.dev/tutorial/custom-js-transitions)) - canned library of Svelte transitions
- Date/Time Picker ([example](https://mantine.dev/dates/date-picker/)) - capture date/times or ranges
- Video Player - wrap HTML5 player, extends features, themed UI

## Third-Party Tooling

> NOTE: likely Post-v1.0

Skeleton will never cover all requires for building a modern web app, however we can provide an opinionated list of tooling that pair well with the library. Perhaps with bonus features such as Tailwind styles, JS snippets, recommended configs, etc.

- Syntax Highlighting - [Highlight.js](https://highlightjs.org/) (used for CodeBlocks!)
- Date/Time - [Date-Fns](https://date-fns.org/), [Day.js](https://day.js.org/)
- Forms - [Felte](https://felte.dev/) + [Yup](https://github.com/jquense/yup)
- Data Viz - [Chart.js](https://www.chartjs.org/), [D3](https://d3js.org/), [Pixi.js](https://pixijs.com/)
- Icons - [FontAwesome](https://fontawesome.com/)
- WYSIWYG - [Quill.js](https://quilljs.com/)