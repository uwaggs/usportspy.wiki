# Basketball Functions

The `usportspy` package provides various functions to retrieve basketball-related data, such as schedules, team box scores, player box scores, and play-by-play data.

## Functions

### `basketball_get_schedule`

Fetches the basketball schedule for the specified gender.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"MALE"` or `"FEMALE"`.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the basketball schedule.

#### Example:
```python
from usportspy import basketball_get_schedule

# Get the schedule for male teams
male_schedule = basketball_get_schedule("MALE")
print(male_schedule.head())

# Get the schedule for female teams
female_schedule = basketball_get_schedule("FEMALE")
print(female_schedule.head())
```

### `basketball_get_team_box_score`

Fetches the team box score data for basketball teams over specified seasons.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned. 

#### Returns:
- `pd.DataFrame`: A DataFrame containing the team box scores.

#### Example:
```python
from usportspy import basketball_get_team_box_score

# Get team box scores for male teams for the 2018 and 2019 seasons
male_team_box_score = basketball_get_team_box_score("MALE", [2018, 2019])
print(male_team_box_score.head())

# Get team box scores for female teams for the 2018 and 2019 seasons
female_team_box_score = basketball_get_team_box_score("FEMALE", [2018, 2019])
print(female_team_box_score.head())
```

### `basketball_get_player_box_score`

Fetches the player box score data for basketball players over specified seasons.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned. 

#### Returns:
- `pd.DataFrame`: A DataFrame containing the player box scores.

#### Example:
```python
from usportspy import basketball_get_player_box_score

# Get player box scores for male teams for the 2018 and 2019 seasons
male_player_box_score = basketball_get_player_box_score("MALE", [2018, 2019])
print(male_player_box_score.head())

# Get player box scores for female teams for the 2018 and 2019 seasons
female_player_box_score = basketball_get_player_box_score("FEMALE", [2018, 2019])
print(female_player_box_score.head())
```

### `basketball_get_pbp`

Fetches the play-by-play (PBP) data for basketball games over specified seasons.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned. 

#### Returns:
- `pd.DataFrame`: A DataFrame containing the play-by-play data.

#### Example:
```python
from usportspy import basketball_get_pbp

# Get PBP data for male teams for the 2018 and 2019 seasons
male_pbp = basketball_get_pbp("MALE", [2018, 2019])
print(male_pbp.head())

# Get PBP data for female teams for the 2018 and 2019 seasons
female_pbp = basketball_get_pbp("FEMALE", [2018, 2019])
print(female_pbp.head())
```
