# BrickBrick

An educational web app for building 3D models from interlocking bricks. The project is also a way to learn AI engineering: product planning, coding agents, workflows, skills, and MCP.

## First-version goal

Users can open an empty 3D scene, choose from a few brick types, place bricks on a grid, rotate and remove them, then save and reopen a model.

## Roadmap

1. **Define the MVP** — intended user, primary workflow, later features, and completion criteria.
2. **Choose the stack and start the app** — compare a small number of options and record the decision in an ADR.
3. **Build a simple 3D editor** — scene, camera, grid, small parts palette, add/move/rotate/remove.
4. **Add the model format and saving** — start with local JSON; consider accounts and cloud storage later.
5. **Connect a parts catalog** — first verify geometry format and license; import a small subset before considering a full catalog.
6. **Add the engineering workflow** — repository instructions, a skill for a repeated task, and MCP only when a specific integration is useful.
7. **Iterate** — each feature gets a short description, a small plan, implementation, manual review, and a note about what we learned.

## Learning principles

- The agent proposes a plan and explains decisions; the project owner understands and approves them.
- Do not add agents, skills, or MCP integrations preemptively. Perform a task first and automate it once a useful pattern repeats.
- Small working steps matter more than a broad feature set.
- Check access terms before using external data, and check redistribution rights for geometry and images before publishing the app.

## Next step

Write a short MVP brief: who will use the app, whether free building or instruction playback matters more, and whether the first version should work without accounts. Save it in `docs/PRODUCT_BRIEF.md` before choosing the technology stack.

## Research

- Initial parts-catalog review: [`docs/research/parts-catalog.md`](docs/research/parts-catalog.md)
- Product reference: [Mecabricks Workshop](https://mecabricks.com/en/workshop)
