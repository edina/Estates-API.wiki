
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


# Installing the Strongloop production server (Centos 6.3)

Ensure python 2.7 installed:

    sudo sh -c 'wget -qO- http://people.redhat.com/bkabrda/scl_python27.repo >> /etc/yum.repos.d/scl.repo'
    sudo yum -y install python27
    scl enable python27 bash
   
I've had problems install ing strongloop-pm with node installed via yum.  Seems to work with node installed from source:
   
    cd /opt
    sudo -s
    wget http://nodejs.org/dist/v0.10.26/node-v0.10.26.tar.gz
    tar xzf node-v0.10.26.tar.gz
    cd node-v0.10.26
   
    python ./configure --prefix=/usr
    make
    make install
   
Install strongloop pm;

    sudo npm install -g strong-pm
    sudo sl-pm-install --upstart=0.6

Start the service:

    sudo /sbin/initctl start strong-pm   
   
View the logs:

    tail -f /var/log/messages


# Confirm the API is working

Add a new image container:

       curl -X POST http://0.0.0.0:3001/api/images/  -H Content-Type:application/json -d '{ "name": "newImageContainer" }'
   
Post an image to the new container:

       curl -F "document=@1.jpg"  http://0.0.0.0:3001/api/images/newImageContainer/upload