## Contents
- [Simple HTTP request](#simple-http-request)
- [Setters](http://google.com)
- [Assert](http://google.com)
- [Verifiers](http://google.com)
- [Logging](http://google.com)
- [Repeater](http://google.com)
- [RestTest Settings](http://google.com)

## Simple HTTP request
To make a simple request you can use ```Endpoint``` class:
```Java
new Endpoint().get("google.com");
```
Or make a request statically using ```RestTest``` class:
```Java
RestTest.get("google.com");
```
**NOTE:** By default for each request is used ```http``` protocol. If you want to use other protocol, make a request using him:
```get("https://google.com")```.
You can use other request methods like ```POST```, ```PATCH```, ```DELETE``` etc...
```Java
post("test.com");
patch("test.com");
delete("test.com");
...
```
To save your response, create a variable of RestTest ```Response``` type.

```Java
import com.github.aivancioglo.resttest.http.Response;
import com.github.aivancioglo.resttest.http.RestTest.get;

...

Response response = get("google.com");
```
## Setters
To make a more complicate request, use setters. Example:
```Java
import com.github.aivancioglo.resttest.http.Response;
import com.github.aivancioglo.resttest.http.RestTest.get;

import static io.restassured.http.ContentType.JSON;
import static com.github.aivancioglo.resttest.setters.Setters.header;
import static com.github.aivancioglo.resttest.setters.Setters.contentType;
import static com.github.aivancioglo.resttest.setters.Setters.queryParam;
...

Response response = get("google.com",
            header("name", "value"),
            contentType(JSON),
            queryParam("key", "value"));
```
Possible setters:

|Setter | Class | Description|
|:---|:---|:---:|
|`param`|Setters|_Parameter that will be sent with the request_|
|`queryParam`|Setters|_Query parameter that will be sent with the request_|
|`formParam`|Setters|_Form parameter that will be sent with the request_|
|`contentType`|Setters|_Content type of your request_|
|`header`|Setters|_Header that will be sent with the request_|
|`body`|Setters|_Body that will be sent with the request_|
|`protocol`|Setters|_Protocol of your request. It can override your previous protocol_|
|`host`|Setters|_Host of your request. It can override your previous host_|
|`path`|Setters|_Path of your request. It can override your previous path_|
|`port`|Setters|_Port of your request. It can override your previous port_|
|`pathParam`|Setters|_Path parameters are used to improve readability of the request path_|
|`multiPart`|Setters|_Use this to upload your multi-part value_|
|`redirect`|Setters|_Setting redirection property_|
|`accept`|Setters|_Specifies the accept header of the request_|
|`urlEncodingEnabled`|Setters|_Defining if url encoding is enabled. By default_ `false`|
|`basicAuth`|Setters|_HTTP basic authentication_|
|`noAuth`|Setters|_Clearing all authentication settings_|
|`consumerKey`|OAuth1|_Setting of OAuth 1.0 consumer key_|
|`consumerSecret`|OAuth1|_Setting of OAuth 1.0 consumer secret_|
|`token`|OAuth1|_Setting of OAuth 1.0 token_|
|`tokenSecret`|OAuth1|_Setting of OAuth 1.0 token secret_|
|`token`|OAuth2|_Setting of OAuth 2.0 token_|
## Assertions
You can use asserts for your response using method ```assertThat(...)```:
```Java
import com.github.aivancioglo.resttest.http.Response;
import com.github.aivancioglo.resttest.http.RestTest.get;

import static com.github.aivancioglo.resttest.http.StatusCode.OK;

...

Response response = get("google.com");

response.assertThat(OK)
```
Use JSON Schemas for validation of your response:
```Java
response.assertThat(OK, "resources/yourSchema.json")
```
JSON schema validation is very powerful tool for testing. Read [more](https://spacetelescope.github.io/understanding-json-schema/) about JSON schema to understand all capabilities.
## Verifiers
Verifiers can be used for more flexible testing. Example:
```Java
import com.github.aivancioglo.resttest.http.Response;
import com.github.aivancioglo.resttest.http.RestTest.get;

import static com.github.aivancioglo.resttest.http.StatusCode.OK;
import static com.github.aivancioglo.resttest.verifiers.Verifiers.path;
import static com.github.aivancioglo.resttest.verifiers.Verifiers.body;
import static org.hamcrest.Matchers.is;
import static org.hamcrest.Matchers.containsString;
...

Response response = get("google.com");

response.assertThat(OK, "yourSchema.json",
            path("This", is("Sparta")),
            body(containsString("Sparta")));
```
Possible verifiers:

|Verifier|Class|Description|
|:---|:---|:---:|
|`statusCode`|Verifiers|_Verifies response status code_|
|`jsonSchema`|Verifiers|_Verifies response body using JSON schema validation_|
|`path`|_Verifiers|_Verifies response body path_|
|`body`|_Verifiers|_Verifies response body_|
|`contentTypeIs`|Verifiers|_Verifies response body content type_|
|`header`|Verifiers|_Verifies if response header exists_|
|`headers`|Verifiers|_Verifies if response headers exist_|
|`time`|Verifiers|_Verify the response time (in milliseconds)_|
## Logging