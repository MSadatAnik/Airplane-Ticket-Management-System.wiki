

#  Coding Standards: Airport Management System (PHP)

## Naming Conventions:

1. Variable Name: _Variables should be in lowerCamelCase._
>  Example:
```
$flightSchedule;  
$passengerCount;  
$isFlightDelayed = true;   
```

2. Constants Name: _Constants should be in ALL_CAPS_WITH_UNDERSCORES_
>  Example:
```
define('MAX_FLIGHT_CAPACITY', 200);  
define('AIRPORT_CODE', 'JFK');
```
3. Method Name: _Method names should be in lowerCamelCase._
>  Example:
```
function calculateDistance() {   
     echo "Calculating distance...";    
}
```
4. Package and Module Names: _Package or module names should be in lowercase_with_underscores._
>  Example: 
```
namespace flight_operations;    
namespace passenger_management;
```

5. Class Name: _Class names should use PascalCase._
>  Example:
```
class FlightSchedule {   
    public function __construct() {
        $this->flightId = null;
    }   
}
```
6. Exception Names: _Exception names should use PascalCase with "Exception" suffix if applicable._
>  Example:
```
class FlightNotFoundException extends Exception {
}
```


## Indentation:

_Use 4 spaces per indentation level._
> Example:
```
if ($thisIsOneThing &&
    $thatIsAnotherThing) {
    doSomething();     
}
```