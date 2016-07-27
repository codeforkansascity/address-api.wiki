## Annexations

# vacantparcels

|     Column    |            Type             | 
| ------------- | --------------------------- |
|  ogc_fid      | integer                     |
|  wkb_geometry | geometry(MultiPolygon,4326) | 
|  kivapin      | character varying           | 
|  apn          | character varying           | 
|  address      | character varying           | 
|  addr         | integer                     | 
|  fraction     | character varying           | 
|  prefix       | character varying           | 
|  street       | character varying           | 
|  street_type  | character varying           | 
|  suite        | character varying           | 
|  own_name     | character varying           | 
|  own_addr     | character varying           | 
|  own_city     | character varying           | 
|  own_state    | character varying           | 
|  own_zip      | character varying           | 
|  zoning       | character varying           | 
|  shape_length | double precision            | 
|  shape_area   | double precision            | 




# capitalprojects


|          Column          |             Type              |
| ------------------------ | ----------------------------- |
|  ogc_fid                 | integer                       |
|  wkb_geometry            | geometry(MultiPolygon,900914) |
|  project_id              | character varying             |
|  status                  | character varying             | =
|  construction_start      | timestamp with time zone      | =
|  current_phase           | character varying             | =
|  owning_department       | character varying             | =
|  address                 | character varying             |
|  city                    | character varying             |
|  state                   | character varying             |
|  zip_code                | character varying             |
|  contact                 | character varying             | =
|  contact_email           | character varying             |
|  contact_phone           | character varying             |
|  substantial_completion  | timestamp with time zone      |
|  constructing_department | character varying             |
|  jurisdiction            | character varying             | =
|  total_budget            | integer                       | =
|  percent_complete        | integer                       |
|  lastupdate              | timestamp with time zone      |
|  display                 | character varying             |
|  project_name            | character varying             |
|  project_status          | character varying             |
|  budget_source           | character varying             |
|  project_scope           | character varying             |
|  council_district        | character varying             |
|  type                    | character varying             |
|  shape_length            | double precision              |
|  shape_area              | double precision              |

# capitalprojects__attach

| ------------- | ----------------- |
|     Column    |       Type        |
| ------------- | ----------------- |
|  ogc_fid      | integer           |
|  rel_objectid | integer           |
|  content_type | character varying |
|  att_name     | character varying |
|  data_size    | integer           |
|  data         | bytea             |




Layer name: Annexations

Geometry: Multi Polygon

Temp Table Name: public.annexations

| field           | type                          |
| --------------- | ----------------------------- |
| id              | integer                       |
| sq_miles        | double precision               | 
| ordnum          | character varying               |
| ordacres        | double precision                |
| acres           | double precision                |
| annexation_year | integer                         |
| effectdate      | character varying               |
| authendate      | character varying               |
| annexationtype  | integer                         |
| sub_year        | character varying               |
| lastupdate      | timestamp with time zone        |

````
select ogc_fid, sq_miles, ordnum, ordacres, acres, annexation_year, effectdate, authendate, annexationtype, sub_year, lastupdate from public.annexations limit 10;

````

|  ogc_fid | sq_miles | ordnum | ordacres |  acres   | annexation_year | effectdate | authendate | annexationtype | sub_year | lastupdate |
| -------- | -------- | ------ | -------- | -------- | --------------- | ---------- | ---------- | -------------- | -------- | ----------- |
|        1 |     1.04 |        |        0 |   666.95 |            1853 |            |            |              1 |          | |
|        2 |      2.8 |        |        0 |  1794.56 |            1859 |            |            |              1 |          | |
|        3 |     1.42 |        |        0 |   906.57 |            1873 |            |            |              1 |          | |
|        4 |     7.94 |        |        0 |  5080.91 |            1885 | 7/21/1885  |            |              1 |          | |
|        5 |     6.35 |        |        0 |  4065.64 |            1897 |            |            |              1 | A        | |
|        6 |     7.09 |        |        0 |  4535.17 |            1897 |            |            |              1 | B        | |
|        7 |    27.31 |        |        0 | 17479.65 |            1909 |            |            |              1 | A        | |
|        8 |     5.85 |        |        0 |  3741.73 |            1909 |            |            |              1 | B        | |
|        9 |     3.08 | 8674   |        0 |  1971.51 |            1947 | 1/1/1947   |            |              1 |          


# areaplanboundaries

| ------------- | ------------------------------ |
| Column    |             Type              
| ------------- | ------------------------------ |
|  ogc_fid      | integer                       |
|  wkb_geometry | geometry(MultiPolygon,900914) | 
|  name         | character varying             | =
|  id_number    | integer                       | 
|  year         | integer                       | 
|  ord          | character varying             | =
|  implement    | character varying             | =
|  acres        | double precision              | =
|  lastupdate   | timestamp with time zone      | 
|  planurl      | character varying             | =
|  planurltext  | character varying             | =
|  notes        | character varying             | =
|  shape_length | double precision              | 
|  shape_area   | double precision              | 

````
SELECT name, implement, acres, planurltext, notes from areaplanboundaries limit 10;
````

|             name             | implement |     acres      |                  planurltext                   |            notes |
| ---------------------------- | --------- | -------------- | ---------------------------------------------- | ----------------------------- |
|  Longview                    |           |  7617.00737598 | Longview Area Plan Document                    | Residents south of Bannister .... |
|  Country Club/Waldo          |           |   4339.7118692 | Country Club/Waldo Area Plan Document          | |
|  Midtown/Plaza               |           |  4097.89967756 | Link to Other Area Plan Documents              | Plans are under development. ... |
|  Greater Downtown            | 2010-2011 |   5937.2596784 | Greater Downtown Area Plan Document            | |
|  Briarcliff/Winnwood         | 2010-2011 | 11787.37519378 | Briarcliff/Winnwood Area Plan Document         | |
|  Truman Plaza                |           |  5493.20832262 | Truman Plaza Area Plan Document                | |
|  Martin City/Richards-Gebaur | 2010-2011 |  7384.27090201 | Martin City/Richards-Gebaur Area Plan Document | |
|  Red Bridge                  |           | 12686.63093043 | Link to Other Area Plan Documents              | Plans are under development. ... |
|  Little Blue Valley          |           | 12407.33506949 | Little Blue Valley Area Plan Document          | |
|  Shoal Creek Valley          |           | 20295.71929274 | Shoal Creek Valley Area Plan Document          | |


# capitalprojects

| ------------------------ | ------------------------------+
|          Column          |             Type              | 
| ------------------------ | ------------------------------+
|  ogc_fid                 | integer                       |
|  wkb_geometry            | geometry(MultiPolygon,900914) | 
|  project_id              | character varying             | 
|  status                  | character varying             | =
|  construction_start      | timestamp with time zone      | =
|  current_phase           | character varying             | =
|  owning_department       | character varying             | =
|  address                 | character varying             | 
|  city                    | character varying             | 
|  state                   | character varying             | 
|  zip_code                | character varying             | 
|  contact                 | character varying             | =
|  contact_email           | character varying             | 
|  contact_phone           | character varying             | 
|  substantial_completion  | timestamp with time zone      | 
|  constructing_department | character varying             | 
|  jurisdiction            | character varying             | =
|  total_budget            | integer                       | =
|  percent_complete        | integer                       | 
|  lastupdate              | timestamp with time zone      | 
|  display                 | character varying             | 
|  project_name            | character varying             | 
|  project_status          | character varying             | 
|  budget_source           | character varying             | 
|  project_scope           | character varying             | 
|  council_district        | character varying             | 
|  type                    | character varying             | 
|  shape_length            | double precision              | 
|  shape_area              | double precision              | 

