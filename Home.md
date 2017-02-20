Welcome to the PHP_websocket wiki!

##Server configuration and launch
<br>
###Launch with default configuration
```PHP
$socket = new WebSocket();
$socket->run();
```

<br>
###Launch with complete configuration
```PHP
$socket = new WebSocket("localhost", 9001);
$socket->setAuthorizedDomains(["localhost", "example.com"]) // The origin domains
       ->setbufferOctets(1024) //the max size of buffer.
       ->setMaxUsersConnected(2)
       ->setDomainForSocket("localhost") // the socket domain for the header
       ->setSocketTimeOut(10000)// in microseconds, depend the CPU capacity and your usage
       ->setMemoryLimits(1024,4096) //set the log (yellow zone) and max (red zone) memory limit. The socket pause if the second limit is exceeded
       ->run();
```
<br>
### Default value list

| Description        | Unit  | Value           | Method  |
| ------------------ |:-----|:---------------| :-----|
| host           | string     | localhost   | constructor |
| port           | int     | 9001   | constructor |
| Authorized domains | array     | localhost   | setAuthorizedDomains(array $list) |
| Buffer size in octet | int     | 1024   | setbufferOctets(int $octets) |
| Maximum of user's connection | int| 100   | setMaxUsersConnected(int $max) |
| Socket Time out (the waiting time for datas) in microseconds | int  | 10000   | setSocketTimeOut(int $msec) |
| Domain use for socket connection (virtualHost) | string| localhost   | setDomainForSocket(string $domain) |
| The log and max memory limit <br> If the log Limit is exceeded, the program log the memory usage,<br> if the max limit is exceeded, the program pause | int| memory_limit   | setMemoryLimits(int $logLimit, int $maxLimit) |

### Add a model class (as example)

The Models Interface perform method who must be implemented to get the instance of the WebSocket.