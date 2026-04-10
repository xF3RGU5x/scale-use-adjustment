# Scale-Use Adjustment for Subjective Survey Data

A practical guide for economists and social scientists on how to adjust for heterogeneity in the use of subjective response scales.

Based on: Benjamin, Cooper, Heffetz, Kimball & Zhou (2026), "Adjusting for Heterogeneity in the Use of Subjective Scales" ([NBER WP 31728](https://www.nber.org/papers/w31728)).

## What this covers

- **The problem**: When people use rating scales differently (e.g., one person's 70 = another's 80), naive regressions are biased
- **Survey design**: How to add calibration questions (CQs) to your survey to identify scale-use heterogeneity
- **The MM estimator**: A simple, transparent method to correct for scale-use bias in regressions
- **LHS vs RHS**: Critical distinction between having subjective variables as dependent vs. independent variables
- **R implementation**: Copy-paste-ready code for the MM estimator
- **Diagnostics**: How to validate the adjustment

## View the guide

Visit: [https://fergusmccormack.github.io/scale-use-adjustment/](https://fergusmccormack.github.io/scale-use-adjustment/)

## Citation

If you use the methods described here, please cite the original paper:

```bibtex
@techreport{benjamin2026adjusting,
  title={Adjusting for Heterogeneity in the Use of Subjective Scales},
  author={Benjamin, Daniel J. and Cooper, Kristen B. and Heffetz, Ori and Kimball, Miles and Zhou, Jiannan},
  year={2026},
  institution={National Bureau of Economic Research},
  type={Working Paper},
  number={31728}
}
```
