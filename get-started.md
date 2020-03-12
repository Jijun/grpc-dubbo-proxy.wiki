dubbo service version 1.0.0
```
package com.example.dubbo;

public interface PersonService {
	public Person findById(long id);
	public void save(Person person);
}
```
# grpc-java client 
``` java

ManagedChannel channel = NettyChannelBuilder.forAddress("127.0.0.1", 5050)
		.negotiationType(NegotiationType.PLAINTEXT).build();

Object[] paramValues = new Object[] { 12345 };
ProxyRequest request = ProxyRequest.newBuilder().setInterfaceName("com.example.dubbo.PersonService")
		.setMethod("findById").setGroup("")
		.setVersion("1.0.0")
		.addTypes("long")
		.setValues(new Gson().toJson(paramValues)).build();

ProxyServiceGrpc.ProxyServiceBlockingStub blockingStub = ProxyServiceGrpc.newBlockingStub(channel)
		.withDeadlineAfter(60, TimeUnit.SECONDS).withCompression("gzip");
ProxyReply rpcResp = blockingStub.invokeProxy(request);
System.out.println(rpcResp.getResult());

```

# [grpc-node](https://github.com/grpc/grpc-node) client
`
npm install --save grpc
npm install --save @grpc/proto-loader
`
```


    const values = [12345];
    const version ='1.0.0';
    const request = {
        interfaceName:'com.example.dubbo.PersonService',
        version: version,
        //group :'',
        method:'findById',
        types :['long'],
        values:JSON.stringify(values)
    };
const PROTO_PATH = __dirname + '/clazz_method_param.proto';

const grpc = require('grpc');
const protoLoader = require('@grpc/proto-loader');
const packageDefinition = protoLoader.loadSync(
    PROTO_PATH,
    {keepCase: true,
     longs: String,
     enums: String,
     defaults: true,
     oneofs: true
    });
const dubbo = grpc.loadPackageDefinition(packageDefinition).dubbo;
// https://github.com/grpc/grpc/blob/master/examples/node/dynamic_codegen/greeter_client.js
  const client = new dubbo.ProxyService('127.0.0.1:5050',
                                       grpc.credentials.createInsecure());
    client.InvokeProxy(request, function(err, response) {
    console.log('result:', response);
  });


```


