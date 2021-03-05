The following Wiki page serves as an Integration Guide for Client Applications willing to utilize the proxy protetion and resource platform for the policy enforcement point.

## Proxy
### Concepts and Approach

All endpoints described in this Integration Guide can be found in the following available discovery documents:

* OIDC Endpoints
```shell script
https://<HOSTNAME>/.well-known/openid-configuration
```
* UMA Endpoints: 
```shell script
https://<HOSTNAME>/.well-known/uma2-configuration
```

#### Proxy and UMA Flows

In order to interact with this service, it is necessary to register fist a resource with the content of the resource url to protect through the resource registration endpoint.
The proxy afterwards will automatically check the existence of that resource in the Mongo database and decide whether or not the user has access to it.
The proxy maps all possibe REST methods redirecting its call to the protected service

.Example:

```shell script
curl https://<HOSTNAME> -d <data> -H 'Content-Type: application/json, Authorization: Bearer <id_token>'
```


#### Resources Endpoint


In order to interact with the resources, it is mandatory an Authenticated user by giving and ID_TOKEN.
The endponint will recive any REST request in order to insert, delete, update resources and some mandatory parameters such as:


* *<DOMAIN>*: /resources

* *Authorization Endpoint* (GET): /resources
Parameters:
>* headers: The response will be a json format so the Content-Type must be set to application/json and the Authorization must include an ID_TOKEN from the user
Response:
>* 

.Example:

```shell script
curl -XGET https://<HOSTNAME>/resources -d 'Content-Type: application/json, Authorization: Bearer <ID_TOKEN>'
```

.Example:

```shell script
curl https://<HOSTNAME> -d <data> -H 'Content-Type: application/json, Authorization: Bearer <id_token>'
```