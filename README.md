# 2026 Qatar Grand Prix McLaren strategy replay

What if McLaren had boxed Oscar Piastri under the lap 11 Virtual Safety Car and left Lando Norris out? This Python notebook estimates where Norris would have been after the VSC, whether he could have got ahead of Max Verstappen after the final stops, and how long he could have stayed there.

The 57-lap race had a 27-lap limit per tyre set, so both cars needed two stops. The replay adapts Ruth Buscombe’s early-and-late strategy idea to McLaren’s lap 11 decision. Piastri keeps his actual stops on laps 11 and 33. Norris stays out under the VSC and runs the same medium–hard–medium tyre sequence as in the race. Stop numbers refer to **pit-in laps**. [Ruth Buscombe’s pre-race analysis](https://ruthbuscombe.substack.com/p/watch-the-tape-all-eyes-on-laps-27) · [FIA competition notes, section 19](https://www.fia.com/system/files/decision-document/2026_qatar_grand_prix_-_race_directors_competition_notes_v3.pdf)

Read the full article on Medium. [What If McLaren Had Left Lando Norris Out in Qatar?](https://medium.com/@nahid.nm57/what-if-mclaren-had-left-lando-norris-out-in-qatar-67ca55ef65b6?sharedUserId=nahid.nm57)

## Results

| Timing | Norris stops | Verstappen final stop | Norris at lap 12 Sector 1 | Norris at lap 32 Sector 1 | Finish gap to Verstappen |
| --- | --- | --- | --- | --- | --- |
| Observed | 11 / 38 | 31 | P11 | P4, 25.92 s ahead | 4.88 s behind |
| Baseline replay | 13 / 30 | 31 | P1 | P5, 1.38 s ahead | 9.30 s behind |
| Baseline replay with Red Bull cover | 13 / 30 | 30 | P1 | P6, 0.75 s behind | 10.38 s behind |

Positions are overall. In the observed race, Norris still had his lap 38 stop to make at the lap 32 checkpoint. The notebook and charts label the baseline runs “Central”. In the baseline replay with Verstappen stopping on lap 31, Norris stayed ahead of him through the end of lap 38. The early stop required Norris to run his final mediums for 27 laps instead of the 19 he ran in the race. [Executed notebook](qatar_2026_mclaren_replay.ipynb) · [Scenario results](outputs/scenario_results.csv)

![Finish-line gap trace for observed race timing and the baseline Norris 13/30 replay with Verstappen stopping on lap 31](outputs/race_gap_trace.png)

*The chart compares gaps at the end of each lap. The replay’s 1.55-second lead at the end of lap 32 and its 1.38-second lead earlier at Sector 1 come from different timing lines.*

## Run locally

Run these commands from the project directory with Python 3.13.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace qatar_2026_mclaren_replay.ipynb
```

Once the dependencies are installed, the notebook runs offline using the files in [`data/`](data/). Execution updates the notebook in place and regenerates the files in [`outputs/`](outputs/).

## Data and method

- FIA race history, sector timing, pit-stop and race-control PDFs supply the official timing records. [FIA event timing](https://www.fia.com/events/fia-formula-one-world-championship/season-2026/qatar-grand-prix/eventtiming-information)
- OpenF1 supplies lap, tyre stint, position and race-control data, plus interval and location samples around the stops. The cache uses meeting `1301` and race session `11428`. [OpenF1 documentation](https://openf1.org/docs/)
- The notebook estimates green-flag pit loss from 20 stops, fits Norris’s pace by tyre age and advances his replay through sector crossings. It tests 280 legal stop pairs under three sets of assumptions and models Verstappen’s lap 30 cover for selected pairs.

The model extrapolates Norris’s pace beyond ten laps on the opening mediums and 19 laps on the final mediums. It approximates following and passing from sector crossings. The baseline replay of his actual stops reaches the lap 39 finish line 0.79 seconds early, a similar margin to the 0.75-second gap in the cover test. Conclusions about the two McLarens depend on Piastri being able to run his observed race.

## Outputs

| File | Contents |
| --- | --- |
| [`scenario_results.csv`](outputs/scenario_results.csv) | The observed race, as-run checks, strategy sweep and lap 30 cover tests |
| [`race_gap_trace.png`](outputs/race_gap_trace.png) | Observed and replayed gaps to the observed leader at the end of each lap |
| [`break_even.png`](outputs/break_even.png) | The best legal second stop for each first stop, plus the required and modelled gains at lap 32 Sector 1 for the 13/30 split |
