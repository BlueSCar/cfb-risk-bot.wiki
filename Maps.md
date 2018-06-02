## Heat Map
To create a heat map, issue the `[[heatmap, <team>(, <turn)]]` command.  If no turn is provided, the command will default to the most recent turn.  The resulting heat map will show where a team placed its weighted star power that turn in all territories relative to one another.

## Odds Map
To create an odds map, issue the `[[oddsmap, <team>(, <turn)]]` command.  If no turn is provided, the command will default to the most recent turn.  The resulting output will be a heat map detailing that teams odds of winning each territory it attacked that turn.

## Cumulative Heat Map
To create a cumulative heat map, issue the `[[heatmap_cum, <team>]]` command. The resulting heat map will show a raw cumulative total of where a team placed its weighted star power in all territories throughout the course of the whole game.

## Normalized Heat Map
To create a normalized heat map, issue the `[[heatmap_norm, <team>]]` command. The resulting heat map will show a where a team placed its own proportional weighted star power in all territories throughout the course of the whole game with each turn normalized to have equal weighting.

## Normalized Heat Map
To create a relative heat map, issue the `[[heatmap_rel, <team>]]` command. The resulting heat map will show a where a team placed its own weighted star power in all territories throughout the course of the whole game with each turn normalized to have equal weighting.  This differs from the normalized heat map in that this heat map shows the teams star power in proportion to the total star power played by all teams each turn whereas the former only takes into account a team's own star power for each turn.

## Battle Map
To create a battle heat map, issue the `[[battlemap(, <turn)]]` command.  If no turn is provided, the command will default to the most recent turn.  The resulting heat map will show where all star power was placed that turn by all teams in all territories relative to one another.

## Cumulative Battle Map
To create a cumulative battle heat map, issue the `[[battlemap_cum]]` command.  The resulting heat map will show where all star power has been placed in the course of the whole game by all teams in all territories relative to one another.