# HUD senior housing data

[![Map of the United States with the number of HUD-assisted senior properties in each state](images/cover.png)](https://surajjha13.github.io/hud-senior-housing-data/)

10,187 HUD-assisted senior housing properties in the 50 states and Washington, DC, with address, phone number and unit count, as plain CSV files.

**[Search the list by city, ZIP code or name](https://surajjha13.github.io/hud-senior-housing-data/)**

This is not a government project. The data comes from public HUD records and does not show vacancies.

## Files

| File | Rows | What is in it |
|---|---:|---|
| [hud-senior-properties.csv](data/hud-senior-properties.csv) | 10,187 | One row per property |
| [senior-housing-by-state.csv](data/senior-housing-by-state.csv) | 51 | Totals for each state and DC, with population and income limits |

```python
import pandas as pd

url = "https://raw.githubusercontent.com/Surajjha13/hud-senior-housing-data/main/data/hud-senior-properties.csv"
df = pd.read_csv(url, dtype={"zip": str, "hud_property_id": str})
print(df[(df.state == "OH") & (df.city == "Dayton")])
```

Read `zip` as text, or ZIP codes that start with 0 lose a digit.

### hud-senior-properties.csv

| Column | Meaning |
|---|---|
| `hud_property_id` | HUD's ID for the property |
| `name` | Property name, with HUD's internal notes removed and all-caps names changed to title case |
| `address`, `city`, `state`, `zip` | Postal address. One property has no street address |
| `phone` | On-site phone number as HUD lists it. Blank for 1,600 properties with no complete number |
| `units` | All units in the property, which can include unsubsidized ones. Blank for 4 properties |
| `client_group` | Who the property mainly serves, in HUD's words |
| `in_202_811_portfolio` | `yes` if HUD marks an active 202 or 811 grant or loan (2,977 properties) |

### senior-housing-by-state.csv

| Column | Meaning |
|---|---|
| `state`, `state_name` | State |
| `properties`, `units` | Totals from the property file |
| `properties_in_202_811_portfolio` | Properties marked `yes` above |
| `residents_65_plus_2025` | Civilian population aged 65 and older, July 1, 2025 estimate |
| `units_per_1000_residents_65_plus` | Units divided by that population, times 1,000 |
| `income_limit_1_person_low`, `income_limit_1_person_high` | HUD's fiscal year 2026 very low income limit for one person, in the lowest and highest area of the state, in dollars |
| `usda_section_515_properties_all_ages` | USDA rural rental properties, for all ages |

SeniorGovBenefits ranks these figures in its [comparison of senior housing by state](https://seniorgovbenefits.com/pages/senior-housing-by-state-comparison).

## How the list was made

1. Start with HUD's [Multifamily Properties - Assisted](https://hudgis-hud.opendata.arcgis.com/datasets/HUD::multifamily-properties-assisted/about) file, which has 23,771 rows. It covers September 2026 and was read on October 30, 2026.
2. Keep rows where HUD's client group type is "Elderly", in the 50 states and DC.
3. Tidy names, addresses and phone numbers. Nothing is estimated: if HUD left a value out, it is blank here.

## Limits

- **Not every property is a Section 202 building.** Use `in_202_811_portfolio` to narrow the list.
- **Not every unit is for seniors.** HUD labels 1,413 of the properties partially elderly.
- **It is not all affordable senior housing.** Public housing, vouchers and tax credit buildings with no HUD assistance are left out.
- **A listing is not a vacancy.** Each building keeps its own waiting list. Nobody called the properties to check these details.

If you are looking for a home rather than data, start with [how to apply for senior housing](https://seniorgovbenefits.com/blog/how-to-apply-for-senior-housing-step-by-step).

## Other sources

[HUD User income limits](https://www.huduser.gov/portal/datasets/il.html), [USDA Section 515 active projects](https://www.sc.egov.usda.gov/data/MFH_section_515.html), and the U.S. Census Bureau's 2025 population estimates.

## License

[CC BY 4.0](LICENSE). Credit [SeniorGovBenefits](https://seniorgovbenefits.com/) and HUD. The HUD records themselves are public.

Found a mistake? Open an issue. If HUD's own record is wrong, only HUD can correct it at the source.
