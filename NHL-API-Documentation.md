# NHL API Documentation
Reference: https://gitlab.com/dword4/nhlapi/-/blob/master/stats-api.md
- Get Carolina Schedule:
https://statsapi.web.nhl.com/api/v1/schedule?teamId=12&season=20202021
- Get Carolina Roster:
https://statsapi.web.nhl.com/api/v1/teams/12?expand=team.roster
- Get Carolina Stats:
https://statsapi.web.nhl.com/api/v1/teams/12/stats
- Get Individual Player Info:
http://statsapi.web.nhl.com/api/v1/people/<PLAYER_ID>
- Get Individual Player Stats:
http://statsapi.web.nhl.com/api/v1/people/<PLAYER_ID>/stats?stats=statsSingleSeason&season=20192020
- Get Game Stats (Detailed):
https://statsapi.web.nhl.com/api/v1/game/<GAME_ID>/feed/live
- Get Game Stats (Box Score):
https://statsapi.web.nhl.com/api/v1/game/<GAME_ID>/boxscore