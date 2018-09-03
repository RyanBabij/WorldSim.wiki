What is a good system for developing interaction with/between objects in a game?

For example, if a player is interacting with a tree, they might want to chop it down, or they might want to climb it. The most obvious approach is to have chop() and climb() functions for the tree. However in this case you need to know whether the object is a tree or not. You can't climb a book, for example.

So if you wanted a more generic system, then you could create an interact() function. However how would you specify what type of interaction? How would the interacting object know how to deal with the result?

One possible solution is to create a list of possible interactions. "read", "open", "climb", etc. And pass those as an argument to the object. For example: book.interact("read"). A bad argument passed will just do nothing, so you don't need to worry about ensuring all possible interactions are valid. However this is not really a generic approach because by passing the argument, you are once again just specialising by object type.

One other possible solution is to create action classes. For example, Action_Read. Action_Read will allow interaction between a Character and a Book, but not a Tree. This is known as [double dispatch](https://en.wikipedia.org/wiki/Double_dispatch) A character will inherit a list of Actions which they can choose from. But how will the Character know what actions are valid between which objects?

I haven't really been able to come up with a perfect system for dealing with this issue. Inevitably you must maintain a list of actions with hardcoded specialisations. And AI must be written to deal with every possible action manually.