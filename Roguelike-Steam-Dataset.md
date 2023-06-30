This page describes the dataset that we use to power the [GROGPOD Roguelike Podcast](https://grogpod.zone/).

# Data pull archive
* 2023-06-05
* [2022-03-27](https://docs.google.com/spreadsheets/d/1EoS-FdPiDrcmqBZNrJfC-fhk9vwBx0wfSha6VWqJSyo/edit#gid=1361243452)
* [2022-12-18](https://docs.google.com/spreadsheets/d/1VcSLsMJ2gneHKwbW-rZCMxZ-G43azwkxxM65Cr_z5_4/edit#gid=1340444780)


# General data workflow
* Get list of Rogue-like, Rogue-lite, Action Roguelike, Traditional Roguelike, Roguevania, Roguelike Deckbuilder games from SteamDB
* Pull tag, review, app details data from Steam
* Apply various scoring techniques to the games
* Games that pass all the scoring techniques get their playtime data scraped from Steam (~200ish)
* Data pushed to CSV

