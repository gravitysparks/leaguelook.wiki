On application start-up the following form will be displayed.
![](http://i.imgur.com/ekyYyw7.jpg)
The next step would be for the user to select the region via the spinner and enter a summoner name of which is currently in a game.

The application will then 

return the current participants via the api Current-Game-V1.0
Cycle through the current participants and fetch the data for the last 10 games(game-v1.3)

the application will use a combination of the data to display the following
summoner name
Team(via colour)
Average Kills for the last 10 games
Average Deaths for the last 10 games
Average Assists for the last 10 games
Average KDA based on the average assists, kills and deaths
The last date which the summoner has played
The average number of wards the summoner placed for the last 10 games
The players current rank

The application filters the data which is used for calculation (such as removing aram and bot games) to provide a more accurate display of information. 



![](https://i.imgur.com/V32bvO0.jpg)