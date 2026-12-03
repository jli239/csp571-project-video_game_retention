# From Peak Popularity to Sustained Engagement: A Predictive Analysis of Steam Games 

## Objective of this project
This project investigates how game characteristics and player engagement patterns can help explain and predict sustained player engagement on Steam

We introduce "Matured Player Ratio", defined as a game's averaged observed palyer count devided by all time peak of the game. This feature will represent how well a game maintained players.

By integrating game metadata and historical player counts, we try using regressions and tree models to predict player engagement.

## data/ (Datasets):
- /data/raw/: initial datasets
    - [tamber_steam-video-games](https://www.kaggle.com/datasets/tamber/steam-video-games) -- included in repo
        - ended up not using due to it not fitting in with the rest of what we used
    - [rabieelkharoua_gaming-behavior](https://www.kaggle.com/datasets/rabieelkharoua/predict-online-gaming-behavior-dataset) -- included in repo 
       - ended up not using as we double checked and realize it was all synthetically-generated data
    - [fronkongames_steam-games-dataset](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset) -- **NOT INCLUDED in repo due to file size**; need to download manually; metadata of the game
    - [steam_idx](https://steamidx.com/api-docs) -- used API to collect data; added to a database with sqlite; History of player count and metadata of the game
- /data/semi_processed: initial cleaning of datasets
- /data/processed: more finalized version of the cleaning; ready-to-use data

The final dataset consists of 807 games, using player activity observed between October 1 and November 20, 2026, with a minimum observation coverage of 90%.

## notebooks/:
- notebooks/history -- predicting "future" 7 days avg players using historical data based off "past" 30 days via sliding windows of averages
- notebooks/with categorical -- predicting "future" 7 days avg players using historical data based off "past" 30 days, as well as categorical values and other statistics
- notebooks/ -- with past avg player count, divide it by all-time peak to see how "alive/dead" the game/community still is. tried to predict that ratio on test set.

## scripts/ (Quick Initial Data Processing and Analyzing)
Run from csp571-project-video_game_retention/
- `python -m scripts.process.process_tamber`
- `python -m scripts.process.process_rabieelkharoua`
- `python -m scripts.process.process_fronkongames` (to open up a smaller sample file for easier viewing, `python -m scripts.process.process_fronkongames --sample`)
- `python -m scripts.process.process_steamidx` <-- converts db and tables within into separate csv files
- `python -m scripts.process.build_matured_player_base`

- `python -m scripts.analyze.analyze_fronkongames`
- `python -m scripts.analyze.analyze_steamidx_games`
- `python -m scripts.analyze.analyze_steamidx_player_history`

## API Fetching and Database Storing (steam_idx)
- .py files from src/
- collection_steamidx.py from scripts/
