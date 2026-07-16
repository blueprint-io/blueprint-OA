# 2D → 3D: Sketch-to-Geometry Challenge

Draw a shape. Turn it into 3D. Make it look cool.

## Overview

Build a browser app where a user sketches a 2D drawing, the sketch is sent to the **Gemini API** for interpretation, and the result is used to generate and render a **3D piece of geometry** in an interactive **three.js** scene — written in **TypeScript**.

Going from a flat sketch to a believable 3D object is inherently ambiguous — a circle could become a sphere, a cylinder, or a cone, and a closed outline could be extruded, revolved, or inflated. There's no single correct answer. This challenge is about how you use an LLM to reason about that ambiguity, and how you translate its output into real geometry on screen.

## The Challenge

Build an app that does the following, end to end:

1. **Draw** — Provide an in-browser canvas where a user can sketch a 2D shape (e.g. freehand or simple line/curve drawing).
2. **Interpret** — Send the drawing to the Gemini API and have it interpret the sketch (shape, proportions, notable features — you decide what to ask for and how).
3. **Generate** — Use Gemini's response to derive a 3D geometry (an extrusion, a lathed/revolved solid, a primitive, a procedurally built mesh — your call).
4. **Render** — Display the resulting geometry in an interactive three.js scene: orbit/rotate the camera, reasonable lighting, and materials that make the object read clearly in 3D.

## Technical Requirements

- **TypeScript** — required.
- **three.js** — required for the 3D scene and geometry.
- **Gemini API** — required for interpreting the drawing. An API key will be provided to you (see [Getting Started](#getting-started)).
- **Runs in the browser.** Framework/bundler choice (Vite, plain HTML, React, etc.) is up to you.

## Constraints / Non-goals

This brief is intentionally open-ended. A few things are explicitly *not* prescribed:

- There's no fixed input format beyond "drawn by the user in-browser" — no file upload, no multi-view/blueprint input (front + side, etc.), just one sketch.
- There's no required Gemini prompting strategy or response schema — design the interpretation step however makes sense to you.
- There's no time limit on this challenge. Take the time you need to build something you're proud of.
- A backend is not required unless you want one (e.g. to keep your API key server-side) — a purely client-side app is fine.

## Suggested Approach (optional)

One possible path, offered only as a starting point — feel free to ignore it entirely:

- Capture the canvas as an image and send it to Gemini asking for a structured description of the shape (e.g. primitive type, approximate dimensions, symmetry, whether it should be extruded or revolved).
- Parse that structured response and use it to construct a corresponding three.js geometry (`ExtrudeGeometry`, `LatheGeometry`, a primitive, or a custom `BufferGeometry`).

You're free to take a completely different approach — e.g. having Gemini reason about the outline's path directly, or chaining multiple prompts.

## Evaluation Criteria

We're mainly looking at:

- **Creativity** — how thoughtfully you handle the ambiguity of turning a 2D sketch into a 3D interpretation.
- **Understanding of geometry** — how well you reason about and construct the resulting 3D form (extrusion, revolution, mesh construction, proportions).
- **Visual quality** — does the final result look good? Lighting, materials, camera controls, overall polish.
- **Functionality** — does it actually work, end to end, for more than one sketch? Reasonable handling of loading states and failures.

Code quality and clean TypeScript are expected, but this challenge is judged first on the creativity and quality of the result.

## Getting Started

1. You'll be provided with a Gemini API key — no need to create your own.
2. Store it as an environment variable (e.g. in a local `.env` file) — **do not commit your API key**.
3. Set up your own project (Node 18+ recommended; package manager and bundler of your choice — Vite + three.js + TypeScript is a solid default if you want one).

## Submission

- Push your work to a GitHub repository (public, or shared with us directly).
- Include your own `README.md` with setup and run instructions (how to install dependencies, add the API key, and start the app).
- Share the repo link with us when you're done.

## Resources

- [three.js documentation](https://threejs.org/docs/)
- [Gemini API documentation](https://ai.google.dev/gemini-api/docs)

Good luck, and have fun with it.
