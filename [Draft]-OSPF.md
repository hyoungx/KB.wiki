OSPF는 Link state protocol

* Link state
    * Link : interface of the router
    * Link state : description of the interface.
        * IP address
        * Mask
        * Network Type
        * Connected routers
    * Link state 들이 link state database를 형성 ( LSDB )
* SPF algorithm
    * 초기화시 혹은 routing information 이 변경되면 LSA 를 생성. LSA는 link-state 모음을 represent
    * 모든 라우터는 flooding 방식으로 Link state를 교환
        * Link stats update를 받으면 자신의 database에 적용하고 다른 라우터에게 전달
    * Database 교환이 끝나면 shorted path tree 계산 수행.
    * 네트워크에 변경이 없다면(코스트 변경, 링크나 네트워크 추가/제거) OSPF는 조용함.​
    * 변경이 일어나면 link state 교환이 일어나고 path 를 재계산함.
    * 모든 라우터가 같은 LSDB를 이용하지만 각 라우터는 자신을 root로 하는 tree를 계산하여 자기 관점에서의 토폴로지를 만들어 냄
* OSPF cost
    * 인터페이스의 Cost(metric)는 특정 인터페이스로 패킷을 보낼 때 필요한 오버헤드(고정비용, 간접비용)를 가리킴
    * cost는 인터페이스의 bandwidth와 반비례
    * cost는 10^9 / bandwidth(bps)
        * 10Mbps 는 10. 100Mbps는 1.
        * 10^9를 reference bandwidth 라고 함. (100Mbps)
* Area, Border Router
    * Link-state update가 flooding 방식으로 교환되므로 하나만 변해도 전체 라우터에 영향이 감.
    * flooding과 Sptree 계산을 제한하기 위해서 area를 도입.
    * AREA 내의 모든 라우터는 database가 같아야 함.
    * AREA는 interface 단위로 설정.
    * 하나의 area 에만 속하는 라우터를 internal 라우터
        * 이 라우터의 모든 interface는 같은 area에 속함.
    * 둘 이상의 area에 속하는 라우터를 ABR
        * ABR은 백본 area와 연결된 다른 area의 정보를 유지해야 함.
    * 다른 protocol과 연결되어 있거나 다른 OSPF instance에 연결된 router를 ASBR
    * 한 라우터는 ASBR, ABR 둘 다 될 수 있음.
    * Area-id 는 32bit길이의 integer. 단 표기는 human readable하도록 A.B.C.D 형태로 표기하는 경우가 많다.
    * area를 나누어 여러 개가 되면 그 중 하나는 무조건 area 0이 되어야 함. ( backbone area )
    * Area 0 에서부터 시작해 다른 area로 확장해 나가나는 것이 좋음.
    * 모든 AREA는 물리적으로 AREA 0 과 연결되어야 함.
        * 단, 물리적인 연결이 제한 되는 경우 virtual link를 설정하여 간접적으로 연결가능
    * Virtual link를 이용하여 area 0 을 분할하여 구성 가능하다. ( partitioning )
* Link state packet
    * 라우터 링크
    * 네트워크 링크
    * Summary route : inter-area route. 다른 area에서 넘어온 route.
    * External route : 다른 protocol 이나 다른 OSPF instance에서 넘어 온 route.
* Neighbor
    * 공통의 segment를 공유하는 router끼리는 그 segment에서 neighbor가 된다.
    * 각 interface로 multicast를 이용하여 hello를 주기적으로 보내면 그 hello를 이용하여 neighbor를 선출.
    * Neighbor가 보낸 hello에 자기 자신이 있으면 neighbor를 수립.
        * 이런 방식으로 양방향 통신이 보장됨
    * Neighbor는 primary address로만 negotiation됨.
        * Secondary address 는 primary address와 같은 area로 제한 됨.
    * negihbor를 맺기 위한 맞아야 할 조건
        * Area-id
        * 같은 subnet
        * Authentication
        * Hello interval
            * Keep alive 역할. Exisatence에 대한 acknowledge가 됨.
            * DR 선출을 위해서도 필요함.
        * Dead interval
            * neighbor가 down 이라고 판단하기 전까지 hello를 못 받는 시간
        * Stub area flag
    * P2P가 아닌 segment의 경우 DR과 BDR을 선출하여야 함
        * Database 교환을 줄이기 위해서. O(n2) --> O(n)
        * 근래에는 대부분 ethernet P2P 구성이므로 생략.
    * Adjacency State
        * Down
        * Attempt
            * NBMA에서만
            * Neighbor로 부터 받은 것이 없음.
            * neighbor를 찾기 위해 짧은 주기로 hello를 보냄? ( reduced rate Poll Interval )
        * Init
            * Neighbor로 부터 hello를 받음. 아직 양방향 통신은 수립되지 않음.
        * 2way
            * neighbor와의 양방향 통신이 수립됨.
            * neighbor로 부터 받은 hello 의 neighbor list에 자기 자신이 있음
            * 이 state의 말미에 DR, BDR이 선출됨.
            * 이 stage의 말미에 database 교환을 위한 adjacency를 맺을지 말지를 결정
                * 상대 router가 DR이나 BDR이냐, p2p냐 virtual link 냐 등등을 고려
        * Exstart
            * Information 교환 시작. 
            * Sequence number를 사용하여 항상 최신의 정보를 받을 수 있도록 보장
            * 둘중 하나가 primary가 되고 남은 하나가 secondary가 됨
                * primary가 secondary의 정보를 polling 하는 방식
            * 모든 LSDB를 database description packet으로 전달.
        * Loading
            * Information exchange가 마무리 됨.
            * Database description으로 주고 받은 정보에 대해서 실제로 link-state request
        * Full
            * Adjacency 완료