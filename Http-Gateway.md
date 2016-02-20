The package `C3.ServiceFabric.HttpServiceGateway` contains the actual gateway logic. It uses the package `C3.ServiceFabric.HttpCommunication` for the communication with the services. Please look at the corresponding document in this wiki to learn more about it. It is important to understand that package if you want to change the options related to the communication.

The gateway is implemented as a ASP.NET Core middleware called `HttpServiceGatewayMiddleware`.

### Features
The gateway has the following features:

#### Resolving HTTP based services
The Service Fabric SDK contains classes for resolving services which use one of the built-in communication channels. (`ServiceProxy`, `ActorProxy`, `WcfCommunicationClientFactory`). 
However if your services use HTTP you have to manually resolve the endpoint by using the lower-level classes like `ServicePartitionResolver`.

The gateway contains an HTTP implementation of `ICommunicationClientFactory` for *resolving HTTP-based services*. (see `C3.ServiceFabric.HttpCommunication` for details)

#### Transparent retry logic
The classes `ServiceProxy` and `ActorProxy` from the SDK implement transparent retry logic in case of failures (e.g. because a node went down or the service returned a timeout). If you are using HTTP, you are on your own again.

This project implements the *retry functionality of `ICommunicationClientFactory` for HTTP*. (see `C3.ServiceFabric.HttpCommunication` for details)

#### Forwarding requests to the service
After the target service address was resolved, the incoming request is forwarded to the target service by *copying all request headers and the request body*. (see `HttpServiceGatewayMiddleware` for details)

#### Support for multiple services
Since this project is implemented as an ASP.NET Core middleware, you can use the `IApplicationBuilder.Map()` feature to bind services to different paths of your gateway. You can e.g. map "/service1" to "InternalService1" and "/service2" to "InternalService2". (see samples/HttpGateway/Startup.cs for details)

You can also use this feature to integrate the middleware into an existing application.

#### Proxy Headers
Since your original client now no longer talks directly to the target service, the target service doesn't get the original IP address of the client and it also doesn't know about the original URL which was requested by the client. 

For this reason, the gateway *adds standard proxy headers* to pass this information to the target services. It implements the new ["Forwarded" HTTP header](https://tools.ietf.org/html/rfc7239) and the non-standard headers `X-Forwarded-For`, `X-Forwarded-Host`, `X-Forwarded-Proto`.

It also sets a custom header called `X-Forwarded-PathBase` which contains the segment of the path under which the gateway hosts the service (e.g. "/service1").

This way, services can adjust their absolute URLs accordingly. (see `HttpRequestMessageExtensions` for details)

### Configuration options

You can configure the library through the class `HttpServiceGatewayOptions`. See below for examples.

* `ServiceName`: Name of the service within Service Fabric. (e.g. `fabric:/MyApp/MyService`)
* `Int64PartitionKeyResolver`: Delegate for resolving Int64 partitioned services.
* `NamedPartitionKeyResolver`: Delegate for resolving string partitioned services.

Retry behavior, timeouts and so on are configured through the `HttpCommunicationOptions`-class. Please look at the corresponding wiki page for details.

## How to use

There is a **sample project** called`samples/HttpGateway` that shows how to use this library.

#### Install the package
The package is available on NuGet: `C3.ServiceFabric.HttpServiceGateway`. You can install the package through various ways:
* project.json: Add the package `C3.ServiceFabric.HttpServiceGateway` to the `dependencies` section
* PowerShell: `Install-Package C3.ServiceFabric.HttpServiceGateway`
* Visual Studio integration: add the package through the 'Manage NuGet Packages...' dialog (search for `C3.ServiceFabric.HttpServiceGateway`)

#### Add dependency injection services (`Startup.ConfigureServices()`)
This package relies on `C3.ServiceFabric.HttpCommunication` which must be configured in your `Startup.ConfigureServices()` method. Please look at the document [HttpCommunication] for a detailed explanation.

If you want to use the HttpCommunicationClient with the default options, just add the following snippet to your `ConfigureServices()` method:

```csharp
services.AddServiceFabricHttpCommunication();
```

#### Configure the request pipeline (`Startup.Configure()`)

The gateway middleware can be added to your request pipeline by calling one of the `RunHttpServiceGateway` extension methods on `IApplicationBuilder`:

```csharp
private void ConfigureHttpServiceGateways(IApplicationBuilder app)
{
	// this would forward every request to the service. this way, your application can only handle one service.

	app.RunHttpServiceGateway("fabric:/GatewaySample/HttpServiceService");

        // ... In most cases however, you would want to serve multiple services in your gateway.
        // Even if you only have one service it is still advisable to serve it on a subfolder
        // to be safe for the future.

	// ... this only forwards requests on a certain path. This is the simplest case for non-partitioned services.

	app.RunHttpServiceGateway("/service1", "fabric:/GatewaySample/HttpServiceService");

	// ... pass an instance of HttpServiceGatewayOptions for more options (e.g. to define the PartitionKeyResolver)

	app.RunHttpServiceGateway("/service", new HttpServiceGatewayOptions
	{
	    ServiceName = new Uri("fabric:/GatewaySample/HttpServiceService")
	});

	// ... if you need to do multiple things within the path branch, you can use app.Map():

	app.Map("/service", appBuilder =>
	{
	    appBuilder.RunHttpServiceGateway(new HttpServiceGatewayOptions
	    {
	        ServiceName = new Uri("fabric:/GatewaySample/HttpServiceService")
	    });
	});
}
```

## Considerations

The retry logic currently also retries the service call if it received a response
with a status code 5xx (Server Error). If your service is actually broken
or too busy, this gateway keeps retrying until the configured maximum is reached.
It does **not** yet implement a Circuit Breaker pattern.

Since the gateway retries failed requests, you have to make sure your services
are idempotent or do not persist any state in case they fail. There are multiple
scenarios where retries are problematic and can lead to logic beeing executed
multiple times:

* The gateway cancels requests after a specified timeout and retries. 
(Your service should react to this cancellation and abort)
* The response from your service might not reach the gateway due to network 
issues which also leads to a retry

*Please take a detailed look at the implementation of the retry-logic to see if
it fits your needs!*