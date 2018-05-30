Welcome to the Cards wiki!

## BEFORE GETTING STARTED
**CUSTOM ELEMENTS ARE CURRENTLY ONLY IMPLEMENTED BY DEFAULT IN CHROME AND SAFARI. FF REQUIRES A FLAG FOR NOW, BUT THE NEXT UPDATE WILL TURN THEM ON PERMANENTLY.  IF YOU NEED TO SUPPORT ADDITIONAL BROWSERS, THAN YOU'LL NEED TO INCLUDE THE CUSTOM-ELEMENTS POLYFILL**

[Custom Elements Polyfill](https://github.com/webcomponents/custom-elements)

# How to get started

- clone the repo to your js directory
- add <script src="path/to/Cards/cards.js" type="module"> to your dom.
- Create a new instance of Cards.  If you have any components or cards to register, you may pass them as arguments into the constructor. 
    - new Cards([componentA, componentB], [cardA, cardB]);
- If your html has any card tags, those card instances will trigger their constructors and connectedCallback methods.
- Cards and components can be added at any time.
- You can have multiple Cards instances running on the same page, however you cannot overwrite any previously registered cards or component elements.

