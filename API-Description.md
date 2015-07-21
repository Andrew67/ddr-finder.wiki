# locator.php #
All below descriptions are GET requests to locator.php with the given parameters, and JSON is returned as defined. Technically they're all returned as JSON strings since the PDO driver in PHP returns all results as strings by default.

## v1.1 (radius mode) ##
Use when what you have is the user's current location.

Input parameters:
```
lat (double): current user latitude
long (double): current user longitude
```
Returns results within +/- 0.5 degrees of the given coordinates.

Return values within items in JSON array:
```
id (int): ZIv arcade location id (can be used to pull up the information page)
name (string): name of arcade
city (string): city of arcade (e.g. "Raleigh, NC")
latitude (double): latitude of arcade
longitude (double): longitude of arcade
hasDDR (boolean): 0 for false, 1 for true, whether the arcade contains dance games (DDR/ITG/PIU)
distance (double): distance in km from input coordinates to arcade location coordinates
```

## v1.1 (box mode) ##
Use when what you have is a map view with corners.

Input parameters:
```
source (string): must be set to "android"
latlower (double): lower latitude boundary of bounding box
latupper (double): upper latitude boundary of bounding box
longlower (double): lower latitude boundary of bounding box
longupper (double): upper longitude boundary of bounding box
```
Where `abs(latupper - latlower) < 1` and `abs(longlower - longupper) < 1`.

Returns results within the bounding box coordinates.

Return values within items in JSON array:
```
id (int): ZIv arcade location id (can be used to pull up the information page)
name (string): name of arcade
city (string): city of arcade (e.g. "Raleigh, NC")
latitude (double): latitude of arcade
longitude (double): longitude of arcade
hasDDR (boolean): 0 for false, 1 for true, whether the arcade contains dance games (DDR/ITG/PIU)
```