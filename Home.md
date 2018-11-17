<img src="https://github.com/ubl-chj/collections-ui/blob/master/packages/collections-ui-app/public/images/icons-192.png" alt="logo" width="75"/>


**Collections-UI** is a discovery and presentation interface for [IIIF](https://iiif.io/) Manifests.

## Deployment
The interface can be deployed behind a reverse proxy with [Docker Compose](https://docs.docker.com/compose/). HTTPS is required on the front-end.  See the [nginx configuration](https://github.com/ubl-chj/collections-ui/tree/master/deployment/nginx) for details.

## Docker
An image can be built from the master branch root with this command:

```$ docker build --no-cache -t {your-org/your-image-name} .``` 

## Dependencies
The search interface requires [Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html).  A turn-key Elasticsearch deployment is provided using this [docker composition](https://github.com/ubl-chj/elastic-manifests/blob/master/src/main/resources/docker-compose.yml).  A [Redis](https://redis.io/) instance is also provided.  Redis will be used to store user-generated annotations.

The viewer interface resolves UUIDs to manifest URIs using a [Firebase realtime database](https://firebase.google.com/docs/web/setup).  A manifest identifier is a version 5 UUID in the `url` namespace that is generated from the URI.  

Authentication is provided using [Firebase Authentication](https://firebase.google.com/products/auth/) 

## Environment
The build requires a `.env` file with the following key to exist in the `packages/collections-ui-app` directory:


    REACT_APP_ELASTICSEARCH_HOST=
    REACT_APP_OSD_COMPONENT_BASE=/view
    REACT_APP_FIREBASE_KEY=
    REACT_APP_VISION_API_KEY=

https://es.iiif.cloud/ is the reference REACT_APP_ELASTICSEARCH_HOST implementation