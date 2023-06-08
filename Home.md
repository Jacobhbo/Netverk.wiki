# Velkommen til Netværk Målpinde!
# Målpinde:

### **1.  At selvstændig eller i samarbejde med andre løse en arbejdsopgave omhandlende en routet netværksløsning.**

Netværksinfrastruktur er hvor man bruger en router til at forbinde forskellige netværk sammen og muliggøre kommunikation mellem dem.

Kan gøres både med kabler og trådløse netværksforbindelser.

Bruges i mange forskellige miljøer såsom hjemmenetværk, små og mellemstore virksomheder

Fordele: Dele internetforbindelsen på tværs af flere enheder. Øget sikkerhed




### **2.  At beregne hvilken vej trafikken vil tage igennem netværket, baseret på output fra routertabeller i IPv4 og/eller IPv6**

For at vide vejen gennem netværket skal du have styr på hvad IP-addressen for afsenderen og destinationen er.

En routertabel er en liste over de forskellige netværksruter, som routeren kender til, og som kan bruges til at sende data videre gennem netværket.

Routertabellen indeholder information om, hvilke ruter der er tilgængelige og hvilke metrics som er for den bedste rute.

Metrics er faktorer som hastighed, afstand, antal hop eller båndbredde.

![image](https://github.com/Jacobhbo/Netverk/assets/111510486/cad9c08b-859d-4444-837c-01e16eb99379)



### **3.  På baggrund af en subnet/wildcard maske at beregne et IP-range.**

Man skal forstå subnet for at kunne beregne et IP-Range

Konverter subnet/wildcard masken til binær form (fks /24 = 11111111.11111111.11111111.00000000)

Find host. Fks 192.168.0.0 - 192.168.0.255. Netværksaddressen får 192.168.0.0 og Broadcast 192.168.0.255 så range er 192.168.0.1 - 192.168.0.254




### **4.  At forklare hvordan en switch fungerer og anvendes i et firmanetværk.**

En swtich hos et firmanetværk bruges til at oprette forbindelse til alle netværksenhederne såsom computere, printere og servere

MAC-adressering (Media Access Control) til at identificere enhederne i netværket. Hver enhed, der er tilsluttet switchen, har en unik MAC-adresse. 
Sendes til den specifikke enhed

Opdele netværket i separate virtuelle netværk, hvor enheder kun kan kommunikere inden for deres tildelte VLAN. Øget sikkerhed og kontrol over netværkstrafikken.

Portmirroring tillader switchen at kopiere og sende en kopi af alle datapakker, der passerer gennem en bestemt port, til en anden port. Godt til overvågning af netværkstrafik eller til fejlfinding.

Quality of Service (QoS): Switchen kan prioritere visse typer af netværkstrafik over andre. For eksempel kan den give højere prioritet til stemme- eller videoopkald for at sikre en god kvalitet af disse tjenester.

Redundans og linkaggregering: Flere porte kombineres for at øge båndbredden og sikre, at der er backup-forbindelser, hvis en port eller forbindelse fejler.




### **5.  At konfigurere basale sikkerhedsfunktioner på en router/switch f.eks. SSH og passwords.**

config t (indtaste konfigurationstilstand.)

crypto key generate rsa (kryptering og dekryptering af data)

giv 1024 bits (længden af nøglen, indflydelse på sikkerheden)

line vty 0 15 (alle VTY-linjerne, samme konfigurationsindstillinger.)

transport input ssh (Kun at acceptere SSH-forbindelser.)

username [brugernavn] privilege 15 secret [adgangskode] (brugerkonto med administratorrettigheder og en adgangskode.)

write memory (gemmes konfigurationen på enhedens startup-konfigurationsfil.)



### **6.  At konfigurere en switch med VLANs, port-security og trunking**

Log ind på Switchen, brug terminalprogram PuTTy.

-------------------------------------------------------------

Opret VLANs:  Definer de ønskede VLANs på switchen ved at tildele dem et VLAN-nummer og et navn. For eksempel kan du bruge kommandoen "vlan <VLAN-nummer> name <VLAN-navn>"

-------------------------------------------------------------

Brug kommandoen "interface <interface-navn>" efterfulgt af "switchport mode trunk" for at konfigurere interfacet som en trunk-port.


### **7.  At implementere Inter-VLAN routing vha. en router eller en L3 Switch.**

For at opnå inter-VLAN-routing med en router, skal du oprette separate fysiske interfaces til hver VLAN. Disse interfaces kan derefter konfigureres med individuelle IP-adresser, og routeren kan oprette routingtabeller for at muliggøre trafikruting mellem VLAN'erne. Routeren vil kræve ekstra konfiguration og kan være mere kompleks at administrere i forhold til en Layer 3-switch.

Layer 3-switch har både switch-funktionalitet til at håndtere VLAN-trafik og routing-funktionalitet til at håndtere trafik mellem VLAN'erne. Layer 3-switches kan konfigureres med VLAN'er og IP-adresser på grænsefladerne, ligesom en router. Fordelen ved at bruge en Layer 3-switch til inter-VLAN-routing er, at den giver højere ydeevne og lavere latenstid end en separat router.

### **8.  At Implementere statisk routing mellem to routere på IPv4 og/eller IPv6.**

Konfigurer IP-adresserne: 
IPv4 kommando : "ip address"
IPv6 kommando : "ipv6 address"

-------------------------------------------------------------

Aktivér routing-funktionaliteten på begge routere ved at aktivere IP-routing.
Kommando : "ip routing"

-------------------------------------------------------------

Identificér de netværk, der skal routes mellem de to routere.

-------------------------------------------------------------

Konfigurer statisk routing på begge routere. 

IPv4 bruges kommandoen "ip route" efterfulgt af destinationssubnettet og næste hop-adressen.

IPv6 bruges kommandoen "ipv6 route" efterfulgt af destinationssubnettet og udgangsgrænsefladen eller næste hop-adressen.

-------------------------------------------------------------

Gentag det ovenover på den anden router, men omvendt. Dette sikrer, at begge routere har den nødvendige information til at sende trafikken til hinanden.

-------------------------------------------------------------

Test forbindelsen ved at sende ping- eller traceroute-kommandoer fra en enhed på et subnet til en enhed på det andet subnet.

### **9.  At forklare funktionen af og konfigurere en default route.**

Til at starte med gå i routerens konfigurationstilstand med kommandoen "config t"

Skriv ind default-route kommandoen, for IPv4 er kommandoen "ip route 0.0.0.0 0.0.0.0 <næste hop-adresse / IP-addressen på gateway>

Gem ændringerne ved at skrive "end" og derefter "write" eller "copy running-config startup-config"


### **10. At konfigurere og idriftsætte en dynamisk routerprotokol (f.eks. RIP).**

Først identificer de routere som er i RIP-netværket. Der skal være mindst to routere for at etablere dynamisk routing.

Konfigurer IP-adresserne på hver router

Aktiver routing-funktionaliteten på hver router med kommandoen "ip routing" i global konfigurationstilstand.

Vælg en version RIP (RIP version 1 eller 2). RIP version 2 er mere moderne og understøtter blandet andet subnetmaskoplysninger og understøttelse af IPv6

Konfigurer RIP på begge router ved at følge disse trin:

Gå ind i routerens konfigurationstilstand ved at skrive "config t"

Skriv kommandoen "router rip" for at aktivere RIP-konfigurationstilstanden.

Skriv kommandoen "version 2" for at vælge RIP version 2

Skriv kommandoen "network <netværksadresse>". Gentag denne kommando for hvert netværk.

Gem ændringerne ved at skrive "end" og derefter "write" eller "copy running-config startup-config"

### **11. At forklare forskellen på dynamiske routerprotokoller (IGP/EGP – Distance Vector/Link State).**

Dynamiske routerprotokoller anvendes i netværk til at udveksle routinginformation mellem routere og opdatere routingtabeller automatisk.

Der er to forskellige typer af dynamiske protokoller: Interior Gateway Protocols (IGP) og Exterior Gateway Protocols (EGP). 

Interior Gateway Protocols (IGP):


### **12. At konfigurere DHCP server på en router.**

Config t

ip dhcp excluded-address first_ip last_ip
ip dhcp pool first_network
default-router 


### **13. At konfigurere og anvende standard Access-lister (ACL) i forbindelse med Network Address Translation (NAT) og simpel IP trafikregulering.**

Det er to forskellige hovedtyper ACL'er:
Standard ACL: Tillade eller blokere trafik baseret på kilde-IP-addressen. En simpel trafikregulering

Udvidede ACL: Kontrollere og filtrere trafik basseret på flere kriterier, såsom kilde- og destinations-IP-addresser, protokoller, portnumre og andre attributter. Avanceret trafikregulering og sikkerhedskontrol 


### **14. At implementere NAT på en router.**

Tildel både en IP-addresse til det eksterne og interne netværk. (eksterne = fysisk,   interne = digitalt)

Vælg hvilken type NAT du ville udføre (Static NAT, Dynamic NAT, NAT overload/PAT)

Opsæt NAT-regler hvor du angiver hvilke IP-addresser der skal oversættes fra interne til eksterne netværk

Opret en netværksrute som fx statisk rute eller en dynamisk ruteprotokol (sikrer at routeren kender ruten til både intern og ekstern netværk)

Du kan tilføje firewall-regler for kontrol over trafikken



