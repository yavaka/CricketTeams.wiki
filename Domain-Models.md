## Aggregate roots
* Player
* Team
* Match

## Value objects and entities
This section lists all the value objects, entities and enumerations of the project
### Player domain model:
* Batting style enumeration
* Bowling style value object
* Fielding position enumeration
* Achievement value object
* History value object has four sub value objects:
    * Match.Batsman value object
    * Match.Bowler value object 
    * Match.FieldingPosition value object
    * Match.Stat value object
### Team domain model:
* Players value object
* Coach entity which has Achievement value object
* Staduim entity
* Achievement value object
* History value object 
* Sponsor value object 
* Achievement value object
### Match domain model:
* Umpire entity
* Score entity
* Statistic value object
* Stadium value object

Score entity has three nested value objects:
1. Inning 
2. Over
3. Ball
 