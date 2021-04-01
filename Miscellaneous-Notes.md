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

Seems more like this app will be for a very specific shared group of people, rather than anyone having access to the information? There’s value in making places like first aid public, but that information could still be used for sabotage. So it seems like having everything private would be better. Plus, if somebody downloaded this app, chances are they were told about it. Because of that, there won't be many people who download this and then don't have anywhere to get a questionnaire link/text.

On second thought, if somebody is told about it over the internet, then they have knowledge of the app but no groups around them.
However, if i'm working directly with organizations, such as the BLM chapters or ACLU, then awareness is kinda controlled. 

Even so, there should be a screen somewhere about “talk to local leaders in your area about using this app for protests” in the event that they don’t know anybody that uses it.

The splash screen could be an input for a code? And a message about if you don't have a code? 

a code/link would be shared by an organizer, (how long till link expires? 30 seconds? would that still be too long? questionnaire also is a form of security against people who get link who aren't supposed to).

all pins, the questionnaire form, and related leaders/organizers will be linked by the access code.

Each leader can build their own questionnaire to vet people on their own to not only make sure that the wrong people aren’t coming but to make sure people are prepared. Only leaders and organizers can add pins. Leaders can assign roles within the group. 

share group by text???

in the end, people will sign up for a specific type of account (i.e. organizing a protest vs attending), for just now tho it'd be easier to hardcode phone ids from people i'm directly working with in a Users mongo collection.

after getting through the code and questionnaire, the user would have access to view all relevant pins.
possible long term organization features: announcements, chat

ability to have a "stream" pin? that is, somebody can share their location and use themselves/their phone as an always-up-to-date pin