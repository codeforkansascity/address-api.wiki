# Address Attributes

The API's all return the same information.  
The parts are:

* Method - `address-attributes`, `address-attributes-id`, `address-attributes-city-id`, `address-attributes-county-id`, 
* Version - `V0`
* Data -  Single Line Address, Address ID, City Address ID (KIVA), County Address ID (APN)
* City - Case insensitive
* State - Case insensitive, two character code

## Address as a single line - `address-attributes`
Street address without City and State.

The following example is for `210 W 19TH TER` in Kansas City, MO

````
http://dev-api.codeforkc.org//address-attributes/V0/210%20W%2019TH%20TER?city=Kansas%20City&state=mo
````

## Address ID `address-attributes-id`
The Address ID is the unique ID for an address in the Address API

The following example is for `25087`

````
http://dev-api.codeforkc.org//address-attributes-id/V0/25087?city=KANSAS%20CITY&state=MO
````

## City Address ID `address-attributes-city-id`
The City Address ID is the unique ID for an address within the City.

The following example is for Kansas City, MO, KIVA PIN `124911`

````
http://dev-api.codeforkc.org//address-attributes-city-id/V0/124911?city=KANSAS%20CITY&state=MO
````

## Neighborhood ID `address-by-neighborhood`
The Address By Neighborhood ID is the unique ID for all addresses within a particular neighborhood.

The following example is for the neighborhood of 'Kirkside`

````
http://dev-api.codeforkc.org//address-by-neighborhood/V0/Kirkside?city=&state=mo
````

## County Address ID `address-attributes-county-id`
The County Address ID is the unique ID for an address within the County.

The following example is for `JA29520250800000000`

````
http://dev-api.codeforkc.org//address-attributes-county-id/V0/JA29520250800000000?city=KANSAS%20CITY&state=MO
````


The following is what is returned for a good call from the above for examples

````
{
    "code":200,
    "status":"success",
    "message":"",
    "data":{        "id":25087,
        "single_line_address":"210 W 19TH TER, KANSAS CITY, MO",
        "street_number":"210",
        "pre_direction":"W",
        "street_name":"19TH",
        "street_type":"TER",
        "post_direction":null,
        "internal":null,
        "city":"KANSAS CITY",
        "state":"MO",
        "zip":"64108",
        "zip4":"",
        "longitude":"-94.5867908690",
        "latitude":"39.0903343205",
        "added":"2015-08-15 01:45:34.050583",
        "changed":"2015-08-19 19:02:14.326343",
        "city_id":124911,
        "city_land_use_code":"3120 - Light Industry \/ Storage \/ Distribution \/ Vehicle Sale\/Service",
        "city_land_use":"Industrial",
        "city_classification":"M1-5",
        "city_sub_class" :"M1",
        "city_nighborhood":"",
        "city_council_district":"4",
        "county_id":"JA29520250800000000",
        "census_block_2010_name":"Block 1017",
        "census_block_2010_id" :"1017",
        "census_track_name":"Census Tract 158",
        "census_track_id":"015800",
        "census_zip":"64108",
        "census_county_id" :"095",
        "census_county_state_id":"29",
        "census_longitude":"-94.586296",
        "census_latitude":"39.090057",
        "census_tiger_line_id" :"91445832"
    }
}
````

The following is returned for a address that a match was not found for:

````
{
    "code":404,
    "status":"error",
    "message":"Address not found",
    "data":[]
}
````

A HTTP Status of `404 NOT FOUND` is returned in the headers.