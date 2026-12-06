# UFC Streaming Simulation

A discrete-event network simulation of UFC fight-night streaming traffic using **OMNeT++**, developed for **CPE 345 — Modeling and Simulation** at Stevens Institute of Technology.

## Project overview

Live sporting events can generate substantial demand for streaming services. This project models viewer requests for video chunks, a shared server bottleneck, and two downstream server paths to investigate how increasing traffic affects network performance and how faster service can mitigate congestion.

This is a simulation of streaming infrastructure, not a functional video-streaming website or an official UFC service.

## Network architecture

```mermaid
flowchart LR
    A[Viewer requests] --> B[Main server queue]
    B --> C[Round-robin router]
    C --> D[Normal server]
    C --> E[Backup server]
    D --> F[Completed requests]
    E --> F
```

The model uses the OMNeT++ queueing library's Source, Queue, Router and Sink modules. All three queues have a configured capacity of 100, and the router distributes jobs using round-robin routing. Arrival and service intervals are exponentially distributed. Each simulation has a 300-second time limit.

## Traffic scenarios

| Scenario | Maximum jobs | Mean interarrival time | Mean arrival rate |
| --- | ---: | ---: | ---: |
| LowTraffic | 500 | 1.2 s | 0.83 jobs/s |
| MediumTraffic | 1,000 | 0.7 s | 1.43 jobs/s |
| HighTraffic | 1,500 | 0.4 s | 2.50 jobs/s |
| OverloadedTraffic | 2,000 | 0.25 s | 4.00 jobs/s |
| ImprovedServer | 2,000 | 0.25 s | 4.00 jobs/s |

The baseline main server has a mean service time of 0.4 seconds, and each downstream server has a mean service time of 0.5 seconds. The ImprovedServer scenario reduces those values to 0.25 and 0.3 seconds, respectively, while retaining the overloaded traffic demand.

## Performance analysis

The simulation is intended to compare:

- End-to-end request delay and queue waiting time
- Queue occupancy and congestion
- Dropped requests and completed-request throughput
- Server utilization and the impact of service capacity improvements

These are analysis objectives, not measured results. The repository currently contains the model and configuration but no exported simulation results.

## Repository contents

| File | Purpose |
| --- | --- |
| [.ned file](.ned%20file) | Network topology and module connections |
| [.ini file](.ini%20file) | Simulation parameters and traffic scenarios |
| README.md | Project documentation |

## Getting started

1. Install [OMNeT++](https://omnetpp.org/) and open its IDE.
2. Create an OMNeT++ project and ensure the bundled queueing library (queueinglib) is available and referenced by your project.
3. Copy the contents of the provided files into `UFCStreamingSimulation.ned` and `omnetpp.ini`, respectively.
4. If your OMNeT++ version requires named configuration sections, change the scenario headers to the form `[Config LowTraffic]`, `[Config MediumTraffic]`, and so on.
5. Build the project, run the desired configuration, and use the OMNeT++ Results Analysis tools to compare scenarios.

The repository does not include a standalone executable or a complete IDE project; the required queueing library must be configured locally.

## Technologies and concepts

OMNeT++ · NED · INI configuration · Discrete-event simulation · Queueing theory · Round-robin load balancing · Exponential arrival and service processes · Network performance modeling

## Project team

- Joshua An
- Stylianos Angelidis
- Christian Arroyo

Academic project — May 2026.
