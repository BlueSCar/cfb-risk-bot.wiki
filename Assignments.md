## Creating an assignment
Assignments can be created by issuing the `[[create_assignment, <name>, <weight>]]` command.  The _name_ parameter must begin with either "Attack" or "Defend" and end with the name of a territory.  To see supported territory names, please see the the `[[teams]]` or `[[territories]]` commands.  The specified _weight_ command is a ratio relative to the combined weight of all assignments.  For example, if an assignment has a weighting of 2 against a combined weight of 4 for all assignments in total, that assignment will be allocated 2/4 = 50% of resources.  This would be identical to giving an assignment a weight of 50 against a combined weighting of 100.

## Getting active assignments
You can get a list of assignments created that day by issuing the `[[get_assignments]]` command.  This will provide a list of assignments, their weightings, and their id numbers.  Assignment id numbers are required to perform some operations.

## Renaming an assignment
Should you need to rename an assignment, you can use the `[[rename_assignment, <id>, <newName>]]` command.  The _id_ parameter refers to the _id_ for the assignment provided by the `[[get_assignments]]` command.

## Updating an assignment's weighting
Should you need to update the weighting of an assignment, you can use the `[[update_assignment, <id>, <newWeight>]]` command.  The _id_ parameter refers to the _id_ for the assignment provided by the `[[get_assignments]]` command.  Please note that updating weights will not affect assignments that have already been issued and tallied.  As an example, say you have two assignments, Assignment1 and Assignment2, both weighted at 1.  This means that each assignment will be given out at an equal ratio.  Let's say you update Assignment1 to give it a weight of 2.  In this scenario, Assignment1 will be assigned to each new user until the ratio between the two assignments is 2:1.  The converse is also true.  Lowering an assignments weighting will cause it not to be assigned again until the ratios are in balance.  Likewise, newly created assignments will be handed out until ratios are in balance.

## Seeing the current tally of assignments
The `[[assignments]]` command can be used to check the state of all assignments.  This includes the weighting of each assignment, the total number of players that have been given each assignment as well as their sum in weighted stars, and star breakdowns for each assignment.  Opponent players and weighted stars reflect yesterday's results and should be taken with a grain of salt.  Likewise, the odds column calculates current tallies against opponent activity in that territory for the previous day.  As such, the odds should be used as a guide but by no means taken as gospel.

## Sending reminders to users
Issuing the `[[send_reminders]]` command will send a reddit PM to all users who opted into reminders the previous day directing them to your assignment website and reminding them to put in a turn.