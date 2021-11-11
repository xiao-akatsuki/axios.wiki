## Example

> Performing a POST request

```java
public void test_post(){
    String url = "http://localhost:8080/demo/base/remove";
    try {
        Axios.post(
            url,
            new Request().add("name","post Value"),
            new Header().add("token","post token")
        )
        .then(response -> {
            System.out.println(response.getStatus());
            System.out.println(response.getStatusText());
            System.out.println(response.getHeaders());
            System.out.println(response.getData());
        });
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```