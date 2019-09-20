`user/status` View information about yourself 
- Payload required: Which user is issuing the command
- Succesfull return: 
- Unsuccsessfull return: 

`user/track` Toggle tracking the time you spend working
- Payload required: Which user is issuing the command
- Succesfull return: 
- Unsuccsessfull return: 

`user/join/project` Join a project
- Payload required: Which user is issuing the command + The project the user wants to join
- Succesfull return: 
- Unsuccsessfull return: 

`user/join/team` Join a team
- Payload required: Which user is issuing the command + The team the user wants to join
- return: 
- Succesfull return: 
- Unsuccsessfull return: 

`team/display` View all teams
- Succesfull return: 
- Unsuccsessfull return: 

`project/display` View your projects
- Succesfull return: 
- Unsuccsessfull return: 

`manager/status` View the status of all users
- Succesfull return: 
- Unsuccsessfull return: 

`manager/move` Move user to a new team
- Succesfull return: 
- Unsuccsessfull return: 

`team/create` Create a team
- Succesfull return: 
- Unsuccsessfull return: 

`team/update` Update the name of a team
- Succesfull return: 
- Unsuccsessfull return: 

`team/delete` Delete a team
- Succesfull return: 
- Unsuccsessfull return: 

`project/create` Create a project
- Succesfull return: "Project created successfully"
- Unsuccsessfull return: "Error has occurred, Something went wrong"

`project/update` Update the name of a project
- Succesfull return: "Project name successfully updated"
- Unsuccsessfull return: "Error has occurred, The specified project does not exist or something went wrong"

`project/delete` Delete a project
- Succesfull return: 
- Unsuccsessfull return: 