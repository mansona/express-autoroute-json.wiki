One of the most basic issues of any API development and arguably the most important. Authantication can often get very comlicated very quickly which is why it is good to get a strong concept in place right from the start.

# Intention
Before continuing I would recommend getting familiar with the basic concepts of express-autoroute-json such as the [[Data Flow|data-flow]] and the [[CRUD Generation|crud-generation]] as we will be assuming a certain knowledge. As ever if you have any questions/comments/improvements please feel free to contribute.

Authentication in autoroute-json makes use of a concept of combined global and local configuration. If you configure the authentication on the global options block and in any of the [[CRUD configurations|crud-generation]] those authentication configurations will **work together**.

The job of the authentication hook is to reject unauthorised access and relevant user data for the rest of the request. We recommend setting a `user` value on the incoming request as is commonly done with express. This way you can make use of the user object later in the query.

If you are using [Authmaker](http://authmaker.com) you can set authentication to simply be `authentication: authmakerVerifyExpress.mongo()` which will authenticate and set the `req.user` for you. [Read more here](https://github.com/Authmaker/authmaker-verify-express).

# Implementation
Post-middleware is a fully blown express middleware (see [[internal middleware types|middleware-types]]) and the global authentication is configured as follows:

```js
module.exports.autoroute = autorouteJson({
  model: Project,
  authentication: function(req, res, next) {
    // check the req is authenticated - cookies, tokens etc.

    // call next() when done - just like any express middleware
  },
  // optional CRUD configurations 👇
  find: {},
  create: {},
  update: {},
  delete: {},
});
```

In this example the authentication will be applied to **all four crud operations**, allowing you to use the same authentication for all operations.

If you want to have both a common "global" configuration for **all** of the CRUD operations but add extra authentication for specific ones you can do as follows:

```js
function isAdmin(req, res, next) {
  if (!req.user.isAdmin) {
    return res.status(401).send('Only admins can update');
  }

  next();
}

module.exports.autoroute = autorouteJson({
  model: Project,
  authentication: authmakerVerifyExpress.mongo(),
  // optional CRUD configurations 👇
  find: {},
  create: {},
  update: {
    authentication: isAdmin,
  },
  delete: {
    authentication: isAdmin,
  },
});
```

In this example a user must be logged in to access any of the CRUD operations, but additionally the user must be an admin to either update or delete a Project.
