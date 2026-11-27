# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Name: Siddharth CM
## Reg.NO:212225040413
## Date : 27-11-2026
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program 
```
client.py

import socket

s = socket.socket()
s.connect(("localhost", 8081))

ch = input("1.Download 2.Upload : ")

if ch == "1":
    req = "GET / HTTP/1.1\nHost: localhost\n\n"
    s.send(req.encode())

    data = s.recv(4096)
    print(data.decode())

else:
    msg = input("Enter data to upload: ")

    req = "POST / HTTP/1.1\nHost: localhost\n\n" + msg
    s.send(req.encode())

    data = s.recv(1024)
    print(data.decode())

s.close()


server.py

import socket

s = socket.socket()
s.bind(("localhost", 8081))
s.listen(1)

print("Server running...")

while True:
    c, addr = s.accept()

    request = c.recv(4096).decode()
    print("Request received")

    if "GET" in request:
        f = open("index.html", "r")
        data = f.read()
        f.close()

        response = "HTTP/1.1 200 OK\n\n" + data
        c.send(response.encode())

    elif "POST" in request:
        data = request.split("\n\n", 1)[1]

        f = open("upload.txt", "w")
        f.write(data)
        f.close()

        response = "HTTP/1.1 200 OK\n\nFile Uploaded"
        c.send(response.encode())

    c.close()

index.html:

<!DOCTYPE html>
<html>
<head>
    <title>CN Lab</title>
</head>
<body>
    <h1>Welcome to CN Lab</h1>
    <p>File Download Successful!</p>
</body>
</html>



```

## OUTPUT
client.py

<img width="1107" height="321" alt="image" src="https://github.com/user-attachments/assets/8b89dfd8-02bf-48db-8cda-eb10cfef03ba" />

<img width="1083" height="285" alt="image" src="https://github.com/user-attachments/assets/d528850d-9588-4980-8dd8-98f58c2bfb3e" />

server.py

<img width="1103" height="292" alt="image" src="https://github.com/user-attachments/assets/6993bf7e-b7e4-407c-8676-6df04da8ba48" />



## Result
Thus the socket for HTTP for web page upload and download created and Executed
