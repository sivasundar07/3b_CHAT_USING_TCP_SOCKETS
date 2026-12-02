# 3b.CREATION FOR CHAT USING TCP SOCKETS
## AIM
To write a python program for creating Chat using TCP Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server
4. Send and receive the message using the send function in socket.
## PROGRAM
Client Side
~~~
import socket
s=socket.socket()
s.connect(('localhost',8000)) 
while True:
     msg=input("Client > ") 
     s.send(msg.encode()) 
     print("Server > ",s.recv(1024).decode()) 
~~~
Server Side
~~~
import socket 
s=socket.socket() 
s.bind(('localhost',8000)) 
s.listen(5) 
c,addr=s.accept() 
while True: 
    ClientMessage=c.recv(1024).decode() 
    print("Client > ",ClientMessage) 
    msg=input("Server > ") 
    c.send(msg.encode()) 
~~~
## OUPUT
<img width="1495" height="933" alt="Screenshot 2026-12-02 083216" src="https://github.com/user-attachments/assets/24ef6d0f-287f-4d28-b096-c368b217e969" />

<img width="1477" height="960" alt="Screenshot 2026-12-02 083227" src="https://github.com/user-attachments/assets/1808b06e-24be-449e-b81f-6c658566ff30" />

## RESULT
Thus, the python program for creating Chat using TCP Sockets Links was successfully 
created and executed.
