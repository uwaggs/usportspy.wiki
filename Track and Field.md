# Track and Field Functions

The `usportspy` package includes functions to retrieve various data related to Track and Field, such as athlete rankings, team rankings, rosters, meet results, and universities.

## Functions

### `tnf_athlete_rankings`

Fetches the rankings of track and field athletes based on gender, seasons, athlete names, events, and universities.

#### Parameters:
- `gender` (str): Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.
- `athlete_names` (list of str, optional): List of athlete names to filter by.
- `events` (list of str, optional): List of events to filter by.
- `universities` (list of str, optional): List of universities to filter by. If nothing is provided, data for all universities will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the filtered track and field athlete rankings.

#### Example:
```python
from usportspy import tnf_athlete_rankings

# Get the rankings for male athletes in the 2019 season
rankings = tnf_athlete_rankings("MALE", seasons=[2019])
print(rankings.head())
```

### `tnf_team_rankings`

Fetches the rankings of track and field teams based on gender, seasons, and universities.

#### Parameters:
- `gender` (str): Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.
- `universities` (list of str, optional): List of universities to filter by. If nothing is provided, data for all universities will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the filtered track and field team rankings.

#### Example:
```python
from usportspy import tnf_team_rankings

# Get the team rankings for male teams in the 2023 season
team_rankings = tnf_team_rankings("MALE", seasons=[2023])
print(team_rankings.head())
```

### `tnf_rosters`

Fetches the rosters of track and field teams based on gender, seasons, and universities.

#### Parameters:
- `gender` (str): Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.
- `universities` (list of str, optional): List of universities to filter by. If nothing is provided, data for all universities will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the filtered track and field team rosters.

#### Example:
```python
from usportspy import tnf_rosters

# Get the rosters for male teams in the 2024 season
rosters = tnf_rosters("MALE", seasons=[2024])
print(rosters.head())
```

### `tnf_meet_results`

Fetches the meet results of track and field events based on seasons and universities.

#### Parameters:
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.
- `universities` (list of str, optional): List of universities to filter by. If nothing is provided, data for all universities will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the filtered track and field meet results.

#### Example:
```python
from usportspy import tnf_meet_results

# Get the meet results for the 2022 season
meet_results = tnf_meet_results([2022])
print(meet_results.head())
```

### `tnf_universities`

Fetches the list of universities that have track and field teams.

#### Parameters:
- None

#### Returns:
- `pd.DataFrame`: A DataFrame containing the list of universities with track and field teams.

#### Example:
```python
from usportspy import tnf_universities

# Get the list of universities
universities = tnf_universities()
print(universities.head())
```
