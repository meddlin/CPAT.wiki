The new architecture will be based on micro-services in order to scale out and/or re-use each "module" where necessary.

### React-based web app.

- React + redux (possibly IndexedDB)
- Styled-components
- formik + yup
- Micro-frontend arch is possible
- SSR is possible
- PWA and offline-first is possible

### GraphQL .NET Core runtime/API

- SignalR: to support web sockets
- Rx.NET: observables and "reactivity" data handling
- GraphQL: flexible API for the complex data
- How to read a changefeed from CockroachDB?

#### Related
SignalR for .NET Core: https://docs.microsoft.com/en-us/aspnet/core/signalr/introduction?view=aspnetcore-3.0

DotNET Reactive: https://github.com/dotnet/reactive

### Python API

- Also GraphQL?
- How to call Python GraphQL API from C# GraphQL API?
- Still allows Python API to be exposed for outside tool integration
- Reactivity is *theoretically* possible: https://github.com/ReactiveX/RxPY
- Flask is available for simple RESTful API

### CockroachDB

- "easily" distributed
- real-time?
- ACID-compliant
- distributed + ACID => fault-tolerant