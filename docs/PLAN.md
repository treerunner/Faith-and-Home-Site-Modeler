# Faith & Home Site Modeler: Development Plan

A drag-and-drop tool inside the interactive pattern book. Congregations compose their property from simple pieces, tag each piece with status and use, and see it as a chipboard study model. The composition then feeds pattern matching alongside the existing culture questionnaire.

## Design principles

1. **Sketch, not rendering.** The model should look like a workshop study model: chipboard, basswood, white foam context. Unfinished on purpose, so people feel invited to change it.
2. **Geometry is the source of truth.** Everything shown is derived from what the user placed. No generated imagery stands in for the design.
3. **Blank grid first, real site second.** The grid works for abstract exercises; the address mode puts the same composition on a real parcel.
4. **Pattern-book vocabulary throughout.** Box, box-plus, cluster, object; urban, suburban, rural; adaptive reuse, new construction. The tool should teach the book's language by using it.

## Vocabulary mapping

| Palette piece | Meaning | Pattern-book link |
|---|---|---|
| Rectangle | A bar or wing | Box; combined pieces make Box-Plus |
| Square | Compact volume (hall, house, cottage) | Cluster when repeated |
| Triangle | Mid-century "object in space" church with no clear front or back | Object |

Building type can be inferred from the composition:

- One structure, one piece: **Box**
- One structure, several joined pieces: **Box-Plus**
- Any structure with a triangle or radial plan: **Object**
- Three or more separate structures: **Cluster**

The user can override the inferred type. Site type (urban, suburban, rural) is asked in grid mode and suggested from location in address mode.

## Data model (TypeScript)

```ts
type Status = 'existing' | 'new' | 'removed';   // what stands; reuse is a ReuseZone (below)
type Use = 'worship' | 'fellowship' | 'education' | 'office' | 'housing'
         | 'community' | 'daycare' | 'social_services' | 'other';
type Roof = 'flat' | 'gable' | 'object';

interface Part {
  id: string;
  shape: 'rect' | 'square' | 'tri';
  x: number; y: number;          // meters, local site coordinates
  w: number; d: number;          // width, depth in meters
  rotation: number;              // degrees
  storiesOverride?: number;      // e.g. a steeple base or tall nave
}

interface Structure {
  id: string;
  label: string;                 // "Sanctuary", "Sunday school wing"
  status: Status;
  uses: Use[];
  stories: number;
  floorHeight: number;           // meters, default 3.5; nave default 9
  roof: Roof;
  parts: Part[];
  dwellings?: number;            // for housing; auto-estimated, editable
  provenance: 'user' | 'osm' | 'overture';
}

interface OpenSpace {
  id: string;
  kind: 'parking' | 'lawn' | 'courtyard' | 'court' | 'garden' | 'cemetery';
  polygon: [number, number][];
}

interface Site {
  id: string;
  name: string;
  mode: 'grid' | 'address';
  origin?: { lat: number; lng: number };  // address mode only
  parcel?: [number, number][];            // local meters
  siteType?: 'urban' | 'suburban' | 'rural';
  structures: Structure[];
  openSpaces: OpenSpace[];
  context: { footprints: [number, number][][]; roads: [number, number][][] };
  annotations: { n: number; x: number; y: number; text: string }[];
}
```

Store sites as JSON in Railway Postgres (via Drizzle ORM), with the parcel and origin also in PostGIS columns for spatial queries later. The modeler schema is managed by Drizzle migrations alongside Directus content tables in the same database. There is one `sites` table holding the Site JSON, plus `site_slugs` for URL history. Since M6 it also has PostGIS `origin` and `parcel` columns (lng/lat), written on save.

### Sites and plans (M5.5)

One property can have several plans. The site holds what belongs to the place; each plan holds one proposal for it.

| Site (the property) | Plan (one proposal) |
|---|---|
| name, mode, origin, parcel, siteType | name |
| context (footprints, roads) | structures, openSpaces, trees |
| congregationProfile | annotations |

- Parcel and context come from geocoding once (M6) and are shared by every plan, never copied.
- Existing buildings are copied into each plan, since each plan gives them its own status (keep, adaptive reuse, removed). Metrics are computed per plan.
- A new site starts with one plan, "Existing conditions". Proposals usually start by duplicating it.
- Plans are parallel alternatives. Versions (deliberate snapshots of one plan, such as before a workshop) are an open question; build plans first.

URLs are clean slugs that nest instead of using literal `site/plan` segments. Site slugs are unique across sites and plan slugs within their site; collisions get `-2`. Old slugs are kept so renames redirect. Slugs are guessable, which is acceptable until auth exists.

- `/modeler/grace-church` opens the site's first plan
- `/modeler/grace-church/housing-on-lot` opens a plan
- `/modeler/grace-church/housing-on-lot/v3` would open a saved version, if versions are added
- `.../view` is the read-only form at any level

UI: under the site name, a plan switcher shows the current plan's editable name, with New plan and Duplicate. The toolbar Duplicate copies the current plan within the site; duplicating a whole site moves to the sites list, which shows each site's plans.

Migration: each existing site becomes a site with one plan.

## Platform context

This modeler will be merged into a broader Faith & Home storytelling platform. The full platform stack:

- **SvelteKit** — front-end and server throughout (modeler + storytelling)
- **Railway** — hosting for all services (SvelteKit app, Directus, Postgres)
- **Railway Postgres** with PostGIS — single database instance
- **Drizzle ORM** — manages the modeler schema (sites, saves, users)
- **Directus** — headless CMS for storytelling content (stories, case studies, images); connects to the same Postgres instance; provides the admin UI for non-technical editors

## Architecture

- **One scene, two cameras.** A single three.js scene (via Threlte in SvelteKit) with an orthographic plan camera for editing and a perspective orbit camera for viewing. No separate 2D editor to keep in sync.
- **Editing happens in plan view** on a meter grid: drag from palette, move, rotate, resize, snap to grid and to neighboring edges, multi-select, group into a structure.
- **Address mode base** is drawn from vector data (parcel line, context footprints as white foam blocks, roads as printed lines on the base board). No raster map tiles in the model, which suits the aesthetic and avoids tile caching terms. A MapLibre map is used only in the address picker step.
- **Metrics are pure functions** of the Site object, so they can be tested and reused by pattern matching.

## Chipboard look

- Existing: grey chipboard, laminated edges visible as fine lines at each floor
- Adaptive reuse: chipboard with pattern-book green tint
- New construction: kraft or basswood with pattern-book orange tint
- Removed: dashed outline only (echoes the cover illustration)
- Context: white foam blocks, slightly translucent
- Base board: off-white with printed roads and parcel line
- Trees: felt or lichen spheres
- Lighting: warm key light, soft shadows, ambient occlusion
- Optional paper grain overlay and hand-drawn annotation markers matching the book's numbered orange dots

## Milestones

Each milestone is one Claude Code session or a few. Start each in plan mode, review the plan, then let it build.

**M0. Setup.** Add the `/modeler` route to the existing SvelteKit app, install Threlte and three, add Vitest and Playwright if missing, write CLAUDE.md.

**M1. Plan-view editor.** Palette, drag to place, select, move, rotate (15° steps, Shift for free), resize handles, grid and edge snapping, delete, undo and redo, keyboard shortcuts. Geometry unit tests.

**M2. Structures and properties.** Group parts into structures, properties panel (label, status, uses, stories, roof), status colors in plan view, open-space polygons.

**M3. Chipboard 3D view.** Extrusion per part with floor lines, gable and object roofs, materials and lighting above, plan/axon toggle, PNG export at print resolution. Visual check with Playwright screenshots.

**M4. Metrics and pattern matching.** Footprint area, gross floor area, lot coverage, dwellings estimate, parking lost, green space. Infer building type. Combine with the culture questionnaire from the earlier prototype to suggest the closest pattern and show its page.

**M5. Save and share.** (Done) Persist to Railway Postgres via Drizzle ORM, shareable read-only links, duplicate a site to make scenarios. No auth yet; edit and ownership rules come with the platform work.

**M5.5. Sites and plans.** (Done) Split the Site into site and plans as described above: schema and migration, nested URLs, plan switcher, duplicate plan, plans on the sites list. Do before M6 so parcel and context land at the site level. Revised in November 2026 after use: the site view is existing conditions (site settings, Social, and the buildings as they stand, edited only there), and plans are alternatives that inherit the site's buildings live. A plan can mark a building to be removed, add reuse zones, add stories or change its roof, but not move, reshape or cut it. Open spaces and trees are copied into each plan. The sites list groups each site's plans under its existing conditions.

**M6. Address mode.** (Done) Address search with suggestions, neighbors as foam and roads printed on the board, choose or draw the parcel, prefill its buildings into the current plan with marked heights, site type suggested from the neighborhood, PostGIS origin and parcel. See data notes.

**After M6: refinements from testing** (agreed order, Nov 2026)
1. (Done) The parcel under the address is preselected to confirm, and neighboring lots can be added. Churches often own several touching parcels (parking, rectory); they merge into one property.
2. (Done) Cut tool: split a structure along a drawn line into grouped pieces, each with its own stories, roof, status and uses. Building-type inference (Box, Box-Plus, Object, Cluster) with a per-plan override, shown on the Spatial tab and in the analysis. Pattern matching followed (see item 5).
3. (Done) Reuse zones. Reuse left the status list: status is what stands (Existing, New, Removed), and a reuse zone marks part of an existing building (area, floors, proposed use) in the reuse green, like "housing, 2nd floor, west side". Zones count toward their use; the use sliders describe the building's current program. Housing zones estimate units at 900 sq ft each until entered.
4. (Done) Terrain (M6.5, below).
5. (Done, placeholder content) Pattern matching, the last piece of M4. A catalog of 8 placeholder patterns in pattern-book vocabulary (`src/lib/patterns/catalog.ts`, shaped for a future Directus collection) with team-tunable weights; facts from the model (building type, site type, reuse and new construction, housing scale) and the congregation profile; the analysis shows the single closest pattern with fit and reasons, only when it reaches a 75% fit (team-tunable), otherwise none; `/patterns` and `/patterns/<slug>` pages. Four culture questions were added to the Social tab as drafts for the team: partnering, stewardship capacity, appetite for change, neighborhood role.
6. (Done, placeholder content) Pattern matrix, replacing the weighted scoring. A site sits in one cell: building type × site type × development type (4 × 3 × 5 = 60 cells). Development type is per plan, inferred from the model (Existing conditions, Adaptive reuse, New development, Reuse + new, Downsize / sell) with an override, since selling is invisible to the model. Each pattern covers a set of cells and no cell belongs to two. Social answers pick a variant within a pattern (for example With a housing partner or Congregation-led). The analysis always names the cell; when no pattern covers it, it shows the closest written pattern and what differs. Pattern pages show their cells and variants; `/patterns/matrix` is the team's coverage checklist. Next: the team writes the real patterns, chooses their cells and variants, and reviews the culture questions.

**M6.5. Terrain.** (Done) Elevation from the AWS Terrain Tiles: global zoom-15 PNGs on S3, read by our own minimal PNG reader, under half a second per board. USGS 3DEP's own service was used first but proved slow and flaky. A 5 m grid is stored on the site and split into triangles. 3D shows it as a smooth surface in the board's off-white, a milled site model with contours etched on it. The ground meets buildings flush, as it naturally would: a building's floors start at the highest ground under it, so it shows its full data height uphill, and a plinth in its own color reaches down to the lowest ground, like a walkout basement. Foam is treated the same. Stacked chipboard layers were tried first, but buildings sank on slopes and the steps read poorly; graded pads with banks were tried next and read as moats. Trees, roads, open spaces and the parcel follow the surface. The contour interval is automatic: the finest of 0.5, 1, 2 or 5 m that keeps the board to about 15 lines. Plan view prints contours, with every fifth line darker; editing stays flat. It is fetched apart from the neighborhood, so setup never waits on it; older sites get "Add terrain"; a Terrain button turns it off for a flat board.

**Auth.** (Done, November 2026) Accounts in our own tables (Directus Core's 3 seats are for pattern editors). Committees own sites and plans so members collaborate; leads manage membership; the Faith & Home team committee can step into any committee, invite, set up demos and peg pattern examples. Three ways in: try without an account, sign up and start a committee (while the team allows it), or be invited. Email-link sign-in via Resend. Per-site visibility (public view link or members only). Optimistic saves: a save from an older version is refused rather than overwriting.

**M7. Workshop features.** Side-by-side plans of one site (existing vs. proposal), numbered annotations in the pattern-book style, presenter mode for large screens.
- (Done, November 2026) The editor's layout: a breadcrumb bar (committee › site › plan) and a right drawer with folder tabs (Spatial, Social, Notes) that slides over the canvas.
- (Done) Notes: the book's numbered dots, placed and written in the Notes drawer, shown on the analysis and PNG exports.
- (Done) Use shares: a plan changes a standing building's mix of uses, and what a use gains over the site's mix is adaptive reuse, without drawing a zone.
- (Done) Compare: two plans side by side (`?compare=` on the plan's URL), synced in plan view and 3D, a strip of what changed, and a printable compare analysis.
- (Done) Land to sell: a plan marks part of the property to be sold, drawn like an open space. The buildings and open spaces on it go with it, the analysis and compare measure what's kept, and a sale with nothing else proposed is inferred as Downsize / sell.
- Frozen for the team to get to know the product (November 2026). Next, after their feedback: presenter mode.
- *Note, post-freeze (not planned yet): zoning setbacks.* The step from visioning toward feasibility. A site holds a few numbers, entered by hand from the local ordinance: front, side and rear setbacks, maximum height (stories or feet) and maximum lot coverage, plus an optional district name. The buildable area is the parcel inset by the setbacks (front edge facing the street, chosen by the user or suggested from the nearest road), drawn as a dashed line on the board. A plan that builds past it, above the height or over the coverage gets a flag in the panel and the analysis, never a block: existing buildings are often nonconforming, and a variance is part of the conversation. Open data won't fill these in: district boundaries are published by some municipalities, but the dimensional standards live in ordinance text (Pennsylvania zones by municipality, dozens of codes in the Lehigh Valley alone). The National Zoning Atlas is the one to watch; a district lookup could prefill the name and link the ordinance where boundaries exist. Keep it to a few numbers and a line; no ordinance parsing.
- *Note, post-freeze (not planned yet): 3D model export for Rhino.* An "Export 3D model" button beside the PNG export saves the plan's 3D view as OBJ, the format the team uses most in Rhino, opened with "OBJ groups as layers." It exports the scene as drawn with three's own `OBJExporter` (no new dependency), with each kind of thing in a named group: Terrain, Context (foam buildings, roads), Parcel, Structures (Existing, New, Removed, Reuse zones, Added stories), Open spaces, Land to sell, Trees, Contours. Handles, selection, drafts, the ghost piece and the grid are left out. Meters, turned Z-up so it lands upright in Rhino; flat colors, no paper grain; instanced trees baked to plain meshes. Follows the Terrain button, so a flat board exports flat. A test checks the file's group names. About a day. A native `.3dm` would need `rhino3dm` (a new dependency): only if OBJ falls short.
- *Note, post-freeze (not planned yet): scenario onboarding. Gamified, not a game.* Onboarding is a story, not a tour of the controls: "You're on the committee at St. Example's. Your property is a sanctuary, a parish hall and a big parking lot. Some members want to sell the back lot; others ask whether the hall could become housing, or condos could go on half the parking lot. What would you like to try?" Each member's idea becomes a plan, and each teaches a tool: land to sell, a reuse zone, new construction with residential use. The story ends where the tool earns its keep: the analysis names each plan's pattern, and compare sets two ideas side by side.
  - **Sample site:** a fictional church shipped with the app, on a saved neighborhood, so it loads instantly, works signed out (`/modeler` is open to try) and fetches nothing. Saved to a committee only if the user chooses.
  - **Steps:** a prompt, an optional pointer at the control to use, and a pure check on the plan ("this plan has land to sell", "the hall has a residential zone") read from the existing metrics. Every step has "Show me", which does it for them: drawing a clean outline on a first try is hard, and the story shouldn't stall on it.
  - **Gamified, not a game:** no score, no winning; the matrix deliberately has no right answer for a congregation. The game is choice and consequence: the user picks which ideas to explore, and the model shows the trade-offs (units gained, floor area kept, development type). Characters can raise the Social questions ("our volunteers are stretched thin"), and the answers change which variant applies.
  - **Order:** after presenter mode, which is also a scripted walk through a site; build presenter mode's step sequencer so scenarios can share it. The team writes the scenario: the committee members' voices are the hard part, not the code. Start with one scenario in code; scenarios could move to Directus later. About 3 to 5 days for the engine, the sample site and one scenario.
- *Note, post-freeze (not planned yet, experimental): guided directions. The agent suggests, the user draws.* Once existing conditions are set up, "Show me possible directions" suggests development pathways to explore, and the user makes each plan. The committee's sketching is the point, so the guide never draws a plan; it says what to try ("Your hall is 2 stories and about 8,000 sq ft. Similar urban box-plus sites put housing on the upper floor. Try a reuse zone on the hall's 2nd floor.") and checks it with the same kind of pure checks as onboarding, then names the cell and pattern the plan landed in.
  - **Same engine as scenarios:** a step is a prompt, an optional pointer and a pure check; here the steps come from the site and the archive instead of a script.
  - **Order, each useful without the next:** (1) presenter mode's step sequencer, (2) scenario onboarding on it, (3) directions from rules: per development type, a few starter prompts from the site's facts (largest building, parking area, open land), (4) once there is an archive of sites, plans and patterns, similar properties (by cell, parcel and footprint area, building count, stories, coverage) make the prompts specific, and an agent (Claude, on the server) can phrase them and answer questions. Checks stay in code; the agent never decides whether a step passed.
  - **Care:** no right answer, so offer several directions with their trade-offs, never a best one. Members-only sites don't inform other committees' suggestions unless the team decides so; public sites, the team's and pattern examples can from the start.
- *Note, post-freeze (not planned yet): mobile version.* A responsive layout for phones and tablets that is navigate and view only: no editing on small screens. Pan, zoom and orbit by touch, switch between plan view and 3D, move between a site's plans, open the drawer to read a building's details and the notes, and read the analysis. Builds on the read-only view (`.../view`, `store.readOnly`).

**M8. Experimental.** Stylized AI sketch renders from depth/edge passes; a splat capture of a real church placed beside chipboard massing. Separate module, off by default.

## Data notes for address mode (verified Nov 2026)

The full, maintained list of sources, terms and upkeep is in [DATA_SOURCES.md](DATA_SOURCES.md).

The tool should eventually work beyond the Lehigh Valley, so sources are global where possible and nothing needs a per-region import.

- **Buildings and roads:** Overture Maps PMTiles (`overturemaps-extras-us-west-2.s3.us-west-2.amazonaws.com/tiles/<release>/{buildings,transportation}.pmtiles`), read with HTTP range requests, about 2 s per z14 tile and global. Buildings carry `height`, `num_floors`, `class` and names; roads carry `class`. Tiles cut buildings at their edges; pieces are merged by Overture id. Update `OVERTURE_RELEASE` in `src/lib/server/overture.ts` every few months (old releases are removed). Attribution: OpenStreetMap contributors, Overture Maps Foundation.
- **Not Overpass:** the public OSM Overpass servers failed repeatedly in testing (at capacity, timeouts), which is too unreliable for live setup in a workshop.
- **Heights:** in an Allentown test tile, about 68% of buildings had a floor count and 10% a measured height. Others get a default, marked "Confirm the stories" until edited, which is also a participatory moment.
- **Parcels:** no free national source. A per-county registry in `src/lib/server/parcels.ts`: Lehigh County via PASDA (2021-08 snapshot; the county's own server blocks bots). No working Northampton source was found. Everywhere else the parcel is drawn.
  - *Note, not planned (Nov 2026): open data only for now.* If tracing proves a burden, the paid option is Regrid (national parcels, one schema; ReportAll USA as a backup). Self-serve plans include about 2,000 records and 200,000 tiles a month, then about $0.10 per standard record and $0.001 per tile; its Data with Purpose program offers academics and nonprofits "pay what you can" pricing, worth applying for. It's billed per record, so the current query (every parcel within 100 m) would cost dollars per setup. Instead query by point: the parcel under the address, then one per neighboring lot clicked, 1 to 3 records a site. Only places no free county source covers would call it, and outlines are saved with the site, so each is fetched once. Standard records only; no tiles needed unless every lot is drawn on the board. Before signing: the plan's base fee, whether a point lookup counts as one record, and whether the license allows storing outlines indefinitely. Credit in `credits.ts` and DATA_SOURCES.md. Also fix then: the Lehigh source's bounding box overlaps Northampton, so it answers there with nothing and a later source would never be tried.
- **Geocoding:** Photon (photon.komoot.io, OSM, global, built for typeahead, fair use) for suggestions; the US Census geocoder (public domain) for free text. Nominatim's public instance forbids autocomplete.
- **Terrain (M6.5):** AWS Terrain Tiles, global (2017 snapshot); national credits by region.
- **Avoid:** Google Photorealistic 3D Tiles for anything other than live display.

## Working with Claude Code

- Keep CLAUDE.md current; it is what each new session reads first.
- One milestone per branch, small commits, review diffs before merging.
- Ask for tests with every geometry or metrics change.
- Name dependencies yourself rather than letting the agent choose.
- For visual work, have it take Playwright screenshots and compare against reference images you provide (pattern-book spreads, photos of real chipboard models).
- Design decisions stay with the team: palette semantics, colors, material references, which metrics appear, which cells each pattern covers and its variants.
