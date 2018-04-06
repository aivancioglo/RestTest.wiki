# [🔙](https://github.com/aivancioglo/RestTest/wiki/RestTest-Wiki)
## Contents
- [Simple HTTP request](#simple-http-request)
- [Setters](#setters)
- [Assertios](#assertions)
- [Verifiers](#verifiers)
- [Logging](#logging)
- [Repeater](#repeater)
- [RestTest Settings](#resttest-settings)

## Simple HTTP request
Execute a simple request using the `Endpoint` class:
```Java
import com.github.aivancioglo.resttest.http.Endpoint;
```
```Java
new Endpoint().get("google.com");
```
Or make a static request using `RestTest` class:
```Java
import com.github.aivancioglo.resttest.http.RestTest;
```
```Java
RestTest.get("google.com");
```
**NOTE:** The `http` protocol is used by default for each request. If you want to use any other protocol,
make a request using the desired one. For example, request with `https` protocol will look like:
```get("https://google.com")```.
You can use other request methods like `POST`, `PATCH`, `DELETE` etc... To change the request method, just put a request method verb before the endpoint:
```Java
post("test.com");
patch("test.com");
delete("test.com");
...
```
Save your response by creating a variable of RestTest `Response` data type.

```Java
import com.github.aivancioglo.resttest.http.Response;
import com.github.aivancioglo.resttest.http.RestTest.get;
```
```Java
Response response = get("google.com");
```
## Setters
Use setters to make a more complex requests. For example, request that contains endpoint, header, content type, and query parameters:
```Java
import com.github.aivancioglo.resttest.http.Response;
import com.github.aivancioglo.resttest.http.RestTest.get;

import static io.restassured.http.ContentType.JSON;
import static com.github.aivancioglo.resttest.setters.Setters.header;
import static com.github.aivancioglo.resttest.setters.Setters.contentType;
import static com.github.aivancioglo.resttest.setters.Setters.queryParam;
```
```Java
Response response = get("google.com",
            header("name", "value"),
            contentType(JSON),
            queryParam("key", "value"));
```
RestTest setters:

|Setter | Class | Description|
|:---|:---|:---:|
|`param`|Setters|_Parameter that will be sent with the request.Can be used multiple times._|
|`queryParam`|Setters|_Query parameter that will be sent with the request. Can be used multiple times._|
|`formParam`|Setters|_Form parameter that will be sent with the request.Can be used multiple times._|
|`contentType`|Setters|_Content type of your request_|
|`header`|Setters|_Header that will be sent with the request.Can be used multiple times._|
|`body`|Setters|_Body that will be sent with the request_|
|`protocol`|Setters|_Protocol of your request. It can override your previous protocol_|
|`host`|Setters|_Host of your request. It can override your previous host_|
|`path`|Setters|_Path of your request. It can override your previous path_|
|`port`|Setters|_Port of your request. It can override your previous port_|
|`pathParam`|Setters|_Path parameters are used to improve readability of the request path.Can be used multiple times._|
|`multiPart`|Setters|_Use this to upload your multi-part value_|
|`redirect`|Setters|_Setting redirection property_|
|`accept`|Setters|_Specifies the accept header of the request_|
|`urlEncodingEnabled`|Setters|_Defining if url encoding is enabled. By default_ `false`|
|`basicAuth`|Setters|_HTTP basic authentication_|
|`noAuth`|Setters|_Clearing all authentication settings_|
|`consumerKey`|OAuth1|_Setting consumer key for OAuth 1.0_|
|`consumerSecret`|OAuth1|_Setting consumer secret for OAuth 1.0_|
|`token`|OAuth1|_Setting token for OAuth 1.0_|
|`tokenSecret`|OAuth1|_Setting token secret for OAuth 1.0_|
|`token`|OAuth2|_Setting token for OAuth 2.0_|
## Assertions
Assert your response data using `assertThat(...)` method:
```Java
import com.github.aivancioglo.resttest.http.Response;
import com.github.aivancioglo.resttest.http.RestTest.get;

import static com.github.aivancioglo.resttest.http.StatusCode.OK;
```
```Java
Response response = get("google.com");

response.assertThat(OK);
```
Use JSON Schemas to validate your response:
```Java
response.assertThat(OK, "resources/yourSchema.json")
```
JSON schema validation is very important part of API testing. Read [more](https://spacetelescope.github.io/understanding-json-schema/) about JSON schema to understand all capabilities.
## Verifiers
Use Verifiers for more flexible assertions and testing. Example of how `path` and `body` verifiers are used:
```Java
import com.github.aivancioglo.resttest.http.Response;
import com.github.aivancioglo.resttest.http.RestTest.get;

import static com.github.aivancioglo.resttest.http.StatusCode.OK;
import static com.github.aivancioglo.resttest.verifiers.Verifiers.path;
import static com.github.aivancioglo.resttest.verifiers.Verifiers.body;
import static org.hamcrest.Matchers.is;
import static org.hamcrest.Matchers.containsString;
```
```Java
Response response = get("google.com");

response.assertThat(OK, "yourSchema.json",
            path("This", is("Sparta")),
            body(containsString("Sparta")));
```

**NOTE:** If the request failed, all failed assertions are printed automatically. But, if you want to print only the first failure, call the `RestTest.enableLogOnlyFirstFailure()` method.

RestTest verifiers:

|Verifier|Class|Description|
|:---|:---|:---:|
|`statusCode`|Verifiers|_Verifies the status code of the response_|
|`jsonSchema`|Verifiers|_Verifies the response body using JSON schema validation_|
|`path`|Verifiers|_Verifies the response body path. Example: path("__class__", is("RestTest"))_|
|`body`|Verifiers|_Verifies the response body_|
|`contentTypeIs`|Verifiers|_Verifies response body content type_|
|`header`|Verifiers|_Verifies if response header exists_|
|`headers`|Verifiers|_Verifies if response headers exist_|
|`time`|Verifiers|_Verify the response time (in milliseconds)_|
## Logging
Logging is helpful when you need to know the request and response details. Example:
```Java
import com.github.aivancioglo.resttest.http.RestTest.get;
```
```Java
get("google.com").log(); // same as .log(LogType.ALL)
```
The `log()` method will print your response and request. By default `LogType` is equal to `ALL`, which means that all the request and response details will be printed. But, you can also log only request or only response details. Example:
```Java
import com.github.aivancioglo.resttest.http.RestTest.get;

import static com.github.aivancioglo.resttest.logger.LogType.REQUEST;
import static com.github.aivancioglo.resttest.logger.LogType.RESPONSE;
```
```Java
get("google.com").log(REQUEST);
get("google.com").log(RESPONSE);
```
The `log()` method can be called after assertions:
```Java
response.assertThat(OK).log();
```
By default, your response and request will be printed if one of the assertions fail. But you can disable it by calling the `RestTest.disableLogIfFailed()` method.

If your test has many requests and you want to log all of them, just call the method `RestTest.enableLogAll()` at the beginning of your test method.

## Repeater
The Repeater functionality will rerun your failing test until it is passing. Example:
```Java
import static com.github.aivancioglo.resttest.http.RestTest.*;
```
```Java
perform()
      .every(1, 500)     // 1 sec 500 mls
      .timeout(1, 500)   // 1 sec 500 mls
      .tries(5)          // max 5 tries
      .until(() -> get("google.com").assertThat(OK));
```
**NOTE:** Methods `every(...)` and `timeout(...)` are overloaded and receive values only in seconds.

Almost all of the `Repeater` methods are optional. It means that you can rerun your test until it passed. Example:
```Java
perform()
    .until(() -> get("google.com").assertThat(OK));
```
## RestTest Settings
All possible settings of RestTest should be setted in property file. Create `resttest.properties` in your `resources`. You can set the following properties:

Property|Type|Default|Description
---|:---:|:---:|---|
`log_if_failed`|_boolean_|**true**|_Log response/request if any assert is failed_
`log_all`|_boolean_|**false**|_Log all responses/requests even everything is passed_
`soft_assertions`|_boolean_|**false**|_`false` - test execution will stop on first failure, `true` - all asserts will be executed_
`use_relaxed_https_validation`|_boolean_|**true**|_SSL sertificat validation_
`connection_timeout`|_integer_|**20000**|_Connection timeout in mls_
`socket_timeout`|_integer_|**60000**|_Socket timeout in mls_
`content_type`|_string_|**application/json**|_Default content type of all your requests. Example: text/plain, application/xml, etc..._
# [🔙](https://github.com/aivancioglo/RestTest/wiki/RestTest-Wiki)
