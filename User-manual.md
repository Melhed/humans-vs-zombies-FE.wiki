# Administrator

If a user is administrator is determined whether the user has a _hvz-admin_ role in **Keycloak**, something that only can be set in the keycloak admin console.
## Create a new game

Admin can create a new game. Hovering on the _Admin Controls_ panel and clicking the button _create game_,
a modal is shown as in the picture below:

![CreateGameView](https://user-images.githubusercontent.com/44838067/228838607-0f8da5b8-10f1-455f-bfc3-8577e999c3d0.PNG)

In this modal it is possible to fill the fields and create new game in the database with the new information by clicking the modals _create_ button.

## Update a existing game

As a admin, one is able to update a game in registration state. Hovering a game in the view for `/game-list-view` and clicking the button _update game_, a 
modal is shown as in the picture below:

![UpdateGameView](https://user-images.githubusercontent.com/47214938/227971580-73f86eec-04ab-4f05-9735-1c17bc3c12c9.JPG)

In this modal it is possible to fill the fields and update the database with the new information by clicking the modals update button.

## Edit player's state
Admin can change the player's state. Hovering on the _Admin Controls_ panel and clicking the button _Edit Plauer_, choose the new state
for the player and click on the _Change_ button.
as in the picture below:

![EditPlayerState](https://user-images.githubusercontent.com/44838067/228842676-8a50b5fe-821f-4f34-9be2-48bc37c95c72.PNG)

## Create a new mission
Admin can craete a new mission. Hovering on the _Admin Controls_ panel and clicking the button _Add Mission_, 
a modal is shown as in the picture below:

![AddMission](https://user-images.githubusercontent.com/44838067/228847712-42d4489c-caa4-4301-bd3d-e49523d02eae.PNG)

In this modal it is possible to fill the fields and create a new misson in the database with the new information by clicking the modals _Create_ button.



## Join a game

When joining a game as an administrator by clicking the button _join game_ the same as described in **Update a consisting game** one is relocated to `game-view` and the following view:

![AdminGameView](https://user-images.githubusercontent.com/44838067/228849226-fb1e299c-7fd8-4004-a8e0-0ca292397e9f.PNG)

The map loads the game map represented by a black square, mission markers represented by by a check mark, kills represented by a skull, squad check-ins represented by a handshake.

## Join a game

When joining a game as an administrator by clicking the button _join game_ the same as described in **update a existing game** one is relocated to `game-view` and the following view:

![JoinGameView](https://user-images.githubusercontent.com/47214938/227974546-7da67ca4-69f2-4249-81af-64cb2e395958.JPG)

The map loads the game map represented by a black square, mission markers represented by by a check mark, kills represented by a skull, squad check-ins represented by a handshake.

# Player

As default a new user is assigned a role as _hvz-user_, representing a participant as a normal player.


### Add a kill

If a player is part of the active game and zombie a user is able to add a kill by clicking the button _Bite Code_. The following modal is then shown:

![AddAKill](https://user-images.githubusercontent.com/47214938/227979141-2adee9b2-6f60-474d-8e34-f799e1086e14.JPG)

A bite code verifying the victim has to be filled, the other fields are optional. If the fields with lng and lat are filled a marker is also added.

### Create a new squad

If a player is part of the active game and not yet part of a squad a user is able to create a new squad by clicking the _Create new squad_ button. The following modal is then shown:

![CreateNewSquad](https://user-images.githubusercontent.com/47214938/227984753-48672f0f-9b6b-4763-9957-bb9421d49546.JPG)

When created the player is automatically part of the squad as a ranking member. And is able to write messages in the specific squad chat. And is no longer able to join nor create another squad.

![Part of new squad](https://user-images.githubusercontent.com/47214938/227988291-a5e5e0a7-bdd1-4691-80e8-45d519bcf71d.JPG)

### Join squad

A player is also able to a join an already existing squad by clicking the button _join_ next to the squad name. The player is then added to the database but not as a ranking member. And can no longer join nor create a new squad, but can write specific squad messages.

#### Create squad check-in

If a player is part of a squad the player is able to create a squad check-in by clicking the button _Squad check-in_. The following modal is then shown:

![Squad Check-in](https://user-images.githubusercontent.com/47214938/228151425-cc88e4cd-86ed-49c8-8703-f9d17c8c85c7.JPG)

After the fields lng and lat is filled the the button _Add_ is clicked the database is updated and a marker is added to the map.