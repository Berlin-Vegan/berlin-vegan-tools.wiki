# json format

## Locations
These fields are common for all location types.

Fieldname               | Datatype    | Comment
----------------------- | ----------- | -------
id                      | string      | unique id
name                    | string      | location name
street                  | string      | location street address
cityCode                | number      | location citycode
city                    | string      | location city
latCoord                | double      | gps lat position
longCoord               | double      | gps long position
telephone               | string      | telephone number
website                 | string      | webpage URL
email                   | string      | email address for location
otMon...otSun           | string      | opening/closing times, format: xx - xx
vegan                   | number      | 1 = omnivore, 2 = omnivore (vegan declared), 3 = vegetarian, 4 = vegetarian (vegan declared), 5 = 100% vegan, Berlin Vegan use only 2,4,5
comment                 | string      | description for location (german)
commentEnglish          | string      | description for location (english)

## Gastronomy locations

api-endpoint: http://www.berlin-vegan.de/app/data/GastroLocations.json

Fieldname               | Datatype    | Comment
----------------------- | ----------- | -------
reviewURL               | String      | web url to a review
district                | string      | district in the city
pictures                | stringarray | url to picture, width, height
publicTransport         | string      | public transport direction description
handicappedAccessible   | number      | handicapped accessible<sup>1</sup>
handicappedAccessibleWc | number      | wc is handicapped accessible<sup>1</sup>
dog                     | number      | dogs allowed<sup>1</sup>
childChair              | number      | child chair available<sup>1</sup>
catering                | number      | catering available<sup>1</sup>
delivery                | number      | delivery available<sup>1</sup>
organic                 | number      | mostly organic food<sup>1</sup>
seatsOutdoor            | number      | number of seats, -1 = unknown
seatsIndoor             | number      | number of seats indoor , -1 = unknown
wlan                    | number      | free wifi available<sup>1</sup>
glutenFree              | number      | gluten free food available<sup>1</sup>
tags                    | stringarray | used for type of location: Restaurant, Imbiss, Eiscafe, Cafe, Bar
openComment             | string      | description for location (german)
brunch                  | number      | brunch available <sup>1</sup>
breakfast               | number      | breakfast available <sup>1</sup>

<sup>(1)</sup> 1 = yes, 0 = no, -1 = unknown

## Shopping locations

api-endpoint: http://www.berlin-vegan.de/app/data/ShoppingLocations.json

Fieldname               | Datatype    | Comment
----------------------- | ----------- | -------
tags                    | stringarray | used for type of location: Bio, Backwaren,Eis, Kleidung
