# 🏏 IPL Exploratory Data Analysis – Python

_Analyzing Indian Premier League match and delivery-level data to uncover team performance patterns, player impact, and scoring trends using Python._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#what-is-ipl">What is IPL?</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#key-metrics--insights">Key Metrics & Insights</a>
- <a href="#analysis-structure">Analysis Structure</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>Overview</h2>

This project performs an end-to-end Exploratory Data Analysis (EDA) on IPL (Indian Premier League) data using Python. It analyzes match-level and ball-level data across multiple seasons to uncover patterns in team performance, player impact, toss influence, venue behavior, and scoring trends — enabling cricket enthusiasts and analysts to draw meaningful insights from one of the world's biggest cricket leagues.

---
<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

With thousands of matches and millions of deliveries across IPL seasons, raw data alone tells very little. This project aims to:
- Identify which teams win the most and what drives their success
- Understand whether toss decisions actually influence match outcomes
- Analyze player-level performance — top batters, bowlers, and match-winners
- Study scoring patterns across overs, innings, and venues
- Determine what score benchmark a team needs to win

---
<h2><a class="anchor" id="what-is-ipl"></a>What is IPL?</h2>

The Indian Premier League (IPL) is a professional Twenty20 cricket league held annually in India. Key characteristics:
- **Format** — T20 cricket: each team faces 20 overs (120 balls)
- **Teams** — 10 franchises representing Indian cities
- **Structure** — League stage followed by playoffs (Qualifier 1, Eliminator, Qualifier 2, Final)
- **Scale** — One of the most-watched cricket leagues globally, with massive viewership and backer engagement

---
<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- **Source**: CSV files (matches and deliveries)
- **Scope**: IPL seasons from 2008 onwards
- **Files Used**:
  - `matches.csv` — Match-level data (teams, toss, winner, venue, season, result margin)
  - `deliveries.csv` — Ball-by-ball data (batter, bowler, runs, extras, wickets)
- **Total Matches**: 1,095
- **Key Fields**: match_id, season, team1, team2, toss_winner, toss_decision, winner, result_margin, venue, city, player_of_match, batter, bowler, batsman_runs, total_runs, is_wicket, dismissal_kind, extras_type

---
<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- Python 3.x
- Pandas (Data Manipulation)
- NumPy (Numerical Operations)
- Matplotlib (Data Visualization)
- Seaborn (Statistical Visualization)
- Google Colab (Cloud-based Notebook Environment)
- GitHub

---
<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
ipl-eda-analysis/
│
├── README.md
├── data/
│   ├── matches.csv(1)                  # Match-level dataset
│   └── deliveries.csv(1)               # Ball-by-ball dataset
│
├── notebook/
│   └── IPL_EDA_Project.ipynb        # Main analysis notebook

```

---
<h2><a class="anchor" id="key-metrics--insights"></a>Key Metrics & Insights</h2>

**Performance Overview:**
- Total Matches Analyzed: 1,095
- Toss Win → Match Win Rate: ~50.6% (toss has minimal impact)
- Average Winning Score: ~166 runs
- Chasing teams win slightly more often than teams batting first

**Top Teams by Total Wins:**
1. Mumbai Indians — 144 wins
2. Chennai Super Kings — 138 wins
3. Kolkata Knight Riders — 131 wins
4. Royal Challengers Bangalore — 116 wins
5. Rajasthan Royals — 112 wins

**Top Teams by Win Percentage:**
1. Rising Pune Supergiant — 62.5%
2. Gujarat Titans — 62.22%
3. Chennai Super Kings — 57.98%
4. Mumbai Indians — 55.17%
5. Lucknow Super Giants — 54.55%

**Key Findings:**
- Toss Impact: Winning the toss results in a match win only ~50.6% of the time — not a significant advantage
- Chasing Strategy: Teams choosing to field first after winning the toss have a higher win percentage, indicating chasing is a more successful strategy in IPL
- Death Overs Dominate: Average runs per over increase significantly in the final overs, reflecting aggressive batting strategies
- Venue Matters: Mumbai, Kolkata, and Delhi host the most matches; certain teams show strong home-ground dominance
- Top Batter in Wins: Virat Kohli, Shikhar Dhawan, and Rohit Sharma score the most runs in winning matches
- Top Bowler in Wins: Lasith Malinga, Ravichandran Ashwin, and Ravindra Jadeja take the most wickets in winning matches

---
<h2><a class="anchor" id="analysis-structure"></a>Analysis Structure</h2>

**1. Match-Level Analysis (matches table)**
  - Tournament & Season Analysis — matches per season, match types, host cities
  - Team Performance — total matches played, wins, win percentage per team
  - Toss Impact — does winning the toss lead to winning the match?
  - Result & Competitiveness — margin of victory across seasons
  - Venue & City Analysis — home-ground advantage, dominant teams per venue
  - Player Impact — Player of the Match award frequency

**2. Ball-Level Analysis (deliveries table)**
  - Scoring Analysis — runs per match, average runs per over, death over patterns
  - Batter Performance — total runs, balls faced, strike rate
  - Bowling Analysis — wickets taken, economy rate, wickets per match
  - Wicket & Extras Analysis — dismissal patterns, extras by team and type
  - Inning Analysis — first vs second innings scoring comparison

**3. Merged Analysis (matches + deliveries)**
  - Match Outcome vs Scoring Patterns — do higher scores lead to wins?
  - Chase Success Rate — success rates by target range (140, 160, 180, 200+)
  - Team Strength — average score and wickets per match by team
  - Venue-Based Insights — high-scoring vs low-scoring venues classification

---
<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

1. Clone the repository:
```bash
git clone https://github.com/ayeshaaask/ipl-eda-analysis.git
```

2. Open Google Colab:
```
Go to https://colab.research.google.com
```

3. Upload the notebook:
```
File → Upload Notebook → Select IPL_EDA_Project.ipynb
```

4. Upload the datasets:
```
In the Colab sidebar → Files → Upload → Select matches.csv(1) and deliveries.csv(1)
```

5. Run all cells:
```
Runtime → Run All
```

---
<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Opt to field first after winning the toss — chasing teams have a statistically higher win rate in IPL
- Target 166+ runs when batting first — matches won by batting teams average ~166 runs
- Invest in death-over specialists — scoring spikes significantly in overs 16–20; having aggressive finishers is critical
- Prioritize venue-specific strategies — team and pitch behavior varies significantly across grounds
- Focus on consistency over peaks — Mumbai Indians and Chennai Super Kings win more through sustained performance, not individual brilliance
- Standardize team names in data — franchise rebranding (e.g. Delhi Daredevils → Delhi Capitals) causes data splits that need cleaning before analysis

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Ayesha Shaikh**  
Data Analyst  
📧 Email: skayesha318siddiqa@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/sk-ayesha-siddiqa)
