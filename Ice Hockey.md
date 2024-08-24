# Ice Hockey Functions

The `usportspy` package includes functions to retrieve ice hockey-related data, such as schedules, team box scores, player box scores, and play-by-play data. Note that only women's ice hockey data is currently available in USPORTS.

## Functions

### `ice_hockey_get_schedule`

Fetches the ice hockey schedule for the specified gender.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"MALE"` or `"FEMALE"`.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the ice hockey schedule.

#### Example:
```python
from usportspy import ice_hockey_get_schedule

# Get the schedule for male teams
male_schedule = ice_hockey_get_schedule("MALE")
print(male_schedule.head())

# Get the schedule for female teams
female_schedule = ice_hockey_get_schedule("FEMALE")
print(female_schedule.head())
```

### `ice_hockey_get_team_box_score`

Fetches the team box score data for ice hockey teams over specified seasons. Only data for women's teams is available.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned. 

#### Returns:
- `pd.DataFrame`: A DataFrame containing the team box scores.

#### Example:
```python
from usportspy import ice_hockey_get_team_box_score

# Get team box scores for male teams for the 2019 and 2021 seasons (note: will return female data)
male_team_box_score = ice_hockey_get_team_box_score("MALE", [2019, 2021])
print(male_team_box_score.head())

# Get team box scores for female teams for the 2019 and 2021 seasons
female_team_box_score = ice_hockey_get_team_box_score("FEMALE", [2019, 2021])
print(female_team_box_score.head())
```

### `ice_hockey_get_player_box_score`

Fetches the player box score data for ice hockey players over specified seasons. Only data for women's teams is available.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned. 

#### Returns:
- `pd.DataFrame`: A DataFrame containing the player box scores.

#### Example:
```python
from usportspy import ice_hockey_get_player_box_score

# Get player box scores for male teams for the 2019 and 2021 seasons (note: will return female data)
male_player_box_score = ice_hockey_get_player_box_score("MALE", [2019, 2021])
print(male_player_box_score.head())

# Get player box scores for female teams for the 2019 and 2021 seasons
female_player_box_score = ice_hockey_get_player_box_score("FEMALE", [2019, 2021])
print(female_player_box_score.head())
```

### `ice_hockey_get_pbp`

Fetches the play-by-play (PBP) data for ice hockey games over specified seasons. Only data for women's teams is available.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned. 

#### Returns:
- `pd.DataFrame`: A DataFrame containing the play-by-play data.

#### Example:
```python
from usportspy import ice_hockey_get_pbp

# Get PBP data for male teams for the 2019 and 2021 seasons (note: will return female data)
male_pbp = ice_hockey_get_pbp("MALE", [2019, 2021])
print(male_pbp.head())

# Get PBP data for female teams for the 2019 and 2021 seasons
female_pbp = ice_hockey_get_pbp("FEMALE", [2019, 2021])
print(female_pbp.head())
```