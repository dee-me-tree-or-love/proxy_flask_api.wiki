# GET: /
hello | welcome page of the API gateway
  
# GET: /events
displays the 25 most recent events published on Facebook by the Proxy community page  
*example of data*  
```json
[
    {
        "start_time": "2017-03-28T16:00:00+0200",
        "name": "Proxy Movie Night at Fontys",
        "description": "Proxy ...",
        "end_time": "2017-03-28T20:00:00+0200",
        "place": {
            "name": "Proxy Fontys ICT English stream",
            "id": "673470346116880",
            "location": {
                "city": "Eindhoven",
                "longitude": 5.4786072,
                "zip": "5612 MA",
                "country": "Netherlands",
                "street": "Rachelsmolen 1",
                "latitude": 51.4511299
            }
        },
        "id": "1878..."
    }
]
```
## GET: /events/<limit:int>
This API method allows to retrieve a specified amount of last events from the page.   
The format of the response is identical to `/events`.  

## GET: /img/random
This route returns a random proxy picture.  