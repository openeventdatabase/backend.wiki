Welcome to the OpenEventDatabase API quick FAQ !

# The big picture

The goal of OpenEventDatabase if to share geo and time related data thru an open public API.

It tries to answer to what/where/when questions.

The basic data is an **Event** defined through a geojson paylod.

The _geometry_ part contains the "where" information and the _properties_ part contains the what and when details.

## Some events examples

Real-time or "live" events can be shared like traffic informations, jams, accidents.
Public transport related events can also be share like delays, cancellations.
Safety alerts, weather warnings, are also useful to share.
This first set of examples are _unscheduled_ events.

A second type of event are schedules ones, like public transport timetables, movie times, planned road works, holidays, etc.

The third type of events are the _forecast_ ones, like weather forecast, traffic forecast.

Last type (so far) is _observed_ events like weather temperature.

## Where do we stop ?

No private information or private events should be shared thru OpenEventDatabase.
Copyrighted data cannot be shared due to all legal issues it could generate.

# Add an event to database

POST the event to http://api.openeventdatabase.org/event

The paylod must be a geojson Feature.

## Event geometry portion
It contains the "where" information. It can be any kind of valid geometry (point, linestring, polygon, etc).

## Event properties portion
It contains the "what" and "when" details.
The required fields are:
* type : scheduled / unscheduled / forecast / observed (see above)
* what : a hierarchical list of keywords describing the event
* when or start + stop : ISO8601 date/time field(s) to define the event points in time (when) or time range (start+stop). This fields must contain timezone information.

The API will return the event unique ID (uuid format) that has just been created.

# Get details about an event

GET http://api.openeventdatabase.org/event/{id}

The returned event is a valid geojson feature with the original fields and the following additionnal fields:
* id : the event uuid
* createdate : event creation timestamp (UTC based)
* lastupdate : event last update timestamp (UTC based)

# Search events using the API

http://api.openeventdatabase.org/event returns the last events shared which are active "now".

Parameters can be used to select events:
* **what** : will return event starting with the "what" parameter, example: what=weather.warning
* **when** : will return events overlapping with the timestamp provided (default is "now")
* **start** and/or **stop** : will return events overlapping the timerange (defaults are "now")
* **bbox** : returns events in the corresponding geographic bounding box (E,S,W,N)
* **near** : returns events near the longitude,latitude provided. A maximum distance (in meters) can be given.

The result returned is a geojson FeatureCollection. By default, the geometry portion is replaced by the event geometry centroid, unless you ask for full geometries using the geom=full parameter.
Only the first 200 events are returned.