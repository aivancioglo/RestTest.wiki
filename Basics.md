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
To make a simple request you can use ```Endpoint``` class:
```Java
import com.github.aivancioglo.resttest.http.Endpoint;
```
```Java
new Endpoint().get("google.com");
```
Or make a request statically using ```RestTest``` class:
```Java
import com.github.aivancioglo.resttest.http.RestTest;
```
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
```
```Java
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
```
```Java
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
```
```Java
Response response = get("google.com");

response.assertThat(OK);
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
```
```Java
Response response = get("google.com");

response.assertThat(OK, "yourSchema.json",
            path("This", is("Sparta")),
            body(containsString("Sparta")));
```

**NOTE:** All failed assertions will be printed automatically. But if you want to print only first failure, call the method: `RestTest.enableLogOnlyFirstFailure()`.

Possible verifiers:

|Verifier|Class|Description|
|:---|:---|:---:|
|`statusCode`|Verifiers|_Verifies response status code_|
|`jsonSchema`|Verifiers|_Verifies response body using JSON schema validation_|
|`path`|Verifiers|_Verifies response body path_|
|`body`|Verifiers|_Verifies response body_|
|`contentTypeIs`|Verifiers|_Verifies response body content type_|
|`header`|Verifiers|_Verifies if response header exists_|
|`headers`|Verifiers|_Verifies if response headers exist_|
|`time`|Verifiers|_Verify the response time (in milliseconds)_|
## Logging
Logging is helping to see your request and response details. Example:
```Java
import com.github.aivancioglo.resttest.http.RestTest.get;
```
```Java
get("google.com").log(); // same as .log(LogType.ALL)
```
Method `log()` will print your response and request. By default `LogType` equal to `ALL`, but you can log only request or only response. Example:
```Java
import com.github.aivancioglo.resttest.http.RestTest.get;

import static com.github.aivancioglo.resttest.logger.LogType.REQUEST;
import static com.github.aivancioglo.resttest.logger.LogType.RESPONSE;
```
```Java
get("google.com").log(REQUEST);
get("google.com").log(RESPONSE);
```
You can also call the `log()` method after assertions:
```Java
response.assertThat(OK).log();
```
By default, your response and request will be printed if one of your assertions will fail. But you can disable it by calling the method `RestTest.disableLogIfFailed()`.

If your test has many requests and you want to log all of them, just call the method `RestTest.enableLogAll()` at the beginning of your test method.

## Repeater
This functionality allows running your test until passing. Example:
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
**NOTE:** Methods `every(...)` and `timeout(...)` is overloaded. They also can receive only seconds.

Almost all methods are optional. It means that you can run your test endlessly until it passed. Example:
```Java
perform()
    .until(() -> get("google.com").assertThat(OK));
```
## RestTest Settings
All possible settings of RestTest should be setted in property file. Create `resttest.properties` in your `resources`. You can set the following properties:

Property|Values|Default
---|:---:|:---:
`log_if_failed`|_true, false_|**true**
`log_all`|_true, false_|**false**
`log_only_first_failure`|_true, false_|**false**
`use_relaxed_https_validation`|_true, false_|**true**
`connection_timeout`|_(mls)_|**20000**
`socket_timeout`|_(mls)_|**60000**
`content_type`|_&#42;/*, text/plain, application/json", application/xml", application/x-www-form-urlencoded, etc..._|**application/json**
# [🔙](https://github.com/aivancioglo/RestTest/wiki/RestTest-Wiki)
