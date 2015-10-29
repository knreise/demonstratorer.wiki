Let’s say you have a dataset in CartoDB like this:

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


