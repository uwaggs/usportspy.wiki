# Track and Field Functions

The `usportspy` package includes functions to retrieve various data related to Track and Field, such as athlete rankings, team rankings, rosters, meet results, and universities. Note for fields that return a part of a URL that the prefix should be `https://www.trackie.com` as that is where the reference is to.

## Functions

### `tnf_athlete_rankings`

Fetches the rankings of track and field athletes based on gender, seasons, athlete names, events, and universities.

#### Parameters:
- `gender` (str): Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.
- `athlete_names` (list of str, optional): List of athlete names to filter by.
- `events` (list of str, optional): List of events to filter by.
- `universities` (list of str, optional): List of universities to filter by. If nothing is provided, data for all universities will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the filtered track and field athlete rankings. The columns of the returned DataFrame are: Rank, Athlete Name, Athlete Link, University, Performance, YOE, Meet, Meet Link, Placement, Date, Gender, Season, Event, and Recorded Date.

#### Example:
```python
from usportspy import tnf_athlete_rankings

# Get the rankings for male athletes in the 2019 season
rankings = tnf_athlete_rankings("MALE", seasons=[2019])
print(rankings.head())
```
Expected output:
```
     Rank     Athlete Name                                  Athlete Link University Performance  YOE  ... Placement        Date Gender     Season     Event        Recorded Date
1775    1  Andre Azonwanna  /usports/tnf/athletes/andre-azonwanna/10118/       GUEL        6.75  1.0  ...         1  03/05/2020    men  2019/2020  60-meter  07/19/2024-22:21:14
1776    1   Praise Olatoke    /usports/tnf/athletes/praise-olatoke/9401/       TRIN        6.75  2.0  ...         2  03/05/2020    men  2019/2020  60-meter  07/19/2024-22:21:14
1777    3   Keysean Powell   /usports/tnf/athletes/keysean-powell/10091/       YORK        6.77  2.0  ...         1  02/21/2020    men  2019/2020  60-meter  07/19/2024-22:21:14
1778    4  Tremaine Harris  /usports/tnf/athletes/tremaine-harris/10122/       GUEL        6.78  1.0  ...         2  01/10/2020    men  2019/2020  60-meter  07/19/2024-22:21:14
1779    5    Karson Lehner     /usports/tnf/athletes/karson-lehner/7366/       SASK        6.80  3.0  ...         3  03/05/2020    men  2019/2020  60-meter  07/19/2024-22:21:14

[5 rows x 14 columns]
```



### `tnf_team_rankings`

Fetches the rankings of track and field teams based on gender, seasons, and universities.

#### Parameters:
- `gender` (str): Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.
- `universities` (list of str, optional): List of universities to filter by. If nothing is provided, data for all universities will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the filtered track and field team rankings. The columns of the returned DataFrame are: Season, Gender, Ranking, University, PTS, and Recorded Date.

#### Example:
```python
from usportspy import tnf_team_rankings

# Get the team rankings for female teams in the 2023 season
team_rankings = tnf_team_rankings("FEMALE", seasons=[2023])
print(team_rankings.head())
```
Expected output:
```
       Season Gender  Ranking    University    PTS        Recorded Date
10  2023/2024  Women        1       Western  120.5  07/19/2024-23:15:02
11  2023/2024  Women        2        Guelph  118.5  07/19/2024-23:15:02
12  2023/2024  Women        3  Saskatchewan   96.0  07/19/2024-23:15:02
13  2023/2024  Women        4       Calgary   75.5  07/19/2024-23:15:02
14  2023/2024  Women        5         Laval   62.0  07/19/2024-23:15:02
```

### `tnf_rosters`

Fetches the rosters of track and field teams based on gender, seasons, and universities.

#### Parameters:
- `gender` (str): Must be either `"MALE"` or `"FEMALE"`.
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.
- `universities` (list of str, optional): List of universities to filter by. If nothing is provided, data for all universities will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the filtered track and field team rosters. The columns of the returned DataFrame are: University, Name, Sex, Birthday, Program/Position, Eligibility, Hometown, Type, and Recorded Date.

#### Example:
```python
from usportspy import tnf_rosters

# Get the rosters for male teams in the 2024 season
rosters = tnf_rosters("MALE", seasons=[2024])
print(rosters.head())
```
Expected output:
```
         University              Name Sex Birthday                          Program/Position  Eligibility            Hometown     Type        Recorded Date
0  Brock University     Spencer House   M      NaN                                     Coach          NaN           Saskatoon  Support  07/19/2024-22:33:56
1  Brock University       Kevin Moore   M      NaN                           Assistant Coach          NaN  St. Catharines, ON  Support  07/19/2024-22:33:56
2  Brock University    Morris Agyeman   M     2005                                       NaN          1.0                 NaN  Athlete  07/19/2024-22:33:56
3  Brock University  Andrew Armstrong   M     1982  PhD Behavioural & Cognitive Neuroscience          NaN         Thorold, ON  Athlete  07/19/2024-22:33:56
4  Brock University  Khalifa Badamasi   M     1992                        General Humanities          NaN      Abuja, Nigeria  Athlete  07/19/2024-22:33:56
```

### `tnf_meet_results`

Fetches the meet results of track and field events based on seasons and universities.

#### Parameters:
- `seasons` (list of int, optional): List of seasons (starting year) to filter by. If nothing is provided, data for all seasons will be returned.
- `universities` (list of str, optional): List of universities to filter by. If nothing is provided, data for all universities will be returned.

#### Returns:
- `pd.DataFrame`: A DataFrame containing the filtered track and field meet results. The columns of the returned DataFrame are: Date, Name, Location, and Results.

#### Example:
```python
from usportspy import tnf_meet_results

# Get the meet results for the 2022 season
meet_results = tnf_meet_results([2022])
print(meet_results.head())
```
Expected output:
```
            Date                              Name       Location                                         Results
1005  12/17/2022                Santa Claus Throws  Saskatoon, SK               /results/santa-claus-throws/9137/
1006  12/17/2022                La Derniere Chance    Moncton, NB               /results/la-derniere-chance/9138/
1007  12/17/2022  Bolton Pole Vault Indoor Meet #1     Bolton, ON  /results/bolton-pole-vault-indoor-meet-1/9140/
1008  12/10/2022           Larmer Friendship Games     Regina, SK          /results/larmer-friendship-games/9118/
1009  12/10/2022                        CSS Opener     Duluth, MN                       /results/css-opener/9136/
```

### `tnf_universities`

Fetches the list of universities that have track and field teams.

#### Parameters:
- None

#### Returns:
- `pd.DataFrame`: A DataFrame containing the list of universities with track and field teams. The columns of the returned DataFrame are: University, Conference, Link, Team Version, and Athlete Version.

#### Example:
```python
from usportspy import tnf_universities

# Get the list of universities
universities = tnf_universities()
print(universities.head())
```
Expected output:
```
              University                    Conference                                               Link Team Version Athlete Version
0       Brock University  Ontario University Athletics  https://www.trackie.com/usports/tnf/universiti...          NaN            BROC
1    Lakehead University  Ontario University Athletics  https://www.trackie.com/usports/tnf/universiti...          NaN            LAKE
2  Laurentian University  Ontario University Athletics  https://www.trackie.com/usports/tnf/universiti...          NaN            LAUR
3    McMaster University  Ontario University Athletics  https://www.trackie.com/usports/tnf/universiti...          NaN            MCMA
4   Nipissing University  Ontario University Athletics  https://www.trackie.com/usports/tnf/universiti...          NaN             NaN
```
