hadoop 용어 정리
1. Hadoop 대용량 데이터를 처리하는 분산처리 플렛폼(오픈소스 플임 워크), 아파치 재단에 응재된 오픈소스
2. HDFS(Hadoop Distribution File System): 하둡 분산처리 파일 시스템 * CORE
3. 하둡 에코시스템(Hadoop EcoSystem): 하둡이라는 플렛폼의 핵심은 hdfs인데 이것은 데이터 저장.수정 읽기 정도가 되기 떄문에 다양한 데이터를 처리하기 위한 프로그램을  하둡과 연동해 놓은 구조 or 시스템을 말한다. (하듑 생태계)

    _____________________________
    |
    | 			MR|PIG|Hive|
    |           Tez|
    |           YARN 
    |           HDFS  * 핵심 코드!
    |____________________________


    Hadoop version -> 2.xxxx
           version -> 3.xxxx

4. node : 서버(컴퓨터)

5. name node(master node) 
  : node들을 관리하고 메인이되는 노드(컴퓨터) 

6. data node(slave node)
  : 실제 데이터가 저장되고 처리 되는 노드(컴퓨터)




                  __
client(고객,웹브라져,모바일,사람) -- >      마스터 노드  |  슬레이브 노드
클라이언트가 무엇을 이야기 하는건가요?             1     |        3
                                      jobtracker ㅡㅡ |     namenode 1   
(병렬 처리 + 백업)                                \    |     test tracker 
												  \	  |      node manager
                                                   \  |     name node 2
                                                      |     test tracker 
                                                      |      node manager
                                                      |      name node 3
                                 hadoop 시스템         |      test tracker
                                  					  |      node manager 

7.하둡처리 방법
 





8.클러스터 :
여러개의 컴퓨터(nood,서버)가 하나처럼 동작하도록 구성해 놓은것


1 - 9:
10. Resource Manager
-  클라이언트가 요청한 어플리케이션 마다 지원을 관리
-  하둡 클러스터 내 1개

11. Node Manager
- 각 슬레이브 노드마다 1개
- 컨테이너와 자원의 상탵를 PM(Resource Manager)에게 통지

12. Application Master
-  어플리케이션의 실행을 관리하고 상태를 RM에게 통지
- 어플리케이션 마다 1개

13. Container
-  어플리케이션을 수행하는 역할
-  제한된 자원을 소유하며, 상태를 AM(Application Master)에게 통지



