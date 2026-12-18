# Parts Catalog: Initial Research

## Finding

There is no single source that automatically solves both problems: **catalog data and part identifiers** and **3D geometry to display in the editor**. Treat these as separate layers.

## Candidates

| Source | What it provides | Limitations / notes | Potential role |
|---|---|---|---|
| [Rebrickable API](https://rebrickable.com/api/v3/docs/) | Catalog of sets, parts, colors, and relationships; API access requires a key. The docs say to use CSV downloads for bulk catalog data instead of making bulk API requests. | Catalog data is not 3D geometry. Check current limits, API terms, and data reuse/redistribution terms before using it. | Names, numbers, colors, and catalog search, if the terms fit. |
| [LDraw Parts Library](https://library.ldraw.org/) | 3D part files in the LDraw format; the official library is maintained and has format documentation. | The app needs to parse LDraw or use a compatible renderer. Check usage and attribution terms before distribution. | Brick geometry for rendering in the scene. |
| [BrickLink API](https://static.bricklink.com/alpha/default/api_wiki.html) | Catalog and store data; the docs include catalog item lookup. | The API is primarily intended for programmatic store management and requires OAuth and registration. It may not be the simplest catalog source for this editor. | Possible future marketplace or pricing integration, not MVP. |

## Proposed sequence

1. Use a few procedural placeholder shapes in the MVP (for example, 2×2 and 2×4 bricks). This lets us learn the editor and project format without depending on an external API.
2. Create a catalog adapter with an independent data model: `partId`, name, dimensions/shape, color variants, source, and geometry identifier.
3. Run a small technical experiment with one LDraw part file and verify that it renders in the browser.
4. Separately investigate mapping part numbers and colors between Rebrickable and LDraw. Do not assume their identifiers map directly in every case.
5. Before including a full dataset, record the decision and the applicable license/terms in an ADR.

## Sources

- [Rebrickable API docs](https://rebrickable.com/api/v3/docs/) — API scope, authentication, and guidance for bulk CSV downloads.
- [LDraw Library](https://library.ldraw.org/) — official parts library, tracker, and format documentation.
- [LDraw Official Part](https://wiki.ldraw.org/wiki/Official_Part) — certification process for official parts.
- [BrickLink API manual](https://static.bricklink.com/alpha/default/api_wiki.html) — catalog and API documentation.
- [BrickLink API terms](https://www.bricklink.com/help.asp?helpID=2436) — API terms of use.
