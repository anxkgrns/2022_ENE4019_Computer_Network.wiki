UDP Chat Room – 디자인 및 구현

우선, terminal에서 입력하고 입력을 받는 부분은 main으로 구성했습니다. 또 UDP 방식으로 peer to peer 형식으로 구현하기 위해 peer class를 만들어 구현했습니다.

Main.java
===
첫 if 문
java Peer (portNo)
- 가장 먼저 입력되어야 하는 ‘java Peer (portNo)’ 형태의 입력을 받고, 형식이 맞지 않다면 프로그램을 종료한다.
- 그 후 만약 올바르게 입력했다면, portnumber를 Peer 클래스에 생성하면서 저장한다

두 번째 if 문의 의미
## #JOIN, #EXIT, #CLOSE, Peer.send(message)
- 명령어로 ‘#’을 치고 입력한다면, # 뒤에 입력된 종류에 따라 명령어들 중에 하나를 실행한다고 간주한다. 만약 아니라면, Peer.send(message)를 실행한다.

### #JOIN – Peer.join_chat(chatgroup, peer_name)
- portNo을 입력하면서 생성한 Peer 클래스가 chat room에 들어가게 한다.
- #JOIN commend 입력 형식이 잘못 되었을 경우 잘못된 형식을 입력했다고 표시한다.
- 만약 peer 클래스가 이미 chat room에 들어가 있다면, 또다른 chat room에 들어가는 일을 방지하기 위해 이미 chat room에 들어가있다고 출력한다.
- 이때 입력한 채팅방 이름을 통해 ip를 생성한다.(hash_ip)
- chat room에 들어갈 때 사용할 이름도 입력받는다.
- 그 후 chat room에 어떤 peer가 들어왔다고 chat room에 띄운다.

### #EXIT – Peer.disconnect()
- Peer 클래스가 들어가있는 chat room을 나온다. 
- chat room을 나갈 때 chat room에 어떤 peer가 나갔다고 띄운다.
- 만약 chat room에 애초에 들어가 있지 않았다면 나올 chat room이 없다고 출력한다
- chat room에 들어가있는지 아닌지 여부를 ip를 null로 초기화해서 생각한다. 

### #CLOSE – System.exit(0)
- while(true)로 무한문을 돌고 있는 main 문을 종료시키는 명령어이다.

## Peer.send(message)
- 만약 ‘#’을 앞에 치지 않고 그냥 terminal에 입력을 했다면, chat room에서 채팅을 친 것으로 생각하고 실행한다.
- 만약 peer가 보내는 message가 공백이라면 message는 최소 한 글자는 포함해야 한다는 창을 띄운다. 
- 또, 만약 chat room에 들어가 있지 않은 상태(#JOIN을 안 친 상태)에서 message를 입력한다면 chat room에 들어가있지 않다고 띄운다.


### 구현 예시)

![image](https://user-images.githubusercontent.com/88487885/210362459-47c4240e-8fe7-4122-b76f-8252373050a4.png)
portNo : 400
chat1, chat2 채널을 방문해 대화를 나누었고, # 명령어들이 중복해서 발생하지 않는 것을 확인했습니다.

![image](https://user-images.githubusercontent.com/88487885/210362482-7b905bcd-da9a-4ff0-878e-f6498b24f771.png)
portNo : 400
#JOIN을 하기 전에 아무것이나 입력한다면 chat room에 안 들어가있다고 명시해준다.
또 chat room에 들어가서도 아무 문자도 선택하지 않은 채로 입력한다면 아무 message도 입력하지 않았다고 말해준다.