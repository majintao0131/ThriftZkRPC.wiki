Welcome to the ThriftZkRPC wiki!

## Server Example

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