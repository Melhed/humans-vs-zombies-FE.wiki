# Administrator

If a user is administrator is determined whether the user has a _hvz-admin_ role in **Keycloak**, something that only can be set in the keycloak admin console.

## Update a consisting game

As a admin, one is able to update a game in registration state. Hovering a game in the view for `/game-list-view` and clicking the button _update game_, a 
modal is shown as in the picture below:

![UpdateGameView](https://user-images.githubusercontent.com/47214938/227971580-73f86eec-04ab-4f05-9735-1c17bc3c12c9.JPG)

In this modal it is possible to fill the fields and update the database with the new information by clicking the modals update button.

## Join a game

When joining a game as an administrator by clicking the button _join game_ the same as described in **Update a consisting game** one is relocated to `game-view` and the following view:

<<INSERT PICTURE>>

# Player

As default a new user is assigned a role as _hvz-user_, representing a participant as a normal player.

## Join a game

When joining a game as an administrator by clicking the button _join game_ the same as described in **Update a consisting game** one is relocated to `game-view` and the following view:

![JoinGameView](https://user-images.githubusercontent.com/47214938/227974546-7da67ca4-69f2-4249-81af-64cb2e395958.JPG)

The map loads the game map represented by a black square, mission markers represented by by a check mark, kills represented by a skull, squad check-ins represented by a handshake.

### Add a kill

As a zombie a user is able to add a kill by clicking the button _Bite Code_. The following modal is then shown:

![AddAKill](https://user-images.githubusercontent.com/47214938/227979141-2adee9b2-6f60-474d-8e34-f799e1086e14.JPG)

A bite code verifying the victim has to be filled, the other fields are optional.