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


## Relational Data (Advanced)
If you have a table that contains a foreign key from another table, you can structure your resources to retrieve the information you want.

For example, if you have a table called brands and a table called cars. Your car table may have a foreign key of brand_id to associated with the specific brand.