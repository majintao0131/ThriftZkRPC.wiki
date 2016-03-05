
This is a framework for RPC which uses zookeeper to make service discovery and thrift for communication protocol.

## Server Example
### server configure file
```xml
<?xml version="1.0" encoding="utf-8"?>
<server>
    <zookeeper>
        <address>192.168.1.66:2181,192.168.1.67:2181,192.168.1.68:2181</address>
        <timeout>3000</timeout>
    </zookeeper>
    <service>
        <path>/rpc/test1</path>
        <version>1.0.0</version>
        <weight>20</weight>
        <port>8080</port>
        <port>8081</port>
        <port>8082</port>
        <port>8083</port>
    </service>
</server>
```
### python source
``` python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

__author__ = 'jintao'

from RPCServer.RPCServerCluster import RPCServerCluster
from demo.EchoService.EchoService import Processor

import logging

logging.basicConfig()

class EchoServiceHandler(object):
    def __init__(self):
        self.__result_index = 0

    def echo(self, param):
        last_index = self.__result_index
        self.__result_index += 1
        return param + str(last_index)

def server():
    handler = EchoServiceHandler()
    rpc_server = RPCServerCluster('Server.xml', handler)
    if not rpc_server.init():
        print 'RPC Server Cluster Init Failed.'
        return
    rpc_server.start(Processor)

if __name__ == '__main__':
    server()

```
## Client example
### client configure file
``` xml
<?xml version="1.0" encoding="utf-8"?>
<client>
    <zookeeper>
        <address>192.168.1.66:2181,192.168.1.67:2181,192.168.1.68:2181</address>
        <timeout>3000</timeout>
    </zookeeper>
    <service>
        <service_name>EchoService1</service_name>
        <name>/rpc/test1</name>
        <version>1.0.0</version>
        <client_module>EchoService.EchoService</client_module>
        <client_class>EchoService.Client</client_class>
    </service>
    <service>
        <service_name>EchoService2</service_name>
        <name>/rpc/test2</name>
        <version>1.2.0</version>
        <client_module>EchoService.EchoService</client_module>
        <client_class>EchoService.Client</client_class>
    </service>
    <service>
        <service_name>EchoService3</service_name>
        <name>/rpc/test3</name>
        <version>4.0.0</version>
        <client_module>EchoService.EchoService</client_module>
        <client_class>EchoService.Client</client_class>
    </service>
</client>
```

### python source
``` python
__author__ = 'jintao'

from RPCClient.RPCClient import RPCClient
import logging
from tornado.ioloop import IOLoop
import datetime
from tornado import gen
import time
from time import clock

rpc_client = None
logging.basicConfig()

@gen.coroutine
def communicate(param):
    global rpc_client
    conn = rpc_client.get_client('EchoService1').echo(param)

    if not conn:
        print 'no valid connection to be used.'
        return
    start = clock()
    result = yield conn.connection().echo(param)
    finish = clock()
    print 'use ' + str(finish - start) + ' us, result : ' + result
    rpc_client.put_client('EchoService1', conn)

def client():
    global rpc_client
    rpc_client = RPCClient('Client.xml')
    if not rpc_client.init():
        print 'client init failed.'
        return
    time.sleep(1)
    io_loop = IOLoop.instance()
    def doCommunicate(param):
        communicate(param)
        io_loop.add_timeout(datetime.timedelta(seconds=0.1), doCommunicate, param)
    io_loop.add_callback(doCommunicate, "test1\n")
    io_loop.start()

if __name__ == '__main__':
    print 'in'
    client()
    print 'out'
```