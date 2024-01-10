# Mail 1

Je vais d'abord ping le serveur mail depuis le client pour voir si il y a accès.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/4643674c-268b-45fc-8939-25a71e630fc4)

Je vais ensuite envoyer un mail via mutt sur le poste client 1 (toto)

![image](https://github.com/Fscalais/sandbox/assets/127421223/0ffbb4d1-77fc-44ba-928c-dceecf1d5f96)
![image](https://github.com/Fscalais/sandbox/assets/127421223/3883e294-3fa6-4fe7-b895-7aec29509c63)  
SMTP session failed  

***
  
En fouillant dans le fichier main.cf, on peut voir une erreur à la ligne mynetworks. Il faut modifier l'addresse 182.168.0.0/24 par 192.168.0.0/24.  
Il faut relancer le serveur mail et ensuite c'est bon. 
![image](https://github.com/Fscalais/sandbox/assets/127421223/39345473-c7f8-4066-a27b-62dd61583892)
![image](https://github.com/Fscalais/sandbox/assets/127421223/eaef9521-c96f-45d0-bcb5-1145e9312bd1) 


***
# Mail 2

L'envoie du mail du poste 1 marche mais la réception sur le poste 2 ne marche pas. Pourtant le serveur mail a bien reçu le fichier.  
![image](https://github.com/Fscalais/sandbox/assets/127421223/fd140cfe-3d28-459f-9acc-02105b0006c8)

Dans le fichier dovecot.conf il y a une erreur dans mail_location. Il faut remplacer le "/etc" par "/var".  

![image](https://github.com/Fscalais/sandbox/assets/127421223/14440a4d-1f99-4de6-bf84-7d78801f8df7)  
![image](https://github.com/Fscalais/sandbox/assets/127421223/a34d7bae-5d1d-4080-8fbb-09be68e8681c)

![image](https://github.com/Fscalais/sandbox/assets/127421223/917d25f3-6234-4cd1-a089-d94e8142e3ea)


![image](https://github.com/Fscalais/sandbox/assets/127421223/39345473-c7f8-4066-a27b-62dd61583892)
![image](https://github.com/Fscalais/sandbox/assets/127421223/eaef9521-c96f-45d0-bcb5-1145e9312bd1)  

![image](https://github.com/Fscalais/sandbox/assets/127421223/a34d7bae-5d1d-4080-8fbb-09be68e8681c)

![image](https://github.com/Fscalais/sandbox/assets/127421223/af4c6a74-c283-4b04-8df6-5cdecbd9b153)

![image](https://github.com/Fscalais/sandbox/assets/127421223/8227f895-a83a-459e-a514-c7d4945983b4)

