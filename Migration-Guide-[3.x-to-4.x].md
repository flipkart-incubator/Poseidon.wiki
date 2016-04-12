# Migration Guide - 3.x to 4.x

1. A new method (**getHeadersConfiguration()**) needs to be overridden in your class that implements Configuration interface which returns an object of type **Headers**.

  1.1 If you have any headers that you want to pass through to downstream services as part of their API calls, then you can provide a **Set** of **HeaderConfiguration**, which describes the Header to be looked for in the calls coming to your service and the default value to be used if the Header is absent.

  1.2 All the headers will be available in an Immutable Map in **RequestContext**.

2. **RequestId** and **isPerfTest** will no longer be available in **RequestContext** out of the box. If these values are required and have been configured as Headers, then these can be fetched from **RequestContext**. For example:

`Map<String, String> headers = RequestContext.get("headers");`

`String requestId = headers.get("X-Request-Id");`