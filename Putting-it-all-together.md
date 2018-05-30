An example of responsibility between cards, components and parts.

Cards
* ScoreCard - A Card which represents the collection of points, their totals, and how those points are displayed to the user.
* EntryCard - A card which represents a collection of point components for a period of time, has a sum property which is used by ScoreCard to update it's Score total PointComponents.

Components
* PointComponent - A Component which contains a label and numeric value. As the value changes, the template re-renders updating the view for the user.

Parts
* PropertyObserver - Used by the EntryCard to watch PointComponent for value changes.  When the mutation occurs, the EntryCard's scoreUpdated method is called. Based upon which type of point component was updated, it updates its own relevant score property. This property change tells ScoreCard to recalculate its point sums and re-render its template.

Baseball Game Score Board

score-card
   point-component currentTeam="visitor" inning="1"
   entry-card inning="1" homeScore="1" visitorScore="1"
      point-component for="home" runs="1" hits="3" homeruns="0" errors="1" outs="3"
         property-observer property="runs"
            this.homeScore = component.runs;
      point-component for="visitor" runs="1" hits="3" homeruns="0" errors="1" outs="1"
         property-observer property="runs"
            this.visitorScore = component.runs;
 

score-card.nextInning();
    this.addComponent(entry-card); 