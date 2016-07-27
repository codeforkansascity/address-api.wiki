## Annexations
Layer name: Annexations
Geometry: Multi Polygon

Temp Table Name: public.annexations

--------------- | ----------------------------- |
field           | type                          |
--------------- | ----------------------------- |
id              | integer                       |
sq_miles        | double precision              |  
ordnum          | character varying             |  
ordacres        | double precision              |  
acres           | double precision              |  
annexation_year | integer                       |  
effectdate      | character varying             |  
authendate      | character varying             |  
annexationtype  | integer                       |  
sub_year        | character varying             |  
lastupdate      | timestamp with time zone      |  
--------------- + ----------------------------- |

````
select ogc_fid, sq_miles, ordnum, ordacres, acres, annexation_year, effectdate, authendate, annexationtype, sub_year, lastupdate from public.annexations limit 10;

````

-------- | -------- | ------ | -------- | -------- | --------------- | ---------- | ---------- | -------------- | -------- | -----------
 ogc_fid | sq_miles | ordnum | ordacres |  acres   | annexation_year | effectdate | authendate | annexationtype | sub_year | lastupdate 
-------- | -------- | ------ | -------- | -------- | --------------- | ---------- | ---------- | -------------- | -------- | -----------
       1 |     1.04 |        |        0 |   666.95 |            1853 |            |            |              1 |          | 
       2 |      2.8 |        |        0 |  1794.56 |            1859 |            |            |              1 |          | 
       3 |     1.42 |        |        0 |   906.57 |            1873 |            |            |              1 |          | 
       4 |     7.94 |        |        0 |  5080.91 |            1885 | 7/21/1885  |            |              1 |          | 
       5 |     6.35 |        |        0 |  4065.64 |            1897 |            |            |              1 | A        |
       6 |     7.09 |        |        0 |  4535.17 |            1897 |            |            |              1 | B        | 
       7 |    27.31 |        |        0 | 17479.65 |            1909 |            |            |              1 | A        | 
       8 |     5.85 |        |        0 |  3741.73 |            1909 |            |            |              1 | B        | 
       9 |     3.08 | 8674   |        0 |  1971.51 |            1947 | 1/1/1947   |            |              1 |          | 


# areaplanboundaries

------------- | ------------------------------+
    Column    |             Type              |
------------- | ------------------------------+
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 name         | character varying             | =
 id_number    | integer                       | 
 year         | integer                       | 
 ord          | character varying             | =
 implement    | character varying             | =
 acres        | double precision              | =
 lastupdate   | timestamp with time zone      | 
 planurl      | character varying             | =
 planurltext  | character varying             | =
 notes        | character varying             | =
 shape_length | double precision              | 
 shape_area   | double precision              | 

````
SELECT name, implement, acres, planurltext, notes from areaplanboundaries limit 10;
````

            name             | implement |     acres      |                  planurltext                   |            notes
---------------------------- | --------- | -------------- | ---------------------------------------------- | -----------------------------
 Longview                    |           |  7617.00737598 | Longview Area Plan Document                    | Residents south of Bannister ....
 Country Club/Waldo          |           |   4339.7118692 | Country Club/Waldo Area Plan Document          |
 Midtown/Plaza               |           |  4097.89967756 | Link to Other Area Plan Documents              | Plans are under development. ...
 Greater Downtown            | 2010-2011 |   5937.2596784 | Greater Downtown Area Plan Document            |
 Briarcliff/Winnwood         | 2010-2011 | 11787.37519378 | Briarcliff/Winnwood Area Plan Document         |
 Truman Plaza                |           |  5493.20832262 | Truman Plaza Area Plan Document                |
 Martin City/Richards-Gebaur | 2010-2011 |  7384.27090201 | Martin City/Richards-Gebaur Area Plan Document |
 Red Bridge                  |           | 12686.63093043 | Link to Other Area Plan Documents              | Plans are under development. ...
 Little Blue Valley          |           | 12407.33506949 | Little Blue Valley Area Plan Document          |
 Shoal Creek Valley          |           | 20295.71929274 | Shoal Creek Valley Area Plan Document          |


# capitalprojects

------------------------ | ------------------------------+
         Column          |             Type              | 
------------------------ | ------------------------------+
 ogc_fid                 | integer                       |
 wkb_geometry            | geometry(MultiPolygon,900914) | 
 project_id              | character varying             | 
 status                  | character varying             | =
 construction_start      | timestamp with time zone      | =
 current_phase           | character varying             | =
 owning_department       | character varying             | =
 address                 | character varying             | 
 city                    | character varying             | 
 state                   | character varying             | 
 zip_code                | character varying             | 
 contact                 | character varying             | =
 contact_email           | character varying             | 
 contact_phone           | character varying             | 
 substantial_completion  | timestamp with time zone      | 
 constructing_department | character varying             | 
 jurisdiction            | character varying             | =
 total_budget            | integer                       | =
 percent_complete        | integer                       | 
 lastupdate              | timestamp with time zone      | 
 display                 | character varying             | 
 project_name            | character varying             | 
 project_status          | character varying             | 
 budget_source           | character varying             | 
 project_scope           | character varying             | 
 council_district        | character varying             | 
 type                    | character varying             | 
 shape_length            | double precision              | 
 shape_area              | double precision              | 

# capitalprojects__attach

------------- | ------------------+
    Column    |       Type        | 
------------- | ------------------+
 ogc_fid      | integer           |
 rel_objectid | integer           | 
 content_type | character varying | 
 att_name     | character varying | 
 data_size    | integer           | 
 data         | bytea             | 

# citylimit

------------- | ------------------------------+
    Column    |             Type              |  
------------- | ------------------------------+
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# councildistricts

-------------------- | ----------------------------- |
       Column        |             Type              |
-------------------- | ----------------------------- |
 ogc_fid             | integer                       |
 wkb_geometry        | geometry(MultiPolygon,900914) | 
 district            | character varying             | 
 acres               | double precision              | 
 lastupdate          | timestamp with time zone      | 
 districtordinal     | character varying             | 
 districtordinalabbr | character varying             | 
 indistrict          | character varying             | 
 indistricttitle     | character varying             | 
 atlarge             | character varying             | 
 atlargetitle        | character varying             | 
 shape_length        | double precision              | 
 shape_area          | double precision              | 

# councildistricts_2001

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 district     | character varying             | 
 acres        | double precision              | 
 ord_no       | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# councildistricts_2010

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 district     | character varying             | 
 acres        | double precision              | 
 ord_no       | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# countyboundary

------------- | ----------------------------- |
    Column    |             Type              |
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 countyname   | character varying             | 
 countycode   | character varying             | 
 statecode    | character varying             | 
 statename    | character varying             | 
 stateabbrev  | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# federalhomeloanbankareas

------------- | ----------------------------- | 
    Column    |             Type              |
------------- | ----------------------------- | 
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 areaname     | character varying             | 
 description  | character varying             | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# greenimpactzone

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# incentivecommunityimprove

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 name         | character varying             | 
 ordnum       | character varying             | 
 cid_id       | integer                       | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# incentiveenterprisezones

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 zone_name    | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# incentivenbhdimprovedistrict

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 name         | character varying             | 
 ord_num      | character varying             | 
 ord_name     | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# incentivenbhdimproveprogram

------------- | ----------------------------- | 
    Column    |             Type              | 
------------- | ----------------------------- | 
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 name         | character varying             | 
 boundary     | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# incentiveplannedindustrialexp

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 name         | character varying             | 
 ordnum       | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# incentivetaxincrementfinancing

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 name         | character varying             | 
 ordnum       | character varying             | 
 status       | character varying             | 
 amendment    | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# incentivetransdevelopdistrict

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 name         | character varying             | 
 ordnum       | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# incentiveurbanredevelopment353

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 projno       | integer                       | 
 caseno       | character varying             | 
 ord          | integer                       | 
 z353         | character varying             | 
 location     | character varying             | 
 abatement    | character varying             | 
 pilots       | character varying             | 
 initial_1    | timestamp with time zone      | 
 initial_ap   | character varying             | 
 current_abmt | character varying             | 
 description  | character varying             | 
 acres        | double precision              | 
 x            | double precision              | 
 y            | double precision              | 
 lastupdate   | timestamp with time zone      | 
 status       | character varying             | 
 ordnum       | character varying             | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# incentiveurbanrenewal

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 name         | character varying             | 
 ordnum       | character varying             | 
 lastupdate   | timestamp with time zone      | 
 status       | character varying             | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# inspectionareas

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 nbhid        | integer                       | 
 nbhname      | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# landmarkkcregister

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 d_or_s       | character varying             | 
 name         | character varying             | 
 abbrname     | character varying             | 
 cncl_dist    | character varying             | 
 address      | character varying             | 
 date_list    | character varying             | 
 architect    | character varying             | 
 date_const   | character varying             | 
 case_no      | character varying             | 
 status       | character varying             | 
 register     | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# landmarknationalregister

----------------- | ----------------------------- |
      Column      |             Type              | 
----------------- | ----------------------------- |
 ogc_fid          | integer                       |
 wkb_geometry     | geometry(MultiPolygon,900914) | 
 name             | character varying             | 
 abbrname         | character varying             | 
 cncl_dist        | character varying             | 
 address          | character varying             | 
 date_list        | timestamp with time zone      | 
 architect        | character varying             | 
 yearconstruction | character varying             | 
 register         | character varying             | 
 lastupdate       | timestamp with time zone      | 
 shape_length     | double precision              | 
 shape_area       | double precision              | 

# landuseplanningareas

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 id           | integer                       | 
 name         | character varying             | 
 status       | character varying             | 
 resolution   | character varying             | 
 date_        | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# maintenancedistricts_pw

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 district     | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# minorhomerepairprogramtargets

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 name         | character varying             | 
 lastupdate   | timestamp with time zone      | 
 status       | character varying             | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# neighborhoodactionplanareas

--------------- | ----------------------------- |
     Column     |             Type              | 
--------------- | ----------------------------- |
 ogc_fid        | integer                       |
 wkb_geometry   | geometry(MultiPolygon,900914) | 
 actionplanarea | character varying             | 
 lastupdate     | timestamp with time zone      | 
 shape_length   | double precision              | 
 shape_area     | double precision              | 

# neighborhoodcensus

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 nbhid        | double precision              | 
 nbhname      | character varying             | 
 rate         | double precision              | 
 color        | double precision              | 
 x            | double precision              | 
 y            | double precision              | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# neighborhoodorganizationsncsd

--------------- | ----------------------------- |
     Column     |             Type              | 
--------------- | ----------------------------- |
 ogc_fid        | integer                       |
 wkb_geometry   | geometry(MultiPolygon,900914) | 
 organizationid | integer                       | 
 datechange     | timestamp with time zone      | 
 grouptitle     | character varying             | 
 boundn         | character varying             | 
 bounds         | character varying             | 
 boundw         | character varying             | 
 bounde         | character varying             | 
 lastupdate     | timestamp with time zone      | 
 status         | character varying             | 
 grouptype      | character varying             | 
 groupid        | integer                       | 
 groupwebsite   | character varying             | 
 groupdesc      | character varying             | 
 shape_length   | double precision              | 
 shape_area     | double precision              | 

# parks

------------------ | ----------------------------- |
      Column       |             Type              | 
------------------ | ----------------------------- |
 ogc_fid           | integer                       |
 wkb_geometry      | geometry(MultiPolygon,900914) | 
 parktype          | character varying             | 
 parkname          | character varying             | 
 parklocation      | character varying             | 
 bookparkname      | character varying             | 
 bookacres         | double precision              | 
 bookacrescommment | character varying             | 
 bookroadway       | double precision              | 
 benefitdistrict   | character varying             | 
 region            | character varying             | 
 council           | character varying             | 
 developed         | integer                       | 
 yearacquired      | integer                       | 
 inkcmo            | integer                       | 
 lastupdate        | timestamp with time zone      | 
 shape_length      | double precision              | 
 shape_area        | double precision              | 

# pointsofinterest

------------- | ------------------------ |
    Column    |           Type           | 
------------- | ------------------------ |
 ogc_fid      | integer                  |
 wkb_geometry | geometry(Point,900914)   | 
 category     | character varying        | 
 type         | character varying        | 
 name         | character varying        | 
 location     | character varying        | 
 place        | character varying        | 
 county       | character varying        | 
 x            | double precision         | 
 y            | double precision         | 
 url          | character varying        | 
 lastupdate   | timestamp with time zone | 

# policedistricts

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 district     | integer                       | 
 sector       | integer                       | 
 division     | integer                       | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# policedivisions

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 division     | integer                       | 
 divisionname | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# policesectors

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 sector       | integer                       | 
 division     | integer                       | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# riverslakes

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# solidwastecollectionzones

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 zone         | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# spatial_ref_sys

---------- | ----------------------- |
  Column   |          Type           |
---------- | ----------------------- |
 srid      | integer                 |
 auth_name | character varying(256)  | 
 auth_srid | integer                 | 
 srtext    | character varying(2048) | 
 proj4text | character varying(2048) | 

# specialreviewdistricts

------------- | ----------------------------- |
    Column    |             Type              | 
------------- | ----------------------------- |
 ogc_fid      | integer                       |
 wkb_geometry | geometry(MultiPolygon,900914) | 
 srd_name     | character varying             | 
 ord_no       | character varying             | 
 lastupdate   | timestamp with time zone      | 
 shape_length | double precision              | 
 shape_area   | double precision              | 

# streetimpactfeedistricts

-------------- | ----------------------------- |
    Column     |             Type              | 
-------------- | ----------------------------- |
 ogc_fid       | integer                       |
 wkb_geometry  | geometry(MultiPolygon,900914) | 
 lastupdate    | timestamp with time zone      | 
 impactfeezone | character varying             | 
 shape_length  | double precision              | 
 shape_area    | double precision              | 

# streetlights

-------------- | ------------------------ |
    Column     |           Type           | 
-------------- | ------------------------ |
 ogc_fid       | integer                  |
 wkb_geometry  | geometry(Point,900914)   | 
 map_number    | character varying        | 
 pole_material | character varying        | 
 pole_type     | character varying        | 
 special_notes | character varying        | 
 cart_id       | character varying        | 
 lastupdate    | timestamp with time zone | 

# swewatershedboundary

--------------- | ----------------------------- |
     Column     |             Type              | 
--------------- | ----------------------------- |
 ogc_fid        | integer                       |
 wkb_geometry   | geometry(MultiPolygon,900914) | 
 watershed_name | character varying             | 
 watershed_area | integer                       | 
 lastupdate     | timestamp with time zone      | 
 publication    | character varying             | 
 shape_length   | double precision              | 
 shape_area     | double precision              | 

# vacantparcels

------------- | --------------------------- |
    Column    |            Type             | 
------------- | --------------------------- |
 ogc_fid      | integer                     |
 wkb_geometry | geometry(MultiPolygon,4326) | 
 kivapin      | character varying           | 
 apn          | character varying           | 
 address      | character varying           | 
 addr         | integer                     | 
 fraction     | character varying           | 
 prefix       | character varying           | 
 street       | character varying           | 
 street_type  | character varying           | 
 suite        | character varying           | 
 own_name     | character varying           | 
 own_addr     | character varying           | 
 own_city     | character varying           | 
 own_state    | character varying           | 
 own_zip      | character varying           | 
 zoning       | character varying           | 
 shape_length | double precision            | 
 shape_area   | double precision            | 

# zoning

------------------- | ----------------------------- |
       Column       |             Type              | 
------------------- | ----------------------------- |
 ogc_fid            | integer                       |
 wkb_geometry       | geometry(MultiPolygon,900914) | 
 classification     | character varying             | 
 landuse            | character varying             | 
 ord_no             | character varying             | 
 classification_old | character varying             | 
 mapped_date        | timestamp with time zone      | 
 ord_date           | timestamp with time zone      | 
 lastupdate         | timestamp with time zone      | 
 classification2    | character varying             | 
 classification3    | character varying             | 
 classification4    | character varying             | 
 classification5    | character varying             | 
 classification1    | character varying             | 
 shape_length       | double precision              | 
 shape_area         | double precision              | 

# zoningoverlaydistricts

---------------- | ----------------------------- |
     Column      |             Type              | 
---------------- | ----------------------------- |
 ogc_fid         | integer                       |
 wkb_geometry    | geometry(MultiPolygon,900914) | 
 classification  | character varying             | 
 landuse         | character varying             | 
 overlaydistrict | character varying             | 
 lastupdate      | timestamp with time zone      | 
 name            | character varying             | 
 ord_no          | character varying             | 
 ord_date        | timestamp with time zone      | 
 shape_length    | double precision              | 
 shape_area      | double precision              | 

