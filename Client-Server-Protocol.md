# 1. text-protocol
## Supported 
* COM_INIT_DB  
Specifies the default schema for the connection.   
* COM_PING  
Sends a packet containing one byte to check that the connection is active.    
* COM_QUERY  
Sends the server an SQL statement to be executed immediately.  
* COM_QUIT  
Client tells the server that the connection should be terminated.   

## Not Supported  
* COM_CHANGE_USER  
Resets the connection and re-authenticates with the given credentials.  
* COM_DEBUG  
Forces the server to dump debug information to stdout  
* COM_RESET_CONNECTION  
Resets a connection without re-authentication.  
* COM_SET_OPTION  
Enables or disables server option.   
* COM_STATISTICS  
Get internal server statistics.  
* COM_CREATE_DB   
* COM_DROP_DB  


## Internal  
* COM_SLEEP  
Used inside the server only.  
 
## Deprecated
* COM_PROCESSLIST  
Deprecated from 5.7.11.  
* COM_PROCESS_KILL  
Deprecated from 5.7.11.   
* COM_FIELD_LIST  
Deprecated from 5.7.11.  
* COM_SHUTDOWN  
Deprecated from 5.7.9.   

# 2. Binary Protocol (Prepared Statements)  
## Supported  
* COM_STMT_CLOSE  
Closes a previously prepared statement.  
* COM_STMT_EXECUTE  
Executes a previously prepared statement.  

* COM_STMT_RESET   
Resets a prepared statement on client and server to state after preparing.   
* COM_STMT_SEND_LONG_DATA  
When data for a specific column is big, it can be sent separately.  

## Faked 
* COM_STMT_PREPARE  
Prepares a statement on the server  
COM_STMT_PREPARE response is faked. Parameters and numbers are faked.   

## Not Supported  
* COM_STMT_FETCH  
Fetches rows from a prepared statement