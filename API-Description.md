# locator.php #
All below descriptions are GET requests to locator.php with the given parameters, and JSON is returned as defined. Technically they're all returned as JSON strings since the PDO driver in PHP returns all results as strings by default. v1 APIs will only return ZIv-sourced data, while v2 will provide more options.

## v1.1 (radius mode) ##
Use when what you have is the user's current location.

Input parameters:
```
lat (double): current user latitude.
long (double): current user longitude.
```
Returns results within +/- 0.5 degrees of the given coordinates.

Return values within items in JSON array:
```
id (int): ZIv arcade location id (can be used to pull up the information page).
name (string): name of arcade.
city (string): city of arcade (e.g. "Raleigh, NC").
latitude (double): latitude of arcade.
longitude (double): longitude of arcade.
hasDDR (boolean): 0 for false, 1 for true, whether the arcade contains dance games (DDR/ITG/PIU).
distance (double): distance in km from input coordinates to arcade location coordinates.
```

## v1.1 (box mode) ##
Use when what you have is a map view with corners.

Input parameters:
```
source (string): must be set to "android". The presence of this field determines box mode.
latlower (double): lower latitude boundary of bounding box.
latupper (double): upper latitude boundary of bounding box.
longlower (double): lower latitude boundary of bounding box.
longupper (double): upper longitude boundary of bounding box.
```
Where `abs(latupper - latlower) < 1` and `abs(longlower - longupper) < 1`.

Returns results within the bounding box coordinates.

Return values within items in JSON array:
```
id (int): ZIv arcade location id (can be used to pull up the information page).
name (string): name of arcade.
city (string): city of arcade (e.g. "Raleigh, NC").
latitude (double): latitude of arcade.
longitude (double): longitude of arcade.
hasDDR (boolean): 0 for false, 1 for true, whether the arcade contains dance games (DDR/ITG/PIU).
```

## v2.0 (multi-source mode) ##
Use when you want data from a different source than ZIv. v2 output is not compatible with v1 clients, as the base JSON is an object containing metadata.

Input parameters:
```
source* (string): comma-separated list of source aliases to request data from (currently valid are "ziv" and "navi"), or the value "all". The server is not required to return data from all the requested sources, but must at least return from the first item in the list. "all" is an alias for "ziv", in that case. The presence of this field determines v2.0 output.
lat (double): current user latitude. The presence of this field determines radius mode.
long (double): current user longitude. Required when lat is specified.
latlower (double): lower latitude boundary of bounding box. Required for box mode if lat is not present.
latupper (double): upper latitude boundary of bounding box. Required for box mode.
longlower (double): lower latitude boundary of bounding box. Required for box mode.
longupper (double): upper longitude boundary of bounding box. Required for box mode.

* This value can be provided either via a cookie or a GET parameter. GET value takes priority over cookie.
In box mode, `abs(latupper - latlower) < 1` and `abs(longlower - longupper) < 1` must hold true.
```
Return value is a JSON structure, the top level is as follows:
```
error (string, optional): only element present when HTTP status code is 4XX. String explanation of the error condition.
sources (array, see below): array of metadata about the sources used in the creation of the result.
locations (array, see below): array of arcade locations.
```