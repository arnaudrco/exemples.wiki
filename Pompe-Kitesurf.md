Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

# réparation d'une pompe de Kitesurf

<img width="189" height="254" alt="image" src="https://github.com/user-attachments/assets/5411737c-05f8-49d7-966a-0bfbff2f2586" />

beaucoup de modèles sont électriques ; rien ne marchait alors que le moteur ékectrique de la pompe seule, la batterie sont intacts

<img width="297" height="355" alt="image" src="https://github.com/user-attachments/assets/d2a3e4a2-5ddb-4d2a-acbd-ec112772ec60" />

La carte est "tropicalisée" : les composants sont collés avec un vernis

<img width="363" height="318" alt="image" src="https://github.com/user-attachments/assets/854d8ace-5373-42fb-943a-fc43ef9a7e40" />

avec l'application, j'ai un suivi de la réparation 

<img width="373" height="377" alt="image" src="https://github.com/user-attachments/assets/847b666a-6969-48c6-818a-a3f45da33c1e" />

## réparation de la carte

je n'avais pu vu ; avec une loupe une diode est effectivement brulee

<img width="525" height="427" alt="image" src="https://github.com/user-attachments/assets/50cc7457-b712-4014-9ad7-8631bb8a1e1d" />

le diagnostic a ensuite été réalisé par [IA](https://github.com/arnaudrco/exemples/wiki/Intelligence-artificielle#r%C3%A9parer-par-ia)

# capteur de pression

Comment réaliser un interrupteur qui va couper la pompe lorsque la pression de consigne est atteinte ? j'utilise un capteur ms5837

<img width="589" height="513" alt="image" src="https://github.com/user-attachments/assets/529ab7ee-4bef-4ccd-8992-3028bdff3f30" />

Il existe un programme Python pour ce capteur ; voici le montage réalisé avec un écran OLED et un controleur esp32c3 

<img width="357" height="290" alt="image" src="https://github.com/user-attachments/assets/352a28b7-b7bb-487a-b2a8-7a710813c798" />


[CODE](https://github.com/anumby-source/developpement-voiture/tree/main/ms5837#readme)
