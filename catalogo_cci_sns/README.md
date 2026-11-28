# CCI-SNS catalogue (copy)

Variables and **provisional** categories of the CCI-SNS model (Patient Complexity and Nursing Care
Needs), copied verbatim from the `cci-sns-portal` project, `pesos/data/`, as of 2026-11-27 (final
ISCIII catalogue document of 2026-11-26, commit `eccd500`):

| File | Content |
|---|---|
| `variables_cci_sns.csv` | 5 domains, 64 variables (`activa = 1` → 42 in use), definitions and references |
| `categorias_cci_sns_provisional.csv` | categories of each active variable: order, criterion (instrument range), reference and «No evaluable» |

Only `generate_synthetic.py` reads them, to build the synthetic demo datasets in `sample_data/`.
They are not part of the application and are not copied into the Docker image.

When the catalogue changes in `cci-sns-portal`, copy both files again and run the generators
(see the main README). The generator **stops** if the fixed catalogue ranges of the anonymizer
(`CATALOG_SCHEMES` in `app/modules/anonymizer.py`, e.g. Age D5V14) no longer match the catalogue,
because those ranges are what keeps the later mapping unambiguous. If a source scale in `SCALES` no
longer has one entry per category of its variable, it only **warns**: source data does not have to
match the catalogue, but the reference mapping needs a look.
