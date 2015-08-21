# How to setup the environment and make changes to AmigoCloud-js

## Setting up the environment

You should already have pip, virtualenv and npm installed.

Clone the project

    git clone https://github.com/amigocloud/amigocloud-js.git some_folder

Create a pip virtual environment

    virtualenv amigoenv

Activate you virtual environment

    source amigoenv/bin/activate

Install nodeenv

    pip install nodeenv

Bind the nodeenv environment to your virtualenv

    nodeenv -p

Install the grunt command line interface

    npm install -g grunt-cli

Move to the frontend root and install the dependencies in package.json

    cd some_folder
    npm install

Once you have made all the new changes, you can generate the new amigocloud.js, amigocloud.css files and the minified versions by running:

    grunt

# Making changes

## Updating existing functionality or fixing bugs

All the functions that are part of AmigoCloud-js are located in the /src folder, if you want to improve some existing function you should do it in this files. Running the grunt task will join all these files together.

## Adding new functions in the L.amigo object

If you're adding completely new functionality you should add it under a new attribute in the src/amigocloud.js file. Lets say your adding the newMethods attribute:

First you should add it in its own file like:

    src/new-methods.js

Add it in src array inside the Gruntfile.js file:

    src: [
        ...
        'src/new-methods.js',
        ...
        'src/amigocloud.js'
    ]

The src/amigocloud.js file should be the last one in this array, since it will reference all the other objects from it.

Then you should reference the newly added object like:

    L.amigo = {
        ...
        newFunction: newFunction,
        ...
    }

Lastly you should run the grunt command to regenerate the amigocloud.js, amigocloud.css files and the minified versions. 