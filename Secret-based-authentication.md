OEDB API does not support authentication in its current implementation.

In order to "lock" events, it is possible to provide a **secret** when the event is created (on POST).

PUT/PATCH and DELETE on the same event are only authorized if the same secret is provided in the properties or as a parameter in the query.

On GET, the secret is hidden from the results.
