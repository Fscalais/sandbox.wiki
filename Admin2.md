# Troubleshooting DNS
_Scalais Florian 10/01/2024 2TL2_

## Introduction et concept théorique
### Pour comprendre de quoi on parle, voici une petite explication de certains concepts important:  
Protocoles de transport utilisé : 
TCP (Transmission Control Protocol) : fiable car s'assure que les données sont correctement reçues par la destination en utilisant des mécanismes de retransmission, d'acquittement, et de contrôle de flux.  
Utilise des ports pour le multiplexage et le démultiplexage. Chaque application sur une machine a un port unique, ce qui permet à TCP de gérer plusieurs connexions simultanées vers différentes applications.  
TCP offre un contrôle de flux pour éviter la congestion du réseau. Il ajuste le débit de transmission en fonction de la capacité du réseau et de la réception par le destinataire.  
TCP est capable de gérer la congestion du réseau en ajustant son débit en fonction de la congestion détectée.

***

UDP (User Datagram Protocol) : Ne garantit pas la fiabilité. Il n'y a pas de mécanismes intégrés pour la retransmission des données perdues.  
UDP utilise des ports pour le multiplexage et le démultiplexage, mais sans le mécanisme de connexion de TCP.  
UDP ne propose pas de mécanismes de contrôle de flux intégrés.  
UDP n'a pas de mécanismes de contrôle de congestion intégrés.


***
Le protocole DHCP (Dynamic Host Configuration Protocol) est un protocole réseau utilisé pour attribuer automatiquement des adresses IP et d'autres informations de configuration réseau à des périphériques sur un réseau.  
  
1. Demande d'attribution d'adresse IP : Lorsqu'un périphérique (client) rejoint un réseau, il peut utiliser le protocole DHCP pour obtenir une adresse IP et d'autres informations de configuration réseau. Le client envoie un message DHCP Discover sur le réseau, indiquant qu'il recherche un serveur DHCP disponible.  

2. Offre du serveur DHCP : Les serveurs DHCP disponibles sur le réseau reçoivent la demande et peuvent répondre en envoyant un message DHCP Offer au client. Le message Offer contient une adresse IP proposée pour le client, ainsi que d'autres informations de configuration telles que la passerelle par défaut, le masque de sous-réseau, les serveurs DNS, etc.  

3. Sélection par le client : Le client peut recevoir plusieurs offres de différents serveurs DHCP. Il sélectionne ensuite une offre en fonction de ses propres critères, généralement en choisissant l'offre avec la configuration la plus appropriée. Le client informe le serveur de sa sélection en envoyant un message DHCP Request.  

4. Attribution par le serveur DHCP : Le serveur DHCP reçoit le message Request du client, confirme la sélection, et attribue définitivement l'adresse IP au client. Le serveur envoie un message DHCP Acknowledgment (ACK) au client, contenant l'adresse IP et les autres paramètres de configuration.  

5. Renouvellement périodique : Les adresses IP attribuées par DHCP ne sont généralement pas permanentes. Les clients doivent renouveler périodiquement leur bail DHCP pour maintenir l'attribution d'adresse IP. Avant que le bail n'expire, le client peut envoyer un message DHCP Request pour renouveler son bail au serveur DHCP, qui peut répondre avec un message DHCP Acknowledgment.  

6. Libération de l'adresse IP : Lorsqu'un périphérique quitte le réseau ou n'a plus besoin de son adresse IP, il peut envoyer un message DHCP Release au serveur pour libérer l'adresse IP et indiquer qu'elle est disponible pour d'autres périphériques.


***
Le DNS (Domain Name System) est un système essentiel sur Internet qui permet de traduire les noms de domaine (par exemple, [www.example.com](http://www.example.com/)) en adresses IP numériques compréhensibles par les machines. Voici comment fonctionne le DNS, en couvrant différents aspects tels que la hiérarchie des noms de domaine, le rôle des serveurs, les protocoles, la délégation, le reverse DNS.  
1. Hiérarchie des noms de domaine : Le DNS utilise une structure hiérarchique pour organiser les noms de domaine. Les noms de domaine sont divisés en labels séparés par des points. Par exemple, "[www.example.com](http://www.example.com/)" a trois labels : "www", "example", et "com". À la racine de la hiérarchie se trouve le point (.) qui représente le niveau le plus élevé. En dessous de la racine, il y a des domaines de premier niveau (TLD) comme ".com", ".org", ".net", etc. Les sous-domaines sont créés en ajoutant des préfixes aux domaines de premier niveau. Par exemple, "subdomain.example.com" est un sous-domaine de "example.com".  

2. Rôle des serveurs DNS : Les serveurs DNS sont responsables de la résolution des noms de domaine en adresses IP. Il existe différents types de serveurs DNS, y compris les serveurs de la racine, les serveurs de noms de domaine de premier niveau (TLD), les serveurs autoritaires et les serveurs de cache.
Les serveurs de cache stockent temporairement les informations DNS pour accélérer les futures requêtes.  

3. Protocoles DNS : Le protocole principal utilisé par le DNS est le protocole UDP (User Datagram Protocol) sur le port 53. Le protocole TCP (Transmission Control Protocol) peut également être utilisé pour des transferts de données plus importants.  

4. Processus de résolution DNS : Lorsqu'un utilisateur entre un nom de domaine dans son navigateur, le système effectue une requête DNS pour obtenir l'adresse IP associée au nom de domaine. Le processus de résolution implique généralement la recherche dans les caches locaux, puis l'interrogation des serveurs DNS récursifs, qui, à leur tour, interrogent d'autres serveurs jusqu'à ce que l'adresse IP soit trouvée.  

5. Délégation : Les domaines peuvent être délégués à d'autres serveurs DNS pour gérer les informations associées. Par exemple, le serveur DNS d'un domaine de premier niveau (.com) peut déléguer la gestion des enregistrements d'un sous-domaine à un autre serveur.  

6. Reverse DNS : Le reverse DNS permet de traduire une adresse IP en nom de domaine. Cela est utile dans des contextes tels que la vérification de la légitimité des courriels (SPF) et l'identification des propriétaires d'adresses IP.  




## Troubleshoot 1

Tout d'abord j'ai essayé de ping "www.google.com" pour vérifier le fonctionnement du resolver.
![image](https://github.com/Fscalais/sandbox/assets/127421223/d89422da-e72d-4927-9aba-701b66c78193)  
On peut voir que ça ne fonctionne pas comme prévu.

***

Lors du ping vers google.com nous ne voyons aucune trace s’afficher vers le résolveur.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/c58baad1-442c-49aa-9d64-febabc44aa46)


***

On peut donc voir que le problème se trouve dans le DHCP et que nous avons besoin de rajouter une option domain-name-servers 192.168.0.1 pour indiquer l'ip du résolveur par défaut.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/d6f8aaf4-981f-4d4e-a723-0a459044e64a)


***
Après avoir relancé le serveur DHCP, nous pouvons ping "www.google.com" depuis le client.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/f2be6705-0933-4d32-a382-c6ff3fb269f0)  
![image](https://github.com/Fscalais/sandbox/assets/127421223/5e1d1c19-a966-4612-87e0-c2aa53358848)

## Troubleshoot 2  

Tout d'abord, j'ai fait un ping www.google.com et on peut voir que il n'y a pas de problème ici.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/f6183595-2df4-4eb5-821d-8b1a3ecf7add)


***
Mais quand on essaie un ping vers www.formation.lab ça ne marche pas et il n'y a pas de requête DNS dans la capture Wireshark.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/340678cf-dfc8-4d26-ac0c-640ce68d6fca)  
![image](https://github.com/Fscalais/sandbox/assets/127421223/1e477b65-f4bc-499f-a12a-5f3cb5fedb79)

***
En regardant dans le named.conf du résolveur on peut voir qu’il n’y a aucune zone qui forward les requêtes vers le formation.lab.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/2e56409b-dda1-485d-bc3d-afa72f5eaebb)

***
On ajoute alors la zone forward et la zone reverse dans le named.conf du résolveur.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/8d609daa-a522-4bef-b141-85870585c562)  

Après avoir ajouté cela, nous pouvons voir qu’un ping vers www.formation.lab fonctionne maintenant.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/b9cb6961-cee7-4e6c-98d7-7b7377991c68)
![image](https://github.com/Fscalais/sandbox/assets/127421223/b5c3ca67-a759-4a46-8922-82b881d3cb4a)  
Et que la zone reverse fonctionne elle aussi en utilisant un nslookup.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/88474b93-0528-489a-9c68-a7a1126ccf4e)


## Troubleshoot 3

Pour commencer nous faisons un ping pour regarder si le résolveur fonctionne et l’on peut voir que la requête fonctionne et l’on voit bien dans la capture wireshark la requête DNS.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/38fd3148-cd2e-4ac3-bede-5546e63e42fb)    
![image](https://github.com/Fscalais/sandbox/assets/127421223/6ff092d5-7054-4869-bf71-b46c12d359a6)  

***
Un nslookup de l’ip 192.168.0.4 nous renvoie bien le nom de domaine correspondant donc la zone reverse du SOA fonctionne.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/4e9b0647-69db-4804-a4fb-1b0a772a2d90)  

***
Lors d’un ping vers “www.formation.lab“ l’on peut bien observer la requête du résolveur au serveur SOA via la trace wireshark mais nous ne recevons pas de réponse correcte. Le problème se trouve donc dans la zone forward du SOA.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/a170dafa-5588-4ff5-ad6d-d905fa70f0db)  
![image](https://github.com/Fscalais/sandbox/assets/127421223/16adba65-5883-427e-8d3d-cd8503118890)

***
Dans le named.conf du SOA nous pouvons voir que la zone forward a l’air d'être bien configurée.
![image](https://github.com/Fscalais/sandbox/assets/127421223/d3c98cfb-77a5-42a0-9181-e88430434d41)  

Nous regardons alors dans le fichier zone forward et voyons ces deux erreurs. Il manque des points après les “soa.formation.lab”  
![image](https://github.com/Fscalais/sandbox/assets/127421223/f2b391d3-94c0-4f98-bdf9-5394b4ca9e06)

***
Nous pouvons voir maintenant avec un ping que la requête DNS fonctionne bien.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/117e622f-6381-4712-a424-d4b0dc6061bb)











