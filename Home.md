> This wiki is a work in progress that may potentially go nowhere. Please check the commit history to see when this was last updated and take this with the appropriate number of grains of salt accordingly.
> 
> If you were looking for my old Journey to Dev guide, a guide for what you need to learn to get your first software developer job, see here: https://github.com/aussio/Journey-to-Dev/wiki .

# Distributed Systems

The goal of this wiki is to encompass my notes on "System Design" topics. If I don't take my own notes, I will be hard-pressed to retain the knowledge. You can find all of this sort of information in much more detail over [in this impressive repo](https://github.com/donnemartin/system-design-primer).

## Definition
> A collection of independent computers that appear to its users as one computer.<sup>2</sup>

* The computers operate concurrently
* The computers fail independently
* The computers do not share a global clock

# Scaling Storage

## Databases

Reads or Writes?

Reads: Read replication 
* Pros:
    * more reads
* Cons:
    * Loss of consistency - not guaranteed that when you write then read, you get what you wrote. At least some delay.
    * Not large scale of writes. Some scale since reads are offloaded, but not a ton of scale for writes.

Writes: Sharding
* Pros:
    * Can scale writes up
* Cons:
    * Can't perform relational queries (joins) across shards

## Consistent Hashing
.... stuff

## CAP Theorum
See: [CAP Theorum](./Databases)

# Scaling Computation
MapReduce stuff. https://en.wikipedia.org/wiki/MapReduce

* [Spark](https://spark.apache.org/) - A nicer API over MapReduce
* [Hadoop](https://hadoop.apache.org/) - MapReduce on distributed data
* [Kafka](https://kafka.apache.org/) - streams that are not necessarily stored somewhere yet

# Scaling Messages
Mostly a bunch of pub-sub stuff of different patterns to scale it's bum off. Similar to how the GOF defined OOP design patterns, [Enterprise Integration Patterns](https://camel.apache.org/components/latest/eips/enterprise-integration-patterns.html) is the defacto source of messaging patterns.

* [RabbitMQ](https://www.rabbitmq.com/)
* [Kafka](https://kafka.apache.org/documentation/#introduction)

---
<sup>1</sup> [YouTube: Distributed Systems in One Lesson by Tim Berglund](https://www.youtube.com/watch?v=Y6Ev8GIlbxc)
<sup>2</sup> [Andrew Tanenbaum](https://en.wikipedia.org/wiki/Andrew_S._Tanenbaum)