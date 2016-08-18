OEDB API does not support a full authentication mecanism in its current implementation but uses a simpler mecanism described below.

In order to "lock" events, it is possible to set a **secret** when the event is created (on **POST**).

**PUT**/**PATCH** and **DELETE** on the same event are only authorized if the same secret is provided in the properties or as a parameter in the query.

On **GET**, the secret is hidden from the results.

Once set, **the secret cannot be changed** by PUT/PATCH. The secret value choice (type, length, etc) is up to the event contributor.

Make sure **HTTPS** is used so that the secret is never transmitted in clear text on the network.

## Example:

New event created with a secret key during **POST**:

    {
    "geometry": {
        "coordinates": [
            3.816597,
            50.148611
        ],
        "type": "Point"
    },
    "properties": {
        "createdate": "2016-08-18T20:52:27.498408",
        "id": "704c2705-b9b1-4e99-b7df-ebc15c23f901",
        "lastupdate": "2016-08-18T20:52:27.498408",
        "lat": 50.148611,
        "lon": 3.816597,
        "type": "observed",
        "what": "test",
        "when": "2016/05/01 23:00:01+02:00",
        "secret": "123456"
    },
    "type": "Feature"
    }

Id returned: 704c2705-b9b1-4e99-b7df-ebc15c23f901

The following **PUT** is ok:

    {
    "geometry": {
        "coordinates": [
            3.816597,
            50.148611
        ],
        "type": "Point"
    },
    "properties": {
        "id": "704c2705-b9b1-4e99-b7df-ebc15c23f901",
        "lat": 51,
        "lon": 4,
        "type": "observed",
        "what": "test",
        "when": "2016/05/01 23:00:01+02:00",
        "secret": "123456"
    },
    "type": "Feature"
    }

Event **DELETE** can be done with: 

    http DELETE "https://api.openeventdatabase.org/event/704c2705-b9b1-4e99-b7df-ebc15c23f901?secret=123456"