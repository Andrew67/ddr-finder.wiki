# locator.php #
All below descriptions are GET requests to locator.php with the given parameters, and JSON is returned as defined. Technically they're all returned as JSON strings since the PDO driver in PHP returns all results as strings by default.
## v1.1 (radius mode) ##
Parameters:
```
lat (double): current user latitude
long (double): current user longitude
```
Returns results within +/- 0.5 degrees of the given coordinates.
Return values:
```
id (int): ZIv arcade location id (can be used to pull up the information page)
name (string): name of arcade
city (string): city of arcade (e.g. "Raleigh, NC")
latitude (double): latitude of arcade
longitude (double): longitude of arcade
hasDDR (boolean): 0 for false, 1 for true, whether the arcade contains dance games (DDR/ITG/PIU)
distance (double): distance in km from input coordinates to arcade location coordinates
```