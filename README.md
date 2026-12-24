## BAKAYMBILA TRADERS NETWORKING SINGLE HOMED SITE TO SITE LINKED TOPOLOGY ##
<img width="960" height="503" alt="TOPOLOGY" src="https://github.com/user-attachments/assets/cebe8c97-70ac-42aa-acd3-ced5a900b924" />
## DNS RESOLUTION PINGS ###
<img width="952" height="511" alt="dns resolution pings" src="https://github.com/user-attachments/assets/a4089317-fb52-4373-ba80-d14310e57585" />
## REMOTE ACCESS ###
<img width="948" height="511" alt="Remote access" src="https://github.com/user-attachments/assets/7729c9c6-0a47-481f-9ce8-26a2b5a80078" />
## SITE TO SITE TRACERT ###
<img width="946" height="498" alt="Site to site pings" src="https://github.com/user-attachments/assets/5a0af5f8-0422-47c8-aaf2-fd11e4124de7" />
## WEBSITE TRACERT ###
<img width="960" height="513" alt="Websites pings" src="https://github.com/user-attachments/assets/8250ba56-89bc-42fb-92d3-fffeb722d568" />
## CREDENTIALS AND DOMAIN (LAB REFERENCE) ###
-**USERNAME:** 'SSEKAMANYAYASIN'
-**IP DOMAIN:**  'yasinssekamanyaitlab.com'
-**PASSWORD:** 'Project3'
-**KAMPALA WIFI PASSWORD:** 'Project3'
-**ENTEBBE WIFI PASSWORD:** 'PRoject3'

## ADDRESSING & VLANS ###
|  Scope                    | Segment/Link                 |    Subnet                 |
| Kampala HQ            | Accounts (VLAN 20)         |  '10.0.1.0/26'           |
| Kampala HQ            | HR Department (VLAN 30)|  '10.0.1.64/27'          |
| Kampala HQ            | Server Room (VLAN 40)    |  '10.0.1.96/29'          |
| Kampala HQ            | DSW1 - EDGE(A)             |  '10.0.1.104/30'        |
| WAN                      | GRE Tunnel                     |  '10.0.2.132/30'        |
| Wakiso Branch       | Sales (VLAN 50)              |  '10.0.2.0/26'            |
| Wakiso Branch       | Server Room (VLAN 60)    |  '10.0.2.64/26'          |
| ISP Edge                | EDGE(A) to ISP               |  '100.0.2.0/30'          |
| ISP Edge                | EDGE(B) to ISP               |  '100.0.2.4/30'          |

## SIMULATED EXTERNAL TARGETS ###
- **You Tube (lab):**  '172.217.166.104/29' 
- **Google DNS (lab):** '8.8.8.0/28'
- **Centenary Bank (lab):** '196.10.138.0/26'

## CONNECTIONS DESCRIPTION ###
## KAMPALA BRANCH
  - **Accountant1:** connected to **ASW1(F0/3)**
  - **Accounts Printer:** connected to **ASW1(F0/4)**
  - **Accountant2:** connected to **ASW1(F0/5)**
  - **HR:** connected to **ASW1(F0/6)**
  - **HR Printer:** connected to **ASW1(F0/7)**
  - **Secretary:** connected to **ASW1(F0/8)**
  - **Kampala router:** connected to **ASW1(F0/9)**
  - **DHCP AND DNS Server** connected to **ASW2(F0/1)**
  - **MGT Server:** connected to **ASW2(F0/2)**
  - **IT TECH:** connected to **ASW2(F0/5)**
  - **ASW1(F0/1) connected to DSW1(F0/1)**
  - **ASW1(F0/2) connected to DSW1(F0/2)**
  - **ASW2(F0/4) connected to DSW1(F0/4)**
  - **ASW2(F0/3) connected to DSW1(F0/3)**
  - **DSW1(G0/1) connected to EDGE(A)G0/1**
  - **EDGE(A)S0/3/1 connected to ISP**

## WAKISO BRANCH ###
  - **Digital marketier** connected to **ASW3(F0/3)**
  - **SALES1** connected to **ASW3(F0/4)**
  - **Sales Printer** connected to **ASW3(F0/5)**
  - **Entebbe Router** connected to **ASW3(F0/6)**
  - **DHCP $ DNS Server** connected to **ASW4(F0/1)**
  - **ASW3(F0/1)** connected to **DSW2(F0/1)**
  - **ASW3(F0/2)** connected to **DSW2(F0/2)**
  - **ASW3(F0/3)** connected to **DSW2(F0/3)**
  - **DSW2(G0/1)** connected to **EDGE(B) G0/1**
  - **EDGE(B)S0/3/0** connected to **ISP**

## ACCESS LISTS
## KAMPALA AND WAKISO BRANCH ###
  - **Access list** 10
      - This was created specifically for PAT giving the router the permision to connvert the allowed addresses to public ip address.
  - **Access list** WEBSITE ACCESS
      - This was created to control what to access on the internet ;
      **GOOGLE(LAB):** Access allowed
      **YOUTUBE(LAB):** Access denied
      **CENTENARY BANK(LAB):** Access allowed
   - **Access list** 20
      - This was created to allow IT TECH PC to access all devices at Entebbe branch remotely from Kampala HQ




