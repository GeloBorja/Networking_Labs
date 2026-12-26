## Site to Site VPN Lab Practice on Packet Tracer
This is my first time learning and implementing a site to site VPN between 3 branch LANs. My goal to provide a secure connection between the sites without a dedicated company owned private connection. 

<p align = "center">
  <img src = "Site_To_Site_VPN_Topology.png" width = "800">
  
### Addressing Scheme
  ### A.LAN Addressing
  | Location | Network | Gateway |
  |---|---|---|
  | Manila HQ | 192.168.10.0/24 | 192.168.10.1 |
  | Cebu | 192.168.20.0/24 | 192.168.20.1 |
  | Davao | 192.168.30.0/24 | 192.168.30.1 |

  ### B. WAN addressing
  | Connection | Network | First router | second router |
  |---|---|---|---|
  | HQ to ISP| 10.0.0.0/30 | HQ: 10.0.0.1 | ISP: 10.0.0.2 |
  | Cebu | 10.0.0.4/30 | Cebu: 10.0.0.5 | ISP: 10.0.0.6 |
  | Davao | 10.0.0.8/30 | Davao: 10.0.0.9 | ISP: 10.0.0.10 |
  
