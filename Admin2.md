# Troubleshooting DNS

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






