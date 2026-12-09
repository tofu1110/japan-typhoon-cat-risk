# Japan typhoon catastrophe model: from storm tracks to the price of a Cat XL layer

An end-to-end natural catastrophe model for typhoon wind in Japan, built with
[CLIMADA](https://github.com/CLIMADA-project/climada_python) (ETH Zurich) on public data:
historical tracks (IBTrACS), synthetic events, asset values (LitPop), a vulnerability
function **calibrated against insured losses reported by the General Insurance Association
of Japan (GIAJ)**, exceedance probability curves, and the price of a catastrophe
excess-of-loss layer with its sensitivity to the modelling choices.

## Summary

**Question.** What is the typhoon wind risk for property insurers in Japan, and what is a
fair price for a catastrophe excess-of-loss (Cat XL) layer protecting a 10% market-share
insurer?

**Answer (base case, main islands, insured property).**

| | |
|---|---|
| Market average annual loss | USD 1.5 bn |
| Market 1-in-100 / 1-in-250 loss (largest event in a year) | USD 24–27 bn / 35–36 bn |
| Layer JPY 316 bn xs 74 bn: expected loss | JPY 4.8 bn per year (90% interval 1.7–8.6 bn) |
| Layer hit in a year | 4.8% (about 1 year in 21) |
| Technical rate on line | 4.5% of the limit (3x the expected loss) |

**Key findings.**

- **Out-of-the-box settings were wrong for Japan.** The default vulnerability over-predicted
  reported typhoon losses by 2–13x, and synthetic storms were too weak inland. I calibrated
  the vulnerability to insured losses reported by the General Insurance Association of Japan
  (GIAJ) and chose the land-decay setting that matches history.
- **Vulnerability is the assumption that matters most.** A reasonable alternative
  calibration more than doubles the layer's expected loss (+172%), more than the sampling
  uncertainty of 45 years of history. The layer amplifies changes: losses x2.3 → layer x2.7.
- **The layer price rests on a few storms.** Only 12 of 658 storm families reach the layer;
  one (Ma-on 2004, also the storm the model over-predicts most) contributes 39% of its
  expected loss.

<p align="center">
  <img src="outputs/06_ep_curves/01_ep_curves_ep.png" width="900"><br>
  <em>Modelled loss by return period against reported insured losses (left), and how the
  calibration choice moves it (right).</em>
</p>

**In plain words.** The insurer keeps the first JPY 74 bn of any single typhoon; the
reinsurer pays the next JPY 316 bn. It expects to pay JPY 4.8 bn a year on average, but in
most years pays nothing. A price of about JPY 14 bn a year covers the cost of holding capital
for a rare, very large loss. How vulnerable Japanese buildings are to wind is the biggest
open question: a reasonable alternative assumption would more than double the price.

## Details

### What I found along the way

1. **The default vulnerability is wrong for Japan, in both directions.** CLIMADA's US default
   impact function over-predicts every reported typhoon loss by 1.8–12.6x; the published
   regional calibration for Japan under-predicts by more than 10x. Calibrating one parameter
   (v_half) to GIAJ's insured losses lands between the two.
2. **Matching individual storms and matching the loss frequency are not the same.** With
   v_half fitted to individual storms (105 m/s), losses of a given size occur 2–3x too often,
   because some storms are badly over-predicted (Ma-on 2004: 26x GIAJ's bound). Fitting the
   loss-experience curve instead (130 m/s) is the base case for pricing; the other is the
   high case.
3. **Synthetic tracks were too weak inland.** CLIMADA's global land-decay rates halved the
   exposure under moderate winds compared with history. I traced this to the decay code and
   chose the setting (decay fitted to West Pacific tracks) that is consistent with the
   historical losses.
4. **The tail rests on a handful of storms.** The 1-in-250 loss lies between the two largest
   of 5,647 events; removing one storm family halves the 1-in-100 loss.
5. **Vulnerability is the assumption that matters most**, ahead of land decay and the dominant
   storm (notebook 08).

<p align="center">
  <img src="outputs/07_xol_layer/01_layer_tower.png" width="900"><br>
  <em>The layer, split into a three-layer tower, on the insurer's OEP curve, and its price
  by height.</em>
</p>

<p align="center">
  <img src="outputs/08_sensitivity/01_sensitivity.png" width="900"><br>
  <em>Sensitivity of the results to vulnerability, land decay and the dominant storm,
  compared with the sampling uncertainty of the base case.</em>
</p>

### How the model is built

| Notebook | Question | Key output |
|---|---|---|
| [01_smoke_test_jebi](notebooks/01_smoke_test_jebi.ipynb) | Does the full chain run on one storm (Jebi 2018)? | One-event loss under two vulnerability functions |
| [02_historical_tracks](notebooks/02_historical_tracks.ipynb) | How often do typhoons reach Japan, and how strong? | 11.4 storms/yr within 300 km (JMA: 11–12); Poisson not rejected |
| [03_hazard_synthetic](notebooks/03_hazard_synthetic.ipynb) | Can 45 years be extended to 450? | 5,647 events (9 synthetic copies per storm), wind fields, land-decay choice |
| [04_exposure_impact](notebooks/04_exposure_impact.ipynb) | What does the default vulnerability give? | First event loss table; losses far too high |
| [05_validation_calibration](notebooks/05_validation_calibration.ipynb) | Which vulnerability matches reported losses? | Calibration A (event sizes) and B (loss experience) |
| [06_ep_curves](notebooks/06_ep_curves.ipynb) | How large are losses, and how often? | OEP/AEP curves, AAL, 1-in-100/250, bootstrap uncertainty |
| [07_xol_layer](notebooks/07_xol_layer.ipynb) | What is the layer worth? | Expected layer loss, attachment probability, rate on line, tower |
| [08_sensitivity](notebooks/08_sensitivity.ipynb) | Which assumption moves the price most? | Vulnerability vs land decay vs dominant storm vs sampling |

Each notebook ends with its own takeaways.

### Methods in brief

- **Hazard**: IBTrACS West Pacific tracks 1980–2024 (JTWC, 1-min winds), interpolated to
  1 h. Nine synthetic tracks per storm (random-walk perturbation of start point, direction
  and speed), generated for all 1,364 tracks and then filtered to those whose eye passes
  within 300 km of Japanese assets. Holland (2008) wind fields on a 150-arcsec grid. Every
  event has frequency 1/450 per year (set explicitly; CLIMADA's automatic value is biased
  after filtering).
- **Exposure**: LitPop (produced capital, 2018 USD), main islands (lat > 30° N). Okinawa is
  excluded: a single nationwide impact function cannot represent its wind-resistant building
  stock.
- **Vulnerability**: Emanuel (2011) impact function, v_thresh = 25.7 m/s, v_half calibrated
  by grid search against GIAJ's insured property losses for 7 typhoons (1991–2019); Hagibis
  2019 is excluded because its losses were mostly from flooding. The calibrated function is
  an *effective* vulnerability: it absorbs insurance take-up, building resistance and the
  missing reduction of wind over land.
- **Loss statistics**: OEP from the event loss table assuming Poisson occurrence
  (OEP = 1 − exp(−λ)); AEP from 200,000 simulated years; uncertainty from a block bootstrap
  over the 45 historical years (each storm kept with its synthetic copies).
- **Layer**: per-occurrence excess of loss on 10% of the market loss at 110 JPY/USD;
  unlimited reinstatements (one reinstatement changes the expected loss by 0.00%).

### Limitations

- Wind only: storm surge and rainfall flooding are not modelled.
- One impact function for the whole country, with an assumed shape; 7 events constrain one
  parameter. Some storms remain badly over-predicted (event-specific hazard errors).
- Synthetic tracks perturb paths, not intensities, and are not independent years: the tail
  rests on a limited number of storm families.
- Reported losses are nominal (not trended) and include small Okinawa and storm-surge parts.
- A uniform 10% market share; a real portfolio is geographically concentrated.
- The risk load (0.3 × standard deviation) is illustrative.

### How to run

```bash
mamba env create -f environment.yml      # or: conda env create -f environment.yml
conda activate climada_env
```

Run the notebooks in order (01 → 08). IBTrACS and LitPop are downloaded automatically on
first use. Notebook 03 is the slowest step (a few minutes with multiprocessing); its hazard
files are written to `data/` (not tracked by git) and reused by later notebooks. Run 03 once
for each land-decay mode (`global`, `fitted`, `none`) to reproduce the comparison in 05 and 08.

```
├── environment.yml
├── notebooks/        01–08, run in order
├── outputs/          figures and tables written by each notebook
└── data/             hazard files and event loss tables (created when run, not tracked)
```

### Use of AI assistance

This project was developed with Claude (Anthropic) as a coding and modelling assistant.
Claude drafted most of the notebook code and explained methods on request. I ran every
notebook, checked the outputs against independent references (JMA statistics, GIAJ losses,
the Japanese building code), questioned results that looked wrong, and made the scope and
modelling decisions (region, exclusion of Okinawa, calibration targets, land-decay setting).

### Data and references

- Aznar-Siguan, G. and Bresch, D. N. (2019). CLIMADA v1: a global weather and climate risk
  assessment platform. *Geoscientific Model Development*. (CLIMADA 6.2 used here.)
- Knapp, K. R. et al. (2010). The International Best Track Archive for Climate Stewardship
  (IBTrACS). *Bulletin of the American Meteorological Society*.
- Eberenz, S. et al. (2020). Asset exposure data for global physical risk assessment
  (LitPop). *Earth System Science Data*.
- Eberenz, S., Lüthi, S. and Bresch, D. N. (2021). Regional tropical cyclone impact functions
  for globally consistent risk assessments. *Natural Hazards and Earth System Sciences*.
- Emanuel, K. (2011). Global warming effects on U.S. hurricane damage. *Weather, Climate,
  and Society*.
- Holland, G. (2008). A revised hurricane pressure–wind model. *Monthly Weather Review*.
- General Insurance Association of Japan: past major insurance payouts for wind and flood
  disasters, as of 31 March 2026
  ([PDF](https://www.atpress.ne.jp/releases/644099/att_644099_2.pdf)).
