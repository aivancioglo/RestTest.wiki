_Read this after [getting started guide](https://github.com/aivancioglo/RestTest/wiki/Getting-started)._

## Contents
- [Simple HTTP request](#simple-http-request)
- [Setters](#setters)
- [Assertions](#assertions)
- [Verifiers](#verifiers)
- [Logging](#logging)
- [Repeater](#repeater)
- [RestTest Properties](#resttest-properties)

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
**NOTE:** The `http` protocol is used by default for each request. If you want to use any other protocol, make a request using the desired one. For example, request with `https` protocol will look like:
```get("https://google.com")```.
You can use other request methods like `POST`, `PATCH`, `DELETE` etc.:
```Java
post("test.com");
patch("test.com");
delete("test.com");
...
```
You can save your response in a variable of RestTest `Response` data type.

```Java
import com.github.aivancioglo.resttest.http.Response;
import com.github.aivancioglo.resttest.http.RestTest.get;
```
```Java
Response response = get("google.com");
```
## Setters
Use setters to make more complex requests. For example, you can adjust your request by setting headers, content type, query parameters or any RestTest setters to your request:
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
|`param`|Setters|_Parameter that will be sent with the request_|
|`queryParam`|Setters|_Query parameter that will be sent with the request_|
|`jsonParam`|Setters|_Json parameter that will be sent with the request as body parameter_|
|`formParam`|Setters|_Form parameter that will be sent with the request_|
|`contentType`|Setters|_Content type of your request_|
|`cookie`|Setters|_Cookie that will be sent with the request_|
|`header`|Setters|_Header that will be sent with the request_|
|`body`|Setters|_Body that will be sent with the request_|
|`protocol`|Setters|_Protocol of your request. It can override your previous protocol_|
|`host`|Setters|_Host of your request. It can override your previous host_|
|`path`|Setters|_Path of your request. It can override your previous path_|
|`port`|Setters|_Port of your request. It can override your previous port_|
|`pathParam`|Setters|_Path parameters are used to improve readability of the request path.Can be used multiple times_|
|`multiPart`|Setters|_Use this to upload your multi-part value_|
|`redirect`|Setters|_Setting redirection property_|
|`accept`|Setters|_Specifies the accept header of the request_|
|`urlEncodingEnabled`|Setters|_Defining if url encoding is enabled. By default_ `false`|
|`basicAuth`|Setters|_HTTP basic authentication_|
|`oauth1`|Setters|_Setting all OAuth 1.0 authentication settings._|
|`oauth2`|Setters|_Setting all OAuth 2.0 authentication settings._|
|`noAuth`|Setters|_Clearing all authentication settings_|
|`consumerKey`|OAuth1|_Setting consumer key for OAuth 1.0_|
|`consumerSecret`|OAuth1|_Setting consumer secret for OAuth 1.0_|
|`token`|OAuth1|_Setting token for OAuth 1.0_|
|`tokenSecret`|OAuth1|_Setting token secret for OAuth 1.0_|
|`token`|OAuth2|_Setting token for OAuth 2.0_|
|`baseUri`|Setters|_Set baseUri of request_|
|`parser`|Setters|_Register a content-type to be parsed using a predefined parser_|
|`defaultParser`|Setters|_Register a default predefined parser that will be used if no other parser (registered or pre-defined) matches the response content-type_|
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
Use Verifiers for more flexible assertions and testing. Example of how verifiers are used:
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

RestTest verifiers:

|Verifier|Class|Description|
|:---|:---|:---:|
|`statusCode`|Verifiers|_Verifies the status code of the response_|
|`jsonSchema`|Verifiers|_Verifies the response body using JSON schema validation_|
|`path`|Verifiers|_Verifies the response body path_|
|`body`|Verifiers|_Verifies the response body_|
|`contentTypeIs`|Verifiers|_Verifies response body content type_|
|`cookie`|Setters|_Verifies your response cookie_|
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
By default, your response and request will be printed if one of the assertions fail. This can be changed in the RestTest [property file](https://github.com/aivancioglo/RestTest/wiki/Basics#resttest-properties).

## Repeater
The Repeater functionality will rerun your failed test until it is passed. Example:
```Java
import static com.github.aivancioglo.resttest.http.RestTest.*;
```
```Java
repeat()
      .timeout(5)   // 5 sec
      .every(2.5)   // 2 sec 500 mls
      .tries(10)    // max 10 tries
      .until(() -> get("google.com").assertThat(OK));

// same as:

repeat(5, 2.5, 10, () -> get("google.com").assertThat(OK));
```
**NOTE:** Methods `every(...)` and `timeout(...)` are overloaded and receive values only in seconds. Almost all of the repeater methods are optional.

Example:
```Java
repeat()
    .until(() -> get("google.com").assertThat(OK));

// same as:

repeat(() -> get("google.com").assertThat(OK));
```
## RestTest Properties
All possible settings of RestTest should be setted in property file. Create `resttest.properties` in your `resources`. You can set the following properties:

Property|Type|Default|Description
---|:---:|:---:|:---:|
|`log_if_failed`|_boolean_|**true**|_Log response/request if any assert is failed_|
|`log_all`|_boolean_|**false**|_Log all responses/requests even everything is passed_|
|`soft_assertions`|_boolean_|**false**|_`false` - test execution will stop on first failure, `true` - all asserts will be executed_|
|`use_relaxed_https_validation`|_boolean_|**true**|_SSL sertificat validation_|
|`connection_timeout`|_integer_|**20000**|_Connection timeout in mls_|
|`socket_timeout`|_integer_|**60000**|_Socket timeout in mls_|
|`content_type`|_string_|**application/json**|_Default content type of all your requests. Example: text/plain, application/xml, etc..._|
|`protocol`|_string_|**http**|_Default protocol for all requests_|
|`host`|_string_|(none)|_Default host for all requests_|
|`decoder_charset`|_string_|(none)|_Specifying the default charset of the content in the response that's assumed if no charset is explicitly specified in the response_|
|`encoder_charset`|_string_|(none)|_Specifying the default charset for the body/content in your request_|
|`baseUri`|_string_|(none)|_Default baseUri for all requests_|