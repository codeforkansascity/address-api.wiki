This is a list of proposed functions for the API.

## Questions/ToDo
- [ ] Conventions for naming, what do we want?
- [ ] How to implement in a RESTful manor
- [ ] Now to pass parameters

## Inspiration

* [cfapi](https://github.com/codeforamerica/cfapi)
* [Census API](http://www.census.gov/data/developers/data-sets/Geocoding-services.html)
* [GitHub API Pagination](https://developer.github.com/guides/traversing-with-pagination/)
* [Best Practices for Designing a Pragmatic Restful API](http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api)

## External Facing Functions

These are rough drafts meant to be changed.

### Normalize Address 
`normalizeaddress(string address)` 

_Example Usage:_

`normalizeaddress('210 W 19th Terr KCMO')`

`normalizeaddress('210 West 19th Terrace, Kansas City, MO, 64083')`

_Returns:_

normalize address in json format

_Considerations:_

Should we have a normalizeStringAddress and normalizeAddress 
where normalize address would take the parts of an address.

### Get Address Info 
`getaddressinfo(string address)` 

_Example Usage:_

`getaddressinfo('210 W 19th Terr KCMO')`

`getaddressinfo('210 West 19th Terrace, Kansas City, MO, 64083')`

_Returns:_

full information related to that address in json format

_Considerations:_

Best method to Normalize the address?

### Get Addresses Within Range
`getaddresseswithinrange(lat, long, radius)`

_Example Usage:_

`getaddresseswithinrange(39.090327,-94.586784, 50)`

_Returns:_

information about every address within a radius around the central coordinates

_Considerations:_

What unit do we use for the radius and what shape? Should shape be defined?

### Get Addresses In
`getaddressesin('state or zip', 'city', 'street')`

_Example Usage:_


`getaddressesin('Kansas', 'Kansas City')`

`getaddressesin('Missouri')` or `getaddressesin('64108')`

`getaddressesin('Missouri', 'Kansas City', 'W 19th Terrace')`

`getaddressesin('64108', 'Kansas City', 'W 19th Terrace')`

_Returns:_

information about every address within the designated location
