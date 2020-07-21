# Types of load balancing
**Which layer?**
* [Layer 4](https://www.nginx.com/resources/glossary/layer-4-load-balancing/) - Load balancing using the network information only. This is largely outdated and irrelevant as modern commodity hardware is powerful enough to perform Layer 7 load balancing efficiently. 
* [Layer 7](https://www.nginx.com/resources/glossary/layer-4-load-balancing/) - Load balancing using all of the information within the request (e.g. url, headers, cookies). In modern times, this is nearly always the type of load balancing used.

**Strategies**
* Random - seldom used as RNG can be unlucky. Usually the most "random" method is the even distribution from the round robin strategy.
* Round robin - Shuffle out the requests like you're playing cards, one to each backend server in turn. This can lead to issues with session affinity and overloading of a particular backend server by chance.
* Sticky sessions / session afinity - Send the same user's requests to the same backend server. This allows the session data on the server and the caches to be reused as the user is not bouncing to different backend servers. The alternative to this would be to use a distributed, shared session database.
* Load-based - It is possible to keep healthcheck metrics from all of your backend servers such that your load balancer is able to send requests to the least-worked server at any given time.

## Internal vs external load balancers
All of the load balancer services through the major cloud providers have a notion of "external" and "internal" load balancers. This basically boils down to internet-facing (external) and non-internet-facing (internal). This section covers when you would use each type.

<img src="https://res.cloudinary.com/https-auss-io/image/upload/v1595363784/code%20snippets/Screen_Shot_2020-07-21_at_3.36.05_PM_wtjec2.png" width="400"/>

Imagine the above common architecture. The Client connects to the Web Servers through an internet-facing (external) load balancer. The web application needs to reach out to two other internal API's. Those API's also are horizontally scaled and as such have multiple "web servers" of their own. Which server does the application reach out to for each API.

Just like your users treat yourapplication.com as if it were a single server by interfacing with your external load balancer, your internal applications and API's should have load balancers as well so that the various layers of your application are able to talk to one another as if each layer were a single server.

This is where internal load balancers come in. Basically, you'll place an internal load balancer in front of every layer of your application that you wish to horizontally scale but still communicate as if they were one entity. In general this will be every API and microservice.

<sub>Google has a really long article [here](https://cloud.google.com/load-balancing/docs/internal/) if you'd like to read WAY more.</sub>

# How to register backend servers to your load balancer
So we know we need a load balancer, but how do we tell our load balancer that it should route to servers A, B, and C? This configuration is different for every technology stack. In general, you want to look for however you're able to automate the adding and removing of servers from your load balancer to make things easier for future-you.

In Google Cloud, a load balancer routes to a given [instance group](https://cloud.google.com/compute/docs/instance-groups/) and servers added or removed from the group are automatically added and removed from the load balancer.

Kubernetes has a similar setup and makes this problem super easy with it's ["service"](https://kubernetes.io/docs/concepts/services-networking/service/) concept.

When rolling your own load balancing, using a service registry and the load balancing tooling combined can be nice (though more complicated of course than hard-coding the backends) like [HAProxy + Consul](https://learn.hashicorp.com/consul/integrations/haproxy-consul).

# Load balancing as a service choices
* [Amazon Elastic Load Balancer](https://aws.amazon.com/elasticloadbalancing/)
* [Google Cloud Load Balancer](https://cloud.google.com/load-balancing/)
* [Azure Load Balancer](https://azure.microsoft.com/en-us/services/load-balancer/)
* [CloudFlare load balancing](https://developers.cloudflare.com/spectrum/getting-started/load-balancer/)

A lot of these LBaaS offerings also give you [anycast DNS](https://en.wikipedia.org/wiki/Anycast) alongside it. This allows you to setup very simple DNS, but have the requests routed in a CDN-like fashion to the nearest hosts.

# Roll your own load balancing
* [HAProxy](https://www.haproxy.org/) - defacto load balancing software
* [Traefik](https://docs.traefik.io/) - Meant for routing requests to the appropriate service, as opposed to horizontal scaling.
* [Envoy](https://www.envoyproxy.io/) - A microservices "service mesh" - helps with networking and service discovery in a microservices architecture.