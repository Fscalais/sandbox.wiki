# Troubleshooting DNS

## Troubleshooting 1

Tout d'abord j'ai essayé de ping "www.google.com" pour vérifier le fonctionnement du resolver.
![image](https://github.com/Fscalais/sandbox/assets/127421223/d89422da-e72d-4927-9aba-701b66c78193)  
On peut voir que ça ne fonctionne pas comme prévu.

***
Lors du ping vers google.com on ne voit aucune trace s'afficher vers le résolveur.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/565934ba-81aa-405a-8fa6-12ced91db8fb)


***


Lors d'un dig en précisant l'ip du resolveur , il y a une réponse pour "www.google.com". Et on peut voir que le resolveur fonctionne bien.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/7515b476-2ac1-468b-aeed-806c22394a50)


***

On peut donc voir que le problème se trouve dans le DHCP et que nous avons besoin de rajouter une option domain-name-servers 192.168.0.1 pour indiquer l'ip du résolveur par défaut.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/d6f8aaf4-981f-4d4e-a723-0a459044e64a)


***
Après avoir relancé le serveur DHCP, nous pouvons ping "www.google.com" depuis le client.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/33600d81-544e-4f16-a144-31690f86e3fc)
