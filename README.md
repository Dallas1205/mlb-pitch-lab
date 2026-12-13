# MLB Pitch Lab

A Python research app that estimates the probability that an MLB plate appearance will continue after the next pitch. The dashboard lets you replay historical pitches and reveal outcomes after inspecting the forecast.

## Model and evaluation

- Reconstructs pre-pitch game state and uses the count, recent pitches, and date-frozen batter and pitcher history.
- Compares models chronologically and evaluates the selected gradient-boosting model on 97,582 pitches from 335 held-out games.
- Held-out continuation log loss was 0.5058 and Brier score was 0.1653. The model improved log loss by 0.00218 over a calibrated count-only baseline.

![Held-out calibration plot](calibration.png)

## Run the dashboard

Download and extract `mlb-pitch-lab-source.zip`. The archive includes Python source, the trained model, and a three-game replay sample. Use Python 3.12 and run these commands in the extracted folder:

```sh
python -m pip install -r requirements.txt
python -m pitchlab serve
```

Open [the local dashboard](http://127.0.0.1:8080). Historical replay uses saved pre-pitch predictions. The MLB feed view requires network access and depends on the upstream feed.

The full set of evaluations used final historical MLB Stats API game feeds. Historical feeds can include corrections made after a game.
