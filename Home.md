# MLBStatsAPI.jl

[MLB Stats API](https://statsapi.mlb.com/) client for Julia.

|Last Update Date|Version|
|:--:|:--:|
|2020-09-22|0.0.3|

## Table of Contents

- Getting Started
- Functions
- Copyright Notes

## Getting Started

### Installation

```bash
$ julia -e 'using Pkg; Pkg.add("MLBStatsAPI");'
```

### Sample Code

```julia
# params
params = Dict("gamePk" => 566279)
gameinfo = game(params)
```

It returns MLB game information as Julia `Dict` object. 

```
Dict{String,Any} with 6 entries:
  "gamePk"    => 566279
  "gameData"  => Dict{String,Any}("game"=>Dict{String,Any}("pk"=>566279,"gameda…
  "copyright" => "Copyright 2020 MLB Advanced Media, L.P.  Use of any content o…
  "link"      => "/api/v1.1/game/566279/feed/live"
  "metaData"  => Dict{String,Any}("wait"=>10,"timeStamp"=>"20190402_051520","lo…
  "liveData"  => Dict{String,Any}("decisions"=>Dict{String,Any}("winner"=>Dict{…
```

## Functions

All of functions return data as Julia `Dict` object.

- [meta](meta)
  - Meta information of MLB Stats API's endpoint.
- [game](game)
  - Game information of specific game.
- [schedulemlb](schedule)
  - Game schedule of specific date(s).
- [attendance](attendane)
  - Attendance data of specific team or league.
- [draft](draft)
  - Draft result by year.
- [people](people)
  - Player information.
- [standings](standings)
  - Standings data.
- [teams](teams)
  - Team information.