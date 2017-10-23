# UCWAClient Usage
Because the garbage collector is non-deterministic in .net and `HttpClient` opens network ports, it's best to keep a long lived client instead of instanciating  one for every call. [see details](https://github.com/kenakamu/UCWA2.0-CS/issues/30)    
This is especially true for server side applications that might deal a great number of parallel threads running at the same time. **The OS the code is running on might run into a port exhaustion issue** (even if we dispose the `HttpClient`, the garbage might/will take longer than the rate of instanciation of new ports and will eventually run out)  
For performances reasons the SDK is leveraging a pool of `HttpClient` to re-use those depending on which endpoint is targeted. **That made the UCWAClient implement IDisposable**.  
For the exact same reasons, **you should not instanciate and dispose the UCWAClient multiple times in a single sequence or use using blocks**.  
It's best to keep the client the longest you need it for the current code sequence and dispose it after.  
You can also implement lazy loading patterns, static references and dispose the client when the [AppDomain](https://docs.microsoft.com/en-us/dotnet/api/system.appdomain.domainunload?view=netframework-4.7.1) is being unloaded, however be careful of thread safety and performance impacts.  

See the [TestClient](https://github.com/kenakamu/UCWA2.0-CS/tree/master/UCWASDK/TestClient) how it uses the library.

# Authentication sequence
TODO: document caching aspect of auth library