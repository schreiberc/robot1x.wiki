## What is a Custom Endpoint
A Custom Endpoint is an endpoint defined by you the developer to perform a specific function not provided through Finglongers’ default endpoints.

As an example, perhaps the application you are building requires users to be able to upload excel files. There is no default functionality within Finglonger to facilitate this so creating a Custom Endpoint is the way to go.

In Finglonger Custom Endpoints are facilitated through the The Central Bureaucracy.


***


## The Central Bureaucracy
The Central Bureaucracy in simplest terms is the folder where the code for all of your custom endpoints will reside.  You can find it in the root of the Finglonger package.  The folder is named **central-bureaucracy** and in that folder is a file named **business-factory-example.php** which contains code for a trivial sample Custom Endpoint, the structure of which will be explained in the next section


***


## Structure of a Custom Endpoint in Finglonger
Finglonger is generally indifferent about how you structure your Custom Endpoints
In simplest terms, an Endpoint is identified by any function found within the “Central Bureaucracy” folder prepended with “fl_”.

Provided in the in the base Finglonger install (available here) is the trivial example shown below. You can find it “central-bureaucracy/business-factory-example.php”

``` php
function fl_simple_example_custom_endpoint(){
 return 'Bite my shiny metal....';
}
```

This Endpoint is accessible at [your-site-root]/service/simple-example-custom-endpoint and will return the following
``` javascript
{"status": "success","data":"Bite my shiny metal...", "message":"","execution-time":0.00255799293518}
```

You’ll notice a couple things.

First, the return value is accessible via the “data” property in the result JSON. This is not limited to scalar values anything that can be JSONified will work.

Second, in the final endpoint URL any “_” in the function name has been converted to a “-“. There is absolutely no logical reason for this. There is a long story you won’t care about as to why this is the case, but bottom line the next update of Finglonger will have this quirk removed. For now you’ll have to put up with it.

Finglonger includes two helper functions that can make writing your own custom Endpoints a bit easier, both of which are explained in the next section.


***


## Custom Endpoint Helper Functions
(coming soon)