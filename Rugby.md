# Rugby Functions

The `usportspy` package provides functions to retrieve Rugby-related data, including game schedules. Currently, only Women's Rugby data is available.

## Functions

### `rugby_get_schedule`

Fetches the Rugby schedule based on gender.

#### Parameters:
- `gender` (str): Must be `"MALE"` or `"FEMALE"`. Note that only `"FEMALE"` data is currently available.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the Rugby schedule.

#### Example:
```python
from usportspy import rugby_get_schedule

# Get the schedule for male Rugby (currently returns female Rugby data)
schedule_male = rugby_get_schedule("MALE")
print(schedule_male.head())

# Get the schedule for female Rugby
schedule_female = rugby_get_schedule("FEMALE")
print(schedule_female.head())
```
