markdown
# Coding Standards: Airport Management System (PHP)

## Naming Conventions

### Variable Name
Variables should be in lowerCamelCase.

Example:

php
$flightSchedule;  
$passengerCount;  
$isFlightDelayed = true;   


### Constants Name
Constants should be in ALL_CAPS_WITH_UNDERSCORES

Example:

php
define('MAX_FLIGHT_CAPACITY', 200);  
define('AIRPORT_CODE', 'JFK');


### Method Name
Method names should be in lowerCamelCase.

Example:

php
function calculateDistance() {   
     echo "Calculating distance...";    
}


### Package and Module Names
Package or module names should be in lowercase_with_underscores.

Example:

php
namespace flight_operations;    
namespace passenger_management;


### Class Name
Class names should use PascalCase.

Example:

php
class FlightSchedule {   
    public function __construct() {
        $this->flightId = null;
    }   
}


### Exception Names
Exception names should use PascalCase with "Exception" suffix if applicable.

Example:

php
class FlightNotFoundException extends Exception {
}


## Indentation

Use 4 spaces per indentation level.

Example:

php
if ($thisIsOneThing &&
    $thatIsAnotherThing) {
    doSomething();     
}
```
```