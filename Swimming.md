# Swimming Functions

The `usportspy` package includes functions to retrieve rankings for swimming teams and athletes.

## Functions

### `swimming_team_rankings`

Fetches the rankings of swimming teams.

#### Parameters:
- None

#### Returns:
- `pd.DataFrame`: A DataFrame containing the swimming team rankings.

#### Example:
```python
from usportspy import swimming_team_rankings

# Get the swimming team rankings
team_rankings = swimming_team_rankings()
print(team_rankings.head())
```

### `swimming_athlete_rankings`

Fetches the rankings of swimming athletes.

#### Parameters:
- None

#### Returns:
- `pd.DataFrame`: A DataFrame containing the swimming athlete rankings.

#### Example:
```python
from usportspy import swimming_athlete_rankings

# Get the swimming athlete rankings
athlete_rankings = swimming_athlete_rankings()
print(athlete_rankings.head())
```
