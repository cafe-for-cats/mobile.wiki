### This doc holds notes that will eventually be sorted in to proper Issues. Think of it as a very informal backlog. 😅


***

* Only refresh a subset of pins per pin addition per user 
  * How would this work if somebody isn't using geolocation? Would they have to at least give a zipcode? Would it be of within the viewport of the map (from the clients perspective)?
* Implement a heatmap for pins (before you get too close to an area, state "12 pins here" so something similar)
* Implement a filterable list of all pins 
  * Pins will be filterable based on location, nearby city infrastructure, and time added.
  * Most likely server-side filtering and pagination(?) because this will be a lot of pins.
* User can route from their location to a pin
  * Active pins on the map will impact route logic (if there are police in the middle of a route, don't route them through the police)


***

* Understanding the needs of the niche:
  * People at protests will be in a state of heightened awareness, or even shock. The app should be built around these things (possibly sacrifice sleek look in favor of usability? also revisit 'Add a Pin' mockups).
  * Users would need up to date location routing based on the pins in their area.
  * Network performance should be considerate of phone data plan usages.
  * Users will need to be aware of the nearby city infrastructure.
  * Users may be coming in from out of town, being in an unfamiliar place.


* Should there be a mongodb equivalent of a linkage table for Pins?

***

*** discord notes ***

Seems more like this app will be for a very specific shared group of people, rather than anyone having access to the information? There’s value in making places like first aid public, but that information could still be used for sabotage. Plus, if somebody downloaded this app, chances are they were told about it.

There should be a screen somewhere about “talk to local leaders in your area about using this app for protests” in the event that they don’t know anybody that uses it.

Each leader can build their own questionnaire to vet people on their own to not only make sure that the wrong people aren’t coming but to make sure people are prepared. Only leaders and organizers can add pins. Leaders can assign roles within the group. 

share group by text???