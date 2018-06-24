Hello all! If you are new to SummitBTW, this is the place for you to be. Just keep on reading, and in minutes you will know exactly what SummitBTW is all about.

## contents
- [The Problem](#the-problem)
- [What Is BTW?](#what-is-btw)
- [Other Applications](#other-applications)
    - [Problems of other Applications](#problems-of-other-applications)
    - [Our Solution](#our-solution)

## The Problem
Driving is an essential part of every man’s life. Almost every day we use are driving a car or using public transportation. The influence of efficient traffic control and flow on our lives is huge. The immediate impact is of course saving time in driving and prevent wasting time on the roads. But less obvious implications are also environmental and economical.
Pollution caused by congested conditions is much higher, compared to uncongested conditions. Pollution is known to be a major public-health issue. Moreover it is known cause cancer and lunge diseases. In addition, high pollution has also an environmental impact. This is including damage to other living creatures such as livestock, plants and even bacteria.
In addition, there is also an economical influence to increasing traffic flow and reduce congestion. One such example is employment growth.
Reducing waiting time in urban roads is a major goal for many applications and organizations. 

## What Is BTW?

Our project implements a smart city with simulated traffic, city hall interface, testing environment and a scheduling algorithm for the traffic lights. The entire project is written in python and uses open source projects such as SUMO and TraCI. Our scheduling algorithm is based on an academic paper that addresses the same problem.
Evaluating our scheduling algorithm showed a significant improvement in traffic throughput and waiting time of smart cities compared to non-smart cities. In addition, we showed our scheduling algorithm is better than a simple scheduling algorithm that utilizes the data from the smart city’s sensors in a simple way.

## Other Applications

Applications to minimize one’s driving time are already exist. A few examples are Waze and Google Maps. These applications are designed to save the driving time for a single person. These applications are used by millions of users and do their job very good.

### Problems of other Applications
One problem with their approach is the “local” approach to minimize driving time, i.e. minimize a single driver’s driving time. There are many factors which cannot be controlled and overcome by this approach. Among these factors are traffic accidents, bad traffic flow on the road and many more.
Therefore the “local” approach is inherently limited and cannot increase the traffic flow by a massive scale. A different approach is called for to improve the traffic flow not of a single driver but of much bigger scale.
The eager supporters of the local approach could claim that a central computer taking into account millions of “local” users, could increase traffic flow by massive scale. As a consequence, and no new approach is needed.
The problem with the previous claim is that the influence of the drivers is inherently limited to change the traffic flow. Of course, the impact of millions of drivers on the traffic flow is incredible, but will always be limited and relies on non-reliable individuals. Therefore it’s inevitable that a new approach to increase traffic flow is needed.

### Our Solution
One such approach is the “global” approach. This approach, taking into account the traffic flow of many drivers but not as many individuals but as one mass. An implementation of this approach is a “smart city”. A smart city is a city that controls its traffic flow with the use of modern technology such as clever hardware (e.g. sensors) and software (e.g. clever traffic control algorithms).
The main example of a smart city’s functionality is a sophisticated control of the city’s traffic lights. Traffic lights are a major bottle neck in most cities. However, the vast majority of cities aren’t trying to optimize the traffic flow in traffic-lighted junctions.
Since a clever traffic light control influence all the drivers as one mass, it has the ability to significantly increase the traffic flow in the city. We all have encountered terribly scheduled traffic lights that cause major traffic jams that could have been easily avoided.
This is exactly what a smart city is trying to change. Such cities understood the importance of efficient traffic light scheduling in order to reduce traffic jams and overall driving time.
controlled by a computer brain. The sensors’ purpose is to supply the input to the computer brain of the junction, e.g. how many vehicles are in each lane, how many crossing the junction per each second and so on. The computer brain’s purpose is to decide the best traffic light scheduling at any moment.
However, single junction optimizations aren’t enough. A smart city also optimizes the traffic flow of many junctions. This is achieved by a communications between the different junctions (directly between them or indirectly via a central computer).