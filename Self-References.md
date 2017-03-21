# Introduction
A "self-reference" is a nice way to have a lazy loaded relationship for a resource that is identified by the parent object's ID. The best way to explain the preceding sentence is with an example. 

In your system you have a User object/model (powered by Authmaker) that has a relationship to a "Twitter info" object/model that has info like avatar, description and latest tweets. In your backend you don't want to save the twitter info in your database, so instead you want it to be a **dynamic** route that always gets the latest info based on the user's ID. Here is an example JSON:API response the shows this working: 

```
{
  "data": {
    "type": "users",
    "id": "58d1393d2f89e476dfbe88cf",
    "attributes": {
      "name": "James",
      "email": "example@stonecircle.io"
    },
    "relationships": {
      "twitterProfileAndTweets": {
        "data": { "type": "twitterUsers", "id": "58d1393d2f89e476dfbe88cf" }
      }
    }
  }
}
```

You will notice that the twitterUser relationship is **exactly the same** as the user ID. In this case you can create an endpoint for twitterUsers (using [Express Autoroute](https://github.com/stonecircle/express-autoroute) directly if you want) which goes through the following steps: 

* gets the user's ID from the url parameter e.g. https://yourawesomeapp.com/v1/twitterUsers/58d1393d2f89e476dfbe88cf
* queries the database for the user object
* gets the user's twitter id and credentials (External Identity if you are using Authmaker)
* queries twitter for info on the user with [Twitter's API](https://dev.twitter.com/rest/public)
* [serialise the response](https://github.com/SeyZ/jsonapi-serializer) from twitter however you would like the JSON:API formatted

## Self-reference syntax
To use self-references you need to tell AutorouteJSON what the relationship name you would like and what type that relationship will be using. The following example is the config you will need for the above example:

```
var autorouteJson = require('../../../');
var authmakerCommon = require('@authmaker/common');

module.exports.autoroute = autorouteJson({
  model: authmakerCommon.models.user,
  selfReferences: {
    twitterProfileAndTweets: 'twitterUsers',
  },
  find: {},
});
```

