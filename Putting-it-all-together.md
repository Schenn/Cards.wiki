An example of responsibility between cards, components and parts.

Cards
* ScoreCard - A Card which represents the collection of points, their totals, current scoring target, score milestones and how those points are displayed to the user.
* EntryCard - A card which represents a collection of point components for a period of time, has a sum property which is used by ScoreCard to update it's Score total PointComponents.

Components
* PointComponent - A Component which contains a label and numeric value. As the value changes, the template re-renders updating the view for the user. It may contain multiple point properties, and the EntryCard provides a property-observer for the ones it's specifically interested in doing something about.

Parts
* PropertyObserver - Used by the EntryCard to watch PointComponent for value changes.  When the mutation occurs, the EntryCard's scoreUpdated method is called. Based upon which type of point component was updated, it updates its own relevant score property. The setter for this property change dispatches an event which the ScoreCard is listening for in order to update the overall game states, such as score totals, current scoring target, or other details that may be relevant to the game.

