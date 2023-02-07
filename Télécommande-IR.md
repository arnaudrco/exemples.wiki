Jouets à réparer

# télécommande de jouets

Réparation de télécommandes IR pour jouets et matériel électronique . Le protocole de certains jouets ( train Lidl à droite) n'est pas toujours standard

![image](https://user-images.githubusercontent.com/90700891/216776080-6678df37-c23d-4c21-8be8-da1d113c212a.png)

Sur arduino, nous utilisons la bibliothèque IRremote en prenant dans exemples>IRremote>ReceiveDemo

Pour un code identifié, le logiciel donne un numéro de commande pour chaque touche reconnue ; 0x45 est la touche arrêt

Protocol=NEC Address=0x0 Command=0x45 Repeat gap=40450us

Pour un code non identifié

Protocol=UNKNOWN Hash=0x0 17 bits (incl. gap and start) received
Received noise or an unknown (or not yet enabled) protocol
rawData[34]: 
 -1456300
 +3250,-1000
 +2150,-1050 +1050,-1050 +1050,-1000 +1100,-1050
 +1050,-1050 +1050,-1050 +2150,-1000 +2100,-1100
 +1000,-1100 +2100,-1050 +2100,-1050 +2100,-1050
 +2100,-1100 +2100,-1050 +1050,-1050 +1050
Sum: 45350
