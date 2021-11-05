* ⏬ [Getting Started](Home)
* ⏬ [Deploy and Configure the PEP](Deploy-And-Configure-the-PEP)
* ⏬ [Chart Configuration](Chart-Configuration)
* ⏬ [Platform Resource Management](Platform-Resource-Management)
* ⏬ [Integration Guide](Integration-Guide)
* ▶️ [Access Enforcement](Access-Enforcement)
* ⏬ [Swagger API (this page)](Policy-Enforcement-Point-API)

The Policy Enforcement Point also exposes a Swagger UI solution to display the aforementioned policy endpoints. Given the separate ports for its two types of endpoints, this Swagger UI solution is also split accordingly.

The endpoints are available on:
- `http://<host>:<PEP Proxy/Authorize NodePort>/swagger-ui/`
- `http://<host>:<PEP Resources NodePort>/swagger-ui/`


## Developer Notes
For this purpose, an existing python library in PyPI was used, [flask-swagger-ui](https://pypi.org/project/flask-swagger-ui/).

This library allows us to use a JSON file to build a Flask blueprint, which is then registered with the PEP Flask instance and exposed as an endpoint. JSON Template for blueprint is available [here](https://editor.swagger.io/).

The blueprint can be built with his code source:
```
swaggerui_blueprint = get_swaggerui_blueprint(
    SWAGGER_URL,                           # Desired endpoint
    API_URL,                               # Empty since this is specified in current spec file
    config={                               # Swagger UI config overrides
        'app_name': SWAGGER_APP_NAME,      # Desired page name for endpoint
        'spec': SWAGGER_SPEC               # Loaded JSON specification
    },
)
```