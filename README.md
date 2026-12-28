# Measuring full-back recovery after possession loss

**Yiannis Kastritis**

Where does a full-back finish relative to his defensive line after his team loses the ball? To investigate that question, I first need a consistent way to identify the loss, define the moving line, measure the gap and describe the situation around it.

These notebooks show how I do that, with my decisions, code, checks and explanations of the outputs.

## What this repository demonstrates

My original project, *Similar width, different defensive transition: why the location of possession loss matters*, used restricted Premier League data. That data is not included here.

This public demonstration uses all 20 matches in a fixed version of [SkillCorner’s open A-League dataset](https://github.com/SkillCorner/opendata). It applies the same core methodology to different data. Its counts and figures belong to this open sample; they do not reproduce the Premier League findings or establish that those findings transfer to another league.

**Status:** All six demonstration notebooks are available, with saved outputs. Stage 6 fits and checks the two Bayesian models on a shared public-data population. Posterior files are not included.

## Watch one transition

![Full-back recovery on open A-League data](assets/fullback_recovery_demo.gif)

[Watch or download the MP4](assets/fullback_recovery_demo.mp4). The red star is the full-back, orange players form the deepest defensive cluster, and the dashed line shows their average depth. Hollow markers are provider estimates. The arrow shows the full-back’s depth gap from that line.

For a clear ending, this is the first measurable regain lasting 5–15 seconds in match/frame/player order. It is selected by ending type, duration and measurement availability—not gap size. It ends with the target full-back, R. Kitto, regaining possession after 12.2 seconds; the clip adds short opening and ending pauses. Stage 5’s earlier static figure remains a separate example. Stage 5 includes the code to regenerate the animation using its unchanged measurement functions. It also checks that the animation’s start and end gaps match the notebook.

## Read the notebooks

You can read the saved tables and figures directly without installing anything or downloading the data.

| Stage | Notebook | What I do |
|---|---|---|
| 1 | [Tracking and event data preparation](01_tracking_and_event_data_prep.ipynb) | Check coordinates, event alignment, missing positions and data-handling choices. |
| 2 | [Possession-loss episodes](02_possession_loss_episodes.ipynb) | Identify the starting moments and eligible full-backs from events and metadata. |
| 3 | [Dynamic defensive line](03_dynamic_defensive_line.ipynb) | Group teammates by depth and use the deepest cluster as a moving reference. |
| 4 | [Movement and position around the loss](04_transition_context.ipynb) | Measure pre-loss movement and teammate-relative position; keep extra descriptions separate. |
| 5 | [Transition endings and gaps](05_transition_endings_and_gaps.ipynb) | Apply ending rules, measure signed gaps and build the eligible table. |
| 6 | [Bayesian modelling and validation](06_bayesian_modelling_and_validation.ipynb) | Fit the two models, check priors and posterior simulations, and evaluate on four different matches. |

Each notebook explains what I am doing, why I chose it, what its outputs show and what they do not show. Long function blocks are labelled **Supporting code**. You can skim them when reading, but run every code cell if reproducing a notebook.

## Run the code

Use Python 3.12. The saved runs used Python 3.12.14; `requirements.txt` records the package versions used.

1. Download or clone this repository. Keep the six notebooks and supporting files together, with the `assets/` folder alongside them.
2. In your Python environment, install the packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Open a notebook in a Jupyter-compatible editor, select that environment and run all its cells from top to bottom. You will need a notebook editor separately; the requirements file lists the calculation libraries.

Read in numbered order to follow the reasoning. Each notebook includes its own required functions and can run independently; it does not import another notebook or depend on a previous notebook’s live variables. Repeating some helper code is deliberate so that each stage remains one file.

The first tracking-data download is about **1.8 GB**, plus event and metadata files. Stage 2 needs only the smaller event and metadata files. Later runs reuse `open_data_cache/` in the working folder. Keep the notebook working directory at the repository folder so they share that cache. Running all matches may take several minutes, depending on the machine and connection. Stage 6 additionally samples four sequential chains for each model, with 2,000 tuning and 2,000 retained draws per chain; allow several minutes or longer. A compiler/BLAS configuration can affect sampling speed. No GPU is required.

Animation export additionally uses Pillow. For MP4 regeneration, install the external `ffmpeg` program and make it available on your system PATH. The included GIF/MP4 can be viewed without either dependency.

The data source is pinned to repository revision `4340d274572876239c154c90bc507a9b3250a656`. Match inputs are checked against recorded SHA-256 hashes. A failed hash check stops the notebook instead of silently accepting different input.

## Reading the measurements

- **T0** is the opponent’s first recorded possession after the loss, under the stated defensive-transition event filter. This is narrower than all possible defensive transitions.
- **Depth** increases towards the player’s attacking goal. The deepest teammates have the smallest depth.
- **Defensive line** means the average depth of the deepest cluster, excluding the target full-back and goalkeeper. It is an operational reference, not a claim about the coach’s intended back line.
- **Gap** is full-back depth minus reference depth. Positive means ahead of the line; negative means behind it. A large gap does not automatically mean poor defending.

In this demonstration, Stage 2 produces 360 candidate full-back rows. Stage 5 retains every candidate with its measurement status. Of these, 218 pass the baseline rules, 202 pass the movement-and-width rules, and 173 also have conventional LB/RB labels. The 173-row subset is before any later ball-context availability restriction. These are sample-selection counts, not model results. All 173 LB/RB rows also have usable ball context. Stage 6 uses the same 144 training rows for both models and evaluates them on the same 29 rows from four held-out matches. Scaling uses the training rows only.

## Limits and next steps

The open sample is not an established representative sample of a league. Roles come from match metadata and do not tell me a player’s instructions. Plausible positions can be provider estimates. Changing cluster membership can move the reference even if the full-back stays still.

There is no new blind human validation of the defensive line on these A-League matches. Implementation checks verify the calculations, not tactical correctness. The notebooks keep older three-deepest comparisons and post-loss descriptions clearly separate from the main measurements and future model inputs.

Stage 6 uses a fixed whole-match split within this already-inspected public sample, not the original next-season external validation. Both fits pass their sampling checks, but the Normal model misses observed skew; both width intervals include zero, and Model 2 does not outperform Model 1 on this split. These differences are reported openly: this is a demonstration of the method, not a reproduction of the original research findings. Duration and ending type are retrospective inputs, so this is a post-match analysis approach. Practical usefulness for analysts still needs testing.

## Data and credit

Public inputs come from [SkillCorner Open Data](https://github.com/SkillCorner/opendata), published with an MIT licence. The notebooks retain the provider’s licence notice in the download cache. See the upstream repository for its specifications and licence.

No restricted Premier League files, private review labels, source bundles, Premier League videos or fitted posteriors are included. The animation in `assets/` is generated solely from the pinned public A-League match data. Downloaded data stays outside version control. This repository has not yet specified a separate licence for the project code; the upstream data licence does not automatically license this code.
