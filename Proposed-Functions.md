This is a list of proposed functions for the API and if they have been implemented yet

### External Facing Functions

- [ ] __Get Address Info__

`getaddressinfo(string address)` 

_Example Usage:_

`getaddressinfo('210 W 19th Terr KCMO')`

`getaddressinfo('210 West 19th Terrace, Kansas City, MO, 64083')`

_Returns:_

full information related to that address in json format

_Considerations:_

Best method to Normalize the address?

- [ ] __Get Addresses Within Range__
`getaddresseswithinrange(lat, long, radius)`

_Example Usage:_

`getaddresseswithinrange(39.090327,-94.586784, 50)`

_Returns:_

information about every address within a radius around the central coordinates

_Considerations:_

What unit do we use for the radius and what shape? Should shape be defined?

- [ ] __Get Addresses In__
`getaddressesin('state or zip', 'city', 'street')`

_Example Usage:_


`getaddressesin('Kansas City', 'Kansas')`

`getaddressesin('Missouri')` or `getaddressesin('64108')`

`getaddressesin('Missouri', 'Kansas City', 'W 19th Terrace')`

`getaddressesin('64108', 'Kansas City', 'W 19th Terrace')`

_Returns:_

information about every address within the designated location
