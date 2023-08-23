# Socket Programming

<aside>
☁️ 
2022-2 Computer Network(ENE4019/12274) Assignment
: Socket Programming

Dept. of Computer Science, Hanyang University 2021038122 Jiyeon Na


</aside>


# *1. server.py*

- 파이썬 라이브러리 중 `socket`, `_thread` 라이브러리 추가

```python
import socket
from _thread import*
```

- 클라이언트간의 채팅을 위해 전역변수로 클라이언트 소켓 정보를 담을 리스트(`clients`)를 만들어준다.
- clients에는 서버에 접속한 클라이언트 목록이 들어간다.

```python
clients = [] #list of clients connected to the server
```

- 서버 IP, Port

```python
#Server IP and Ports to open
HOST = '127.0.0.1'
PORT = 9999
```

- 서버 소켓 생성

```python
#creating a Server Socket
print('>> Server Start')
```

- `socket(family, type)`으로 소켓을 생성한다. family에는 IP4v, IPv6등이 있고, type은 소켓 타입으로 raw 소켓, 스트림 소켓, 데이터그램 소켓 등이 있다.
- IPv4를 사용하고, TCP 프로토콜로 통신할 것이기 때문에 `AF_INET`과 `SOCK_STREAM`을 사용한다.

```python
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```

- `setsockopt(socket, level, optname, optval, optlen)`을 이용해서 소켓 옵션을 설정한다.
- socket은 소켓의 번호, level은 옵션의 종류, optname은 설정을 위한 소켓 옵션의 번호, optval은 설정 값이 저장된 주소값, optlen은 optval 버퍼의 크기이다.

```python
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
```

- `bind(host, port)`를 이용해 IP주소와 Port를 할당한다.
- `listen()`을 통해 연결 대기를 해준다.

```python
server.bind((HOST, PORT))
server.listen()
```

- 쓰레드에서 실행되는 코드로, 접속한 클라이언트마다 새로운 코드가 생성되어 통신을 한다.
- 해당 클라이언트에게 받은 데이터를 다른 클라이언트에게 보내기 위해 소켓 정보 리스트를 가져와 다른 클라이언트의 소켓으로 데이터를 전송하게 구현한다.
- 클라이언트가 접속을 끊을 때까지 반복한다. (while문)
- 클라이언트와 지속적으로 정보를 주고 받아야하기에 `recv()`와 `send()` 부분을 반복문으로 반복시켜준다.

```python
#code that runs on the thread
#A new thread is created for each connected client to communicate
def threaded(client, addr):
    print('Connected by : ', addr[0], ':', addr[1])

    #repeat until the client disconnects
    while True:
        try:
            #when the data is received, it is sent back to the client (Echo)
            data = client.recv(1024)

            if not data:
                print('Disconnected by ' + addr[0], ':', addr[1])
                break;

            print('Received from ' + addr[0], ':', addr[1], data.decode())

            #Send a message to a client who is connected to the server except for the person who sent the message
            for client_socket in clients :
                if client_socket != client :
                    client_socket.send(data)

        except ConnectionResetError as e:
            print('Disconnected by ' + addr[0], ':', addr[1])
            break

    if client in clients:
        clients.remove(client)
        print('remove client list : ', len(clients))

    client.close()
```

- 클라이언트가 접속하면 새로운 thread를 생성해준다.
- 해당 클라이언트와 통신을 담당할 소켓을 thread에서 배정하고, 소켓 정보 리스트(`clients`)에 추가해준다.

```python
try:
    while True:
        print('Wait')

        client, addr = server.accept()
        clients.append(client)
        start_new_thread(threaded, (client, addr))
        print("Number of participants : ", len(clients))

except Exception as e:
    print('Error : ', e)

finally:
    server.close()
```

# *2. client.py*

- 파이썬 라이브러리 중 `socket`, `_thread` 라이브러리 추가

```python
import socket
from _thread import*
```

- 서버 IP와 열어줄 포트

```python
HOST = '127.0.0.1'
PORT = 9999
```

- 소켓 생성후, `connect()` 메소드에 접속하고자 하는 서버의 IP주소와 포트 번호를 넣어준다.

```python
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect((HOST, PORT))
```

- 서버에서 보내오는 데이터에 대한 메세지를 받는 메소드인 `recv_data(client)`를 만든다.
- thread로 구동을 시켜 `send()`와 `recv()`가 별개로 작동하도록 해준다.
- ***server.py***와 마찬가지로 접속한 동안 코드가 끝나지 않도록 반복문을 통해 계속 유지시켜준다.

```python
# method to receive messages from the server
# Thread-driven to work separately from the code sending the message
def recv_data(client):
    while True:
        data = client.recv(1024)

        print('recieve : ', repr(data.decode()))

start_new_thread(recv_data, (client,))
print('Connect Server')

while True:
    message = input('')
    if message == 'quit':
        close_data = message
        break

    client.send(message.encode())

client.close()
```

# *3. 실행 결과*

- 실행 환경 : ***MacBook Pro (13-inch, M1, 2020)***
- ***iTerm2***에서 윈도우 4개를 띄우고 실행했다.

### 1) *server.py* 실행

<img width="700" alt="sp1" src="https://github.com/najiyeon/2022_ENE4019_Computer_Network/assets/113894257/0cc22c3f-a367-4031-9a59-9f8708fad6ed">

- ***server.py***를 실행하면 server가 실행되고 기다린다.

<br>

### 2) *client.py*를 3개의 윈도우에서 각각 실행

<img width="700" alt="sp2" src="https://github.com/najiyeon/2022_ENE4019_Computer_Network/assets/113894257/91459802-3cc3-4321-b025-8bad4f8a8e22">

첫번째 client 접속

<br>

<img width="700" alt="sp3" src="https://github.com/najiyeon/2022_ENE4019_Computer_Network/assets/113894257/3dae1c4c-8d90-4122-921c-9d31caaf8711">


두번째 client 접속

<br>

<img width="700" alt="sp4" src="https://github.com/najiyeon/2022_ENE4019_Computer_Network/assets/113894257/00563ba8-e95a-4dc7-8878-cd3538323a95">

세번째 client 접속

<br>

- 위와 같이 client들이 접속하면 서버에 연결되었다는 메세지가 뜨고, 서버에는 몇개의 클라이언트들이 연결되었는지 뜬다.

<br>

### 3. client간의 채팅

<img width="700" alt="sp5" src="https://github.com/najiyeon/2022_ENE4019_Computer_Network/assets/113894257/ea43558e-69e8-425b-a8d7-f84a7b0a9b99">


첫번째 client에 메세지 입력

<br>

<img width="700" alt="sp6" src="https://github.com/najiyeon/2022_ENE4019_Computer_Network/assets/113894257/9bb59f14-60bb-405e-91b1-da82b5c61df4">

<br>

- 위와 같이 하나의 client에서 채팅을 치면 서버로 메세지를 보내고, 그 메세지를 다른 client들에게 전송하여 클라이언트들에게 메세지가 가는 것을 확인할 수 있다.

<br>

### 4. client 연결 끊기

<img width="700" alt="sp7" src="https://github.com/najiyeon/2022_ENE4019_Computer_Network/assets/113894257/448fad57-72ce-41af-9fb1-1e2a3d29687a">

첫번째 client 종료

<br>

- 위와 같이 quit을 입력하면 client의 연결이 끊기는 것을 볼 수 있다.
- 서버에서도 disconnected되었다는 메세지가 출력되고 연결된 클라이언트 수가 줄어든 것을 확인할 수 있다.

<br>

<img width="700" alt="sp8" src="https://github.com/najiyeon/2022_ENE4019_Computer_Network/assets/113894257/482121e3-2204-4500-b51e-1a3b83203541">

두번째 client에 메세지 입력

<br>

- 다른 클라이언트에서 메세지를 입력하면 종료한 클라이언트에는 메세지가 가지 않고, 세번째 클라이언트에게는 정상적으로 메세지가 가는 것을 확인할 수 있다.

<br>

<img width="700" alt="sp9" src="https://github.com/najiyeon/2022_ENE4019_Computer_Network/assets/113894257/83d60e95-2d07-415c-a767-8ced22facf60">

두번째 client 종료

<br>

<img width="700" alt="sp10" src="https://github.com/najiyeon/2022_ENE4019_Computer_Network/assets/113894257/e8cf7e12-3ebf-46c4-b5a8-4fc4b6739873">

세번째 client 종료

<br>

- 위와 같이 다른 client들도 정상적으로 종료되고 서버에 연결이 끊겼다는 메세지가 뜬다.
