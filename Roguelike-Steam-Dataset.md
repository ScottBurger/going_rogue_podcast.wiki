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

# Column Info
* Appid - Steam-based unique identifier for a given game
* Name - App's name
* Release date - Release date set by the Steam API. This can be changed by the developer later on, but this is when it was actually published to Steam at the time.
* Positive reviews
* Negative reviews
* tag_dict - Python dictionary of the tag data for the game along with the number of votes for that tag
* Total reviews
* score_percent - Positive reviews / Total reviews
* rogue_tag_votes - How many total tag values there are for this game that are like "Roguelike", "Roguelite", "Action Roguelike", "Roguevania", "Roguelike Deckbuilder", "Traditional Roguelike" 
* total_tag_votes
* rogue_score - rogue_tag_votes divided by the total tags applied
* leading_rogue_tag - True if one of the first 5 tags for the game are one of the roguey tags in our dataset, otherwise False. These would typically include the tags you see on the store page without clicking into the rest of them. "Does the game brand itself as a rogue-type game?"
* review_rank - 