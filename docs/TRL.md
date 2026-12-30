# Technology readiness (TRL) of the article component

**Level: TRL 4** for the component in `research/s_iai_fidps`: change-point log zonation module (independent of the product's claimed functions) (component validated in a laboratory setting).

| Evidence | Where |
|---|---|
| Code with unit tests (synthetic data generated in the tests and labelled as such, never reported as results) | `research/s_iai_fidps/tests` |
| Continuous integration | `.github/workflows/research-ci.yml` |
| Real-data validation | 62 FORCE 2020 wells with stratigraphic GROUP boundaries as a surrogate, not formation-damage measurements; results in `research/s_iai_fidps/results.json`. Earlier SEG comparison is not the cohort in that file. |

Not claimed: TRL 5 (relevant environment) for the whole product. This component is separate from the product's claimed functions; no claimed function is implemented or disclosed here. A patent attorney must review before any publication.
