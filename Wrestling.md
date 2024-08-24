# Wrestling Functions

The `usportspy` package offers functions to retrieve wrestling-related data, such as athlete rankings by weight category and team rankings.

## Functions

### `wrestling_athlete_rankings`

Fetches wrestling athlete rankings for a specified gender and weight category.

#### Parameters:
- `gender` (str): Specifies the gender of the athletes. Must be either `"MALE"` or `"FEMALE"`.
- `weight` (int): The weight category in kilograms.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the rankings of athletes in the specified weight category.

#### Example:
```python
from usportspy import wrestling_athlete_rankings

# Get male athlete rankings in the 57kg weight category
male_athlete_rankings = wrestling_athlete_rankings("MALE", 57)
print(male_athlete_rankings.head())

# Get female athlete rankings in the 56kg weight category
female_athlete_rankings = wrestling_athlete_rankings("FEMALE", 56)
print(female_athlete_rankings.head())
```

### `wrestling_team_rankings`

Fetches wrestling team rankings for a specified gender.

#### Parameters:
- `gender` (str): Specifies the gender of the teams. Must be either `"MALE"` or `"FEMALE"`.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the team rankings.

#### Example:
```python
from usportspy import wrestling_team_rankings

# Get male team rankings
male_team_rankings = wrestling_team_rankings("MALE")
print(male_team_rankings.head())

# Get female team rankings
female_team_rankings = wrestling_team_rankings("FEMALE")
print(female_team_rankings.head())
```

