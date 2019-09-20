`user/status` View information about yourself 
- Payload required: Which user is issuing the command
- Succesful return: 
- Unsuccsessful return: 

`user/track` Toggle tracking the time you spend working
- Payload required: Which user is issuing the command
- Succesful return: "Success. Time tracking is now active/inactive."
- Unsuccsessful return: "Error has occurred, Something went wrong. Please panic..."

`user/join/project` Join a project
- Payload required: Which user is issuing the command + The project the user wants to join
- Succesful return: 
- Unsuccsessful return: 

`user/join/team` Join a team
- Payload required: Which user is issuing the command + The team the user wants to join
- Succesful return: "Project successfully joined."
- Unsuccsessful return: "Error has occurred. The specified project does not exist."

`team/display` View all teams
- Payload required:
- Succesful return: 
- Unsuccsessful return: 

`project/display` View your projects
- Payload required: Which user is issuing the command
- Succesful return: 
- Unsuccsessful return: 

`manager/status` View the status of all users
- Payload required: 
- Succesful return: 
- Unsuccsessful return: 

`manager/move` Move user to a new team
- Payload required: Which user is issuing the command + Which team the user is to join
- Succesful return: "User Moved to a new team successfully"
- Unsuccsessful return: "Error has occurred, Something went wrong."

`team/create` Create a team
- Payload required: The name of the new team
- Succesful return: "Team created successfully"
- Unsuccsessful return: "Error has occurred, Something went wrong"

`team/update` Update the name of a team
- Payload required: The name of the team to be changed + the desired new name
- Succesful return: "Team name successfully updated"
- Unsuccsessful return: "Error has occurred, The specified team does not exist or something went wrong"

`team/delete` Delete a team
- Payload required: The name of the team to be deleted
- Succesful return: "Team successfully deleted"
- Unsuccsessful return: "Error has occurred, The specified team does not exist"

`project/create` Create a project
- Payload required: The name of the new project
- Succesful return: "Project created successfully"
- Unsuccsessful return: "Error has occurred, Something went wrong"

`project/update` Update the name of a project
- Payload required: The name of the project to be changed + the desired new name
- Succesful return: "Project name successfully updated"
- Unsuccsessful return: "Error has occurred, The specified project does not exist or something went wrong"

`project/delete` Delete a project
- Payload required: The name of the project to be deleted
- Succesful return: "Project successfully deleted"
- Unsuccsessful return: "Error has occurred, The specified project does not exist"