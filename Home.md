Welcome to the Data-Rep-Project wiki!

In order to start the project we first open a cmd windows in the source directory of the project then we run the command
`Npm start`,
If you are using vscode then in the backend folder open a terminal from which you can run the command 
`node ./server.js` in order to start the server.

You will then be brought to the home page of the app where you are presented with a selection of games which you may add to the cart,
after adding a game to the cart you can navigate to the checkout which is the far right icon in the nav bar and your selected game will appear 
there, you can then checkout out the selected game.

The stripe checkout is implemented in order to checkout games, it will initially present an error when you press pay with card as the stripe component requires a unique  key in order to process payments, I did not acquire such key as this app will not be deployed and there is not need to actually process payments for the purpose of the app.

The next component is the Auction component which presents the user with games which are auctioned off by other users, it presents the user with the name, image and description of the game followed by a 7 day timer for the auction, you can place a bid on the game which must be more than the current bid or simply buy the game outright with the buy now button for the buy now price which also uses the stripe checkout.

There is also a delete button which is there to simply show the delete functionality working where the selected game will disappear from the auction house, this obviously wouldn't be like that in the real world where anyone can just delete things from the auction house.

Lastly we have the sell component which allows the user to list a game with the specified criteria, the game then gets sent to the auction house from which it can be viewed. 

Notes:
The general UI design isn't great both due to me not being very good at designing things and also because react inherits CSS properties to each component of that type i.e. A card component will inherit the same style in two different components although they have different style sheets.