# Soccer Functions

The `usportspy` package offers functions to retrieve various data related to Soccer, including schedules, team and player box scores, and play-by-play data.

## Functions

### `soccer_get_schedule`

Fetches the schedule for Soccer games based on gender.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the schedule for Soccer games.

#### Example:
```python
from usportspy import soccer_get_schedule

# Get the schedule for male Soccer
schedule_male = soccer_get_schedule("MALE")
print(schedule_male.head())

# Get the schedule for female Soccer
schedule_female = soccer_get_schedule("FEMALE")
print(schedule_female.head())
```

### `soccer_get_team_box_score`

Fetches the team box scores for Soccer games based on gender and seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the team box scores for the specified seasons.

#### Example:
```python
from usportspy import soccer_get_team_box_score

# Get team box scores for male Soccer for the 2019 and 2021 seasons
team_box_scores_male = soccer_get_team_box_score("MALE", [2019, 2021])
print(team_box_scores_male.head())

# Get team box scores for female Soccer for the 2019 and 2021 seasons
team_box_scores_female = soccer_get_team_box_score("FEMALE", [2019, 2021])
print(team_box_scores_female.head())
```

### `soccer_get_player_box_score`

Fetches the player box scores for Soccer games based on gender and seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the player box scores for the specified seasons.

#### Example:
```python
from usportspy import soccer_get_player_box_score

# Get player box scores for male Soccer for the 2019 and 2021 seasons
player_box_scores_male = soccer_get_player_box_score("MALE", [2019, 2021])
print(player_box_scores_male.head())

# Get player box scores for female Soccer for the 2019 and 2021 seasons
player_box_scores_female = soccer_get_player_box_score("FEMALE", [2019, 2021])
print(player_box_scores_female.head())
```

### `soccer_get_pbp`

Fetches the play-by-play (PBP) data for Soccer games based on gender and seasons.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the play-by-play data for the specified seasons.

#### Example:
```python
from usportspy import soccer_get_pbp

# Get play-by-play data for male Soccer for the 2019 and 2021 seasons
pbp_male = soccer_get_pbp("MALE", [2019, 2021])
print(pbp_male.head())

# Get play-by-play data for female Soccer for the 2019 and 2021 seasons
pbp_female = soccer_get_pbp("FEMALE", [2019, 2021])
print(pbp_female.head())
```
