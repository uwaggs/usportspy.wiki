# Football Module

The `usportspy` package provides functions to retrieve Football-related data, including game schedules, team and player statistics, and more. Currently, only Men's Football data is available.

## Functions

### `fb_get_schedule`

Fetches the Football schedule based on gender.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Note that only `"MALE"` data is currently available.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football schedule.

#### Example:
```python
from usportspy import fb_get_schedule

# Get the schedule for male Football
schedule_male = fb_get_schedule("MALE")
print(schedule_male.head())
```

### `fb_get_returns`

Fetches the Football returns data for specified seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Note that only `"MALE"` data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football returns data.

#### Example:
```python
from usportspy import fb_get_returns

# Get returns data for male Football for seasons 2019 and 2021
returns_data = fb_get_returns("MALE", [2019, 2021])
print(returns_data.head())
```

### `fb_get_offence`

Fetches the Football offence data for specified seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Note that only `"MALE"` data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football offence data.

#### Example:
```python
from usportspy import fb_get_offence

# Get offence data for male Football for seasons 2019 and 2021
offence_data = fb_get_offence("MALE", [2019, 2021])
print(offence_data.head())
```

### `fb_get_defence`

Fetches the Football defence data for specified seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Note that only `"MALE"` data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football defence data.

#### Example:
```python
from usportspy import fb_get_defence

# Get defence data for male Football for seasons 2019 and 2021
defence_data = fb_get_defence("MALE", [2019, 2021])
print(defence_data.head())
```

### `fb_get_kicking`

Fetches the Football kicking data for specified seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Note that only `"MALE"` data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football kicking data.

#### Example:
```python
from usportspy import fb_get_kicking

# Get kicking data for male Football for seasons 2019 and 2021
kicking_data = fb_get_kicking("MALE", [2019, 2021])
print(kicking_data.head())
```

### `fb_get_pbp`

Fetches the Football play-by-play data for specified seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Note that only `"MALE"` data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football play-by-play data.

#### Example:
```python
from usportspy import fb_get_pbp

# Get play-by-play data for male Football for seasons 2019 and 2021
pbp_data = fb_get_pbp("MALE", [2019, 2021])
print(pbp_data.head())
```

### `fb_get_scoring_summaries`

Fetches the Football scoring summaries for specified seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Note that only `"MALE"` data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football scoring summaries.

#### Example:
```python
from usportspy import fb_get_scoring_summaries

# Get scoring summaries for male Football for seasons 2019 and 2021
scoring_summaries = fb_get_scoring_summaries("MALE", [2019, 2021])
print(scoring_summaries.head())
```
