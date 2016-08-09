###Scheduled Intervals
#### Non-GPX
If `UseGPXPathing` is set to `false`,
Sniping will execute every Pokestop.

#### GPX
If `UseGPXPathing` is set to `true` and `GPXFile` is found,
Sniping will execute every second or based on the value in milliseconds for `MinDelayBetweenSnipes` (whichever is higher).

### Description
With this setup, Necrobot will rely on a seperate location feeder service instead of the config. This service will run on the same machine as Necrobot to supply dynamic Pokemon locations from the Discord server channels for sniping.

###Configuration

####PokeFeeder Setup
1. Download the [newest PokeFeeder release](https://github.com/5andr0/PogoLocationFeeder/releases)
2. Unzip the PokeFeeder release
3. Execute `PogoLocationFeeder.exe`

### Necrobot Setup

1. Open Necrobot's Config.json
2. Make sure your values are set like below:

    ```JSON
  "SnipeAtPokestops": true,
  "SnipeIgnoreUnknownIv": false,
  "SnipeLocationServer": "localhost",
  "SnipeLocationServerPort": 16969,
  "UseSnipeLocationServer": true,
  "GetSniperInfoFromPokezz": false,
  "GetOnlyVerifiedSniperInfoFromPokezz": false,
  "GetSniperInfoFromPokeSnipers": false,
```
3. Run Necrobot
4. Pogofeeder should give you a new notification about a connection.
5. If you start getting notifications about Pokemon in PogoFeeder, you set it up correctly. You should see Necrobot attempt to catch some of the Pokemon, but it will not catch them all depending on how quick Pogofeeder finds the coordinates.