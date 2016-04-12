# Migration Guide - 3.x to 4.x

1. A new method (**getHeadersConfiguration()**) needs to be overridden in your class that implements Configuration interface which returns an object of type **Headers**.

  1.1 If you have any headers that you want to pass through to downstream services as part of their API calls, then you can provide a **Set** of **HeaderConfiguration**, which describes the Header to be looked for in the calls coming to your service and the default value to be used if the Header is absent.

  1.2 You can also describe if you want the value of the Header to be available in your **RequestContext**, it will be added as key-value pair of header name and value.

2. **RequestId** and **isPerfTest** will no longer be available in **RequestContext** out of the box. If these values are required, please have a look at **1.2**.
