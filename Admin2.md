# Troubleshooting DNS

## Troubleshoot 1

Tout d'abord j'ai essayé de ping "www.google.com" pour vérifier le fonctionnement du resolver.
![image](https://github.com/Fscalais/sandbox/assets/127421223/d89422da-e72d-4927-9aba-701b66c78193)  
On peut voir que ça ne fonctionne pas comme prévu.

***
Lors du ping vers google.com on ne voit aucune trace s'afficher vers le résolveur.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/586523a2-0692-44ef-b6e4-b01fff4dac5c)
![image](https://github.com/Fscalais/sandbox/assets/127421223/6a5c3c3a-9bf4-4ea9-ad65-750df3a4d11d)


***


Lors d'un dig en précisant l'ip du resolveur , il y a une réponse pour "www.google.com". Et on peut voir que le resolveur fonctionne bien.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/fdd695ae-c41a-4abe-a6b6-39978bc02363)  
![image](https://github.com/Fscalais/sandbox/assets/127421223/1cac2f35-6cbb-4273-b108-032e7d0cdc5b)  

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
Lorsque l'on fait un dig en précisant l'ip du SOA pour vérifier son fonctionnement, nous avons une réponse et voyons une requête DNS dans la trace Wireshark. Le problème vient donc du resolver.




