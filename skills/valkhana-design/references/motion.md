# Motion, video and 3D

Pick the simplest tool that does the job. Return to [SKILL.md](../SKILL.md) for routing and the zero-cost rule.

| Tool | Use when | Not when |
|---|---|---|
| CSS / WAAPI transitions | Hover, focus and simple state motion | Layout or exit choreography that needs JS |
| UI motion library already in the project | Shared-element or exit choreography in a project that already has one | The project has none and CSS suffices; never add a second one |
| `scroll-craft` | Scroll-linked parallax or pinned scroll storytelling on a live page (Windows Desktop only) | The deliverable is a video file |
| HyperFrames | Deterministic HTML/CSS/GSAP motion graphics rendered to MP4 or GIF, no React | The video needs React state or Three.js scenes |
| Remotion | React-templated or data-driven video, or Three.js composed into video | The project is not React, or does not qualify for the free licence; use HyperFrames |
| Three.js | An interactive 3D scene in a live page, no React | The output is video |
| React Three Fiber | The same 3D scene inside a React project | The project is not React |
| FFmpeg | Transcode, GIF palette, mux, frame extraction after a render | Re-rendering in a headless browser would do |

## Rules

- Never combine overlapping motion frameworks in one deliverable (for example HyperFrames and Remotion, or two UI motion libraries).
- Video rendering, headless 3D rendering and FFmpeg encoding run on the Windows Desktop only. Never install rendering stacks on Main, Auxiliary or Hub.
- Remotion and HyperFrames agent skills stay project-local, recorded in each project's `skills-lock.json`.

## Licence and cost

- Remotion: free only for individuals, teams of up to 3 people in total (contractors count), qualifying non-profits, or evaluation; 4 or more people need a paid Company License. Never `@remotion/lambda` or `@remotion/cloudrun`. Client-side rendering telemetry cannot be disabled, so avoid it.
- HyperFrames: no `media-use`, no HeyGen, no ElevenLabs, no `publish`. Telemetry off (`DO_NOT_TRACK=1`, `HYPERFRAMES_NO_TELEMETRY=1`).
- FFmpeg on the Desktop is a GPLv3 build. Use it locally; never redistribute the binary.
- Animate (`cth9191/animate`) was evaluated and deferred. Do not use it unless the owner asks.
