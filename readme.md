# Pulsar

Pulsar is a small TypeScript runtime for browser-based ambient displays and kiosk screens. It watches for inactivity, mounts an ambient scene, and exits again when the user interacts with the page.

The project uses native ES modules and a small OS-inspired architecture. There is no bundler or framework.

## Quick start

Requirements: Node.js 20+ and npm.

```bash
npm install
npm run start:app
```

This builds the default `spaceface` domain and serves the generated `public/` directory. Open the URL printed by `serve`.

Useful commands:

```bash
npm run build                         # build spaceface
npm run serve                         # serve an existing public/
npm test                              # build and run the complete test suite
node bin/build-app.mjs starter        # build another domain
node bin/build-app.mjs demo --embed   # inline HTML partials into index.html
```

`public/` is disposable. Each build deletes it, recompiles `src/`, copies the selected domain's static files, and verifies its entrypoint.

## Repository layout

```text
src/
├── os/          Kernel and public runtime primitives
├── drivers/     Browser event adapters: input, media, resize, visibility, wake lock
├── lib/         Pure math and placement helpers
├── apps/        Reusable scenes, elements, and UI helpers
└── domains/     Standalone page targets, each with index.html and boot.ts

bin/             Build and HTML-rebasing scripts
test/            Node test suite using node:test and jsdom
public/          Generated output; ignored by Git
```

The source-to-output mapping is:

- `src/apps/` compiles to `public/pulsar/apps/`.
- `src/os/`, `src/drivers/`, and `src/lib/` compile alongside it.
- The selected `src/domains/<name>/` is compiled and flattened to `public/pulsar/app/` so every built page loads `./pulsar/app/boot.js`.
- The selected domain's non-TypeScript files are copied to the root of `public/`.

Available domains currently include `spaceface`, `starter`, `barebone`, `demo`, `demo-o`, `cursor`, and `spaceface-old`.

## How the runtime works

`<attract-mode>` owns the idle-to-attract lifecycle. The kernel handles mounting, fade transitions, focus, resize, media and iframe awareness, wake lock, aborts, and error reporting.

The page entrypoint calls `launch()` with a named scene registry:

```ts
import { launch } from '../../os/launcher.js';
import { DebugScene } from '../../apps/scenes/debug-scene.js';

const app = launch({
  timeoutMs: 60_000,
  mountTimeoutMs: 5_000,
  scenes: {
    standby: new DebugScene({ title: 'STANDBY' }),
  },
  initialScene: 'standby',
  onAttractStateChange(isActive) {
    document.querySelector('#app')?.toggleAttribute('inert', isActive);
  },
});

// app.attract.enter();
// app.dispose();
```

`launch()` creates `<attract-mode id="attract">` if the page does not already contain one. Its main options are:

| Option | Purpose |
| --- | --- |
| `scenes` | Named `AttractScene` instances available to the page |
| `initialScene` | Scene key mounted when attract mode starts |
| `timeoutMs` | Inactivity period before attract mode starts |
| `fadeMs` | Fade duration |
| `mountTimeoutMs` | Maximum time allowed for a scene mount |
| `wakeLock` | Keep the display awake while active |
| `ignoreMedia` | Allow attract mode while audio or video is playing |
| `pauseInStandby` | Objects with `pause()` / `resume()` to suspend during attract mode |
| `cursor` | Configure an existing `<ascii-cursor>`, or pass `false` to disable it |

## Scene contract

Reusable scenes live under `src/apps/scenes/`. A scene mounts into the runtime stage and must clean up everything it creates:

```ts
export interface AttractScene {
  mount(
    stage: HTMLElement,
    signal: AbortSignal,
    reportError?: (error: unknown) => void,
  ): void | Promise<void>;
  resize?(width: number, height: number): void;
  unmount(stage: HTMLElement): void;
}
```

Respect `signal.aborted` during asynchronous work, use `reportError` for failures after mounting, and make `unmount()` safe to call after a partial mount.

Included reusable modules:

- `DebugScene` — diagnostic dimensions and uptime overlay.
- `SlideshowScene` — animated image slideshow.
- `FloatingImagesScene` — ambient image movement and collision avoidance.
- `PlaylistScene` — timed scene rotation.
- `SlidePlayerScene` — autoplaying markup slides.
- `createHtmlPartialScene()` — loads HTML partials as scenes.
- `<ascii-cursor>` — Shadow DOM ASCII pointer trail.

## Creating a domain

Start from the template:

```bash
cp -R src/domains/starter src/domains/my-domain
node bin/build-app.mjs my-domain
npm run serve
```

Then edit `src/domains/my-domain/index.html` and `boot.ts`. The HTML entrypoint should reference the compiled boot module using this form:

```html
<script type="module" src="./pulsar/app/my-domain/boot.js"></script>
```

The build rewrites that path in the generated root page to `./pulsar/app/boot.js` after flattening the selected domain.

Keep domain-specific HTML, CSS, images, audio, and partials inside the domain directory. Shared behavior belongs in `src/apps/`; browser integration belongs in `src/drivers/`; lifecycle policy belongs in `src/os/`.

## HTML partials

Use the loader from a domain boot file:

```ts
import { createHtmlPartialScene } from '../../apps/scenes/html-partial-scene.js';

const scene = createHtmlPartialScene('./scenes/standby.html');
```

The loader supports external partials and embedded templates, rebases relative asset URLs, preloads referenced assets, and isolates styles with Shadow DOM where requested. `--embed` collects partials into `public/index.html` for deployments that should not make runtime partial requests.

## Tests and boundaries

Run the full suite with:

```bash
npm test
```

The tests cover the lifecycle state machine, scene mounting and cleanup, idle and media behavior, asset loading, HTML rebasing, build flattening, and domain asset references. They also enforce dependency boundaries: `os/` and `drivers/` must not import reusable app modules, and `lib/` must remain self-contained.

## Design notes

- TypeScript is strict and targets ES2022.
- Runtime modules are loaded as native browser ES modules.
- Scene failures are reported through `attract:error` and do not leave the page trapped in attract mode.
- Reduced-motion preferences disable fades and the cursor effect is disabled on touch/coarse pointers.
- The detailed implementation contracts are in `src/os/types.ts` and `src/os/launcher.ts`.
