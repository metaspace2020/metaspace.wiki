## Component layout

<img src="https://raw.githubusercontent.com/metaspace2020/metaspace/LachlanStuart-docs/docs/System%20Layout.drawio.svg" alt="System layout diagram"></img>

*(NOTE: This can be edited - grab the raw file from [/docs/System Layout.drawio.svg](https://github.com/metaspace2020/metaspace/blob/master/docs/System%20Layout.drawio.svg) and edit it in https://app.diagrams.net/)*

## Web Server

### nginx

Configuration is primarily defined [through ansible settings](https://github.com/metaspace2020/metaspace/blob/d23ed28aba0013ed15e39443656fabe1ff0f64b1/ansible/aws/templates/all/vars.yml.template#L259-L381). The compiled results can be seen at `/etc/nginx/sites-enabled/default` on the web server.

At time of writing, it's used for:
* a gateway to the sm-graphql API server, with separate mappings for:
    * GraphQL API (HTTP and web sockets)
    * Authentication/signup HTTP endpoints
    * Dataset and MolDB upload signing HTTP endpoints (actual uploads go to S3, these endpoints just generate signatures)
    * Raw optical image upload/download. 
        * Previously other image types (iso images, ion thumbnails, etc.) used these handlers, but they were moved to S3 storage
        * [There's a task to move raw optical images to S3](https://github.com/metaspace2020/metaspace/issues/803) so that this endpoint can be removed
* serving the compiled webapp files
    * `index.html` has a 10 minute cache expiry. Resource files have a 1 year/immutable cache expiry.
    * The JS/CSS/image files for the previous deployed version are also kept and served so that the website doesn't break for people that loaded a slightly old version of `index.html`. All resource files except `index.html` have a hash in their filename to avoid name conflicts between different versions. Only 1 previous version is kept (in `/var/www/webapp/old_ver/`)
    * All unrecognized URLs that don't look like a filename serve `index.html`. This is necessary so that all the Vue Router paths like `/datasets` load `index.html`
* serving molecule images (shown in the "Molecules" section on the annotations page)
    * These images are manually obtained from the provided database, or [manually generated](https://github.com/metaspace2020/metaspace/tree/master/metaspace/engine/docker/mol-struct-gen) from the molecules InChI/SMILES descriptors

### RabbitMQ queues

### Redis: web session storage & cluster lock

### sm-graphql

### engine: sm-api

### engine: update daemon

### engine: lithops daemon

## Other AWS

### engine: annotate daemon, Spark cluster, cluster auto-start daemon

### off-sample service

## IBM Cloud

Used exclusively for [[Lithops|Lithops cloud infrastructure setup]]

