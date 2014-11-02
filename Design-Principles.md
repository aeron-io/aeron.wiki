To achieve low-latency with minimal variance, while achieving high throughput, it is important to define a set of design principles that guide the development. When a trade off is required then the design principles help guide the decision in choosing between competing alternatives.

Many design principles come to bear on any implementation. Not all design principles require trade-offs but many do. The following set of design principles are key to the design of Aeron and the likely to drive most trade-offs. When two or more design principles conflict with each other then the one with the highest rank wins.

1. [Garbage free in steady state running](Design-Principles#garbage-free-in-steady-state-running)
1. [Apply Smart Batching in the message path](apply-smart-batching-in-the-message-path)
1. [Wait-free algorithms in the message path](Design-Principles#wait-free-algorithms-in-the-message-path)
1. [Non-blocking IO in the message path](Design-Principles#Non-blocking-IO-in-the-message-path)
1. [No exceptional cases in the message path](Design-Principles#no-exceptional-cases-in-the-message-path)
1. [Apply the Single Writer Principle](Design-Principles#apply-the-Single-Writer-Principle)
1. [Prefer unshared state](Design-Principles#prefer-unshared-state)
1. [Strict Separation of Concerns](Design-Principles#strict-separation-of-concerns)
1. [Avoid unnecessary data copies](Design-Principles#avoid-unnecessary-data-copies)

### Garbage free in steady state running

Stuff

### Apply Smart Batching in the message path

Stuff

### Wait-free algorithms in the message path

Stuff

### Non-blocking IO in the message path

Stuff

### Strict Separation of Concerns

Stuff

### Apply the Single Writer Principle

Stuff

### Prefer unshared state

Stuff

### No exceptional cases in the message path

Stuff

### Avoid unnecessary data copies

Stuff
