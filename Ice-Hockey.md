# Ice Hockey Functions

The `usportspy` package includes functions to retrieve ice hockey-related data, such as schedules, team box scores, player box scores, and play-by-play data. Note that only women's ice hockey data is currently available in U SPORTS.

### `ice_hockey_get_schedule`

Fetches the ice hockey schedule for the specified gender.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"m"` or `"w"`.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the ice hockey schedule. The columns of the returned DataFrame are: `league`, `season`, `game_id`, `date`, `exhibition`, `conference`, `playoffs`, `championship`, `home_team`, `away_team`, `home_score`, `away_score`, `game_link`.

#### Example:
```python
from usportspy import ice_hockey_get_schedule

# Get the schedule for female teams
female_schedule = ice_hockey_get_schedule("w")
print(female_schedule.head())
```
Expected output:
```
  league   season game_id        date  exhibition  conference  playoffs  championship   home_team            away_team  home_score  away_score game_link
0   wice  2009-10     NaN  2009-09-18        True       False     False         False        york            concordia           1           0       NaN
1   wice  2009-10     NaN  2009-09-20        True       False     False         False       brock             carleton           0           5       NaN
2   wice  2009-10     NaN  2009-09-25        True       False     False         False  waynestate                 york           3           2       NaN
3   wice  2009-10     NaN  2009-09-26        True       False     False         False        york  mississaugajrchiefs           2           2       NaN
4   wice  2009-10     NaN  2009-09-27        True       False     False         False    niagarau                brock           5           2       NaN
```

---

### `ice_hockey_get_player_box_score`

Fetches the player box score data for ice hockey players over specified seasons. Only data for women's teams is available.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"m"` or `"w"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the player box scores.

#### Example:
```python
from usportspy import ice_hockey_get_player_box_score

# Get player box scores for the 2019 and 2021 seasons (note: will return female data)
male_player_box_score = ice_hockey_get_player_box_score("m", [2019, 2021])
print(male_player_box_score.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/icehockey.py", line 61, in ice_hockey_get_player_box_score
    h.validate_season(f"{prefix}_player_box", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `ice_hockey_get_pbp`

Fetches the play-by-play (PBP) data for ice hockey games over specified seasons. Only data for women's teams is available.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"m"` or `"w"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the play-by-play data.

#### Example:
```python
from usportspy import ice_hockey_get_pbp

# Get PBP data for female teams for the 2019 and 2021 seasons
female_pbp = ice_hockey_get_pbp("w", [2019, 2021])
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
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/icehockey.py", line 89, in ice_hockey_get_pbp
    h.validate_season(f"{prefix}_pbp", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```