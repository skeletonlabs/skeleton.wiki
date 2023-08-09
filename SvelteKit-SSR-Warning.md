## SSR Load Function Issues

Please aware that there are [known issues when using Svelte stores with SSR](https://github.com/sveltejs/kit/discussions/4339#discussioncomment-2384978). This is an issue that could affect the following features within Skeleton:

* Drawers via `drawerstore`
* Modals via `modalStore`
* Toasts via `toastStore`

In order to prevent these issues, Skeleton now requires you to initialize the stores in your root layout using the following:

```ts
import { initializeStores } from '@skeletonlabs/skeleton';

ininitializeStores();
```

## Additional Context

[Please see this thread for more information](https://github.com/skeletonlabs/skeleton/pull/580).