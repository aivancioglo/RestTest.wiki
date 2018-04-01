## Contents
- [Intro](#Your own endpoint)
- [Variables](#variables)
- [Your own endpoint](#your-own-endpoint)
- [Payloads (Serializing)](#Payloads (Serializing))
- [Model (Deserializing)](#Model (Deserializing))
- [Steps](#Steps)

## Intro
Just imagine that you have a test scenario like here:
```Java
import com.github.aivancioglo.resttest.http.Response;
import org.junit.Test;

import static com.github.aivancioglo.resttest.http.OAuth1.*;
import static com.github.aivancioglo.resttest.http.RestTest.get;
import static com.github.aivancioglo.resttest.http.RestTest.post;
import static com.github.aivancioglo.resttest.http.StatusCode.OK;
import static com.github.aivancioglo.resttest.setters.Setters.body;
import static com.github.aivancioglo.resttest.setters.Setters.queryParam;
import static com.github.aivancioglo.resttest.verifiers.Verifiers.path;
import static org.hamcrest.Matchers.is;

public class DataTest {
    private Response response;

    @Test
    public void unoptimizedRestTest() {
        response = post("tools.com/data",
              consumerKey("consumerKey"),
              consumerSecret("consumerSecret"),
              token("token"),
              tokenSecret("tokenSecret"),
              body("{" +
                    "\"name\":\"RestTest\"," +
                    "\"language\":\"Kotlin\"" +
                    "}"));

        response.assertThat(OK);

        String id = response.path("id");

        response = get("tools.com/data",
              consumerKey("consumerKey"),
              consumerSecret("consumerSecret"),
              token("token"),
              tokenSecret("tokenSecret"),
              queryParam("id", id));

        response.assertThat(OK, "schemas/dataGetPositiveSchema.json",
              path("name", is("RestTest")),
              path("language", is("Kotlin")));
    }
}
```
As you can see, we are using the same endpoint few times. Each time we need to set the same main parameters for him i. e. `consumerKey`, `consumerSecret`, etc. Lets optimize this test and make it several time sorter.

## Your own endpoint
One of the ways for test optimizing is creating your own endpoint. Your own endpoint allows you to send a request with predefined parameters. Use it to make your tests more sorter and readable. Lest create an endpoint``:
```Java
import com.github.aivancioglo.resttest.http.Request;
import com.github.aivancioglo.resttest.http.Response;
import com.github.aivancioglo.resttest.setters.Setter;

import static com.github.aivancioglo.resttest.http.OAuth1.*;
import static com.github.aivancioglo.resttest.setters.Setters.host;
import static com.github.aivancioglo.resttest.setters.Setters.path;
import static io.restassured.http.Method.GET;
import static io.restassured.http.Method.POST;

public class Data extends Request {
    public final static String GET_POSITIVE_SCHEMA = "schemas/dataGetPositiveSchema.json";
    public final static String POST_POSITIVE_SCHEMA = "schemas/dataPostPositiveSchema.json";

    private final String PATH = "/data";

    {
        set(
              host("host.com"),
              path(PATH),
              consumerKey("consumer key"),
              consumerSecret("consumer secret"),
              token("token"),
              tokenSecret("token secret")
        );
    }

    public Response get(Setter... setters) {
        return send(GET, PATH, setters);
    }

    public Response post(Setter... setters) {
        return send(POST, PATH, setters);
    }
}
```
Test example:
```Java
import com.github.aivancioglo.resttest.http.Response;
import org.junit.Test;
import project.Data;

import static com.github.aivancioglo.resttest.http.StatusCode.OK;

public class DataTest {
    @Test
    public void getData() {
        Response response = new Data().get();

        response.assertThat(OK);
    }
}

```
## Payloads (Serializing)
## Model (Deserializing)
## Steps