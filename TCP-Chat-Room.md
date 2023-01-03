TCP Chat Room – 디자인 및 구현

TCP 채팅 프로그램을 구성하기 위해서 client 과 server를 구성해 만들었습니다. 

Server.java
===
- ‘java Server (portnumber1) (portnumber2)’를 통해 Server를 실행하고 (portnumber1)을 통해 채팅 시스템을 담당하는 ServerSocket(server_socet_chat), (portnumber2)를 통해 파일 다운로드와 전송을 위한 ServerSocket(server_socket_file) 두 개를 구성한다.

## //message
- Client가 실행되고 만들어지면, ServerSocket(portnumber1).accept()를 통해 socket을 생성하고 그 socket을 기준으로 Server가 client로부터 메시지를 받고 메시지를 보내주는 Server_rec_thread() thread를 시작시킨다.

## //file
- #PUT #GET 함수를 실행시키면 Client에서 (portnumber2)를 기준으로 생성된 socket이 만들어지고, 이때, server에서는 (portnumber2)를 기준으로 만들어 놓은 ServerSocket.accept()를 통해 socket을 만듭니다. 
- #PUT 명령어일 때는, socket을 통해 server에 받아온 파일을 FileServerSave/(chat room name) 디렉토리 안에 받아와서 저장한다(다운로드). 
- #GET 명령어 때는, socket을 통해 FileServerSave/(chat room name) 디렉토리 안의 (file_path) 파일을 client로 보내준다 (파일 전송).

Client.java
===
- ‘java Client (IP) (portnumber1) (portnumber2)’를 통해 Client를 실행한다. 

## //message
- Client가 실행되면 (IP)와 (portnumber1)를 통해 socket을 생성하고 그 socket을 통해 client가 sever로부터 메시지를 받는 Client_rec_thread()와 server로 메시지를 보내주는 Client_send_thread(), 총 thread 두 개를 실행시킨다. 

## //file
- #PUT 함수를 실행시키면 Client_send_thread()에서 (IP)와 (portnumber2)를 통해 socket을 생성하고, FilePutSpace 디렉토리 안의 (file_path) 파일을 Server로 보내준다.
- #GET 함수를 실행시키면 Client_rec_thread()에서 (IP)와 (portnumber2)를 통해 socket을 생성하고, FileGetSpace 디렉토리 안에 Server로부터 받아온 파일을 저장한다 (다운로드).
 
![image](https://user-images.githubusercontent.com/88487885/210363522-86dd650c-1dfa-4e93-9ed3-6ce3ab5dd909.png)
#JOIN, #CREATE, #STATUS, #PUT, #GET, #EXIT는 명령어로 나머지는 client가 보내는 message처럼 취급해서 출력 메시지를 보내준다.   
-> 명령어들이 각 thread에서 어떻게 작용하는지는 아래에서 서술하겠습니다.

# #JOIN, #CREATE, #STATUS, #EXIT
- Chat_room_manager.java & Chat_room.java  
![image](https://user-images.githubusercontent.com/88487885/210363546-a21010e4-c231-4fa5-adc9-17df8e277730.png)
  
-> How Chat_room_manage & Chat_room works  
- Chat_room_manager가 List<Chat_room> room_lists를 가지고 있어, server에 어떤 chat room들이 생성되었는지 확인할 수 있다.
- Chat_room은 만들어진 Chat_room을 의미하고, 채팅방의 이름과 HashMap<String,Server_rec_thread> users를 가지고 있어, 각 채팅방의 이름과 각 채팅방에 누가(Client) 들어가 있고, 어떤 Server_rec_thread와 각 Client가 메시지, 명령어를 주고 받는지 알 수 있다.

## #JOIN
- 만들어진 server가 가지고 있는 chat_room_manger에서 Client가 들어가고 싶어하는 chat_room이 있는지 확인한다. 
- (내가 들어가고자 하는 채팅방 이름이 list안에 있는지 확인) 있다면 해당 Chat_room에 Client와 그 Client가 주고받는 Server_rec_thread를 HashMap에 추가하고, Client를 채팅방에 추가해준다. 
- 만약, 채팅방에 Client와 같은 이름의 다른 client가 있다면 name +“*”을 통해 이름에 *을 붙혀 다른 사람임을 표현했다. 채팅방이 없다면 안된다고 출력한다.

## #CREATE
- server가 가지고 있는 chat_room_manger에서 Client가 만들고 싶어하는 chat_room이 있는지 확인한다. 
- 만약 채팅방이 없다면 채팅방을 Chat_room_manager에 추가해주고, 해당 Chat_room에 Client를 추가해준다. 
- 채팅방이 있다면 안된다고 출력한다.

## #STATUS
- Client가 지금 속해있는 Chat_room을 확인하고, 그 Chat_room의 이름, 그 채팅방에 들어가있는 Client들의 이름을 출력한다.
- 채팅방에 속해있지 않으면 STATUS를 출력할 수 없다

## #EXIT
- Client가 속해있는 Chat_room에서 Client를 제거하고, Client가 속해있는 Chat_room이 없게 만든다.
- 한번 생성한 Chat_room는 내가 생성한 것이기 때문에, 그 채팅방을 구성하는 Client가 없더라도 Chat_room은 제거되지 않는다.
- 채팅방에 속해있지 않다면 제거할 수 없다고 나온다.

## send_chat_room_msg(String msg)
- Client가 속해있는 Chat_room을 Chat_room_manager가 확인해서 그 채팅방에 들어가있는 모든 Client 들에게 msg를 보내는 함수이다.

# #PUT, #GET 
- 채팅방 안에서만 실행되는 명령어이다.
- 여러번 반복해서 실행해도 잘 실행된다.

## #PUT – Client_send_thread -> Server_rec_thread
 -> 주의사항 : FilePutSpace안에 있는 파일만 전송이 가능하다.(+txt.java.png,gif,hwp.mp4 							       확장자들만 보낼 수 있다.)  
- Client.Connect_file_Server()를 통해 (IP) (portnumber2)을 통해 socket 만든다. 
- 이렇게 만든 socket을 Server_rec_thread에서는 Server을 만들 때 만든 ServerSocket(server_socket_file)에서 .accept()를 통해 socket을 받아온다. 
- Client가 만든 socket은 Client_rec_thread에서 .close()한다. Server에서 받아온 socket은 파일을 다 전송받고(다운로드) .close()를 통해 socket을 닫는다.
- Client_send_thread에서 FilePutSpace 디렉토리 안에 있는 파일(file_path)를 buffer단위(64KB)로 전송한다(전송할 때 #을 출력해서 진척도를 표시한다). 
- 파일(file_path)가 디렉토리가 없다면 파일을 전송할 수 없다. 이렇게 전송한 파일은 Server_rec_thread에서 다운로드된다. - Server에 다운로드하기 위해 FileServerSave/(chat_room) 디렉토리를 만들어 그 안에 파일(file_path)를 저장한다. 
- 디렉토리를 다음과 같이 만드는 이유는 파일을 업로드한 채팅방에서만 파일에 접근이 가능해야 하기 때문이다.

## #GET - Server_rec_thread -> Client_rec_thread

- Server_rec_thread에서는 socket을 #PUT에서 하는 것처럼 .accept()를 통해 받아온다. 
- Client_rec_thread에서는 Client.Connect_file_Server()를 통해 #PUT와 같이 socket을 만든다. 
(뒤에 받아오는 thread에서 socket을 만들고 그것을 보내주는 server에서 socket을 감지하고 사용한다는 것이 가능한 이유가 socket을 만들거나, 파일을 보내기 전에 명령어를 먼저 넘겨 각각의 thread가 동작하도록 만들었기 때문이다 – thread의 성질을 활용한다)
- Client가 속해있는 방에서 사용할 수 있는 명령어이다. 
- Server_rec_thread에서 FileServerSave/(chat_room) (여기서, chat_room은 Client가 속해있는 채팅방이다) 디렉토리에 저장되어있는 파일(file_path)을 전송한다. 
- 만약 이 디렉토리 안에 파일(file_path)가 없다면 파일을 전송할 수 없다. 
- Client_rec_thread에서는 그 전송된 파일을 FileGetSpace 디렉토리에 저장한다.(다운로드)


# 구현 예시)

![image](https://user-images.githubusercontent.com/88487885/210363574-902eedaf-ff59-4e6f-959e-0e65ebc173d2.png)

intellij에서 여러 6개의 Client와 1개의 Server를 실행한 모습이다.


구현된 file들과 그 디렉토리 )  
![image](https://user-images.githubusercontent.com/88487885/210363634-59b3a24d-f7df-491b-8473-13f9d77d927b.png)  -> ![image](https://user-images.githubusercontent.com/88487885/210363657-fcae77f4-a287-47a8-8849-68b8bb3b16ce.png)

다음과 같이 파일이 전송, 다운로드 되고, 디렉토리가 만들어진다.