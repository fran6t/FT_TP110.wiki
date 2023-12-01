Pour contourner le problème d'adresse IP qui peuvent changer de la ou des prises, il est possible d'agir au niveau de ce que l’on appelle le serveur DHCP de votre réseau, chez moi cette mission est confiée à la FreeBox Révolution. 

La première étape consiste à bien identifier sa prise, pour cela nous allons regarder dans l'application TAPO du téléphone, car nous avons deux choses importantes, l'adresse IP et l'adresse MAC (adresse unique de la carte réseau d'une marque)

Exemple ici

![1701418485341](https://github.com/fran6t/FT_TP110/assets/4406087/38a61523-bd0e-4506-b085-82690bbd0481)

Comme l'indique l'illustration, l'adresse IP ici est 192.168.0.41

Pour mémoire lorsque vous branchez un équipement WIFI (ici la prise Tapo) la première chose que l'équipement fait c'est de rechercher une borne WIFI souvent dans la maison c'est la Box de notre opérateur, l'équipement s'y connecte en demandant une adresse IP que la box va lui donner pour un certains temps (bail) nous allons donc agir à ce niveau pour que la box à la demande de l'équipement fournisse alors toujours la même adresse. Chez moi le réseau commence à 192.168.0.1 (c'est l'adresse du routeur et de ma box) celle-ci répond aussi sur l'adresse 192.168.0.254 j'ai décidé chez moi qu'à partir de 70 ce serait les prises réseau, j'ai donc fixé des baux statiques pour mes prises c'est avec l'adresse mac que la freebox ou le DHCP peut reconnaitre l'équipement et lui donner une adresse fixe. 

Sur la freebox il suffit d'aller dans la partie DHCP 

D'identifier son équipement, puis de faire un clic du bouton droit pour affecter un bail statique 

Sur l'écran ci-dessous nous pouvons voir deux prises P110 qui sont encore avec une adresse dynamique puisque pas dans la plage d'ip que je veux il y a la 35 et la 41 
![Bail-Static-Freebox-Revolution-1](https://github.com/fran6t/FT_TP110/assets/4406087/57ee7089-41dc-45b2-ac45-1996de34ffdd)

Maintenant j'affecte à cette prise l'adresse 192.168.0.72 je pourrais ainsi la commander depuis le plugin script par cette adresse
![Bail-Static-Freebox-Revolution-2](https://github.com/fran6t/FT_TP110/assets/4406087/b7e9f796-8e56-4117-a4d2-7b194293c005)





