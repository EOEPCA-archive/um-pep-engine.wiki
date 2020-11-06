The API will expose an endpoint to interact with the protected resource references. The main endpoints for the resource operations exposed by the API are now secured with OAuth/OIDC, it would accept both OAuth and JWT in order to authorize the user and both are expected on the header.

This check will retrieve the UUID for the user and insert it on the data model of the resource storage, so when any call is made against a resource, the API will double check if the UUID of the requester matches the one associated to the resource in order to operate against it.

## Demonstration Scripts

Testing and Demo for the validation with OAuth/OIDC:

Execute the `test_validation_token.py` in `um-pep-engine/tests/`

## API Specification

An OpenAPI 3.0 SwaggerHub doc is available [HERE](https://app.swaggerhub.com/apis/hector-rodriguez/EOEPCA-Resources-API/1.0.0)