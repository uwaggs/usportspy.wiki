# Football Module

The `usportspy` package provides functions to retrieve Football-related data, including game schedules, team and player statistics, and more. Currently, only Men's Football data is available.

### `fb_get_schedule`

Fetches the Football schedule based on gender.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`. Note that only Men's data is currently available.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football schedule. The columns of the returned DataFrame are: `league`, `season`, `game_id`, `date`, `exhibition`, `conference`, `playoffs`, `championship`, `home_team`, `away_team`, `home_score`, `away_score`, `game_link`.

#### Example:
```python
from usportspy import fb_get_schedule

# Get the schedule for male Football
schedule_male = fb_get_schedule("m")
print(schedule_male.head())
```
Expected output:
```
  league   season        game_id        date  exhibition  ...     home_team    away_team  home_score away_score                                          game_link
0  fball  2009-10  20090829_5s7o  2009-08-29       False  ...           ubc  simonfraser           1          0  https://en.usports.ca/sports/fball/2009-10/box...
1  fball  2009-10  20090903_i7gc  2009-09-03       False  ...      montreal       mcgill          66         14  https://en.usports.ca/sports/fball/2009-10/box...
2  fball  2009-10  20090904_w209  2009-09-04       False  ...       alberta          ubc          24         25  https://en.usports.ca/sports/fball/2009-10/box...
3  fball  2009-10  20090904_veg9  2009-09-04       False  ...    sherbrooke      bishops          25         20  https://en.usports.ca/sports/fball/2009-10/box...
4  fball  2009-10  20090904_apij  2009-09-04       False  ...  saskatchewan      calgary          20         20  https://en.usports.ca/sports/fball/2009-10/box...

[5 rows x 13 columns]
```

---

### `fb_get_returns`

Fetches the Football returns data for specified seasons.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`. Note that only Men's data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football returns data.

#### Example:
```python
from usportspy import fb_get_returns

# Get returns data for male Football for seasons 2019 and 2021
returns_data = fb_get_returns("m", [2019, 2021])
print(returns_data.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/football.py", line 38, in fb_get_returns
    h.validate_season("fball_returns", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `fb_get_offence`

Fetches the Football offence data for specified seasons.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`. Note that only Men's data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football offence data.

#### Example:
```python
from usportspy import fb_get_offence

# Get offence data for male Football for seasons 2019 and 2021
offence_data = fb_get_offence("m", [2019, 2021])
print(offence_data.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/football.py", line 68, in fb_get_offence
    h.validate_season("fball_offence", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `fb_get_defence`

Fetches the Football defence data for specified seasons.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`. Note that only Men's data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football defence data.

#### Example:
```python
from usportspy import fb_get_defence

# Get defence data for male Football for seasons 2019 and 2021
defence_data = fb_get_defence("m", [2019, 2021])
print(defence_data.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/football.py", line 98, in fb_get_defence
    h.validate_season("fball_defence", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `fb_get_kicking`

Fetches the Football kicking data for specified seasons.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`. Note that only Men's data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football kicking data.

#### Example:
```python
from usportspy import fb_get_kicking

# Get kicking data for male Football for seasons 2019 and 2021
kicking_data = fb_get_kicking("m", [2019, 2021])
print(kicking_data.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/football.py", line 128, in fb_get_kicking
    h.validate_season("fball_kicking", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `fb_get_pbp`

Fetches the Football play-by-play data for specified seasons.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`. Note that only Men's data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football play-by-play data.

#### Example:
```python
from usportspy import fb_get_pbp

# Get play-by-play data for male Football for seasons 2019 and 2021
pbp_data = fb_get_pbp("m", [2019, 2021])
print(pbp_data.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/football.py", line 158, in fb_get_pbp
    h.validate_season("fball_pbp", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `fb_get_scoring_summaries`

Fetches the Football scoring summaries for specified seasons.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`. Note that only Men's data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football scoring summaries.

#### Example:
```python
from usportspy import fb_get_scoring_summaries

# Get scoring summaries for male Football for seasons 2019 and 2021
scoring_summaries = fb_get_scoring_summaries("m", [2019, 2021])
print(scoring_summaries.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/football.py", line 188, in fb_get_scoring_summaries
    h.validate_season("fball_scoring_summaries", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `fb_get_drive_summaries`

Fetches the Football drive summaries for specified seasons.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`. Note that only Men's data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football drive summaries.

#### Example:
```python
from usportspy import fb_get_drive_summaries

# Get drive summaries for male Football for seasons 2019 and 2021
drive_summaries = fb_get_drive_summaries("m", [2019, 2021])
print(drive_summaries.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/football.py", line 245, in fb_get_drive_summaries
    h.validate_season("fball_drive_summaries", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```

---

### `fb_get_team`

Fetches the Football team data for specified seasons.

#### Parameters:
- `gender` (str): Must be `"m"` or `"w"`. Note that only Men's data is currently available.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Football team data.

#### Example:
```python
from usportspy import fb_get_team

# Get team data for male Football for seasons 2019 and 2021
team_data = fb_get_team("m", [2019, 2021])
print(team_data.head())
```
Expected output:
```
ERROR:
Traceback (most recent call last):
  File "/Users/pierreaucoin/PycharmProjects/Test/main.py", line 48, in capture
    exec(compile(code, "<docgen>", "exec"), {})  # noqa: S102
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<docgen>", line 4, in <module>
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/football.py", line 217, in fb_get_team
    h.validate_season("fball_team", seasons)
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 51, in validate_season
    a_seasons = available_seasons(tag)
                ^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/pierreaucoin/PycharmProjects/Test/venv/lib/python3.11/site-packages/usportspy/helpers.py", line 47, in available_seasons
    raise Exception(f"Failed to retrieve release data: {response.status_code} {response.reason}")
Exception: Failed to retrieve release data: 403 rate limit exceeded
```