## SSR Load Function Issues

Please aware that there are [known issues when using Svelte stores with SSR](https://github.com/sveltejs/kit/discussions/4339#discussioncomment-2384978). This is an issue that could affect the following features within Skeleton:

* Drawers via `drawerstore`
* Modals via `modalStore`
* Toasts via `toastStore`

In order to prevent these issues, avoid the use of these stores within **SvelteKit Load functions** in your application

## Route Initializations Issues

Likewise, if you need to trigger these stores on route initialization, we advise triggering the `open()` method after the [SvelteKit Browser environment context](https://kit.svelte.dev/docs/modules#$app-environment) is available.

```ts
import { browser } from '$app/environment';
if (browser) drawerStore.open(settings);
```

## Additional Context

[Please see this thread for more information](https://github.com/skeletonlabs/skeleton/pull/580).