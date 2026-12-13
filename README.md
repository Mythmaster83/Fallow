# Fallow

Built at HackPerimeter 2026 by Ali Ahmed (@Mythmaster83), @Asrasarker, @RahRah101 and Al Sadik (@alsadik0).

Fallow is a survival-grade kitchen and garden planner. It tracks what is in
your pantry, uses an LLM to predict what will spoil first, and builds a
cooking plan so nothing goes to waste. A pluggable sensor feed (location,
weather, soil condition) then drives a grow plan that tells you what you can
plant and how to balance your food supply for resilience. Nothing rots,
nothing is wasted, everything is planned.

An **LLM** is a language model you call over the network. Fallow asks it for
JSON, then checks that JSON against a fixed shape. A **heuristic** is the
offline backup: a shelf-life table plus the expiry date already on the item.
A **protocol** here is the small contract every sensor must follow: one
`read()` method that returns the same snapshot type.

The live sensor reads weather, frost, and soil moisture from Open-Meteo. The
mock sensor replays a saved reading so the garden page works offline.

## Setup

From this directory, with Python 3.11 or newer:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
```

Leave `LLM_API_KEY` blank to stay on the shelf-life table. Set
`SENSOR_MODE=mock` (the default) or `SENSOR_MODE=live`.

## Launch

This is a local website. Streamlit is the web server: it turns `app.py` into
pages you open in a browser. You do not need a separate frontend.

From this directory, with the virtualenv activated:

```bash
streamlit run app.py
```

Streamlit prints a local address, usually `http://localhost:8501`. Open that
in a browser. The top bar has Dashboard, Pantry, Soil & farm, Health,
Food & recipes, and Cycle.
in a browser. There are six pages in the top bar (on a phone, behind the
menu button):

- **Dashboard**: what to cook first, food health, spoilage, and planting.
- **Pantry**: everything on hand; add and remove food.
- **Soil & farm**: the sensor reading and what to plant.
- **Health**: which food groups (fresh food, calorie staples, protein) the
  pantry holds past the next three days.
- **Food & recipes**: step-by-step meals from food on hand. **Mark as cooked**
  uses up the main food and one portion of the staple.
- **Cycle**: dirt to plate and back; planting, harvest, cooking and compost
  move real pantry rows through their lifecycle.

The dashboard also shows **Weather** (from the sensor, including air CO2 and
radiation when the station reports them) and **Health** (blood oxygen and
heart rate from `fixtures/body.sample.json` until a watch or oximeter is
connected; wellness info, not medical advice).

**Your cycle** turns the loop into a game: cooking, checking health and
planting earn XP and unlock achievements, each with an animated popup.
**Reset demo data** at the bottom of the dashboard restores the sample pantry
and clears progress, for rehearsing the pitch.

The look (lavender backdrop, white cards, lime accents) lives in
`.streamlit/config.toml` and `fallow_ui.py`. The Plus Jakarta Sans font is
served from `static/fonts/`, so the app looks the same with no internet. After editing `fallow_ui.py`, stop the server with Ctrl+C and
start it again so Streamlit picks up the new styles.

Leave this command running while you use the site. Stop it with Ctrl+C in
that terminal.

The inventory is a SQLite file at `data/fallow.db`. The first launch copies
in `fixtures/inventory.sample.json`. Delete that database file to load the
sample again.

## Deploy

A push to `main` builds and publishes the website to Cloudflare Workers on the
free plan, through `.github/workflows/deploy-cloudflare.yml`:

- `/` is the landing page (`site/index.html`) with two buttons:
  **Watch the presentation** and **Try the live demo**.
- `/web/pitch/` is the pitch deck, with `/web/demo/`, `/web/watch3d/` and
  `/web/probe3d/` next to it as the deck expects.
- `/app/` is the real Fallow app. stlite runs the Streamlit app inside the
  visitor's browser, so Cloudflare only serves files.

Build and preview it locally:

```bash
python deploy/build_static.py      # writes dist/
python deploy/serve_spa.py 8502    # open http://localhost:8502
```

The workflow reads `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` from the
`Fallow` environment secrets. Each visitor's live demo starts from the sample
pantry and resets on reload. The live sensor reads Open-Meteo through the
browser (falling back to the sample reading offline); the LLM is off, so
spoilage uses the shelf-life table.

## Web demo, 3D watch and hardware

These run without Python. Open them in a browser (they need internet for
fonts, and the 3D page also loads Three.js from a CDN).

- `web/demo/index.html`: clickable demo of the whole app. Phone, Watch and
  Website views, a sensor simulator, cooking, planting and achievements.
- `web/watch3d/index.html`: 3D exploded view of the survival watch built from
  the CAD files, plus a detailed motherboard, battery, vibration motor and the
  optical heart and blood oxygen sensor on the back. The watch face has four
  screens (Home, Vitals, Air, Garden bed) driven by sliders for heart rate,
  blood oxygen, CO2, humidity, soil pH and soil moisture. Tap the face to
  change screens. Controls sit in a bottom bar (View, Watch screen,
  Sensors, Parts) so the watch fills the screen.
- `web/pitch/index.html`: the HackPerimeter pitch deck. Eleven slides with the
  demo and the 3D watch running live inside, a pantry clock, a playable loop
  and the grow advisor. Arrow keys move slides, T starts a 90 second timer,
  N shows speaker notes, F goes full screen. Keep it inside `web/` so it can
  find `../demo/`, `../watch3d/` and `../probe3d/`. Slide 6 presents the two
  products (the Fallow Stake probe and the Fallow Watch), slide 7 shows the
  probe live, and slide 8 shows what each one costs to build next to the
  assembly video.
- `web/probe3d/index.html`: the Fallow Stake, our garden probe design, in 3D.
  Switch between Probe Lite, Plus and Pro to snap modules on and off, and
  explode it to see every part with labels. `?still=1&tier=pro` renders a
  transparent still for slides.
- `web/pitch/media/fallow-assembly.mp4`: 15 second video that names every
  part of the watch and then assembles it. `fallow-assembly-clean.mp4` is the
  same on the slide background with no captions (`&clean=1&bg=F6F5F2`). Re-render it from the 3D viewer
  with `web/watch3d/index.html?film=1` (call `window.__film(seconds)`).
- `hardware/cad/`: the Onshape STEP files (Assembly 1).
- `hardware/fallow-watch.glb`: the same assembly as one GLB, one named node
  per part, for Blender or Three.js.
- `assets/logo/`: the Fallow logo as SVG (dark, lime, app tiles) and a 512 px PNG.

## Tests

```bash
pytest
```

`tests/test_spoilage_fallback.py` checks that a failed model call still
returns shelf-life risks. `tests/test_planner_inventory_only.py` checks that
every meal uses food already in the inventory. `tests/test_recipes_and_health.py`
checks the recipe steps and the food-group grades the new screens show.

## Layout

```
├── README.md
├── web/demo/index.html          # Clickable demo (no Python needed)
├── web/watch3d/index.html       # 3D exploded watch view
├── hardware/                    # STEP files, GLB, renders
├── assets/logo/                 # Logo SVG + PNG
├── pyproject.toml
├── .env.example                 # LLM_API_KEY, SENSOR_MODE=mock|live
├── app.py                       # Streamlit entry: theme + top navigation
├── fallow_ui.py                 # Shared styles and card components
├── .streamlit/config.toml       # Theme, colors, font files
├── static/fonts/                # Plus Jakarta Sans (SIL Open Font License)
├── views/
│   ├── dashboard.py
│   ├── pantry.py                # Was pages/1_Inventory.py
│   ├── farm.py                  # Was pages/2_Grow.py
│   ├── health.py
│   ├── recipes.py
│   └── cycle.py                 # Dirt to plate and back
├── larder/
│   ├── models.py                # Pydantic: InventoryItem, SpoilageRisk, MealPlan, GrowPlan
│   ├── spoilage/
│   │   ├── predictor.py         # LLM call + heuristic fallback
│   │   └── shelf_life.py        # Static baseline table
│   ├── meals/
│   │   ├── planner.py
│   │   └── recipes.py           # Steps and "mark cooked" amounts
│   ├── health/nutrition.py      # Food-group reserve report
│   ├── health/vitals.py         # Wearable vitals: exertion shapes the meal plan
│   ├── health/body.py           # Body readings (SpO2, CO2, radiation) + labels
│   ├── achievements.py          # XP, levels, achievements (SQLite)
│   ├── grow/
│   │   ├── advisor.py
│   │   └── balance.py
│   ├── sensors/
│   │   ├── base.py              # SensorSnapshot model + Sensor protocol
│   │   ├── mock.py
│   │   └── live.py              # Built last
│   ├── llm/
│   │   ├── client.py            # Retries, timeout, JSON validation
│   │   └── prompts.py
│   └── store.py                 # SQLite
├── fixtures/
│   ├── inventory.sample.json
│   └── sensor.sample.json
├── tests/
│   ├── test_spoilage_fallback.py
│   └── test_planner_inventory_only.py
└── docs/
    ├── architecture.md
    └── demo-script.md
```

Each package under `larder/` also has an `__init__.py` so Python can import it.

## Known issues

The basic path works offline: sample pantry, shelf-life spoilage, a three-day
cook list, and a mock garden plan. Rough edges are written down in
[docs/known-issues.md](docs/known-issues.md) instead of being patched in this
baseline.

## License

Apache License 2.0. See `LICENSE`.
