> NOTE: since most tasks here are now complete, please check the updated roadmap provided in this discussion thread: https://github.com/Brain-Bones/skeleton/discussions/503

---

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

## General

These are miscellaneous improvements to the Skeleton project as a whole.

- ~Accessibility (a11y) - focus/keyboard/ARIA~ - via [41](https://github.com/Brain-Bones/skeleton/issues/41)
- ~Decouple From SvelteKit~ - via [68](https://github.com/Brain-Bones/skeleton/issues/68)
- ~Major SvelteKit Update~  - via [96](https://github.com/Brain-Bones/skeleton/issues/96)
- ~Investigate support for Skeleton + Daisy UI~ - See Docs > Comparison
- ~Invesgitate support for Skeleton + Flowbite~ - See Docs > Comparison
- ~README - add banner graphic, improve and extend info~
- ~Support for Tailwind alternatives ([windi](https://windicss.org/) | [unocss](https://uno.antfu.me/))~ - via [152](https://github.com/Brain-Bones/skeleton/issues/152)
- ~Design a new and unique brand logo for the Skeleton project~
- Accessibility (a11y) for visual disabilities and color contrast - via [151](https://github.com/Brain-Bones/skeleton/issues/151)
- I18n/RTL Support - far reaching and best aimed for post-v1.0

## Documentation

Improvements targeting the documentation website:

- ~SEO - improve natural search traffic (meta head elements, etc)~ - via [#99](https://github.com/Brain-Bones/skeleton/issues/99)
- ~Compare to X - detail how Skeleton compares to other UI libraries ([example](https://vitest.dev/guide/comparisons.html))~ via [#143](https://github.com/Brain-Bones/skeleton/issues/143)
- ~Improve component docs that support `$$restProps`~
- Docs site design refresh:
    - ~Improve navigation, layout, and UX~ - via [158](https://github.com/Brain-Bones/skeleton/issues/158)
    - ~Doc improvements import snippet, Github links for comp/docs~ - via [#302](https://github.com/Brain-Bones/skeleton/issues/302)
    - Table of Contents - easier to navigate individual doc pages  - via [357](https://github.com/Brain-Bones/skeleton/issues/357)
    - ~Site Search - via [Angolia](https://www.algolia.com/)~
- Tutorials / Videos - these age quickly so best when things are stable; post-v1.0
- Blog - allows for long-form content (headless: Dev.to, Ghost, etc)

## Themes

Improvements and extensions to themes.

- ~Provide via Package - allow for direct import from NPM package (add to /lib)~ - via [136](https://github.com/Brain-Bones/skeleton/issues/136)
- ~Modular Stylesheets - separate/shareable Tailwind stylesheets for Typography, Forms, etc.~ - via [136](https://github.com/Brain-Bones/skeleton/issues/136)
- ~Theme Picker + Previews - allow users to preview preset themes immediately~ - via [282](https://github.com/Brain-Bones/skeleton/pull/282)
- ~Theme Generator Overhaul~ - overhaul and combine into a single component via [278](https://github.com/Brain-Bones/skeleton/pull/278)
- ~More Curated Presets - add more presets; generated with [theme generator](https://www.skeleton.dev/guides/themes/generator)~

## Improvements

Improvements to existing components and utilities.

- ~Hover Styles - default to hover brightness 110% (brighter) instead of 90% (darker)~ - via [124](https://github.com/Brain-Bones/skeleton/issues/124)
- ~SVG Icons - abstract all SVG icons to `/lib/icons.ts`~ via [121](https://github.com/Brain-Bones/skeleton/issues/121)
- ~Alerts - a minor design update to match Skeleton homepage alert~ - via [141](https://github.com/Brain-Bones/skeleton/issues/141)
- ~Vitest Config - review options to improve the Vitest config~ - via [144](https://github.com/Brain-Bones/skeleton/issues/144) | [146](https://github.com/Brain-Bones/skeleton/issues/146)
- ~Conic Gradient - nearly complete, just needs to support color prop values~ - via [203](https://github.com/Brain-Bones/skeleton/issues/203)
- ~Code Block - implement the “copy button” component~ - via [204](https://github.com/Brain-Bones/skeleton/issues/204)
- Dialogs - visually display queue dialogs - via [197](https://github.com/Brain-Bones/skeleton/issues/197)
- Toasts - visually display queued toasts - via [198](https://github.com/Brain-Bones/skeleton/issues/198)
- Animations - improve animations and transitions for all relevant components - via [374](https://github.com/Brain-Bones/skeleton/issues/374)
- Improved automated test coverage and testing "depth" - via [150](https://github.com/Brain-Bones/skeleton/issues/150)

## Components

Implement additional components to the library.

- ~App Bar ([example](https://mui.com/material-ui/react-app-bar/)) - top bar for page header~ - via [168](https://github.com/Brain-Bones/skeleton/issues/168)
- ~App Shells ([example](https://mantine.dev/core/app-shell/)) - supports multiple responsive layouts~ - via [158](https://github.com/Brain-Bones/skeleton/issues/158)
- ~Keys ([example](https://mantine.dev/core/kbd/)) - visual reference for keyboard shortcuts~ - via [200](https://github.com/Brain-Bones/skeleton/issues/200)
- ~Skeleton/Placeholder ([example](https://bootstrap-vue.org/docs/components/skeleton)) - text load state placeholders~ - via [205](https://github.com/Brain-Bones/skeleton/issues/205)
- Swapper ([example](https://daisyui.com/components/swap/)) - toggles between two `<slot>` contents - via [202](https://github.com/Brain-Bones/skeleton/issues/202)
- ~Timer ([example](https://dribbble.com/shots/14483761-Timer)) - visualize amount/time remaining - via [206](https://github.com/Brain-Bones/skeleton/issues/206)~
- Chips ([Example](https://material.io/components/chips#types)) - have various configurations for selection and toggle

## Actions

Make use of Svelte Actions (aka directives) for these features.

- ~Copy to Clipboard ([example](https://mantine.dev/core/copy-button/))~ - copies any provided data/text to clipboard - via [199](https://github.com/Brain-Bones/skeleton/issues/199)
- ~File Button + Dropzone ([example](https://mantine.dev/core/file-button/)) - open file picker button plus drag/drop area - via~ [201](https://github.com/Brain-Bones/skeleton/issues/201)
- ~Improve Tooltips - using actions with or in place of the component~ - via [195](https://github.com/Brain-Bones/skeleton/issues/195)
- ~Improve Menus - using actions with or in place of the component~ - via [196](https://github.com/Brain-Bones/skeleton/issues/196)

## Utilities

Implement additional utility features to the library. Utilities are features that may go beyond the scope of components.

> NOTE: may separate each of these to dedicated NPM packages (ala Mantine).

> Contributors: please review with core maintainers before proceeding.

- Autocomplete ([example](https://mantine.dev/core/autocomplete/)) - provide typeahead suggestions for inputs, etc. - via [377](https://github.com/Brain-Bones/skeleton/issues/377)
- Color Picker ([example](https://mantine.dev/core/color-picker/)) - color mixer; import/export hex, rgba, hsl, etc. - [376](https://github.com/Brain-Bones/skeleton/issues/376)
- Transitions ([css](https://svelte.dev/tutorial/custom-css-transitions), [js](https://svelte.dev/tutorial/custom-js-transitions)) - canned library of Svelte transitions - via [374](https://github.com/Brain-Bones/skeleton/issues/374)
- Date/Time Picker ([example](https://mantine.dev/dates/date-picker/)) - capture date/times or ranges
- Video Player - wrap HTML5 player, extends features, themed UI

## Third-Party Tooling

> DONE: see Docs > Recommended section in docs

Skeleton will never cover all requires for building a modern web app, however we can provide an opinionated list of tooling that pair well with the library. Perhaps with bonus features such as Tailwind styles, JS snippets, recommended configs, etc.

- Syntax Highlighting - [Highlight.js](https://highlightjs.org/) (used for CodeBlocks!)
- Date/Time - [Date-Fns](https://date-fns.org/), [Day.js](https://day.js.org/)
- Forms - [Felte](https://felte.dev/) + [Yup](https://github.com/jquense/yup)
- Data Viz - [Chart.js](https://www.chartjs.org/), [D3](https://d3js.org/), [Pixi.js](https://pixijs.com/)
- Icons - [FontAwesome](https://fontawesome.com/)
- WYSIWYG - [Quill.js](https://quilljs.com/)