On this page, information related to the backend side of the program will be displayed. The payload described further down on the page might look something like the following: 

```javascript
{
    "token": "ATokenDecidedOnInEnv",
    "user_id": "AUniqueId",
    "user_name": "test.testsson",
    "text": ""
}
```



Where the `text` is the most significant for the program as that is what contains the argument necessary to run the commands. For example, when running the `team/create` command, `text` is what contains the name for the new team.

`help` Lists all available help or specific help within a category
- No payload required
- Succesful return: The 5 categories of help the user can choose from
- No unsuccessful return

`help [Category]` Lists the commands for a specific category
- Payload required: Which category of help the user wants
- Succesful return: All commands within the selected category
- Unsuccessful return: "Error: help category '" + help + "' doesn't exist"

`user/status` View information about yourself 
- Payload required: Which user is issuing the command
- Succesful return: 
- Unsuccessful return: 

`user/track` Toggle tracking the time you spend working
- Payload required: Which user is issuing the command
- Succesful return: "Success. Time tracking is now active/inactive."
- Unsuccessful return: "Error has occurred, Something went wrong. Please panic..."

`user/join/project` Join a project
- Payload required: Which user is issuing the command + The project the user wants to join
- Succesful return: "Project successfully joined."
- Unsuccessful return: "Error has occurred. The specified project does not exist."

`user/join/team` Join a team
- Payload required: Which user is issuing the command + The team the user wants to join
- Succesful return: "Project successfully joined."
- Unsuccessful return: "Error has occurred. The specified project does not exist."

`team/display` View all teams
- Payload required: None
- return: "These are the currently existing teams (list of teams)"

`project/display` View your projects
- Payload required: Which user is issuing the command
- Succesful return: 
- Unsuccessful return: 

`manager/status` View the status of all users
- Optional payload: Which user to view the status of 
- Succesful return: 
- Unsuccessful return: 

`manager/move` Move user to a new team
- Payload required: Which user is issuing the command + Which team the user is to join
- Succesful return: "User Moved to a new team successfully"
- Unsuccessful return: "Error has occurred, Something went wrong."

`team/create` Create a team
- Payload required: The name of the new team
- Succesful return: "Team created successfully"
- Unsuccessful return: "Error has occurred, Something went wrong"

`team/update` Update the name of a team
- Payload required: The name of the team to be changed + the desired new name
- Succesful return: "Team name successfully updated"
- Unsuccsessful return: "Error has occurred, The specified team does not exist or something went wrong"

`team/delete` Delete a team
- Payload required: The name of the team to be deleted
- Succesful return: "Team successfully deleted"
- Unsuccessful return: "Error has occurred, The specified team does not exist"

`project/create` Create a project
- Payload required: The name of the new project
- Succesful return: "Project created successfully"
- Unsuccessful return: "Error has occurred, Something went wrong"

`project/update` Update the name of a project
- Payload required: The name of the project to be changed + the desired new name
- Succesful return: "Project name successfully updated"
- Unsuccessful return: "Error has occurred, The specified project does not exist or something went wrong"

`project/delete` Delete a project
- Payload required: The name of the project to be deleted
- Succesful return: "Project successfully deleted"
- Unsuccessful return: "Error has occurred, The specified project does not exist"

`debug` Should return a json of the payload