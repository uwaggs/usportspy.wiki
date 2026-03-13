# Volleyball Functions

The `usportspy` package includes functions to retrieve volleyball-related data, such as schedules, team box scores, player box scores, and play-by-play data.

### `volleyball_get_schedule`

Fetches the volleyball schedule for the specified gender.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"m"` or `"w"`.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the volleyball schedule. The columns of the returned DataFrame are: `league`, `season`, `game_id`, `date`, `exhibition`, `conference`, `playoffs`, `championship`, `home_team`, `away_team`, `home_score`, `away_score`, `game_link`.

#### Example:
```python
from usportspy import volleyball_get_schedule

# Get the schedule for male teams
male_schedule = volleyball_get_schedule("m")
print(male_schedule.head())

# Get the schedule for female teams
female_schedule = volleyball_get_schedule("w")
print(female_schedule.head())
```
Expected output:
```
   league   season        game_id        date  exhibition  ...   home_team  away_team  home_score away_score                                          game_link
0  mvball  2009-10            NaN  2009-10-02        True  ...      queens       york           3          1                                                NaN
1  mvball  2009-10            NaN  2009-10-03        True  ...  sherbrooke       york           2          3                                                NaN
2  mvball  2009-10            NaN  2009-10-16        True  ...        york     seneca           4          0                                                NaN
3  mvball  2009-10            NaN  2009-10-17        True  ...        york     humber           4          0                                                NaN
4  mvball  2009-10  20091023_ju03  2009-10-23       False  ...     alberta    calgary           3          1  https://en.usports.ca/sports/mvball/2009-10/bo...

[5 rows x 13 columns]
   league   season        game_id        date  exhibition  ...  home_team  away_team  home_score away_score                                          game_link
0  wvball  2009-10            NaN  2009-10-09        True  ...     guelph       york           3          1                                                NaN
1  wvball  2009-10            NaN  2009-10-11        True  ...    ryerson       york           1          3                                                NaN
2  wvball  2009-10  20091016_2ibt  2009-10-16       False  ...    western    laurier           3          0  https://en.usports.ca/sports/wvball/2009-10/bo...
3  wvball  2009-10  20091023_yolp  2009-10-23       False  ...    alberta    calgary           3          1  https://en.usports.ca/sports/wvball/2009-10/bo...
4  wvball  2009-10  20091023_8fmb  2009-10-23       False  ...     regina   manitoba           0          3  https://en.usports.ca/sports/wvball/2009-10/bo...

[5 rows x 13 columns]
```

---

### `volleyball_get_team_box_score`

Fetches the team box score data for volleyball teams over specified seasons.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"m"` or `"w"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the team box scores.

#### Example:
```python
from usportspy import volleyball_get_team_box_score

# Get team box scores for male teams for the 2019 and 2021 seasons
male_team_box_score = volleyball_get_team_box_score("m", [2019, 2021])
print(male_team_box_score.head())

# Get team box scores for female teams for the 2019 and 2021 seasons
female_team_box_score = volleyball_get_team_box_score("w", [2019, 2021])
print(female_team_box_score.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/volleyball.py", line 33, in volleyball_get_team_box_score
    h.validate_season(f"{prefix}_team_box", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `volleyball_get_player_box_score`

Fetches the player box score data for volleyball players over specified seasons.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"m"` or `"w"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the player box scores.

#### Example:
```python
from usportspy import volleyball_get_player_box_score

# Get player box scores for male teams for the 2019 and 2021 seasons
male_player_box_score = volleyball_get_player_box_score("m", [2019, 2021])
print(male_player_box_score.head())

# Get player box scores for female teams for the 2019 and 2021 seasons
female_player_box_score = volleyball_get_player_box_score("w", [2019, 2021])
print(female_player_box_score.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/volleyball.py", line 62, in volleyball_get_player_box_score
    h.validate_season(f"{prefix}_player_box", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `volleyball_get_pbp`

Fetches the play-by-play (PBP) data for volleyball games over specified seasons.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"m"` or `"w"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the play-by-play data.

#### Example:
```python
from usportspy import volleyball_get_pbp

# Get PBP data for male teams for the 2019 and 2021 seasons
male_pbp = volleyball_get_pbp("m", [2019, 2021])
print(male_pbp.head())

# Get PBP data for female teams for the 2019 and 2021 seasons
female_pbp = volleyball_get_pbp("w", [2019, 2021])
print(female_pbp.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/volleyball.py", line 90, in volleyball_get_pbp
    h.validate_season("volleybal_pbp", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```