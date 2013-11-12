This page attempts to collect the current state of proposed or existing extensions/modifications/etc for representing paratransit/flexible route/demand-response/etc transportation services in [GTFS](https://developers.google.com/transit/gtfs/).

Sources for this is the [GTFS proposed changes site](https://sites.google.com/site/gtfschanges/) and discussions on the [gtfs-changes mailing list](https://groups.google.com/forum/?fromgroups=#!forum/gtfs-changes).

A summary of what seems to have been proposed at various times is:

1. add new location_type to stops.txt for a service area, plus an areas.txt or polygons.txt to define them
1. add fields to routes.txt or trips.txt to define "hail-a-ride" routes or sections of routes
1. extend pickup_type and drop_off_type in stops.txt to trips.txt or routes.txt to indicate no fixed stops on trip/route
1. add field to routes.txt for reservations lead time
1. add reservations url to agency.txt
1. represent DRT service in existing trips.txt, stop_times.txt, etc (sounds kludgy)
1. represent deviated fixed route similarly (also sounds kludgy)
1. eligibility (actually no concrete proposal, and may need to just wait on the fare working group)

# On the GTFS proposed changes site:

There actually do not seem to be any outstanding proposals on the list related to this.  Seems to me some of the items below should really be on the list as outstanding proposals.

# From the gtfs-changes mailing list:

In reverse-chron order:

## Feb 28 2012

https://groups.google.com/d/msg/gtfs-changes/JqmjN9M2EJ4/imDssy02DeYJ

(started by T Sobota, answered by Brian Ferris)

### Schedule

> \#1 When do riders board the bus?  Is there a fixed schedule?  A flexible schedule?  A completely ad-hoc on-demand schedule?

....

> You can probably due a lot with a combination of frequencies.txt and some rough timing estimates in stop_times.txt but maybe we need more?  I don't have any concrete proposals here.

### Stops/boarding

> \#2 Where do riders board the vehicle?  It could be a fixed stop, a flexible service area (defined by a centroid or a polygon), or any point along a fixed route.

...

> Regarding stops, I think Tim's proposal and Aaron's original proposal are the most obvious ways to tackle some of the key representations.  To handle flexible zones, we add a new "location_type" value in stops.txt to indicate that this stop represents the center of a service area instead of a fixed stop.  I'd actually argue against using "2" because this is already in use by a number of agencies for modeling entrances in GTFS (whether that ultimately makes it into the spec is still an open question).  Maybe "3" instead?
>
> In addition, I'd riff on Aaron's original proposal and add a "areas.txt" file that would allow an agency to define the actual area covered by a flex zone.  Something like:
>
> stop_id,area_pt_lat,area_pt_lon,area_pt_sequence
>
> Similar to shapes.txt, except keyed by stop_id and defining a polygonal area instead of a shape.  Not every agency would want to or even be able to define such flex areas, but I know a number of the UK agencies already have this info and it'd be nice to show to riders / integrate into routing algorithms potentially.
>
> Regarding routes where you can board or alight at any point. this seems like a good candidate for a new field in routes.txt or trips.txt.  Something like "flexible_pickup" and "flexible_drop_off", where 0 is the current default behavior of pickup / drop off only at stops, while 1 could indicate anywhere along the route.  Some agencies have been working around this current limitation of the spec by just injecting extra stops, but that definitely seems like a hack ;)

### How do riders coordinate with the agency? 

> \#3 How do riders coordinate with the agency?  Is it a matter of flagging the operator?  Calling ahead?

...

> we already have a mechanism for tackling #3 of sorts in stop_times.txt pickup_type and drop_off_type that allow you to specify that a stop must be coordinate with the driver or perhaps with the agency in advance.  There's probably an argument for specifying these flags in trips.txt or routes.txt, especially in cases where a route or trip doesn't have stops in the traditional sense.

## April 2009

https://groups.google.com/d/msg/gtfs-changes/xI7MfzPQVUs/BVmq82K9PPwJ

## Describing availability/eligibility

Aaron:

> Representing general service dial-a-ride or flexible service and paratransit dial-a-ride or flexible service would require identical GTFS capabilities to describe the time/day and area bounds of available service.  For paratransit/ADA service, individual elderly/disabled, etc. eligibility requirements would also need to be included.
> 
> Seeing this overlap, I suggest we work together for to develop one proposal for a GTFS modification to enable describing day / time and service area bounds for dial-a-ride and flex route services.  The proposal could include the capability to describe elegibility requirements for paratransit services, or that could be added later.

## Mar 2009

https://groups.google.com/forum/#!topic/gtfs-changes/zBhhIXked7g/discussion

Started by Aaron Antrim.  Lots of items.

### Define service areas for DRT or flexible routes in shapes.txt or a new polygons.txt

Aaron:

> Add a shape_id field to stops.txt.  shape_id would reference a shape in shapes.txt.  Shapes referenced by a stops.txt record would be treated as closed polygons that indicate the bounds of a service area for dial-a-ride or flex route service.  Referencing demand service bounds through stops.txt would mean the existing zone_id field in stops.txt could be used in defining fare_rules for travel between demand response service, or fixed route service zones
> - shape_dist_traveled would be ignored for every stop_times.txt row that references a stop which references a polygonal zone.

Joe Hughes:

> It's clear that we'd need some way to represent polygons for flexible coverage areas.  Rather than overloading shapes.txt (which comes close to acting as a way to define route patterns), it'd probably be better to add a new "polygons.txt" file for representing closed regions/shapes

### Add route_type values for non-fixed-route

Aaron:

> - modification of route_type field based on existing proposal (http://tinyurl.com/dkz7by) with the addition of values for dial-a-ride, deviated fixed route, and point deviation.

### Reservations lead time

Aaron:
> - addition of adv_reservation_secs field to routes.txt that indicates how soon reservations must be made for travel on the service in seconds.

### change meaning of value 2 for pickup_type and drop_off_type

Aaron:

> - change meaning of value 2 for pickup_type and drop_off_type to "Advance reservations required," rather than "Must phone agency…," because more agencies are looking into, or implementing web-based reservation systems

### reservations url

Aaron:

> - incorporate proposal similar to proposal for agency_ticket_url (http://tinyurl.com/c547mk) to enable advance reservations for a demand response trip through an agency's own web-based system

### Representing common forms of service in GTFS

Aaron:

> - A general dial-a-ride service could be described by a trip with only two stop times, both of which reference stop locations that include a shape_id for polygonal bounds (dwh: or polygon ID).  A row in frequency.txt would indicate the bounds of service hours.
>
> - A deviated fixed route trip could be described by stop_times.txt rows that reference discrete stop locations interspersed with rows that reference polygonal bounds.
