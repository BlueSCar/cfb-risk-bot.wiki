# About cfb-risk-bot
This is a Discord bot for use in planning strategy and managing groups for CFB Risk.

## Issuing Commands
All commands are enclosed in double brackets with the first parameter being the name of the command itself and subsequent parameters any input to issue to the command: `[[commandName, param1, param2]]`. Not all commands have parameters and sometimes parameters are optional.  Everything inside the brackets are treated as case-insensitive and the spacing between parameters is ignored as everything inside the brackets is expected to be comma-delimited.

## Notation used in this guide
Parameter descriptions will be enclosed in angled-brackets `<>` and optional parameters will be enclosed in parentheses ().  For example, in `[[command, <team>]]`, _command_ refers to the name of the command and _`<team>`_ implies that a team name is required to be specified.  In the example command `[[command(, <turn>)]]`, at optional parameter of _turn_ can be issued.  If no turn value is provided, most commands default to the most recent turn in which data is available.
