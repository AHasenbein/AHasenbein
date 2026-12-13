# Alex Hasenbein

**Incoming Software Engineering Intern at Waymo** (Commercialization, Summer 2027). Previously Software Engineering and ML Intern at **Flex**.

Computer Science major, Mathematics minor at Penn State University Park, graduating May 2028. I build complex software systems and run machine learning experiments, with a focus on neural network optimization and LLM research.

[alexhasenbein.com](https://alexhasenbein.com) · [Research](https://research.alexhasenbein.com) · [LinkedIn](https://www.linkedin.com/in/alexhasenbein)

### Experience

- **Waymo**, Software Engineering Intern, Commercialization (incoming, Summer 2027)
- **Flex**, Software Engineering and ML Intern (Summer 2026). Built a LightGBM model forecasting board build time on 1M+ records, with 90% of predictions within 30 seconds of actual on a leakage-controlled test set. Eliminated tempdb exhaustion on 4M+ row production queries by parallelizing query chunking, and shipped real-time C#/ASP.NET dashboards for the process engineering team.
- **Nori Power**, Co-founder. Built all of the software for a 5-person renewable energy startup turning sargassum seaweed into energy.

## Research

**[Bayesian vs. random hyperparameter search for small neural networks](https://github.com/AHasenbein/Quadratic-Equation-Predictor-V2)** · Python, PyTorch, Optuna, SciPy

Penn State honors research supervised by Dr. Ziyun Huang (Spring 2025). In November and December 2026 I independently re-ran the full study after fixing data-generation bugs and seeding both samplers, then added a follow-up on fresh test data. [Write-up](https://research.alexhasenbein.com)

- Across 1,800 trained networks (10 paired seeds × 2 methods × 90 trials), Bayesian search's median trial had 91.7% lower validation MSE than random search's, and was lower on all 10 seeds (Wilcoxon signed-rank, p = 0.002).
- Retraining each search's best configuration from new initializations and testing on 9,999 fresh equations showed no detectable difference between the methods (p = 0.63). Bayesian search wasted far fewer trials but did not find a more accurate final model.
- A data ablation requiring |a| ≥ 0.5 (roots scale as 1/a) raised a fixed 2×32 network from R² 0.48 to 0.95 with no model change.
- Every search, dataset and initialization is seeded. With the library versions listed in the repo, a re-run reproduces the stored validation losses exactly, and a scripted check confirms it.

**[TrueSearch](https://github.com/AHasenbein/TrueSearch)** · TypeScript, React, MongoDB, Gemini, GROBID, Docker

LLM literature-mining pipeline built to pull quantitative evidence from the sargassum pyrolysis literature for Nori Power. It ingests papers from Semantic Scholar and Crossref, web sources and PDFs (GROBID), and extracts metrics into schema-validated JSON with a model-quoted source snippet and confidence score for each value, so every number can be traced to the sentence it came from. Extractions can be approved, edited or rejected in a review UI. Search runs are staged (query expansion, discovery, extraction, unit normalization, confidence-weighted aggregation) and stream progress over server-sent events.

## Selected Engineering Projects

**[DevCord](https://github.com/AHasenbein/Devcord-Multi-Agent)** · 1st Place, AI Agents & LLMs, Behrend Hackathon · Built solo · TypeScript, Discord.js, OpenRouter, Whisper

Multi-agent orchestration inside Discord. Manager, Lead SWE and QA agents each run as their own bot with scoped roles, and a validated manifest assigns models per agent so LLMs can be swapped without touching orchestration logic. The Manager decomposes a project into task threads, the Dev agent runs multi-pass code generation into a path-confined workspace with an allowlisted command runner, and runs persist with pause, resume and cancel. Voice Q&A in Discord calls uses local Whisper speech-to-text and TTS. [Demo](https://www.youtube.com/watch?v=mAAqsrhs_VM)

**Lepus Analytics** · [lepusanalytics.com](https://lepusanalytics.com) (source private) · Founder, live product serving a real estate investment client · JavaScript, React, Node.js, MongoDB

Home valuation and underwriting platform for Austin rental investors. The valuation model is gradient-boosted trees I wrote from scratch in JavaScript. On 14,824 Austin home sales under 5-fold cross-validation, it reaches 9.5% median valuation error against 12.1% for a ZIP and size regression baseline, and its 80% price ranges contain the actual sale 79.8% of the time. Comparable sales come from a spatial grid index, and a unit-tested deterministic engine computes cash flow, DSCR, 10-year IRR and the max offer. LLM deal memos explain the numbers but never change them.

**[MiamiTix](https://github.com/AHasenbein/MiamiTix)** · [tixmiami.com](https://tixmiami.com) · TypeScript, Next.js, Express, MongoDB

Live ticket marketplace. A TypeScript monorepo with a Next.js frontend on Netlify and an Express API on Fly.io. The API is split into auth, events, listings, seller and admin modules, each layered into domain, application, infrastructure and presentation, with repository interfaces backed by MongoDB. Email verification, Google OAuth with signed state, bcrypt, Zod validation, attempt limiting and an admin-approved seller workflow.

**[SwipeHire](https://github.com/AHasenbein/JobSwipe)** · NexHacks 2026 at Carnegie Mellon, team of 4 · Next.js, TypeScript, MongoDB

Swipe-based candidate screening backed by an LLM Extract → Score → Email pipeline. I built the frontend (the swipe interface, candidate views, job creation and the jobs dashboard), added MongoDB persistence with a local-storage fallback, and fixed the Netlify deployment. 32 of the team's 74 commits.

## Technical Skills

- **Languages:** Python, TypeScript, JavaScript, C#, Java, SQL
- **Machine learning:** PyTorch, scikit-learn, LightGBM, Optuna, NumPy, SciPy, pandas, LLM APIs (Gemini, OpenRouter)
- **Backend:** Node.js, Express, ASP.NET, FastAPI, MongoDB, SQL Server, REST, server-sent events
- **Frontend:** React, Next.js, Tailwind CSS, PyQt6
- **Infrastructure:** Docker, AWS, Fly.io, Netlify, Git
