# Troubleshooting 1:  

Essayer d'accéder au site formation.lab  
![image](https://github.com/Fscalais/sandbox/assets/127421223/d3d4c21c-c940-4116-9c89-848aa6208e09)  
![image](https://github.com/Fscalais/sandbox/assets/127421223/c9df6d16-54cd-4a34-8b82-cb98f1bad1d0)  
Le site est inaccessible et on peut voir que le client n'a pas accès au site formation.lab  
![image](https://github.com/Fscalais/sandbox/assets/127421223/10125230-3543-4853-88e0-522477cb32bf)  
Il y a un échange mais dès que le client appele le serveur apache, on voit que le serveur renvoie "RST" donc n'atteints pas le serveur.  

Nous avons observé que le port écouté dans le fichier port.conf est le 80 mais a été configuré
au port 8080 sur le serveur via la commande “netstat -nltp”   
![image](https://github.com/Fscalais/sandbox/assets/127421223/8cdc4e55-c352-4a18-8fb2-163a5d23cd83)  
![image](https://github.com/Fscalais/sandbox/assets/127421223/9001ec93-2dd4-4130-824c-b6b127bd230d)  

***
Allons voir dans le fichier apach2.conf    
![image](https://github.com/Fscalais/sandbox/assets/127421223/2acc2a1b-a33e-4e8f-9f9b-6cf3a83026e1)  

![image](https://github.com/Fscalais/sandbox/assets/127421223/27981d68-f40f-4d51-9fce-dbb006f07e7f)  
Maintenant, le client a accès au site.  


***
 
# Troubleshooting 2:  

Accès au site formation.lab  
![image](https://github.com/Fscalais/sandbox/assets/127421223/d3d4c21c-c940-4116-9c89-848aa6208e09)    
Accès au site mais il y a un message d'erreur.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/ae4601c4-edf7-4cea-9372-07b7930a530c)  
Aucune perte entre le client et le serveur.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/ae961ff9-25e3-4ea3-af4f-5414c493768d)  
Il manque DirectoryIndex index.html dans le fichier apache2.conf.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/41b2daf5-f656-4bea-8ca2-e3f509947085)  
Le client a bien accès au site et toujours sans perte d'échange.




 




