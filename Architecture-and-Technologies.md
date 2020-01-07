## Technologies
Meteor Defense incorporates the following technologies:
- Javascript for game logic/object
- Canvas for rendering of game and capturing playing input
- Webpack for bundling game & styling files

## Architecture
In addition to the index.js entry file, Meteor Defense is comprised of several Javascript files for the handling of game logic

- App.js loads the page and initiaizes the Game
- Game.js handles win/lose logic and game state. Renders initial canvas
- Meteor.js handles logic for creating / updating(moving) / destroying meteors
- Missile.js handles logic for player firing missiles at falling meteors