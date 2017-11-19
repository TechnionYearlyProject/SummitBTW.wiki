# What is libosmscout?
Libosmscout is a C++ library for offline map rendering, routing and location lookup based on OpenStreetMap data.
For official sources regarding it, go to: [GitHub Link](https://github.com/Framstag/libosmscout), [Homepage](http://libosmscout.sourceforge.net/)

# Features
All basic features for
- importing OSM data
- quering the resulting database
- rendering fancy maps nobody have ever seen
- finding locations no one else could find
- and routing you to all these strange places

are implemented.

## Supported Platforms
- Linux (using gcc or clang, with cmake)
- Mac OS X (using XCode/clang)
- Windows (using VS / MINGW)
- Android (using Qt)

The compiler must support C++11.

## Routing
As well as the obvious routing by shortest way and fastest way, we are given support of some fancier options.

Routing profiles allow to define custom costs for individual way segments and areas. Provided implementations allow calculation of shortest and fastest route.

Routing profile supports custom max speed per way type, so you can define your own max speed values for each way type.

The routing takes into account - oneways, roundabouts, turn restrictions.
The routing **does not** take into account the traffic light waiting time, stop sign waiting time, and does not support time based routing.

Once a route is determined, we can display the route on the map.

### Routing API explained (briefly)
[osmscout::RoutingProfile](http://libosmscout.sourceforge.net/api-doc/html/classosmscout_1_1RoutingProfile.html) is an abstract interface for a routing profile. A routing profile decides about the costs of taking a certain way. It thus may hold information about how fast ways can be used, maximum speed of the traveling device etc.
We can implement this interface and determine our own costs for ways.

[osmscout::FastestPathRoutingProfile](http://libosmscout.sourceforge.net/api-doc/html/classosmscout_1_1FastestPathRoutingProfile.html) this is an example of a profile that defines costs based on the time the traveling device needs for a certain way resulting in the fastest path chosen (cost=distance/speedForWayType).

[osmscout::RoutingService](http://libosmscout.sourceforge.net/api-doc/html/classosmscout_1_1RoutingService.html) is an abstract class for routing algorithms. So to create our own routing algorithm, it will be best to inherit from this class.

[osmscout::SimpleRoutingService](http://libosmscout.sourceforge.net/api-doc/html/classosmscout_1_1SimpleRoutingService.html) is a simple implementation of osmscout::RoutingService. It recieves an osmscout::RoutingProfile instance for its routing capabilities.

## Map Rendering
Rendering is supported with multiple backends, such as Qt, cairo and agg.

The rendering can draw:
- nodes
- ways
- multiple lines per way
- labels on top of the way
- plates on top of way (render motorway numbers)
- areas

We can handle layers, and draw symbols and external images on top with a simple API.
[Render on top of the map](http://libosmscout.sourceforge.net/tutorials/renderonmap/)

# osmscout-server
osmscout-server offers a HTTP interface to libosmscout databases compatible to common online providers. Can be used on desktop or mobile.
[GitHub Link](https://github.com/rinigus/osmscout-server), [User's Guide](https://rinigus.github.io/osmscout-server/en/)

