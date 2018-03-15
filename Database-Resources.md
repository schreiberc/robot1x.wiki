## Creating database data
Create a new table in phpMyAdmin. Name it whatever is appropriate for your content. It requires a auto increment key and some form of content row. See sample below.

Insert some content into your database.


***


## Adding your resource in MOM
Login to the MOM panel using the credentials you set during the setup process. Click on resources in the left hand nav. You should see your table under the available resource tab.

Click create on your resource.

On the resource page you will see a GET, POST & DELETE toggle for each user type that exists.

Open is the free user type that you don't need to be logged-in to see. Toggle the GET switch on for open and click save.

You can now navigate to finglonger/services/{your-resource} and should see the dummy content you populated earlier.

You can also test the GET request right from that page using the big GET button under the test the response section.


***


## Calling the resource in your App
Inside your javascript application its as simple as adding an AJAX call to the resource you created.
Example: (replace {your-resource} with one from your active resource tab in MOM) 
``` javascript
$.ajax({
   url: "api/service/{your-resource}",
   dataType: 'json'
}).done(function(data) {        
   console.log(data);
});
```


***


## Relational Data
If you have a table that contains a foreign key from another table, you can structure your resources to retrieve the information you want.

For example, if you have a table called brands and a table called cars. Your car table may have a foreign key of brand_id to associated with the specific brand. Your two tables might look like this.

**Brands**

brand_id | label
-------- | ---------
1 | Toyota
2 | Honda

**Cars**

car_id   | label     | brand_id
-------- | --------- | -----------
1 | Corolla | 1
2 | Civic | 2

If your foreign key is set you can hit /service/brands and retrieve all brands and cars under that brand
``` json
{
   "status":"success",
   "data":[
      {
         "brand_id":1,
         "label":"Toyota",
         "cars":[
            {
               "car_id":1,
               "label":"Corolla",
               "brand_id":1
            }
         ]
      },
      {
         "brand_id":2,
         "label":"Honda",
         "cars":[
            {
               "car_id":2,
               "label":"Civic",
               "brand_id":2
            }
         ]
      }
   ],
   "message":"",
   "execution-time":0.0037739276886
}
```

Alternatively you can also hit the cars resource and restrict the list based on brand_id like this:
/service/cars?brand_id=1
``` json
{
   "status":"success",
   "data":[
      {
         "car_id":1,
         "label":"Corolla",
         "brand_id":1
      }
   ],
   "message":"",
   "execution-time":0.00375914573669
}
```
