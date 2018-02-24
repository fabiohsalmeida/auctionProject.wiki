Create a auction system that respect the following rules using TDD:
* Isn't possible to create a bid without an user bound
* Isn't possible to create a bid without a value
* Isn't possible to create a bid with negative value
* Isn't possible to create a bid with zero value
* Isn't possible for an user to propose more than five bids
* Isn't possible for an user to propose more than one bid in a row
* It's possible for to propose bid with an user and a value
* Isn't possible for an user to double his last bid if that user had never propose a bid
* Isn't possible for an user to double his last bid if that user was the last user to propose a bid
* Isn't possible for an user to double his last bid if that user has already propose five bids
* It's possible to double the last bid from a user
* It's possible to get the last bid from a auction
* Isn't possible to get the last bid from a empty auction
* It's possible to get the average of values from a auction after evaluate an auction
* Isn't possible to get average of values from a auction before evaluate an auction
* It's possible to get the three highest bids from a auction after evaluate
* Isn't possible to get the three highest bids from a auction before evaluate
* It's possible to get the highest bids from each user after evaluate
* Isn's possible to get the highest bids from each user before evaluate
* Isn't possible to evaluate an nonexistent auction
* It's possible to evaluate auction, and by that is possible to get the lowest and the highest bid