The new architecture will be based on micro-services in order to scale out and/or re-use each "module" where necessary.

### React-based web app.

- React + redux (possibly IndexedDB)
- Styled-components
- formik + yup
- Micro-frontend arch is possible
- SSR is possible
- PWA and offline-first is possible

#### Related

Example: Connecting React to SignalR Server [https://codingblast.com/asp-net-core-signalr-chat-react/](https://codingblast.com/asp-net-core-signalr-chat-react/)

### GraphQL .NET Core runtime/API

- SignalR: to support web sockets
- Rx.NET: observables and "reactivity" data handling
- GraphQL: flexible API for the complex data
- How to read a changefeed from CockroachDB?

#### Related

Wiki: [Building-GraphQL-Server-in-.NET-Core](Building-GraphQL-Server-in-.NET-Core)

SignalR for .NET Core: https://docs.microsoft.com/en-us/aspnet/core/signalr/introduction?view=aspnetcore-3.0

DotNET Reactive: https://github.com/dotnet/reactive

Connect C#/.NET Core to CockroachDB: https://www.cockroachlabs.com/docs/stable/build-a-csharp-app-with-cockroachdb.html

### Python API

- Also GraphQL?
- How to call Python GraphQL API from C# GraphQL API?
- Still allows Python API to be exposed for outside tool integration
- Reactivity is *theoretically* possible: https://github.com/ReactiveX/RxPY
- Flask is available for simple RESTful API

#### Related

Python Library for Docker Engine: https://github.com/docker/docker-py This might be useful for automating kicking off scripts, in their own containers for portability, from behind the "OSINT API"

### Rx.NET (System.Reactive)

What started as ReactiveX, had a C# adoption called Rx.NET, which was then adopted into official .NET as of 4.x.

ReactiveX Site: [http://reactivex.io/](http://reactivex.io/)

ReactiveX Design Guidelines: [https://github.com/dotnet/reactive/blob/master/Rx.NET/Documentation/Rx%20Design%20Guidelines.pdf](https://github.com/dotnet/reactive/blob/master/Rx.NET/Documentation/Rx%20Design%20Guidelines.pdf)

### CockroachDB

- "easily" distributed
- real-time?
- ACID-compliant
- distributed + ACID => fault-tolerant

#### Related

Notes: [Cockroach DB Notes](https://github.com/meddlin/cpat/wiki/Cockroach-DB-Notes)

.NET Tutorial (works w/ .NET Core): [https://www.cockroachlabs.com/docs/stable/build-a-csharp-app-with-cockroachdb.html#insecure](https://www.cockroachlabs.com/docs/stable/build-a-csharp-app-with-cockroachdb.html#insecure)

Download: [https://www.cockroachlabs.com/docs/stable/install-cockroachdb-windows.html](https://www.cockroachlabs.com/docs/stable/install-cockroachdb-windows.html)

Run locally (Windows): [https://www.cockroachlabs.com/docs/stable/start-a-local-cluster.html](https://www.cockroachlabs.com/docs/stable/start-a-local-cluster.html)

Experimental Changefeed feature: https://www.cockroachlabs.com/docs/stable/changefeed-for.html (The enterprise version of this would be 'create changefeed')

Change Data Capture, also related to "changefeed": https://www.cockroachlabs.com/docs/stable/change-data-capture.html#create-a-core-changefeed

### Kafka

Understanding Kafka: [https://medium.com/swlh/understanding-kafka-a-distributed-streaming-platform-9a0360b99de8](https://medium.com/swlh/understanding-kafka-a-distributed-streaming-platform-9a0360b99de8)

Confluent (free version): [https://www.confluent.io/download/](https://www.confluent.io/download/) -- *Is this is a good option for monitoring Kafka architecture outside of IoT?*
