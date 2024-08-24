# Field Hockey Functions

The `usportspy` package provides functions to retrieve various data related to Field Hockey, including schedules, team and player box scores, and play-by-play data.

## Functions

### `fh_get_schedule`

Fetches the schedule for Field Hockey games based on gender.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Currently, only `"FEMALE"` data is available in USPORTS.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the schedule for Field Hockey games.

#### Example:
```python
from usportspy import fh_get_schedule

# Get the schedule for female Field Hockey
schedule_female = fh_get_schedule("FEMALE")
print(schedule_female.head())
```

### `fh_get_team_box_score`

Fetches the team box scores for Field Hockey games based on gender and seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Currently, only `"FEMALE"` data is available in USPORTS.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the team box scores for the specified seasons.

#### Example:
```python
from usportspy import fh_get_team_box_score

# Get team box scores for female Field Hockey for the 2018 and 2019 seasons
team_box_scores_female = fh_get_team_box_score("FEMALE", [2018, 2019])
print(team_box_scores_female.head())
```

### `fh_get_player_box_score`

Fetches the player box scores for Field Hockey games based on gender and seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Currently, only `"FEMALE"` data is available in USPORTS.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the player box scores for the specified seasons.

#### Example:
```python
from usportspy import fh_get_player_box_score

# Get player box scores for female Field Hockey for the 2018 and 2019 seasons
player_box_scores_female = fh_get_player_box_score("FEMALE", [2018, 2019])
print(player_box_scores_female.head())
```

### `fh_get_pbp`

Fetches the play-by-play (PBP) data for Field Hockey games based on gender and seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Currently, only `"FEMALE"` data is available in USPORTS.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the play-by-play data for the specified seasons.

#### Example:
```python
from usportspy import fh_get_pbp

# Get play-by-play data for female Field Hockey for the 2018 and 2019 seasons
pbp_female = fh_get_pbp("FEMALE", [2018, 2019])
print(pbp_female.head())
```
