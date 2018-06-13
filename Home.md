Net sniffer(Packet Capture Application Program)


# -Introduction
## 1. 목적
Altera FPGA DE2-115 Board에서 보내는 데이터를 Host PC에서 감지, 전송 받기 위함.

## 2. 윈도우
실행환경: Windows 7, 10, Visual studio 2017<br/>
검증: Wireshark(Windows) 2.6.1(검증)<br/>
사용 언어: C<br/>
사용 라이브러리: WinPcap 4.1.2 Developer's Pack+WinPcap 4.1.3+pcap 헤더<br/>

## 3. 리눅스
실행환경: Virtualbox, CentOS 6.9<br/>
검증: Wireshark(Redhat) (검증용)<br/>
사용 언어: C<br/>
사용 라이브러리: Libpcap<br/>

# -Algorithm
 ![1](https://user-images.githubusercontent.com/40204622/41333743-6c936f9c-6ed2-11e8-90a9-5054fba76d28.PNG)

# -Progression
## 1. 라이브러리 설치
Windows와 Linux 환경 모두 pcap 헤더 및 라이브러리 선행 설치를 요구

Windows의 경우,
1. Winpcap 4.1.2 developer’s pack을 프로젝트 폴더에 넣고 
2. 프로젝트 속성에서 C/C++->일반->추가 포함 디렉터리에 .. \WpdPack\Include를 추가
 ![2](https://user-images.githubusercontent.com/40204622/41333744-6ce5ed62-6ed2-11e8-9e25-f74182de7399.PNG)
3. C/C++->전처리기->전처리기 정의 부분에서 WIN32;WPCAP;HAVE_REMOTE; 를 추가
 ![3](https://user-images.githubusercontent.com/40204622/41333745-6d18e834-6ed2-11e8-97fe-fd96c2e34588.PNG)
4. 다음, 링커->일반->추가 라이브러리 디렉터리에서 라이브러리 ..\WpdPack\Lib 를 추가
 ![4](https://user-images.githubusercontent.com/40204622/41333746-6d510700-6ed2-11e8-81e1-331cd1798ddf.PNG)
5. 마지막으로 링커->입력->추가 종속성에서 wpcap.lib;Packet.lib; 라이브러리를 추가
 ![5](https://user-images.githubusercontent.com/40204622/41333748-6d8c6f20-6ed2-11e8-9bc8-11bf4987b0cd.PNG)
6. 설정을 저장하면 환경 설정이 끝남

Linux의 경우, <br/>
sudo yum-config-manager --enable rhel-6-server-optional-rpms<br/>
sudo yum install libpcap-devel<br/>
sudo yum-config-manager --disable rhel-6-server-optional-rpms<br/>
3개의 명령어를 실행시켜서 libpcap을 다운하면 필요한 위치에 자동적으로 저장되고, pcap.h 사용시 알아서 라이브러리를 호출.<br/>

## 2. Bridge 네트워크 설정
가상머신 내에서 Host PC와 같은 데이터를 받기 위해선 네트워크 설정이 필요.<br/>
VMware에서는 네트워크 설정에서 네트워크를 VMNet0로, <br/>
VirtualBox에서는 어댑터에 브릿지로 설정<br/>

 ![6](https://user-images.githubusercontent.com/40204622/41333750-6dce11be-6ed2-11e8-9555-54d1f55ef8e8.PNG)
 ![7](https://user-images.githubusercontent.com/40204622/41333751-6dfdb982-6ed2-11e8-9796-6dd40d3e8f3a.PNG)

가상머신을 이용해서 통신을 하고 싶다면 우선 이더넷 장치를 구축해야 함<br/>
vi /etc/sysconfig/network-scripts/ifcfg-eth0<br/>
명령어를 이용해서 eth를 만들어준 다음, 포맷에 맞게 필요한 부분을 채움.<br/>
이때, vi명령어 맨 뒤의 eth0부분에서 0은 임의로 다른 원하는 숫자로 바꿀 수 있고, 이를 이용해서 여러 개의 이더넷 장치를 생성할 수 있음.

반드시 포함해야 될 이더넷 포맷은 다음과 같다.<br/>
DEVICE=eth0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//pcap_findalldevs을 이용해서 불러올때 device의 이름<br/>
BOOTPROTO=none&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//ip 부여 방식. Static은 고정, none은 따로 형식 부여 안함, dynmaic은 변화 가능<br/>
ONBOOT=yes&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//시스템 시작시 이더넷 장치 활성화 여부<br/>
HWADDR=xx:xx:xx:xx:xx:xx&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//이더넷 하드웨어 주소<br/>
NM_CONTROLLED=no&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//네트워크 설정 허용 여부<br/>
NETMASK=255.255.255.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//pcap_compile시 사용될 서브넷 마스크 주소<br/>
GATEWAY=192.168.xxx.xxx&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//gateway 주소 설정<br/>
DNS1=192.168.xxx.xxx&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//DNS 주소 설정<br/>
IPADDR=192.168.xxx.xxx&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//IP 주소 설정<br/>
TYPE=Ethernet&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//장치 설정. Ethernet 장치이므로 Ethernet. <br/>
IPV6INIT=no&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//IPV6 사용 여부<br/>
USERCTL=no&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//사용자 제어 가능 여부<br/>

이더넷 장치를 구축했다면, 가상머신 프로그램에서 해당 장치를 어댑터에 연결해서 네트워크 어댑터의 종류를 설정해줄 필요가 있음. <br/>
네트워크의 종류는 크게 3가지, NAT(Network Address Translation), Host-only, Bridge가 있음<br/>

**1. NAT**

 ![bridged](https://user-images.githubusercontent.com/40204622/41333621-0461b212-6ed2-11e8-88df-b327528124cc.jpg)

가상머신은 Host PC가 연결된 네트워크에 직접적으로 접근이 불가능하지만, NAT device를 통해 물리 장치와는 별개의 정보를 가진 상태로 네트워크에 접근이 가능한 형태의 어댑터

**2. Host-only**

 ![host-only](https://user-images.githubusercontent.com/40204622/41333622-04977f50-6ed2-11e8-8e31-59b9dae82cb2.jpg)
가상머신은 물리장치와만 통신이 가능하며, 가상머신끼리의 통신 역시 물리장치를 통해야만 가능 한편, HostPC와 연결된 네트워크와는 직접적인 통신이 불가능하고, 물리장치만 통신 가능

**3. Bridge**

 ![nat](https://user-images.githubusercontent.com/40204622/41333624-04ff94f0-6ed2-11e8-9950-35d150ce2c87.jpg)
가상머신과 물리장치 모두 HostPC의 네트워크에 직접적으로 연결되어 있어 통신 가능
주소 등의 정보 역시 모두 하나로 공유
프로그램에 어울리는 네트워크 형태는 Bridged 네트워크

## 3. Network filter
Pcap_compile, pcap_setfilter는 받을 패킷 데이터의 정보를 사전에 제어할 수 있음.<br/>
자세한 filter는 tcpdump 홈페이지에서 확인 가능<br/>
주로 사용되는 filter는 다음과 같음<br/>

Host&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//Host number<br/>
Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//Port number<br/>
Dst&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//Destination Address<br/>
Src&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//Source Address<br/>

Ip/tcp/ether&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//각각 IP, TCP, Ethernet을 의미. 데이터 계층 종류<br/>

Format은 주로 데이터 계층+주소 식으로 이루어짐.<br/>
예를 들어 우리 프로그램에서 사용된 filter는<br/>
"ether dst FFFFFFFFFFFF and ether src 01606e11020f"<br/>
로, 이는 이더넷 전송 시 설정한 source address 및 destination address<br/>


## 4. PCAP Function
프로그램에서 사용된 PCAP Function은 다음과 같음

* int pcap_findalldevs(pcap_if_t **alldevsp, char *errbuf)<br/>
OS에 연결된 모든 디바이스 정보를 불러옴<br/>
alldevsp는 디바이스 정보를 담고 있는 포인터, errbuf는 에러 버퍼<br/>

* void pcap_freealldevs(pcap_if_t *alldevsp)<br/>
해당 디바이스 리스트 포인터 해제<br/>

* pcap_t* pcap_open_live(char* device, int snaplen, int promisc, int to_ms, char *ebuf)<br/>
현재 사용하는 네트워크 디바이스의 패킷을 캡처<br/>
device는 연 네트워크 디바이스 이름, <br/>
snaplen은 캡처할 패킷 크기,<br/>
promisc는 캡처모드(1은 모든 패킷을 캡처),<br/>
to_ms는 타임아웃 설정 딜레이,<br/>
ebuf는 에러 버퍼<br/>

* int pcap_datalink(pcap_t* p)<br/>
현재 링크의 type를 return함<br/>
프로그램 내에선 이더넷 데이터만 받기 위해 사용<br/>
P는 open_live를 통해 받아온 네트워크 디바이스의 패킷<br/>

* int pcap_compile(pcap_t* p, struct bpf_program *fp, char *str, int optimize, buf_u_int32 netmask)<br/>
netmask와 filter를 패킷에 적용해서 bpf_program 형식의 구조체에 저장<br/>
bpf_program* fp는 패킷에 대한 필터를 만들어주고 이걸 기반으로 setfilter와 loop에서 패킷을 잡음<br/>
optimize는 network filter,<br/>
netmask는 네트워크의 mask, 서브넷mask<br/>

* int pcap_setfilter(pcap_t* p, struct bpf_program *fp)<br/>
저장한 구조체(필터) 형식을 코드 내부에서 적용함<br/>

* int pcap_loop(pcap_t* p, int cnt, pcap_handler callback, u_char* user)<br/>
패킷 데이터를 받는다<br/>
cnt는 읽을 개수(0이면 무한)<br/>
callback은 처리할 방법(별도로 구현)<br/>
user는 패킷 데이터 포인터<br/>

## 5. Ethernet Data Format (Protocol)
프로그램 내부에서 우리가 따로 구현한 데이터 포맷을 받기 위해 전용 구조체를 구현<br/>
크게는 IEEE 802.3 protocol 형식을 따름<br/>
하지만, 해당 protocol은 type/length가 0x0800.<br/>
Wireshark로 확인해본 결과 llc format의 일부를 따르므로, llc 형태를 필요에 따라 수정해서 구조체를 따로 구현<br/>

![8](https://user-images.githubusercontent.com/40204622/41333752-6e58a068-6ed2-11e8-866f-de358444838d.PNG)

![9](https://user-images.githubusercontent.com/40204622/41333753-6e8d881e-6ed2-11e8-840d-31caf4167101.PNG)

![10](https://user-images.githubusercontent.com/40204622/41333754-6ed0ccdc-6ed2-11e8-8151-82789f57af1d.PNG)

**Data Payload<br/>**
따라서 데이터를 받기 위해<br/>
전체 packet data에서 Ethernet byte수만큼 구현한 Ethernet 구조체에 넣고 제외,<br/>
LLC byte수만큼 동일한 작업 수행<br/>

원래대로라면 <br/>
이후 남는 Data가 순수 Data Payload여야 되지만, 우리가 사용한 protocol은 LLC까지도 data로 사용하는 format<br/>
따라서, 데이터 값 사용시에는 LLC+Data Payload 총 46byte를 사용<br/>

# -Result
 ![12](https://user-images.githubusercontent.com/40204622/41333755-6f183e14-6ed2-11e8-8e7f-241ff66ce66c.PNG)

실제 data를 보여줄 때 LLC 부분의 DSAP, SSAP, CF까지 포함한 모습을 확인 가능

# -Reference
이더넷 생성-https://www.lesstif.com/pages/viewpage.action?pageId=13631535
네트워크 설정-http://www.innervoice.in/blogs/2013/12/02/linux-bridge-virtual-networking/
패킷 필터-https://www.tcpdump.org/manpages/pcap-filter.7.html
pcap함수-http://karfn84.tistory.com/entry/ccnetwork-winpcappcaph-%ED%95%A8%EC%88%98-%EB%B6%84%EC%84%9D
