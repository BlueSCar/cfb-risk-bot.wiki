
        calculateProbabilityChart,
        calculateAverageProbabilityChart,
        getBotUsers,

## School list
The `[[teams]]` and `[[territories]]` commands are identical and will each bring up the list of teams/territories supported by other commands.

## Power
The `[[power(, <turn>)]]` command displays a ranking of teams according the weighted star power for the specified turn.  If no turn is specified, the command defaults to the most recent turn for which data is available.

## Territory
The `[[territory, <territory>(, <turn>]]` command shows territory specifics for the specified turn, including splits for all teams that attack that territory.  If no turn is specified, the command defaults to the most recent turn for which data is available.

## User history
The `[[user, <username>]]` command shows turn history for the specified user, including star ranking, multiplier, team, and move.

## Team territory splits
The `[[team_ter, <team>(, <turn>)]]` command displays territory splits for the specified team for the specified turn.  If no turn is specified, the command defaults to the most recent turn for which data is available.

## Team opponent splits
The `[[team_opp, <team>(, <turn>)]]` command displays opponent splits for the specified team for the specified turn.  If no turn is specified, the command defaults to the most recent turn for which data is available.

## Team odds
The `[[team_prob, <team>(, <turn>)]]` command displays territory splits for the specified team for the specified turn with a focus on the team's chances of winning each territory that turn.  If no turn is specified, the command defaults to the most recent turn for which data is available.

## Alliance stats
The `[[allies, <team1>(, <team2>, <team3>, ...)]]` command displays alliance statistics for the list of teams specified.

## Team trends
The `[[players, <team>]]` command shows a player history for the specified team, broken down by turn.

## Team MVPs
The `[[mvps, <team>(, <turn>)]]` command displays a list of MVPs for the specified team on the specified turn.  If no turn is specified, the command defaults to the most recent turn for which data is available.

## Bots _deprecated_
The `[[bots, <team>]]` command shows the list of users flagged as bots on the specified team along with the last turn each player played.  This command has been deprecated now that the game creators are no longer publicly releasing turn multipliers.

## Probability chart
The `[[prob_chart, <territory>, <turn>, <team>]]` generates a probability chart displaying which the specified team's odds of winning the specified territory on the specified turn would've been based on various weighted star values.

## Average probability chart
The `[[prob_chart_avg, <territory>, <turn>, <team>]]` generates a probability chart displaying which the specified team's odds of winning the specified territory for the average turn would be based on various weighted star values.