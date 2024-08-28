# Rugby Functions

The `usportspy` package provides functions to retrieve Rugby-related data, including game schedules. Currently, only Women's Rugby data is available.

## Functions

### `rugby_get_schedule`

Fetches the Rugby schedule based on gender.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Note that only `"FEMALE"` data is currently available.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Rugby schedule. The columns of the returned DataFrame are: Date, Away, Away_score, Home, home_score, Status, Notes, Month, conference, division, Exhibition, PostSeason, and season.

#### Example:
```python
from usportspy import rugby_get_schedule

# Get the schedule for female Rugby
schedule_female = rugby_get_schedule("FEMALE")
print(schedule_female.head())
```
Expected output:
```
columns: Date, Away, Away_score, Home, home_score, Status, Notes, Month, conference, division, Exhibition, PostSeason, and season

      Date  Away  Away_score                            Home  home_score        Status                                       Notes        Month  conference  division  Exhibition  PostSeason   season
0  Wed. 21  StFX         NaN                            Army         NaN   5:00 PM EDT                            (Non-Conference)  August 2024           0         0           1           0  2024-25
1  Thu. 22  StFX         NaN  American International College         NaN   3:00 PM EDT                            (Non-Conference)  August 2024           0         0           1           0  2024-25
2  Fri. 23  StFX         NaN                      Quinnipiac         NaN   9:00 AM EDT                            (Non-Conference)  August 2024           0         0           1           0  2024-25
3  Fri. 23  StFX         NaN                    Sacred Heart         NaN  11:00 AM EDT  (Non-Conference)   @ Quinnipiac University  August 2024           0         0           1           0  2024-25
4  Sat. 24  StFX         NaN                           Brown         NaN  11:00 AM EDT                            (Non-Conference)  August 2024           0         0           1           0  2024-25
```

