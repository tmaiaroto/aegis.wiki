# Architecture Decisions 

When building your Lambda function, you can choose to handle it's events with Aegis' router. It works and reads like any normal HTTP router, but it's not really dealing with HTTP requests and responses. The motivation behind this was speed and convention.

Many cloud functions and microservices aim to be tiny. So a "cloud function" is more or less one function. However, in a typical CRUD (create, read, update, delete) scenario, it may make more sense or be more convenient to combine a few actions into one cloud function or AWS Lambda. For example a "blog service" may be responsible for managing blog posts CRUD. Perhaps not the user authentication or blog commenting, but it's quite reasonable to have one cloud function/microservice and even API to handle everything for blog posts. Of course, others may disagree here, but if this architecture decision makes sense for you and your application then you may enjoy Aegis' router.

Of course there's nothing preventing you from adding even more functionality to your Lambda. Keep in mind that each invocation isn't necessarily sharing anything. You are still working in a distributed and scalable environment, even if your code doesn't seem to reflect that or has functionality grouped together.

In fact, this decision may help solve a few problems people have with microservice cross cutting concerns, debugging, and testing. The choice is yours.

# Using the Router

So how does the router work? Simple. The event passed to AWS Lambda is sent to your Go app via stdio and by using Aegis `framework` package you can handle the event. When using its router, the event can be handled by registering handlers based on the HTTP method and path used with API Gateway and then proxied over in the event. This is why the router isn't really a normal HTTP router, but it still looks like one. For example:

```
import aegis "github.com/tmaiaroto/aegis/framework"

func() main {
    // Set up a new Router and give it a "fall through" handler that serves as a catch all
    router := aegis.NewRouter(fallThrough)

    // Add as many handlers as needed
    router.Handle("GET", "/", root)

    // Named path parameters work with this router just like you'd see in any HTTP router
    router.Handle("GET", "/:path/:params", root)

    // Listen for events, much like you'd start an HTTP server in an app
    router.Listen()
}

// Handles everything not defined and serves up a 404 response
func fallThrough(ctx context.Context, req *aegis.APIGatewayProxyRequest, res *aegis.APIGatewayProxyResponse, params url.Values) error {
    res.StatusCode = 404
    return nil
}

// The main handler in this case, which returns some JSON
func root(ctx context.Context, req *aegis.APIGatewayProxyRequest, res *aegis.APIGatewayProxyResponse, params url.Values) error {
    aegis.Log.Info("logging to CloudWatch")
    log.Println("normal go logging (also goes to cloudwatch)")

    res.JSON(200, map[string]interface{}{"event": req})
    return nil
}
```

In the example above you'll notice some `APIGatewayProxyResponse` struct. This has some helpful functions on it like `JSON()` for example. Ultimately the `ProxyResponse` passes JSON back to AWS Lambda and through API Gateway. When using API Gateway with Lambda as a Lambda Proxy, the response format is as follows:

```
{
  "statusCode": "200",
  "headers": { "Content-Type": "application/json" },
  "body": "body string",
  "isBase64Encoded": false
}
```

The `APIGatewayProxyResponse` struct marshals this JSON message and the helper functions hide a lot of it for you (not that there's much to it). There's a bit of convention over configuration here. Some things are assumed, but you are of course free to set the fields on the struct as you see fit.

Note that the `isBase64Encoded` field is usually set to false, but can be set true if the `body` field contains base64 encoded binary data. Be sure to set the `Content-Type` header appropriately.

You don't always have to return JSON from the route handlers of course. You could return HTML, XML, binary data, etc. However you must always use a string with the `body` field (and this is part of why there are many helper functions - so you don't always have to convert things to strings yourself).

Keep in mind that your handlers must return nil or error. This is in part for AWS XRay traces.

## Error Responses

If you do return an error from your handler, Aegis will automatically set the body to the error string. If you set headers for a JSON response then it will return `{"error": "the error string"}`. If it's XML, it will return an XML structure. If it's HTML or plain text, it will return appropriate responses as well.

If you wish to return your own errors, you will need to set all of the response properties and return nil from your handler instead of an error. Just note that XRay may not show the errors in this case. You can use XRay yourself to log annotations, metadata, etc.

## Middleware

The Router also supports middleware that works pretty much like any other middleware you're used to.

```
router.Handle("GET", "/", root, middlewareA, middlewareB)
```

In order to continue along the chain, each middleware handler would need to return true. If one returns false, it stops there.