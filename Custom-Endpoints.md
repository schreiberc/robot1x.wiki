## What is a Custom Endpoint
A Custom Endpoint is an endpoint defined by you the developer to perform a specific function not provided through Finglongers’ default endpoints.

As an example, perhaps the application you are building requires users to be able to upload excel files. There is no default functionality within Finglonger to facilitate this so creating a Custom Endpoint is the way to go.

In Finglonger Custom Endpoints are facilitated through the The Central Bureaucracy.

## The Central Bureaucracy
The Central Bureaucracy in simplest terms is the folder where the code for all of your custom endpoints will reside.  You can find it in the root of the Finglonger package.  The folder is named **central-bureaucracy** and in that folder is a file named **business-factory-example.php** which contains code for a trivial sample Custom Endpoint, the structure of which will be explained in the next section

## Structure of a Custom Endpoint in Finglonger
Finglonger is generally indifferent about how you structure your Custom Endpoints
In simplest terms, an Endpoint is identified by any function found within the “Central Bureaucracy” folder prepended with “fl_”.

Provided in the in the base Finglonger install (available here) is the trivial example shown below. You can find it “central-bureaucracy/business-factory-example.php”

``` php
function fl_simple_example_custom_endpoint(){
 return 'Bite my shiny metal....';
}
```