## 도메인 루트
```
https://kr.api.riotgames.com
```

<br>

### [GET] 소환사 정보
```
/lol/summoner/v4/summoners/by-name/{summonerName}
```

<details>
<summary>response</summary>

```json
{
  "id": "UV-e51OskBbXtC3bUdeQRSvRvz87bEYF7u8GJgQ5d3TmZjk",
  "accountId": "zPin5pSgKbCUPFhB3k8WfD_0CEdY5maWRvVUrmr3KeBqIOmddK1-IkR2",
  "puuid": "F7Kn-ilFWqqDPUpC5ZGLImR_setQW3w7hJzgEHeNPvE41F4_lTp6scm-BGm88IVmoyRARhGRlCaN5g",
  "name": "이걸 또 만드네",
  "profileIconId": 904,
  "revisionDate": 1591418657,
  "summonerLevel": 24
}
```
```
id: {encryptedSummonerId}
accountId: {encryptedAccountId}
```

</details>

<br>

### [GET] 랭크 정보
```
/lol/league/v4/entries/by-summoner/{encryptedSummonerId}
```

<details>
<summary>response</summary>

```json
[
    {
        "leagueId": "3189729d-e1e8-478f-9c63-24d8e333d6c5",
        "queueType": "RANKED_SOLO_5x5",
        "tier": "SILVER",
        "rank": "III",
        "summonerId": "G8VBjI8eDJ4Mv4qwZZpMG6j6XuzA7YuP0_XJMUp769uMJv0",
        "summonerName": "점심뭐먹을까",
        "leaguePoints": 5,
        "wins": 194,
        "losses": 214,
        "veteran": false,
        "inactive": false,
        "freshBlood": false,
        "hotStreak": false
    },
    {
        "leagueId": "e47ee776-464d-47cc-a8ab-0f6f75550bb6",
        "queueType": "RANKED_FLEX_SR",
        "tier": "SILVER",
        "rank": "IV",
        "summonerId": "G8VBjI8eDJ4Mv4qwZZpMG6j6XuzA7YuP0_XJMUp769uMJv0",
        "summonerName": "점심뭐먹을까",
        "leaguePoints": 90,
        "wins": 37,
        "losses": 30,
        "veteran": false,
        "inactive": false,
        "freshBlood": false,
        "hotStreak": false
    }
]
```

</details>

<br>

### [GET] 게임 기록
```
/lol/match/v4/matchlists/by-account/{encryptedAccountId}
```

<details>
<summary>response</summary>

```json
{
    "matches": [
        {
            "platformId": "KR",
            "gameId": 4459703212,
            "champion": 238,
            "queue": 430,
            "season": 13,
            "timestamp": 1592655757540,
            "role": "SOLO",
            "lane": "MID"
        },
        {
            "platformId": "KR",
            "gameId": 4459677091,
            "champion": 238,
            "queue": 430,
            "season": 13,
            "timestamp": 1592654397431,
            "role": "DUO_SUPPORT",
            "lane": "NONE"
        }
    ],
    "startIndex": 0,
    "endIndex": 100,
    "totalGames": 126
}
```

</details>

<br>

### [GET] 게임 정보
```
/lol/match/v4/matches/{matchId}
```

<details>
<summary>response</summary>

```json
{
    "gameId": 4459703212,
    "platformId": "KR",
    "gameCreation": 1592655757540,
    "gameDuration": 1690,
    "queueId": 430,
    "mapId": 11,
    "seasonId": 13,
    "gameVersion": "10.12.325.6222",
    "gameMode": "CLASSIC",
    "gameType": "MATCHED_GAME",
    "teams": [
        {
            "teamId": 100,
            "win": "Fail",
            "firstBlood": false,
            "firstTower": true,
            "firstInhibitor": false,
            "firstBaron": false,
            "firstDragon": false,
            "firstRiftHerald": false,
            "towerKills": 3,
            "inhibitorKills": 0,
            "baronKills": 0,
            "dragonKills": 0,
            "vilemawKills": 0,
            "riftHeraldKills": 0,
            "dominionVictoryScore": 0,
            "bans": []
        },
        {
            "teamId": 200,
            "win": "Win",
            "firstBlood": true,
            "firstTower": false,
            "firstInhibitor": true,
            "firstBaron": true,
            "firstDragon": true,
            "firstRiftHerald": true,
            "towerKills": 9,
            "inhibitorKills": 1,
            "baronKills": 1,
            "dragonKills": 3,
            "vilemawKills": 0,
            "riftHeraldKills": 1,
            "dominionVictoryScore": 0,
            "bans": []
        }
    ],
    "participants": [
        {
            "participantId": 1,
            "teamId": 100,
            "championId": 59,
            "spell1Id": 14,
            "spell2Id": 4,
            "stats": {
                "participantId": 1,
                "win": false,
                "item0": 3147,
                "item1": 3142,
                "item2": 3074,
                "item3": 3814,
                "item4": 1028,
                "item5": 3111,
                "item6": 3364,
                "kills": 12,
                "deaths": 6,
                "assists": 0,
                "largestKillingSpree": 5,
                "largestMultiKill": 2,
                "killingSprees": 3,
                "longestTimeSpentLiving": 930,
                "doubleKills": 1,
                "tripleKills": 0,
                "quadraKills": 0,
                "pentaKills": 0,
                "unrealKills": 0,
                "totalDamageDealt": 126375,
                "magicDamageDealt": 6506,
                "physicalDamageDealt": 109648,
                "trueDamageDealt": 10221,
                "largestCriticalStrike": 0,
                "totalDamageDealtToChampions": 23520,
                "magicDamageDealtToChampions": 1576,
                "physicalDamageDealtToChampions": 21230,
                "trueDamageDealtToChampions": 714,
                "totalHeal": 935,
                "totalUnitsHealed": 1,
                "damageSelfMitigated": 16384,
                "damageDealtToObjectives": 5123,
                "damageDealtToTurrets": 4574,
                "visionScore": 18,
                "timeCCingOthers": 12,
                "totalDamageTaken": 21815,
                "magicalDamageTaken": 3185,
                "physicalDamageTaken": 17531,
                "trueDamageTaken": 1098,
                "goldEarned": 14244,
                "goldSpent": 13925,
                "turretKills": 2,
                "inhibitorKills": 0,
                "totalMinionsKilled": 166,
                "neutralMinionsKilled": 12,
                "neutralMinionsKilledTeamJungle": 4,
                "neutralMinionsKilledEnemyJungle": 0,
                "totalTimeCrowdControlDealt": 140,
                "champLevel": 15,
                "visionWardsBoughtInGame": 1,
                "sightWardsBoughtInGame": 0,
                "wardsPlaced": 7,
                "wardsKilled": 3,
                "firstBloodKill": false,
                "firstBloodAssist": false,
                "firstTowerKill": true,
                "firstTowerAssist": false,
                "firstInhibitorKill": false,
                "firstInhibitorAssist": false,
                "combatPlayerScore": 0,
                "objectivePlayerScore": 0,
                "totalPlayerScore": 0,
                "totalScoreRank": 0,
                "playerScore0": 0,
                "playerScore1": 0,
                "playerScore2": 0,
                "playerScore3": 0,
                "playerScore4": 0,
                "playerScore5": 0,
                "playerScore6": 0,
                "playerScore7": 0,
                "playerScore8": 0,
                "playerScore9": 0,
                "perk0": 8112,
                "perk0Var1": 1947,
                "perk0Var2": 0,
                "perk0Var3": 0,
                "perk1": 8143,
                "perk1Var1": 715,
                "perk1Var2": 0,
                "perk1Var3": 0,
                "perk2": 8138,
                "perk2Var1": 18,
                "perk2Var2": 0,
                "perk2Var3": 0,
                "perk3": 8106,
                "perk3Var1": 4,
                "perk3Var2": 0,
                "perk3Var3": 0,
                "perk4": 9111,
                "perk4Var1": 716,
                "perk4Var2": 240,
                "perk4Var3": 0,
                "perk5": 8014,
                "perk5Var1": 547,
                "perk5Var2": 0,
                "perk5Var3": 0,
                "perkPrimaryStyle": 8100,
                "perkSubStyle": 8000,
                "statPerk0": 5008,
                "statPerk1": 5008,
                "statPerk2": 5002
            },
            "timeline": {
                "participantId": 1,
                "creepsPerMinDeltas": {
                    "10-20": 6.6,
                    "0-10": 7.2
                },
                "xpPerMinDeltas": {
                    "10-20": 591.2,
                    "0-10": 462.6
                },
                "goldPerMinDeltas": {
                    "10-20": 565.1,
                    "0-10": 330.6
                },
                "csDiffPerMinDeltas": {
                    "10-20": 4.440892098500626e-16,
                    "0-10": 0.30000000000000027
                },
                "xpDiffPerMinDeltas": {
                    "10-20": 50.400000000000034,
                    "0-10": 2.9000000000000057
                },
                "damageTakenPerMinDeltas": {
                    "10-20": 774.8,
                    "0-10": 191.89999999999998
                },
                "damageTakenDiffPerMinDeltas": {
                    "10-20": 121.09999999999997,
                    "0-10": -254.49999999999997
                },
                "role": "SOLO",
                "lane": "MIDDLE"
            }
        },
    ],
    "participantIdentities": [
         {
            "participantId": 7,
            "player": {
                "platformId": "KR",
                "accountId": "zPin5pSgKbCUPFhB3k8WfD_0CEdY5maWRvVUrmr3KeBqIOmddK1-IkR2",
                "summonerName": "이걸 또 만드네",
                "summonerId": "UV-e51OskBbXtC3bUdeQRSvRvz87bEYF7u8GJgQ5d3TmZjk",
                "currentPlatformId": "KR",
                "currentAccountId": "zPin5pSgKbCUPFhB3k8WfD_0CEdY5maWRvVUrmr3KeBqIOmddK1-IkR2",
                "matchHistoryUri": "/v1/stats/player_history/KR/2400225983982976",
                "profileIcon": 904
            }
        },
    ]
}
```

</details>

<br>
