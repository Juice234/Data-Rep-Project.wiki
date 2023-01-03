Hello and welcome to the Data-Rep-Project Wiki!

In order to start the project, we first open a cmd window in the source directory of the project, and then we run the command `Npm start`. If you are using VS Code, then in the backend folder open a terminal from which you can run the command `node ./server.js` in order to start the server.

You will then be brought to the home page of the app where you are presented with a selection of games that you may add to the cart. After adding a game to the cart, you can navigate to the checkout icon, which is the far right icon in the nav bar, and your selected game will appear there. You can then checkout out the selected game.

The Stripe checkout is implemented in order to check out games, but it will initially present an error when you press "Pay with Card" as the Stripe component requires a unique key in order to process payments. I did not acquire such a key as this app will not be deployed and there is no need to actually process payments for the purpose of the app.

The next component is the auction component, which presents the user with games that are auctioned off by other users. It presents the user with the name, image, and description of the game, followed by a 7-day timer for the auction. You can place a bid on the game, which must be higher than the current bid, or simply buy the game outright with the buy now button for the buy now price, which also uses the Stripe checkout.

There is also a delete button that is there to simply show how the delete functionality works, where the selected game will disappear from the auction house. This obviously wouldn't be like that in the real world, where anyone can just delete things from the auction house.

Lastly, we have the sell component, which allows the user to list a game with the specified criteria; the game then gets sent to the auction house, where it can be viewed.

Notes: The overall UI design isn't great, partly because I'm not very good at designing things and partly because react inherits CSS properties to each component of that type, so a card component will inherit the same style in two different components, even if they have different style sheets. 