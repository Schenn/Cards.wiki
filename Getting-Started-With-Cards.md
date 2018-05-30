Welcome to the Cards wiki!

# How to get started

- clone the repo to your js directory
- add <script src="path/to/Cards/cards.js" type="module"> to your dom.
- Create a new instance of Cards.  If you have any components or cards to register, you may pass them as arguments into the constructor. 
    - new Cards([componentA, componentB], [cardA, cardB]);
- If your html has any card tags, those card instances will trigger their constructors and connectedCallback methods.
- Cards and components can be added at any time.
- You can have multiple Cards instances running on the same page, however you cannot overwrite any previously registered cards or component elements.

