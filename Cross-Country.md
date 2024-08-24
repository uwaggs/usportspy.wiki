# Cross-Country Module

The `usportspy` package provides functions to retrieve various data related to Cross-Country, such as team rankings, rosters, meet results, and universities.

## Functions

### `xc_team_rankings`

Fetches the rankings of cross-country teams based on gender, seasons, and universities.

#### Parameters:
- `gender` (str): Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.
- `universities` (list of str, optional): List of universities to filter by. If nothing is provided, data for all universities will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the filtered cross-country team rankings.

#### Example:
```python
from usportspy import xc_team_rankings

# Get the team rankings for male teams in the 2023 season
team_rankings = xc_team_rankings("MALE", seasons=[2023])
print(team_rankings.head())
```

### `xc_rosters`

Fetches the rosters of cross-country teams based on gender, seasons, and universities.

#### Parameters:
- `gender` (str): Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.
- `universities` (list of str, optional): List of universities to filter by. If nothing is provided, data for all universities will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the filtered cross-country team rosters.

#### Example:
```python
from usportspy import xc_rosters

# Get the rosters for male teams in the 2024 season
rosters = xc_rosters("MALE", seasons=[2024])
print(rosters.head())
```

### `xc_meet_results`

Fetches the meet results of cross-country events based on seasons and universities.

#### Parameters:
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.
- `universities` (list of str, optional): List of universities to filter by. If nothing is provided, data for all universities will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the filtered cross-country meet results.

#### Example:
```python
from usportspy import xc_meet_results

# Get the meet results for the 2022 season
meet_results = xc_meet_results([2022])
print(meet_results.head())
```

### `xc_universities`

Fetches the list of universities that have cross-country teams.

#### Parameters:
- None

#### Returns:
- `pd.DataFrame`: A DataFrame containing the list of universities with cross-country teams.

#### Example:
```python
from usportspy import xc_universities

# Get the list of universities
universities = xc_universities()
print(universities.head())
```
