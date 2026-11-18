# Welcome to the Clout wiki

**Clout is an election game played on a simulated social network.**

You lead a party campaign in a country of up to a million simulated voters. They live in four regions, talk to their
friends and keep their real wishes hidden. Survey them, promise a budget, then spend on party workers and local media
to win **more than half the vote**.

Clout is also a research tool for **multi-agent systems**. One PyTorch engine runs a single game in your browser or
thousands of games on a GPU. We used it to test campaigns against theory: opinion dynamics, contagion, optimisation,
and epistemic and temporal logic.

<p align="center">
  <img src="https://raw.githubusercontent.com/saikaushhikp/CLOUT/main/slides/assets/network-title.png" width="420" alt="A 1,000-voter Clout electorate: four regions of voters, coloured by region">
</p>

---

## Start here

| I want to… | Go to |
|---|---|
| **Play the game** | [How to Play](https://github.com/saikaushhikp/CLOUT/blob/main/HOW_TO_PLAY.md) |
| **Install and run it** | [README: Quick start](https://github.com/saikaushhikp/CLOUT#quick-start) |
| **Understand the model** | [Project report (PDF)](https://github.com/saikaushhikp/CLOUT/blob/main/reports/DumbocracyReport.pdf) |
| **View the presentation** | [Project slides (PDF)](https://github.com/saikaushhikp/CLOUT/blob/main/slides/out/DumbocracySlides_Project-CLOUT.pdf) |
| **Use the engine from Python** | [README: Using the engine](https://github.com/saikaushhikp/CLOUT#using-the-engine-from-python) |
| **Contribute** | [Contributing guide](https://github.com/saikaushhikp/CLOUT/blob/main/CONTRIBUTING.md) |

---

## Play in 60 seconds

```bash
git clone https://github.com/saikaushhikp/CLOUT.git && cd CLOUT
conda env create -f environment.yml && conda activate mas
cd web && npm ci && cd ..
scripts/run_game.sh
```

Open **http://127.0.0.1:61007** and press **Start campaign**.

No conda? Use any Python 3.11+ environment with `pip install -r requirements.txt`, plus Node.js 20.9+ for the web game.

---

## How a game goes

| Stage | What you do |
|---|---|
| **1. Set up** | Choose the number of voters (1,000 to 1,000,000), rounds (3 to 5), starting money (Đ500 to Đ1,000,000) and an optional seed |
| **2. Research** | Pay Đ10 per survey question to learn which **archetype** each region has |
| **3. Manifesto** | Split a budget across Education, Welfare, Agriculture, Industry and Environment. Once committed, it's fixed. |
| **4. Campaign** | Each round, hire **party workers** (Đ20 each) and buy **local media** (about Đ50 an airing) |
| **5. Election** | Votes are counted. Then the hidden truth is revealed, with a round-by-round debrief of what you knew. |

**The rules of thumb:** pick a winning group of 2–3 regions, hire a few workers early, spread media across regions,
and spend everything.

---

## The model in one table

| Piece | How it works | Theory |
|---|---|---|
| **Electorate** | Four regions (each at least 15% of voters), about 30 friends per voter, mostly local | Stochastic block model |
| **What voters want** | An ideal budget split around their region's hidden archetype | Dirichlet preferences |
| **Opinion drift** | Each round, voters move part of the way towards their friends' average | Damped DeGroot consensus |
| **Zealots** | 5% of voters never change, which prevents full consensus | Stubborn agents (Friedkin–Johnsen) |
| **Party workers** | Pinned to your manifesto; they convert friends one hop per round, at most 3 attempts per voter | Independent Cascade, take-off at λ_max(A·D_q) > 1 |
| **Media** | Reaches 60% of a region; a temporary pull that weakens with each repeat | Diminishing returns |
| **Voting** | The chance of voting for you rises steeply once agreement passes 82.5% | Logistic spatial voting |
| **Knowledge** | What the player *knew*: possible, known and guaranteed victory | Epistemic (S5) and temporal logic |

---

## What we found

- **No manifesto wins on day one.** The best possible manifesto reaches only about 37% before any campaigning.
- **A few early workers go a long way.** Five workers bought in round 1 lift the expected vote share from 45% to 58%.
  Their cascade reaches about 9,000 of 10,000 voters and crosses region borders.
- **When you hire matters about ten times more than where.** Each round of delay costs the cascade one hop.
- **Blending regions beats serving one.** With no campaign, a 4-region blend leads a single-region manifesto by about
  7.6 points after 5 rounds.
- **Planning beats seeing.** A Bayesian player that sees only what you see beats an all-seeing greedy Oracle
  (0.639 vs 0.628 expected vote share).

---

## FAQ

**Do I need a GPU?**
No. Everything runs on CPU. A CUDA GPU speeds up large electorates and the experiments.

**Can I replay or share a world?**
Yes. The same seed and number of voters always build the same country. Share both with a friend to play the same
world.

**Can the computer give me hints?**
Yes. `scripts/advisor.py` reads your game and says what the smart player would do next. It never acts for you and
never sees hidden information.

**Where are the demo games?**
In [`Demo/`](https://github.com/saikaushhikp/CLOUT/tree/main/Demo): one scripted game you can win and one you can't.

**Something broke.**
Open an [issue](https://github.com/saikaushhikp/CLOUT/issues) with the seed, number of voters, rounds, starting money,
and whether the engine ran on CPU or GPU.

---

## Team Dumbocracy

Indian Institute of Technology Hyderabad, Multi-Agent Systems course project.

| Name | Main area |
|---|---|
| Pakki Sai Kaushik | Epistemic and temporal logic, game engine, GPU experiment harness |
| G. Madhava Asrith Murthy | Smart player, manifesto optimisation, strategy experiments |
| Vuppula Hemanth Reddy | Information model, surveys, workers and media, price calibration |
| Vishank Singh | Web game and web API |
| B. U. Deekshith Patel | Electorate model, opinion drift, voting |

Clout is released under the [MIT License](https://github.com/saikaushhikp/CLOUT/blob/main/LICENSE).
