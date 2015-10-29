Let’s say you have a dataset in CartoDB like this:

![](http://knreise.no/images/tutorial/cartodb.png)

And you want to add it as a dataset in a map through knreise-demonstratorer.

This tutorial shows you how that can be done in some simple steps. There are however some stuff I assume you have already done: setting up your local environment.  See [Getting started in the readme](https://github.com/knreise/demonstratorer/blob/master/README.md#development---getting-started) 


## Make your dataset in CartoDB public
1. Click “edit” and “Change Privacy” in CartoDB when viewing your dataset	
2. Choose “With link” and click “save settings”

## Set up a new demonstrator in knreise-demonstrator
Using your favorite text editor, navigate to the demonstratorer_content-folder, add two files: 
- breweries.js
- breweries.txt

Where **breweries** is the name of your demonstrator, your probably has a different name.

The content of breweries.txt is the description shoed in the splash screen, we'll leave it empty for now.

breweries.js is the JavaScript behind our map, make a first version that looks like this

    (function () {
        'use strict';

        var api = new KR.API({
            cartodb: {
                user: 'norkart'
            }

        });

        var datasets = [
            {
                name: 'Bryggerier',
                provider: 'Bryggerier',
                dataset: {
                    api: 'cartodb',
                    table: 'breweries'
                },
                isStatic: true,
                bbox: false
            }
        ];

        KR.setupMap(api, datasets, {
            title: title,
            bbox: '2.4609375,56.9449741808516,33.3984375,71.85622888185527',
            description: $('#description_template').html(),
            layer: 'norges_grunnkart'
        });

    }());


Keep things as they are for now, but change a few things: 
1. If you are using the knreise CartoDB-account, there is no need to set user: 'norkart' on the fifth line, knreise is the default user.
2. Change the name of the table in line 17 to your table name.


Then edit ```/build.config.js```, find the section called ```demonstrators``` and add something like:

    {
      id: 'breweries',
      name: 'Bryggerier',
      description: 'TEST'
    }

now run ```grunt demos```

And the demonstrator should be listed on localhost:8080. If you click it, You should see something like this:

![](http://knreise.no/images/tutorial/map1.png)

Here everything seems to work, but clicking on a feature doesn't seem to work

![](http://knreise.no/images/tutorial/map2.png)

This is because we expect some attributes to be set on our data, namely:

- title
- content
- thumbnail
- images

But our dataset does not expose these. We could rename the columns in cartoDb to macth the expexted names, but we could also use the 'columns'-parameter to the cartodb-dataset and do some renaming:
add line:

    dataset: {
        api: 'cartodb',
        table: 'breweries',
        columns: ['name as title', 'comment as content']
    },

![](http://knreise.no/images/tutorial/map3.png)

Now things looks better. Notice that the title shows up when you mouseover a marker as well.

## Changing colors
The default marker color is blue, but this can be changed using the style property:

        var datasets = [
            {
                name: 'Bryggerier',
                provider: 'Bryggerier',
                dataset: {
                    api: 'cartodb',
                    table: 'breweries',
                    columns: ['name as title', 'comment as content']
                },
                isStatic: true,
                bbox: false,
                style: {fillcolor: '#FF8000'}
            }
        ];

![](http://knreise.no/images/tutorial/map4.png)

#Clustering
To disable clustering, set cluster property to false

        var datasets = [
            {
                name: 'Bryggerier',
                provider: 'Bryggerier',
                dataset: {
                    api: 'cartodb',
                    table: 'breweries',
                    columns: ['name as title', 'comment as content']
                },
                isStatic: true,
                bbox: false,
                style: {fillcolor: '#FF8000'},
                cluster: false
            }
        ];


## Use images

We have a column named 'image', but using the above trick we can rename it to thumbnail, and add the thumbnail: true-property to the style, and we have images:

        var datasets = [
            {
                name: 'Bryggerier',
                provider: 'Bryggerier',
                dataset: {
                    api: 'cartodb',
                    table: 'breweries',
                    columns: ['name as title', 'comment as content', 'image as thumbnail']
                },
                isStatic: true,
                bbox: false,
                style: {fillcolor: '#FF8000', thumbnail: true},
                cluster: false
            }
        ];

![](http://knreise.no/images/tutorial/map5.png)

## Custom templates

But, we could do better, and add our own template for the dataset:
Go to ```/templates/datasets/``` and add a file, ```breweries.tmpl```

And then edit ```/build.config.js```, find demoDatasetTemplates and add ```breweries```

Finaly edit breweries.js again, add the template-property:

        var datasets = [
            {
                name: 'Bryggerier',
                provider: 'Bryggerier',
                dataset: {
                    api: 'cartodb',
                    table: 'breweries',
                    columns: ['name as title', 'image as thumbnail', '*']
                },
                isStatic: true,
                bbox: false,
                style: {fillcolor: '#FF8000', thumbnail: true},
                cluster: false,
                template: KR.Util.getDatasetTemplate('breweries')
            }
        ];

Your popup is now blank, but add html (and use <%= property %> to insert data from feature properties) to breweries.tmpl

Notice that I've changed the columns-property as well, to select all columns as well as the renaming.

Mine looks like this:

    <h3><%= title %></h3>

    <img class="fullwidth img-thumbnail" src="<%= image %>" />

    <address>
      <strong><%= title %></strong><br>
      <%= street %><br>
      <%= address %><br>
      <abbr title="Phone">P:</abbr> <%= phone %>
    </address>


    <a href="<%= website %>"><%= website %></a>

And this gives this result:

![](http://knreise.no/images/tutorial/map6.png)

## Limiting area
Yo don't want to show all of norway? Fine, limit your map to a bounding-box (see http://bboxfinder.com) 

If I set the bbox 10.162354,59.664273,11.205368,59.959135 (oslo area) in the call to KR.setupMap my map gets initially centered on that area. But, the api still loads everything from cartoDB

Add another parameter to the dataset: bbox: true

Now only breweries in the oslo area will show up. If you want to load new breweries when you pan the map, set isStatic to false.

It is also possible to substitute the bbox-parameter with either ```fylke``` or ```kommune```.

Here is kommune: '0602'

        KR.setupMap(api, datasets, {
            title: title,
            //bbox: '10.162354,59.664273,11.205368,59.959135',
            komm: '0602',
            description: $('#description_template').html(),
            layer: 'norges_grunnkart'
        });

![](http://knreise.no/images/tutorial/map7.png)


#Customizing splashscreen

Did you notice the parameters title and description passed to setupMap?

title is a global variable that matches the "name" you set in build.config.js, and ```$('#description_template').html()``` just gets the contents of breweries.txt. In additon you can provide a link to an image, using ```image```, so all this is tweakable:

        KR.setupMap(api, datasets, {
            title: 'My title',
            //bbox: '10.162354,59.664273,11.205368,59.959135',
            komm: '0602',
            image: 'http://baconmockup.com/300/200/',
            description: 'Long description here',
            layer: 'norges_grunnkart'
        });

![](http://knreise.no/images/tutorial/map8.png)


#more layers

Do you want another dataset in your map? Take a look at one of the other demonstrators and borrow the relevant code, adding wikipedia is simple:

    (function () {
        'use strict';

        var api = new KR.API({
            cartodb: {
                user: 'norkart'
            }

        });

        var datasets = [
            {
                name: 'Bryggerier',
                provider: 'Bryggerier',
                dataset: {
                    api: 'cartodb',
                    table: 'breweries',
                    columns: ['name as title', 'image as thumbnail', '*']
                },
                isStatic: true,
                bbox: true,
                style: {fillcolor: '#FF8000', thumbnail: true},
                cluster: false,
                template: KR.Util.getDatasetTemplate('breweries')
            },
            {
                name: 'Wikipedia',
                provider: 'Wikipedia',
                dataset: {
                    api: 'wikipedia'
                },
                template: KR.Util.getDatasetTemplate('wikipedia'),
                style: {template: true},
                minZoom: 13
            }
        ];

        KR.setupMap(api, datasets, {
            title: 'My title',
            komm: '0301',
            image: 'http://baconmockup.com/300/200/',
            description: 'Long description here',
            layer: 'norges_grunnkart'
        });

    }());

![](http://knreise.no/images/tutorial/map9.png)


##Known problems

remember to run ```grunt demos``` after changing your code


## The code for this tutorial is in the cdb_tutorial branch https://github.com/knreise/demonstratorer/tree/cdb_tutorial