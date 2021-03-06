### This doc holds notes that will eventually be sorted in to proper Issues. Think of it as a very informal backlog. 😅


***

* Only refresh a subset of pins per pin addition per user 
  * How would this work if somebody isn't using geolocation? Would they have to at least give a zipcode? Would it be of within the viewport of the map (from the clients perspective)?
* Implement a heatmap for pins (before you get too close to an area, state "12 pins here" so something similar)
* Implement a filterable list of all pins 
* User can route from their location to a pin
  * Active pins on the map will impact route logic (if there are police in the middle of a route, don't route them through the police)

* Should there be a mongodb equivalent of a linkage table for Pins?