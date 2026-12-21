---
title: Realtime APIs
---

Digitransit itself hosts an MQTT broker for fetching vehicle positions. Other types of real-time data are hosted by Digitransit stakeholders or their partners. The [getting started guide](./1-getting-started/) has more information on the available formats and APIs.

**Note:** service alerts, trip updates and occupancy information from vehicle positions are incorporated to the [routing API](../1-routing-api/). The routing API should provide enough prediction and alert data for most use cases.

## APIs

| API                                                | Description            |
|----------------------------------------------------|------------------------|
| [Vehicle positions](./vehicle-positions/)          | Provides positions (and events) from vehicles in [GTFS-RT](https://gtfs.org/documentation/realtime/feed-entities/vehicle-positions/) format and in a custom High-frequency positioning format. 
