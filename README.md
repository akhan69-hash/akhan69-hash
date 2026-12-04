# Abrar Daiyan Khan

Data science student at UNC Charlotte. I turn messy data into analysis people can act on: forecasting models, validation done properly, and apps that make the results usable.

## Featured work

**[Royale IQ](https://github.com/akhan69-hash/royale-iq)** ([live at royaleiq.com](https://royaleiq.com)): a live Clash Royale analytics site (players, decks and cards) built on a growing archive of real battles and the game's official API. The repo covers the architecture, screenshots and engineering notes.

**[Space Cadet](https://github.com/akhan69-hash/space-cadet)** (UNC Charlotte team project; [original repo](https://github.com/kpaters4/space-cadet)): can we predict whether a piece of orbital debris will reenter within 365 days, and does knowing what the Sun is doing help? The team built the data pipeline and models together, and I built the game, the feature transformer and the API.
- **Game, Space Cadet World ([play it](https://akhan69-hash.github.io/space-cadet/), [source](https://github.com/akhan69-hash/space-cadet/tree/game/game))** (mine): a retro cockpit game where you launch from anywhere on Earth, scan 10 real debris objects and choose which to shoot (it stays up) or leave (it burns up on its own), racing an AI opponent driven by the project's best model. It ends with a boss fight. The scan card uses the weaker logistic model and the AI uses the winning gradient-boosting model, both fitted on training years only.
- **Feature transformer and serving pipeline** (mine): a custom scikit-learn transformer (`OrbitFeatureBuilder`) inside a saved pipeline, with fit-on-train-only checks so no test row is ever read.
- **FastAPI service** (mine): `/health`, `/pipeline-info` and `/predict` (422 on invalid input, 503 when the model is missing), a Modal deployment, and a script that checks local against deployed outputs on fixed inputs.
- **Team work:** a leakage-safe pipeline from Space-Track and CelesTrak data (orbit features only from element sets on file before each monthly snapshot, object-disjoint chronological splits), baselines, bootstrap-interval evaluation, and a presentation site. Gradient boosting reached PR-AUC 0.96 on validation, against 0.31 for the base rate and 0.43 for a physics baseline. Space weather added almost nothing on the main validation split and gave mixed results in walk-forward CV, and we reported it that way.

**NYC Air Pollution, Forecasting and Environmental Justice**: co-authored study of PM2.5, NO2 and Ozone across NYC's UHF42 neighborhoods, 2009-2023.
- Random Forest reached R² 0.98 on a held-out 2023 test set, with time-series cross-validation (R² 0.96) so the model never trains on the future.
- K-Means on census demographics plus pollution surfaced high-poverty Bronx neighborhoods with elevated NO2.

## More projects

**[Clash Royale Battle Explorer](https://github.com/akhan69-hash/DTSC-3601)**: Streamlit and Plotly EDA app over 20,000 battles.

**[Card Select](https://github.com/akhan69-hash/card-select)**: Next.js card explorer with a draggable 3D card and interactive insights charts.

## Skills
Python, pandas, scikit-learn, FastAPI, Modal, Streamlit, Plotly, SQL, Next.js and TypeScript, Supabase, Docker

## Contact
[GitHub](https://github.com/akhan69-hash)
