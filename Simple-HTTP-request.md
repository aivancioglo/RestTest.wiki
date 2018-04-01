To make a simple request you can use ```Endpoint``` class:
```Java
new Endpoint().get("google.com");
```

Or make a request statically using ```RestTest``` class:
```Java
RestTest.get("google.com");
```
___
**NOTE:** By default for each request is used ```http``` protocol. If you want to use other protocol, make a request using him:
```get("https://google.com")```.
___
You can use other request methods like ```POST```, ```PATCH```, ```DELETE``` etc...
```Java
post("test.com");
patch("test.com");
delete("test.com");
...
```
___
To save your response, create variable of RestTest ```Response``` type.

```Java
import com.github.aivancioglo.resttest.http.Response;
import com.github.aivancioglo.resttest.http.RestTest;

...

Response response = get("google.com");
```
