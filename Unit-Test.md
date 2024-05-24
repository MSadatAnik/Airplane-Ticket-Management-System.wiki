# Tool Used: PHPUnit

## Overview 
PHPUnit is a unit testing framework for PHP that is inspired by JUnit. It supports test automation, sharing of setup and teardown code, aggregation of tests into collections, and independence of the tests from the reporting framework. PHPUnit helps ensure that individual units of code (e.g., functions, classes) work as expected.

## Text Fixture
A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.

## Text Suite
A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.

## Text Runner
A test runner is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

## PHPUnit Installation

To install PHPUnit, you typically use Composer, the dependency manager for PHP. Here are the steps to install PHPUnit using Composer:

1. **Install Composer**: If you haven't already installed Composer, you can do so by following the instructions on the [Composer website](https://getcomposer.org/download/).

2. **Create a `composer.json` file (optional)**: If you haven't already set up a `composer.json` file for your project, create one in the root directory of your project. This file specifies the dependencies for your project. If you already have a `composer.json` file, you can skip this step.

    ```json
    {
        "require-dev": {
            "phpunit/phpunit": "^9.0"
        }
    }
    ```

    This `composer.json` file specifies that PHPUnit is a development dependency (`require-dev`), and it should install version 9 or higher (`^9.0`) of PHPUnit.

3. **Install PHPUnit**: Run the following command in your terminal or command prompt in the root directory of your project:

    ```bash
    composer require --dev phpunit/phpunit
    ```

    This command tells Composer to install PHPUnit as a development dependency for your project.

4. **Verify PHPUnit installation**: After installation, you can verify that PHPUnit is installed correctly by running the following command:

    ```bash
    ./vendor/bin/phpunit --version
    ```

    This command should output the version of PHPUnit you installed.

That's it! PHPUnit is now installed and ready to use in your PHP project. You can start writing tests using PHPUnit.

## Summary 

This guide provides an overview of how to use PHPUnit for unit testing in PHP. It covers key concepts such as test fixtures, test cases, test suites, and test runners, and includes a basic example to demonstrate these concepts. By following these steps, you can write and run unit tests for your PHP code using PHPUnit, ensuring your code works as expected.

## Example
### Main Function
```
    //function for creating new flight
    function createFlight($adminName,$departure,$destination,$fTime,$fDate,$availableSeats,$economySeats,$businessSeats,$firstClassSeats,$pilot,$airHostess1,$airHostess2,$con)
    {
       

        $query="INSERT INTO flight (adminName,departure, destination, fDate, fTime, totalSeats,economySeats,businessSeats,firstClassSeats,pilot,airHostess1,airHostess2)
                VALUES ('$adminName','$departure', '$destination', '$fDate', '$fTime', '$availableSeats', '$economySeats', '$businessSeats', '$firstClassSeats','$pilot','$airHostess1','$airHostess2')";

        /*if(mysqli_query($con,$query) == TRUE) {
            return"Flight created successfully!";
        } else {
            return "Error: <br>" . $con->error;
        }*/
        if($con->query($query)) {
            
            return"Flight created successfully!";
        } else {
            return "Error: <br>";
        }
    }

```
### Unit Test

```

public function testCreateFlightSuccess()
    {
        
        //creating mock database
        $con = $this->createMock(mysqli::class);
        $con->expects($this->once())
            ->method('query')
            ->withAnyParameters()  // Simulate any query being executed
            ->willReturn(true);     // Simulate successful query execution

        // Define test data
        $adminName = "admin";
        $departure = "NYC";
        $destination = "LAX";
        $fTime = "10:00:00";
        $fDate = "2024-06-01";
        $availableSeats = 100;
        $economySeats = 50;
        $businessSeats = 30;
        $firstClassSeats = 20;
        $pilot = "1";
        $airHostess1 = "2";
        $airHostess2 = "3";



        // Call the function with test data and injected connection
        $flight = new flight;

        $result = $flight->createFlight($adminName, $departure, $destination, $fTime, $fDate, $availableSeats, $economySeats, $businessSeats, $firstClassSeats, $pilot, $airHostess1, $airHostess2, $con);
        $this->assertEquals("Flight created successfully!",$result);//checking expected and actual output
    }
```

## ScreenShot


![Screenshot 2024-05-24 203544](https://github.com/MSadatAnik/Airplane-Ticket-Management-System/assets/140901874/9ac8e9a9-4357-4fe9-8d78-35d43f6a35fc)
