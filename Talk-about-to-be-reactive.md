# Talk about to be reactive


Play! framework is reactive. Thats why exists this post here. PLay is reactive because of .....


## Combinations of reactive approaches.

Which reactive approaches can we combina with which other ones ?

| | Reactive Extensions | Reactive Streams | Vert.X (Verticles) | Actor model |
| --- | --- | --- | --- | --- |
| **Reactive Extensions** | x | OK | OK | OK |
| **Reactive Streams** | OK | x | OK | OK |
| **Vert.X (Verticles)** | OK | OK | x | possible with adaptor between them |
| **Actor model** | OK | OK | possible with adaptor between them | x |

## Reactive manifesto and  reactive approaches

[Reactive manifesto](http://www.reactivemanifesto.org/) defines what does it mean be reactive. How this manifesto meets reactive approaches ?

| | Reactive Extensions | Reactive Streams | Vert.X (Verticles) | Actor model |
| --- | --- | --- | --- | --- |
| **Responsive** | OK | OK | OK | OK |
| **Resilient (Fault tolerant)** | OK | OK (+ backpressure) | OK | OK |
| **Elastic (scalable)** | up to deployment | up to deployment | OK |OK |
| **Message driven** | x | x | OK | OK |

