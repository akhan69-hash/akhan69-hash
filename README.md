# Hi, I'm Abrar Daiyan Khan 👋

**Data Science major, Statistics minor, UNC Charlotte. 4.0 GPA.**

I like problems where the data is messy and the answer has to hold up. I'd rather spend an extra day proving a model isn't fooling me than ship a number that looks good and falls apart later. Then I like building something people can actually click on, so the analysis doesn't die in a notebook.

A few things I'm proud of, and what they say about how I work:
- **I finish things and put them in front of real users.** Royale IQ is live at [royaleiq.com](https://royaleiq.com), running on a growing archive of real battles. I run it myself: deploys, HTTPS, backups, rate limiting, and a nightly data backup.
- **I don't trust a result until it survives a fair test.** I split by time so models never train on the future, check for leakage, and report uncertainty. When the Sun turned out to barely help our debris model, we said so instead of dressing it up.
- **I debug from evidence.** When users hit connection errors, I matched the proxy logs to the deploy history, found the cause and fixed it, instead of guessing.
- **I carry a full course load and build on the side.** Straight A's, plus four real projects with working demos.
- **I work well in a team.** On Space Cadet I owned the game, the feature transformer and the API, and I still worked on the shared pipeline with everyone else.

## Featured work

**[Royale IQ](https://github.com/akhan69-hash/royale-iq)** ([live at royaleiq.com](https://royaleiq.com)): a live Clash Royale analytics site (players, decks and cards) built on a growing archive of real battles and the game's official API. The repo covers the architecture, screenshots and engineering notes.

**[Space Cadet](https://github.com/akhan69-hash/space-cadet)** (UNC Charlotte team project; [original repo](https://github.com/kpaters4/space-cadet)): can we predict whether a piece of orbital debris will reenter within 365 days, and does knowing what the Sun is doing help? The team built the data pipeline and models together, and I built the game, the feature transformer and the API.
- **Game, Space Cadet World ([play it](https://akhan69-hash.github.io/space-cadet/), [source](https://github.com/akhan69-hash/space-cadet/tree/game/game))** (mine): a retro cockpit game where you launch from anywhere on Earth, scan 10 real debris objects and choose which to shoot (it stays up) or leave (it burns up on its own), racing an AI opponent driven by the project's best model. It ends with a boss fight. The scan card uses the weaker logistic model and the AI uses the winning gradient-boosting model, both fitted on training years only.
- **Feature transformer and serving pipeline** (mine): a custom scikit-learn transformer (`OrbitFeatureBuilder`) inside a saved pipeline, with fit-on-train-only checks so no test row is ever read.
- **FastAPI service** (mine): `/health`, `/pipeline-info` and `/predict` (422 on invalid input, 503 when the model is missing), a Modal deployment, and a script that checks local against deployed outputs on fixed inputs.
- **Team work:** a leakage-safe pipeline from Space-Track and CelesTrak data (orbit features only from element sets on file before each monthly snapshot, object-disjoint chronological splits), baselines, bootstrap-interval evaluation, and a presentation site. Gradient boosting reached PR-AUC 0.96 on validation, against 0.31 for the base rate and 0.43 for a physics baseline. Space weather added almost nothing on the main validation split and gave mixed results in walk-forward CV, and we reported it that way.

**[NYC Air Pollution, Forecasting and Environmental Justice](https://github.com/akhan69-hash/nyc-air-pollution-environmental-justice)**: co-authored study (with Vincent Vocke) of PM2.5, NO2 and Ozone across NYC's UHF42 neighborhoods, 2009-2023.
- Random Forest reached R² 0.98 on a held-out 2023 test set, with time-series cross-validation (R² 0.96) so the model never trains on the future.
- K-Means on census demographics plus pollution grouped neighborhoods by pollution and demographics. The result was more nuanced than "poor areas are more polluted," and the write-up says so.

**[AK's AI Repair](https://github.com/akhan69-hash/aks-ai-repair)** ([live demo](https://frontend-kappa-sepia-2h5z0uwceb.vercel.app)): describe a car problem in your own words ("my car is making a noise") and get matched to the right repair service.
- A custom scikit-learn transformer (synonyms, typo handling, light stemming) feeding TF-IDF, ranking a 66-service catalog by cosine similarity. Served by FastAPI on Modal, with a Vercel frontend and a Postman test collection.
- Checks real NHTSA recall data for the customer's make, model and year and flags relevant recalls.
- I A/B tested my own design: an SVD step tied plain TF-IDF on accuracy but was overconfident on its one wrong answer, so I removed it.

## More projects

**[Clash Royale Battle Explorer](https://github.com/akhan69-hash/DTSC-3601)**: Streamlit and Plotly EDA app over 20,000 battles.

**[Card Select](https://github.com/akhan69-hash/card-select)**: Next.js card explorer with a draggable 3D card and interactive insights charts.

## Skills

| Area | What I use |
|---|---|
| **Data science and statistics** | Python, pandas, NumPy, scikit-learn, regression and classification, Random Forest, gradient boosting, K-Means, time-series cross-validation, leakage checks, bootstrap confidence intervals, feature engineering |
| **Visualization and notebooks** | Plotly, matplotlib, Streamlit, Jupyter |
| **Backend and APIs** | FastAPI, SQL, SQLite, Supabase (auth), REST API design and third-party API integration (Supercell, NHTSA), rate limiting |
| **Frontend** | React, Vite, Tailwind, Next.js, TypeScript |
| **Deploy and operations** | Docker, Caddy (HTTPS), Modal, Linux servers on Oracle Cloud, automated backups, server hardening |
| **AI-assisted development** | Claude Code every day: I use it to move fast, and I read, test and validate everything it writes |
| **Habits** | Git, small commits, tests before "done", writing up limitations honestly |

## Get in touch
[GitHub](https://github.com/akhan69-hash)
