In the current system their are two databases.  
One for spatial data `code4kc` and the for attributes `address_api`.
The `address_api` is where most of the data that the API is from.

The best place to see how the `address_api` tables relate to each other is in `src/Code4KC/Address/Address.php` in SQL stored in `VAR $base_sql` and it's join statement:

````
FROM city_address_attributes c
LEFT JOIN address_keys k ON k.city_address_id = c.id
LEFT JOIN address a on a.id = k.address_id
LEFT JOIN census_attributes b ON b.city_address_id = k.city_address_id
LEFT JOIN county_address_attributes j ON j.id = k.county_address_id
LEFT JOIN county_address_data cd ON cd.id = k.county_address_id
````

It is used by the function `Address::get_attributes($address_id)` which is called by most of the API's that return a single
property.  See `webroot/index.php` function `get_address_attributes()`.

![address_api database doc for v0](http://address-api.codeforkc.org/images/database_v0_address_api.png)

As you can see `address_keys` is the glue of the database being in the center of things.

Comments on design:

* The `county_address_data` and `county_address_attributes` should of been one table.
  Early on this was some discussion of what is an attribute and what is data....
* To add a new attribute we have to add the attribute to the city or county table.
* To help identify the *source* of the data we have created the the city, county, and census tables, which is poor.
* Please list more




