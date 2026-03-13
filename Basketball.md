# Basketball Functions

The `usportspy` package provides various functions to retrieve basketball-related data, such as schedules, team box scores, player box scores, and play-by-play data.

### `basketball_get_schedule`

Fetches the basketball schedule for the specified gender.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"m"` or `"w"`.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the basketball schedule. The columns of the returned DataFrame are: `league`, `season`, `game_id`, `date`, `exhibition`, `conference`, `playoffs`, `championship`, `home_team`, `away_team`, `home_score`, `away_score`, `game_link`.

#### Example:
```python
from usportspy import basketball_get_schedule

# Get the schedule for male teams
male_schedule = basketball_get_schedule("m")
print(male_schedule.head())

# Get the schedule for female teams
female_schedule = basketball_get_schedule("w")
print(female_schedule.head())
```
Expected output:
```
  league   season        game_id        date  exhibition  ...  home_team             away_team  home_score away_score                                          game_link
0   mbkb  2009-10            NaN  2009-09-05        True  ...       york  tennesseechattanooga          71         78                                                NaN
1   mbkb  2009-10            NaN  2009-10-09        True  ...       york         findlayoilers          66         94                                                NaN
2   mbkb  2009-10  20091010_3re4  2009-10-10        True  ...      brock               findlay          82         86  https://en.usports.ca/sports/mbkb/2009-10/boxs...
3   mbkb  2009-10  20091016_bzve  2009-10-16        True  ...      brock             dalhousie          68         79  https://en.usports.ca/sports/mbkb/2009-10/boxs...
4   mbkb  2009-10  20091017_eu0v  2009-10-17        True  ...      brock              winnipeg          83         86  https://en.usports.ca/sports/mbkb/2009-10/boxs...

[5 rows x 13 columns]
  league   season game_id        date  exhibition  conference  playoffs  championship  home_team         away_team  home_score  away_score game_link
0   wbkb  2009-10     NaN  2009-10-03        True       False     False         False      brock  niagaraall-stars          84          64       NaN
1   wbkb  2009-10     NaN  2009-10-09        True       False     False         False       york           western          52          69       NaN
2   wbkb  2009-10     NaN  2009-10-10        True       False     False         False      brock     senecacollege          80          38       NaN
3   wbkb  2009-10     NaN  2009-10-16        True       False     False         False      brock              upei          76          51       NaN
4   wbkb  2009-10     NaN  2009-10-17        True       False     False         False  dalhousie              york          69          54       NaN
```

---

### `basketball_get_team_box_score`

Fetches the team box score data for basketball teams over specified seasons.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"m"` or `"w"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the team box scores.

#### Example:
```python
from usportspy import basketball_get_team_box_score

# Get team box scores for male teams for the 2018 and 2019 seasons
male_team_box_score = basketball_get_team_box_score("m", [2018, 2019])
print(male_team_box_score.head())

# Get team box scores for female teams for the 2018 and 2019 seasons
female_team_box_score = basketball_get_team_box_score("w", [2018, 2019])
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
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/basketball.py", line 33, in basketball_get_team_box_score
    h.validate_season(f"{prefix}_team_box", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `basketball_get_player_box_score`

Fetches the player box score data for basketball players over specified seasons.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"m"` or `"w"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the player box scores.

#### Example:
```python
from usportspy import basketball_get_player_box_score

# Get player box scores for male teams for the 2018 and 2019 seasons
male_player_box_score = basketball_get_player_box_score("m", [2018, 2019])
print(male_player_box_score.head())

# Get player box scores for female teams for the 2018 and 2019 seasons
female_player_box_score = basketball_get_player_box_score("w", [2018, 2019])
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
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/basketball.py", line 61, in basketball_get_player_box_score
    h.validate_season(f"{prefix}_player_box", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `basketball_get_pbp`

Fetches the play-by-play (PBP) data for basketball games over specified seasons.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"m"` or `"w"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the play-by-play data.

#### Example:
```python
from usportspy import basketball_get_pbp

# Get PBP data for male teams for the 2018 and 2019 seasons
male_pbp = basketball_get_pbp("m", [2018, 2019])
print(male_pbp.head())

# Get PBP data for female teams for the 2018 and 2019 seasons
female_pbp = basketball_get_pbp("w", [2018, 2019])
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
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/basketball.py", line 89, in basketball_get_pbp
    h.validate_season(f"{prefix}_pbp", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```
