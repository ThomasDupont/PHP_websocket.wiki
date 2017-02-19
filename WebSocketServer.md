# WebSocketServer documentation

## abstract class WebSocketServer

### __construct(_string_ $host = "localhost", _int_ $port = 9001)

create a websocket with the $host and $port specified<br>

***

### abstract protected void operation (_Socket_ $changedSocket)

The operation to do after a client message, $changedSocket is the client socket.<br>
This method could be linked with a model. To perform a notification loop, please use a thread.<br>
[php Threads](http://php.net/manual/en/class.threaded.php)

### abstract protected void push(_array_ $args = [])

Push a message to clients, the optional arguments contain all needing to perform the action.<br>

***
public methods <br>
### public array getClients ()

Get all connected clients, format: array(['token' => $token, 'client' => $socket], ... ). <br>

### public int getnbUsersConnected()

Get the total number of connected clients.<br>

### public string getInputStream()

Get the message send by the connected client, the client have to send a JSON object. <br>

### public WebSocketServer setOutputStream (_array_ $output)

Set the response before sending to the client. The array will be encoding to JSON.<br>

### protected void pushToClient(_array_ $clients)

Send the response to the array of clients, format: array(['token' => $token, 'client' => $socket], ... ).<br>

***
protected methods <br>

### protected void onConnect(_stdClass_ $args)

Perform action for each connection, $args format: ['ip' => $ip, 'socket' => ['token' => $token, 'client'=> $socket]]. <br>

### protected void onDisconnect(_stdClass_ $args)

Perform action for each disconnection, $args format: ['ip' => $ip, 'socket' => ['token' => $token, 'client'=> $socket]]. <br>



