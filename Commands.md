There are several commands that users can utilize. All of them, along with descriptions of their functions, will be listed below.

## Help

`/ma-help` "Lists all available help" - This command lists 5 categories of help which the user is meant to choose from in the help_specific command.

`/ma-help-specific [category]` "Lists the commands for a specific category" - Allows the user to choose a specific category in which they need help and lists all commands from that category.

## Users

`/ma-status` "View information about yourself" - This command shows the user whether they've toggled their time tracking, how many hours they've put in both today and during the week, the project that's currently selected and the team the user is a part of.

`/ma-track` "Toggle tracking the time you spend working" - This command toggles the main function of the application, time tracking. 

`/ma-project-join [name of project]` "Join a project" - This command allows you to join a project of your choosing.

`/ma-team-join [name of team]` "Join a team" - This command allows you to join a team of your choosing.

`/ma-teams` "View all teams" - This command shows all teams. 

`/ma-projects` "View your projects" - This command shows all your projects.

## Managers

`/ma-m-status` "View the status of all users" - Note the m before status in this command. It is to signify that this command is meant for managers. This command shows all users and their status. That means their time tracked this day and week, along with the project they're currently working on.

`/ma-m-move [name of user] [name of new team]` "Move user to a new team" - Similarly to the previous command, this is meant for managers. It allows for the movement of a user from one team to another.

## Configuration

`/ma-team-create [name of team]` "Create a team" - This command allows for the creation of a new team.

`/ma-team-update [name of team] [new name]` "Update the name of a team" - This command allows updating the name of a team.

`/ma-team-delete [name of team]` "Delete a team" - This command allows for the deletion of a team.

`/ma-project-create [name of project]` "Create a project" - This command allows for the creation of a new project.

`/ma-project-update [name of project] [new name]` "Update the name of a project" - This command allows updating the name of a project.

`/ma-project-delete [name of project]` "Delete a project" - This command allows for the deletion of a project.

## Debug

`/ma-debug`Should return a json of the payload