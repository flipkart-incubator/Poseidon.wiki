# Migration Guide - 3.x to 4.x

1. A new method (**getHeadersConfiguration()**) needs to be overridden in your class that implements Configuration interface which returns an object of type **Headers**.

  1.1 If you have any headers that you want to pass through to downstream services as part of their API calls, then you can provide a **Set** of **HeaderConfiguration**, which describes the Header to be looked for in the calls coming to your service and the default value to be used if the Header is absent.

  1.2 All the headers will be available in an Immutable Map in **RequestContext**.

2. **RequestId** and **isPerfTest** will no longer be available in **RequestContext** out of the box. If these values are required and have been configured as Headers, then these can be fetched from **RequestContext**. There is a convenience method provided for this in the **Headers** interface. (**getGlobalHeader(String)**)

3. Service clients runtime and generation are separated as two modules so that applications don't get generation dependencies in their runtime. Mvn application archetype to create service client is updated with this change. Existing service clients have to make [similar changes](https://github.com/flipkart-incubator/Poseidon/commit/81eba5d418d91c8084f7327fbdf9ea3d852f6467#diff-474c9341ce7aa9990846683352e57dec).

4. **getRewriteFilePath()** method of the **Configuration** class is now optional, it may return null if there are no url paths to be rewritten.

5. **getAttribute()** method of Requests (**PoseidonRequest** & **DataSourceRequest**) and **get()** method of **RequestContext** now support generic types and no longer return Object class. For example, Storing the result of one of these methods into a String object will cause an implicit cast to String.

6. **DataType** is no longer **Identifiable**, therefore any sub classes will have to remove the overridden methods **getId()** and **getName()**

7. While defining an API for your application, **httpMethod** is now a required field.

8. **CallableNameHelper** will now be available only in **com.flipkart.poseidon.helper** package
 