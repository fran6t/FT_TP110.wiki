# Configuration du Virtuel Jeedom

Pour configurer ce virtuel suivez les étapes suivantes :

Pour fonctionner, ce virtuel repose sur deux autres objets, un objet Script c'est lui qui réellement permet de faire les actions comme la mise en route ou l'arret de la prise, et l'objet MQTT qui permet d'obtenir le rafraichissement de la puissance qui traverse la prise

1. **Rendez vous dans la partie gestion des virtuels :**
   Les virtuels sont rangés dans la catégorie "Programmation". Accédez à "Plugins" -> "Programmation" -> "Virtuel" et cliquez sur l'icône "Ajouter".

![Creation-Objet-Jeedom-Virtuel-0](https://github.com/fran6t/FT_TP110/assets/4406087/7d2df66f-f5c2-4134-b314-b2571cc10378)


2. **Installation du Plugin Script :**
   Une fois installé, le plugin sera rangé dans la catégorie "Programmation". Accédez à "Plugins" -> "Programmation" -> "Script" et cliquez sur l'icône "Ajouter".

3. **Configuration de l'Objet Script :**
   - Assurez-vous que l'objet script est actif.
   - La visibilité et l'énergie ne sont pas obligatoires, car cet objet script ne sera pas utilisé directement, mais plutôt par un virtuel que nous créerons ultérieurement.

   ![Exemple de définition de l'objet](https://github.com/fran6t/FT_TP110/assets/4406087/4b05f4ca-ec34-48d9-a6a9-5222731d6741)

4. **Création des Commandes Script :**
   - Créez cinq commandes script de type action.
   - Assurez-vous de passer les arguments corrects comme indiqué ci-dessous.

   ![Détail des commandes action](https://github.com/fran6t/FT_TP110/assets/4406087/01b04d3c-9bc2-4bfc-8dad-3cf1044eae2e)

Nous supposons que vous avez déjà placé le programme `ft_tp110` au bon endroit avec son fichier de configuration. Assurez-vous d'obtenir un écran similaire à celui illustré dans la dernière image.
