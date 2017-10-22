We are re-using HttpClient instances by URIs. To get best performance, reuse UCWAClient instance, and dispose it ONLY when you don't need it anymore.

See the [TestClient](https://github.com/kenakamu/UCWA2.0-CS/tree/master/UCWASDK/TestClient) how it uses the library.
