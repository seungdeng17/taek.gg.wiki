- 도메인 루트
```
https://kr.api.riotgames.com
```

<br>

- [GET] 소환사 정보
```
/lol/summoner/v4/summoners/by-name/{summonerName}
```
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
id: (encryptedSummonerId)
```

<br>

- [GET] 랭크 정보
```
/lol/league/v4/entries/by-summoner/{encryptedSummonerId}
```
```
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

<br>