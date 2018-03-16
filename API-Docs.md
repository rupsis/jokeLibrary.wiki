# Jokes
GET `/jokes`  will return all jokes from the database

Results:
```
[
    [
        1,
        "What did one toilet say to the other toilet? You look flushed!"
    ],
   .
   .
   .
]
```

GET `/jokes/<id>` (i.e `/jokes/2`)  will return the joke by <id> passed into the route.

Results:
```
[
   2,
   "Why is there a gate around cemeteries? Because people are dying to get in!"
]
```

*** 

Post `/jokes/` will create a new joke in the library

Body:
```
{
	"joke":"This is a joke!"
	
}
```

***
Put `/jokes/<id>` will update the joke specified by the `<id>` in the route

Body:
```
{
	"joke":"This is a updated joke!"
	
}
```

***
Delete `/jokes/<id>`
will delete the joke from the database