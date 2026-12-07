# 2a_Stop_and_Wait_Protocol
## AIM 
To write a python program to perform stop and wait protocol
## ALGORITHM
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM


## server
```


import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

print("Server waiting for client...")
c, addr = s.accept()

while True:
    i = input("Enter a data: ")

    if i.lower() == "exit":
        break

    c.send(i.encode())

    ack = c.recv(1024).decode()

    if ack:
        print("Acknowledgement:", ack)
    else:
        break

c.close()
s.close()

```

## client:
```

import socket

s = socket.socket()
s.connect(('localhost', 8000))

while True:
    data = s.recv(1024).decode()

    if not data:
        break

    if data.lower() == "exit":
        print("Server disconnected")
        break

    print("Received data:", data)

    ack = "ACK: Data received"
    s.send(ack.encode())

s.close()


```



## OUTPUT

## server:



<img width="486" height="405" alt="Screenshot 2026-11-26 142625" src="https://github.com/user-attachments/assets/61c7efb8-ac29-4e03-b6f1-aed12290903d" />


## client:

<img width="496" height="398" alt="Screenshot 2026-11-26 142631" src="https://github.com/user-attachments/assets/b27a1418-f8a2-4e4a-9823-8f68f1d3b3c9" />


## RESULT
Thus, python program to perform stop and wait protocol was successfully executed.
