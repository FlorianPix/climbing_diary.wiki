# spot

A "spot" contains the following information:
* description: str - A description of what the spot is like, e.g. "nice holds", "close to the sea", "a lot of slab"
* coordinates: List[float] - The GPS coordinates of the spot as two floats i.e. latitude and longitude
* distance_parking: int - This is the time in minutes it takes to hike from the nearest parking to the spot.
* distance_public_transport: int- This is the time in minutes it takes to hike from the nearest public transport station to the spot.
* location: List[str] - This is a list of location descriptions, e.g ["Norway", "Bergen", "Øygarden"].
* media_ids: List[str] - This is a list of media_ids. It's initialized as an empty list. Ids can be added or removed later by adding or deleting media.
* name: str - This is the name of the spot, e.g. Uteveggen.
* rating: int - A number between 0 and 5 (incl.) that indicates how much you like the spot, 5 being the best and 0 the worst rating.
* trip_ids: List[str] - A list of ids of the trips you did to this spot. It's initialized as an empty list. Ids can be added or removed later by adding or deleting trips that have this spot_id.
* route_ids: List[str] - A list of ids of the routes you added for this spot. It's initialized as an empty list. Ids can be added or removed later by adding or deleting routes that have this spot_id.
* spot_id: str - The id of this spot.
* user_id: str - The id of the user that created this spot.

## add a new spot

```mermaid
graph LR
A( ) -- get <br/>current <br/>coordinates --> B{spot is at the <br/>current location}
B --> C(let the user <br/>change the <br/>coordinates)
B --> E
C --> E(fill out name <br/>and location) 
E --> F(Optionally add <br/>comment, <br/>distance_parking, <br/>distance_public_transport)
F -- Post request <br/>with CreateSpot <br/>to ClimbingAPI --> G(spot is added <br/>to the database <br/>with a spot_id <br/>and user_id)
G -- Spot response --> H( ) 
linkStyle 1 stroke: red
linkStyle 2 stroke: green
```

## update a spot
Only the following data can be edited directly in a dialog:
Description, coordinates, distance_parking, distance_public_transport, location, name and the rating. 

The spot_id and the user_id are not editable.

Media_ids, trip_ids, route_ids are added or removed automatically by adding or removing media, trips or routes with this spot_id.

```mermaid
graph LR
A( ) -- open spot <br/>update dialog--> B(Change description, <br/>coordinates, <br/>distance_parking, <br/>distance_public_transport, <br/>location, <br/>name <br/>or the rating.)
B -- Update request <br/>with UpdateSpot <br/>to the ClimbingAPI --> C(changes are applied <br/>to the database)
C -- changed Spot <br/>response --> D( )
```

## delete a spot
**TODO what happens if any of the deletions fail ?**

```mermaid
graph LR
A( ) -- Delete request <br/>with spot_id --> B(For all associated trips <br/>go through all climbed routes <br/>and their climbed pitches.)
B --> C(Delete all media <br/>of the climbed pitches)
C --> D(Delete all <br/>climbed pitches)
D --> E(Delete all media <br/>of the climbed routes)
E --> F(Delete all <br/>climbed routes) 
F --> G(Delete all media <br/>of the trips)
G --> H(Delete all <br/>the trips)
H --> I(Delete <br/>the spot)
I -- 204 No content <br/> response --> J( )
```
