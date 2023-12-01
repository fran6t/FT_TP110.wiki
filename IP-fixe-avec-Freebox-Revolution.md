Pour contourner le problème d'adresse IP qui peuvent changer de la ou des prises, il est possible d'agir au niveau de ce que l'on appel le serveur DHCP de votre réseau, chez moi cette mission est confiée à la FreeBox Révolution. 

La première étapes consiste à bien identifier sa prise, pour cela nous allons regarder dans l'application TAPO du téléphone, car nous avons deux choses importantes, l'adresse IP et l'adresse MAC (adresse unique de la carte réseau d'une marque)

Exemple ici

![1701418485341](https://github.com/fran6t/FT_TP110/assets/4406087/38a61523-bd0e-4506-b085-82690bbd0481)

Comme l'indique l'ilustration, l'adresse IP ici est 192.168.0.41

Pour mémoire lorsque vous branchez un équipement WIFI (ici la prise Tapo) la première chose que l'équipement fait c'est de rechercher une borne WIFI souvent dans la maison c'est la Box de notre opérateur, l'équipement s'y connecte en demandant une adresse IP que la box va lui donner pour un certains temps (bau) nous allons donc agir à ce niveau pour que la box à la demande de l'équipement fournisse alors toujours la meme adresse. Chez moi le réseau commence à 192.168.0.1 (c'est l'adresse du routeur et de ma box) celle-ci répond aussi sur l'adresse 192.168.0.254 j'ai décidé chez moi qu'a partir de 70 ce serait les prises réseau, j'ai donc fixé des baux statics pour mes prises c'est avec l'addresse mac que la freebox ou le dhcp peut reconnaitre l'équipement et lui donner une adresse fixe. 

Sur la freebox il suffit d'aller dans la partie dhcp 

D'identifier son équipement, puis de faire un clique du bouton droit pour affecter un bail static 
![Bail-Static-Freebox-Revolution-0](https://github.com/fran6t/FT_TP110/assets/4406087/427d2d94-5dae-4d32-bc8c-4a8de4d8b809)
![Bail-Static-Freebox-Revolution-1](https://github.com/fran6t/FT_TP110/assets/4406087/57ee7089-41dc-45b2-ac45-1996de34ffdd)
![Bail-Static-Freebox-Revolution-2](https://github.com/fran6t/FT_TP110/assets/4406087/b7e9f796-8e56-4117-a4d2-7b194293c005)





