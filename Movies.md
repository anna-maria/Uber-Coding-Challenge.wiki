## GET /movies
This endpoint handles retrieving a list of all movies. 

Sample Request:
> GET /movies

Sample Response:
 ```
[
    {
        "id":"1",
        "name":"180",
        "locations" : 
            [{
                "lat":"37.8195",
                "lng":"-122.4785"
            },
            {
                "lat":"37.8495",
                "lng":"-122.458"
            }]
    },
    {
        "id":"2",
        "name":"Test",
        "locations" : 
            [{
                "lat":"37.825",
                "lng":"-122.4525"
            },
            {
                "lat":"37.8455",
                "lng":"-122.4593"
            }]
    }
]
```

###Query Parameters
This endpoint also allows the use of the following query parameters: fields, sort, and name. These query parameters can be combined to create more complex queries such as: movies/?fields=name&sort=name. The response is similar to the above sample response.
####fields
To limit with fields are returned to you, you may use the field query parameter. At this time, we only allow name and we return id along with all responses. 

Sample  Request:
> GET /movies?fields=name

####sort
To retrieve a list of movies in a desired DESC order we can use the sort query parameter and set the value to the field we wish to sort. At this time only id and name are supported.
Sample  Request:
> GET /movies?sort=id

####name (used for autocomplete)
This query parameter is used primarily for autocomplete. A term ("18" in the sample) is set as the value of the name parameter key. The name query parameter is used mainly with the fields=name for returning a proper movie name list. 
Sample  Request:
> GET /movies?name=18

## GET /movies/:id
This endpoint handles retrieving a specific movie based on id.

 Sample Request:
> GET /movies/1

Sample Response:
 ```
{
    "id":"1",
    "name":"180",
    "locations" : 
        {
            "lat":"37.8195",
            "lng":"-122.4785"
        },
        {
            "lat":"37.8495",
            "lng":"-122.458"
        }
}
```

## POST /movies
This endpoint handles creating a movie resource.

Sample Request:
> POST /movies

Sample POST body (JSON):
```
{"name": "Hello"}
```

Sample Response:
 ```
{
    "name": "Hello",
    "id": "2"
}
```

## PUT /movies/:id
This endpoint handles updating a movie resource by id.

Sample Request:
> PUT /movies/:id

Sample PUT body (JSON):
```
{"name": "Hello Change"}
```

Sample Response:
```
There is no response body - a 200 HTTP status code should be returned.
```

## DELETE /movies/:id
This endpoint handles deleting a movie resource by id.

Sample Request:
> DELETE /movies/2

Sample Response:
```
There is no response body - a 204 HTTP status code should be returned.
```