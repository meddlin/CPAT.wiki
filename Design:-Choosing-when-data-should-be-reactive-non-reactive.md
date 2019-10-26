A core piece of the design should allow for specifying when data is:

- reactively sent between client and server
- queried from client to server non-reactively (i.e. a "simple lookup")

Looking back at Meteor.js, there were concerns about over-using data reactivity. When the client can only request data from the server via a reactive endpoint it forces extra overhead of tracking connections--*and in-effect, UI changes*--for every piece of data. This means simple queries for data that doesn't change (or changes relatively infrequently) only needs communication overhead for sending identifying data and returning a singular response.

<hr />

*NOTE: A quick note on Meteor.js. It allowed for RESTful queries/non-reactive data, but the framework sometimes made this difficult as it was built for reactive data first.*

<hr />

*A simpler REST API or GraphQL API could handle these smaller requests while SignalR handles reactive data communication.*

## Reactive Data: SignalR Hubs

### Resources

[https://docs.microsoft.com/en-us/aspnet/core/tutorials/signalr?view=aspnetcore-3.0&tabs=visual-studio](https://docs.microsoft.com/en-us/aspnet/core/tutorials/signalr?view=aspnetcore-3.0&tabs=visual-studio)

[https://docs.microsoft.com/en-us/aspnet/core/signalr/introduction?view=aspnetcore-3.0](https://docs.microsoft.com/en-us/aspnet/core/signalr/introduction?view=aspnetcore-3.0)

[https://docs.microsoft.com/en-us/aspnet/core/signalr/hubs?view=aspnetcore-3.0](https://docs.microsoft.com/en-us/aspnet/core/signalr/hubs?view=aspnetcore-3.0)

[https://docs.microsoft.com/en-us/aspnet/core/signalr/javascript-client?view=aspnetcore-3.0](https://docs.microsoft.com/en-us/aspnet/core/signalr/javascript-client?view=aspnetcore-3.0)

## Non-reactive Data: REST API and/or GraphQL API