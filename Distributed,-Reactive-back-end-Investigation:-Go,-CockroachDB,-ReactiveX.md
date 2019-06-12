## Goal

Provide a proof-of-concept for a distributed, resilient system of nodes (physical, i.e. flying drones) each harvesting data, reporting to other nodes, and reacting to new data introduced to the system from other nodes. Additionally, there should also be the ability to safely recover data (i.e. export) from the system once all nodes have returned to a "safe" location.


### Cockroach DB

[https://www.cockroachlabs.com/pricing/](https://www.cockroachlabs.com/pricing/)

- Resiliency with distributed data mindset first

### Go

- Fast
- Flexible for APIs, data transforming, transport, network-y stuff, etc.

### ReactiveX

[https://github.com/ReactiveX/RxGo](https://github.com/ReactiveX/RxGo)

[https://medium.com/@jochasinga/go-reactivex-programming-4a2d5e077ce9](https://medium.com/@jochasinga/go-reactivex-programming-4a2d5e077ce9)

- Reactive programming library in Go
- Adds ability for nodes to reactively take action based on what other nodes are placing in the data store(s)

## Further

This implementation could also prove to be a "closer to fundamentals" approach than relying on aging frameworks, such as Meteor.js. Such an implementation would reduce project/code fragmentation between this distributed scenario and the more "admin-panel-oriented" idea of the web/desktop version of this software.