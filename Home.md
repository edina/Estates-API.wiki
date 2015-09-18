
#Creating the Estates-API

The following commands were run to create this API in the first instance:

    npm install loopback-component-storage
    slc loopback
    mkdir -p server/storage

Create the datasource:

    slc loopback:datasource
    ? Enter the data-source name: image
    ? Select the connector for images: other
    ? Enter the connector name without the loopback-connector- prefix: loopback-component-storage

Amend the generated datasources.json with the provider and root fields:

    "imageContainer": {
    "name": "imageContainer",
    "connector": "loopback-component-storage",
    "provider": "filesystem",
    "root": "/var/storage"
    }

Create the model:

    slc loopback:model
    ? Enter the model name: image
    ? Select the data-source to attach image to: images (loopback-component-storage)
    ? Select model's base class: Model
    ? Expose image via the REST API? Yes
    ? Custom plural form (used to build REST URL):
    Let's add some image properties now.
    Enter an empty property name when done.
    ? Property name:


Can run locally with:

    node .

To deploy to production server, first package (including node dependencies) then run the deploy command:

    slc build --install --scripts --pack
    slc deploy http://localhost:8701/ ../Estates-API-1.0.0.tgz

To change the profile on the production server (e.g. to user datasources.production.json)
    
    slc ctl -C http://localhost:8701/   env-set Estates-API NODE_ENV=production   
