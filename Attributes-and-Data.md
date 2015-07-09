This is a preliminary listing of Attributes and Data associated with each attribute. It does not include everything that will be in the final version and does not represent the final structure of the data. One of our current considerations is _identification vs attribution vs data_.

## Address Data

### Census
They have a new [API](http://uscensusbureau.github.io/citysdk/) and some [old docs](http://www.census.gov/data/developers/data-sets.html) about APIs.  
Also of interest will be the Census Bureau [Relationship Files](http://www.census.gov/geo/maps-data/data/relationship.html) which include the relationship of Census tabulation geography to zip code.
- Block
- Block Group
- Census Tract
- Census Neighborhood

### City
- Block 
- Neighborhood 
- School Dist 
- Voting Dist 
- Fire EMS Dist 
- Zoning 
- Neighorhood Assoc. 
- Police Dist 
- Homeowners Assoc.
- Tax Dist 
 - TIFF
 - CID 
 - TDD
 - PSFF
- Area Plan
- Council Dist
- Zip 
- Parcel 
 - Kiva Pin
- Land Use Code

### County
- Liens
 - Tax
 - Mechanic
- APN

### Other Jurisdictions
- Historic Preservation/property
- Flood Plane
- Political Districts
- Owner

### Historical Data
- Address Mergers

## Data Over Time
Another major consideration is how to store past data and the source of the data. Since much of the data is volatile we need to identify which data changes frequently and which data will stay the same over long periods of time. Ideally we would store a snapshot of the data every x amount of months as well. Solutions discussed included dumping the data to an SVN and uploading it to github, a Google Drive, Socrates.

## Data Not Specific to one Address
Some data is not associated with a specific address but is considered useful to have.

- Owner Data
 - Name
 - Address?
- Unassociated Data
 - Zoning Code Definitions
- Metadata
 - Source of Data
 - Date and Time of Data Retrieval