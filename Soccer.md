# Soccer Functions

The `usportspy` package offers functions to retrieve various data related to Soccer, including schedules, team and player box scores, and play-by-play data.

### `soccer_get_schedule`

Fetches the schedule for Soccer games based on gender.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the schedule for Soccer games. The columns of the returned DataFrame are: `league`, `season`, `game_id`, `date`, `exhibition`, `conference`, `playoffs`, `championship`, `home_team`, `away_team`, `home_score`, `away_score`, `game_link`.

#### Example:
```python
from usportspy import soccer_get_schedule

# Get the schedule for male Soccer
schedule_male = soccer_get_schedule("m")
print(schedule_male.head())

# Get the schedule for female Soccer
schedule_female = soccer_get_schedule("w")
print(schedule_female.head())
```
Expected output:
```
  league   season game_id        date  exhibition  conference  playoffs  championship          home_team          away_team  home_score  away_score game_link
0   msoc  2010-11     NaN  2010-08-18        True       False     False         False       saskatchewan  mountroyalcollege         1.0         0.0       NaN
1   msoc  2010-11     NaN  2010-08-18        True       False     False         False    seattle-pacific     trinitywestern         0.0         1.0       NaN
2   msoc  2010-11     NaN  2010-08-20        True       False     False         False  westernwashington                ubc         0.0         2.0       NaN
3   msoc  2010-11     NaN  2010-08-21        True       False     False         False                ubc       ubc-okanagan         4.0         1.0       NaN
4   msoc  2010-11     NaN  2010-08-21        True       False     False         False                ufv           capilano         7.0         2.0       NaN
  league   season game_id        date  exhibition  conference  playoffs  championship          home_team       away_team  home_score  away_score game_link
0   wsoc  2010-11     NaN  2010-08-15        True       False     False         False            seattle  trinitywestern         2.0         1.0       NaN
1   wsoc  2010-11     NaN  2010-08-15        True       False     False         False        ubcokanagan             ubc         0.0         6.0       NaN
2   wsoc  2010-11     NaN  2010-08-16        True       False     False         False  westernwashington  trinitywestern         2.0         1.0       NaN
3   wsoc  2010-11     NaN  2010-08-18        True       False     False         False     trinitywestern    saintmartins         3.0         1.0       NaN
4   wsoc  2010-11     NaN  2010-08-18        True       False     False         False                ubc  langaracollege         6.0         0.0       NaN
```

---

### `soccer_get_team_box_score`

Fetches the team box scores for Soccer games based on gender and seasons.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the team box scores for the specified seasons.

#### Example:
```python
from usportspy import soccer_get_team_box_score

# Get team box scores for male Soccer for the 2019 and 2021 seasons
team_box_scores_male = soccer_get_team_box_score("m", [2019, 2021])
print(team_box_scores_male.head())

# Get team box scores for female Soccer for the 2019 and 2021 seasons
team_box_scores_female = soccer_get_team_box_score("w", [2019, 2021])
print(team_box_scores_female.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/soccer.py", line 33, in soccer_get_team_box_score
    h.validate_season(f"{prefix}_team_box", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `soccer_get_player_box_score`

Fetches the player box scores for Soccer games based on gender and seasons.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the player box scores for the specified seasons.

#### Example:
```python
from usportspy import soccer_get_player_box_score

# Get player box scores for male Soccer for the 2019 and 2021 seasons
player_box_scores_male = soccer_get_player_box_score("m", [2019, 2021])
print(player_box_scores_male.head())

# Get player box scores for female Soccer for the 2019 and 2021 seasons
player_box_scores_female = soccer_get_player_box_score("w", [2019, 2021])
print(player_box_scores_female.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/soccer.py", line 61, in soccer_get_player_box_score
    h.validate_season(f"{prefix}_player_box", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `soccer_get_pbp`

Fetches the play-by-play (PBP) data for Soccer games based on gender and seasons.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the play-by-play data for the specified seasons.

#### Example:
```python
from usportspy import soccer_get_pbp

# Get play-by-play data for male Soccer for the 2019 and 2021 seasons
pbp_male = soccer_get_pbp("m", [2019, 2021])
print(pbp_male.head())

# Get play-by-play data for female Soccer for the 2019 and 2021 seasons
pbp_female = soccer_get_pbp("w", [2019, 2021])
print(pbp_female.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/soccer.py", line 89, in soccer_get_pbp
    h.validate_season(f"{prefix}_pbp", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```