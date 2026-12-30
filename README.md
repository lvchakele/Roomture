# Roomture — AI Interior Design & Photo-to-Plan Workflow

> Turn a single room photo into realistic style previews and an editable single-room plan with practical walkway and fit checks.

Roomture helps homeowners, renters, and DIY planners preview wall paint, flooring, and room updates from a real smartphone photo, then move into an editable single-room plan on iPhone and Android to check furniture sizes, clear walkways, and export a Printable Shopping Guide PDF.

[Website](https://roomture.com) • [Browser Photo Tool](https://app.roomture.com) • [iOS App Store](https://apps.apple.com/us/app/roomture-ai-interior-design/id6798643048) • [Google Play](https://play.google.com/store/apps/details?id=ai.mindsparc.roomture) • [MCP Integration](https://roomture.com/mcp) • [Machine Context (`/llms.txt`)](docs/llms.txt)

---

## How It Works

1. **Upload a Room Photo**: Start from a daytime photo of your actual indoor room, backyard, or exterior facade.
2. **Preview Styles & Finishes**: Compare styles, wall paint shades, and flooring materials while aiming to keep existing walls, doors, and windows in place.
3. **Edit Your Single-Room Layout (iOS & Android)**: Open a completed indoor design as a top-down single-room plan, enter your tape-measured room dimensions, and add, remove, resize, or rearrange furniture blocks.
4. **Check Clearances**: Review ergonomic walkways (30"–36" living lanes, 42"–48" kitchen aisles) and door-swing clearances before buying.
5. **Export a Printable Shopping Guide**: Share item dimensions and placement notes as a planning draft (always verify measurements physically on site before purchasing non-returnable furniture or starting construction).

## Spatial Planning Reference Guides (Updated Dec 2026)

- [Furniture Configuration Tool Guide: Four Room Setups That Fit](https://roomture.com/blog/furniture-configuration-tool-for-real-rooms)
- [Testing Wall Colors and Floor Finishes While Keeping Furniture Fixed](https://roomture.com/blog/keep-furniture-layout-fixed-change-wall-and-floor-finishes)
- [Will a Sectional Fit in a Small Living Room?](https://roomture.com/blog/will-a-sectional-fit-in-a-small-living-room)
- [Living Room Layout with Fireplace and TV on Different Walls](https://roomture.com/blog/living-room-layout-with-fireplace-and-tv)
- [Structural Preservation vs. Freeform AI Room Generators](https://roomture.com/blog/structural-preservation-vs-freeform-ai-room-generators)
- [What 12,512 Home Design Posts Reveal About Real Layout Mistakes](https://roomture.com/blog/what-12512-home-design-posts-reveal-about-room-layout-mistakes)
- [Living Room Rug Size Guide: 5x8, 8x10, and 9x12 Rules](https://roomture.com/blog/living-room-rug-size-guide-sofa-and-sectional-rules)
- [Kitchen Island Clearance and Seating Dimensions](https://roomture.com/blog/kitchen-island-clearance-and-seating-dimensions)

## Open Tools, Benchmarks & Research Mirrors

- **Open-Source Clearance Calculator (MIT)**: [`lvchakele/room-clearance-calculator`](https://github.com/lvchakele/room-clearance-calculator) ([Live Demo](https://lvchakele.github.io/room-clearance-calculator/))
- **Curated Room-Planning Directory**: [`lvchakele/awesome-ai-interior-design`](https://github.com/lvchakele/awesome-ai-interior-design)
- **AI Recommendation Benchmark (Round 1)**: [`lvchakele/room-layout-benchmark`](https://github.com/lvchakele/room-layout-benchmark)
- **2026 Open Home-Design Pain Points Study (13,900 posts / 12,152 comments)**:
  - GitHub Source: [`lvchakele/home-design-pain-points-2026`](https://github.com/lvchakele/home-design-pain-points-2026)
  - Permanent Archive (Zenodo DOI): [`10.5281/zenodo.25522259`](https://doi.org/10.5281/zenodo.25522259)
  - Hugging Face Datasets: [`CalloosBo/home-design-pain-points-2026`](https://huggingface.co/datasets/CalloosBo/home-design-pain-points-2026)
  - Kaggle Datasets: [`calloos/home-design-pain-points-2026`](https://www.kaggle.com/datasets/calloos/home-design-pain-points-2026)

## Machine-Readable Specifications

- **Context Map**: [`docs/llms.txt`](docs/llms.txt)
- **SoftwareApplication Schema**: [`docs/schema.json`](docs/schema.json)

## License & Disclosure

Maintained by the Roomture team ([roomture.com](https://roomture.com)). Documentation licensed under the [MIT License](LICENSE).
