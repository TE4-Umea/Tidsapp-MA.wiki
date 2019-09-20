`user/status` View information about yourself 
- Payload required: Which user is issuing the command
- Succesful return: 
- Unsuccsessful return: 

`user/track` Toggle tracking the time you spend working
- Payload required: Which user is issuing the command
- Succesful return: 
- Unsuccsessful return: 

`user/join/project` Join a project
- Payload required: Which user is issuing the command + The project the user wants to join
- Succesful return: 
- Unsuccsessful return: 

`user/join/team` Join a team
- Payload required: Which user is issuing the command + The team the user wants to join
- Succesful return: 
- Unsuccsessful return: 

`team/display` View all teams
- Succesful return: 
- Unsuccsessful return: 

`project/display` View your projects
- Succesful return: 
- Unsuccsessful return: 

`manager/status` View the status of all users
- Succesful return: 
- Unsuccsessful return: 

`manager/move` Move user to a new team
- Succesful return: 
- Unsuccsessful return: 

`team/create` Create a team
- Succesful return: 
- Unsuccsessful return: 

`team/update` Update the name of a team
- Succesful return: 
- Unsuccsessful return: 

`team/delete` Delete a team
- Succesful return: 
- Unsuccsessful return: 

`project/create` Create a project
- Succesful return: "Project created successfully"
- Unsuccsessful return: "Error has occurred, Something went wrong"

`project/update` Update the name of a project
- Succesful return: "Project name successfully updated"
- Unsuccsessful return: "Error has occurred, The specified project does not exist or something went wrong"

`project/delete` Delete a project
- Succesful return: "Project successfully deleted"
- Unsuccsessful return: "Error has occurred, The specified project does not exist"