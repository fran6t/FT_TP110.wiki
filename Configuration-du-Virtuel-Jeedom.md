# Configuration du Virtuel Jeedom

Pour configurer ce virtuel suivez les étapes suivantes :

Pour fonctionner, ce virtuel repose sur deux autres objets, un objet Script c'est lui qui réellement permet de faire les actions comme la mise en route ou l'arret de la prise, et l'objet MQTT qui permet d'obtenir le rafraichissement de la puissance qui traverse la prise

Exemple du virtuel que nous allons créer 

![Creation-Objet-Jeedom-Virtuel-0](https://github.com/fran6t/FT_TP110/assets/4406087/7d2df66f-f5c2-4134-b314-b2571cc10378)

1. **Rendez vous dans la partie gestion des virtuels :**
   Les virtuels sont rangés dans la catégorie "Programmation". Accédez à "Plugins" -> "Programmation" -> "Virtuel" et cliquez sur l'icône "Ajouter".

   Chez moi les objets sont rangé dans maison, il faut cette fois-ci que activé et visible soit cochés sinon vous n'aurez pas d'affichage dans votre tableau de bord

![Creation-Objet-Jeedom-Virtuel-1](https://github.com/fran6t/FT_TP110/assets/4406087/3840b64b-693d-4aa8-9c10-9aa5383057eb)

2. **Les commandes et infos du virtuel**
   Ci-dessous nous voyons comment est réalisé le virtuel, nous pouvons voir qu'il y a deux commandes de type "info" et deux commandes "action"

   Les deux commandes de type info sont tenues automatiquement à jour par le retour que fait l'objet MQTT

   Les deux commandes de type action actionnent leurs correspondants du plugin script

![Creation-Objet-Jeedom-Virtuel-2](https://github.com/fran6t/FT_TP110/assets/4406087/476291c0-5adf-4842-8385-89b8dcba6696)


