import org.springframework.web.client.RestClient;

    public class MyRestClient {

        private final RestClient restClient;

        public MyRestClient() {
            this.restClient = RestClient.create("http://localhost:8080/api");
        }

        public MyObject getMyObject(Long id) {
            return restClient.get()
                    .uri("/myobjects/{id}", id)
                    .retrieve()
                    .body(MyObject.class);
        }

        public MyObject createMyObject(MyObject newObject) {
            return restClient.post()
                    .uri("/myobjects")
                    .body(newObject)
                    .retrieve()
                    .body(MyObject.class);
        }
    }
