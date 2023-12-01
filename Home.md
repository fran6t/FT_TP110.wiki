Cette première version de doc est faite pour l’usage du script avec l’option mqtt, cela doit fonctionner aussi sans mqtt mais dans ce cas seule la partie [Utilisation Plugin officiel Script Jeedom](https://github.com/fran6t/FT_TP110/wiki/Utilisation-Plugin-officiel-Script-Jeedom) est intéressante

Pour rappel: 

 - La prise Tapo P110 est tout d’abord configurée et installée via l’application officielle de TP-LINK
 - Nous avons donc une prise fonctionnelle qui est configurée sur le même réseau que son Raspberry ou machine JEEDOM
 - Le programme va donc permettre sans l'option mqtt de mettre sur on, sur off la prise, d'interroger ses infos de puissances et autres infos que la prise fournie

Chez moi étant fan de MQTT qui permet une grande souplesse cela permet en cas d’option mqtt de rendre cette prise quasi compatible MQTT dans le sens ou tout ce qu'elle répond lorsqu’elle est interrogée par le programme est alors publié vers le broker MQTT et ainsi permettre de profiter de tous les avantages du MQTT (2 ou 3 Raspberry qui écoutent, éventuel afficheur autonome qui écoute, détection automatique de tous le topic d’info par le plugin MQTT de JEEDOM...)  