# Difficultés Rencontrées et Retours d'Expérience

Le déploiement sur site du système de contrôle d'accès autonome a présenté plusieurs défis techniques majeurs. Leur résolution a permis de fiabiliser l'infrastructure globale de **Nautilus SARL**.

---

### 1. Défaut de raccordement physique entre la Centrale Cloud+ et la carte mère du Tourniquet
* **Le Problème :** Lors des premiers essais, le serveur Flask validait correctement les tickets et renvoyait un signal d'autorisation, mais le tourniquet restait obstinément bloqué. L'analyse au multimètre a révélé une absence totale de transmission du signal électrique. La centrale Cloud+ était mal reliée aux broches de commande de la carte mère du tourniquet, empêchant le relais de fermer le circuit de déclenchement (Contact Sec).
* **L'Impact :** Rupture totale du flux d'échange d'informations entre la logique réseau et l'actionneur mécanique. La commande d'ouverture se perdait au niveau du bornier mal serré.
* **La Solution :** Reprise complète du câblage sur le bornier de la carte de contrôle du tourniquet, vérification de la continuité électrique de la ligne de commande, et sécurisation des liaisons filaires pour tolérer les vibrations mécaniques dues aux passages des utilisateurs.

### 2. Divergence et mutisme des routes de l'API constructeur
* **Le Problème :** La documentation officielle du constructeur stipulait que la centrale interrogeait la route `/data/Acs.aspx`. Cependant, l'écoute du trafic réseau a montré que le micrologiciel réel de la machine appelait la route `/api/AcsDataApi/RequestStatus`.
* **La Solution :** Mise en place d'un mécanisme de multi-routage (Multi-routing) au sein du script Flask. Le serveur écoute et répond désormais de manière transparente sur les deux endpoints, évitant un blocage si le constructeur venait à mettre à jour son firmware.

### 3. Le bug du "White Space" dans le parseur JSON de la centrale
* **Problème :** Le serveur Flask transmettait une réponse HTTP `200 OK` avec le bon dictionnaire JSON, mais la centrale Cloud+ rejetait la trame. Son parseur interne, très rigide, n'acceptait aucun espace vide ou saut de ligne dans la chaîne de caractères JSON reçue.
* **La Solution :** Optimisation de la sérialisation sous Python en forçant l'effacement de tous les espaces superflus grâce au paramètre compact `separators=(',', ':')` dans la fonction `json.dumps()`.

### 4. Gestion ergonomique de l'aller-retour (Pause Pipi)
* **Problème :** Le cahier des charges initial imposait un usage unique strict du QR Code. Cependant, lors d'un événement réel, un utilisateur VIP déjà entré doit pouvoir sortir momentanément (boutique, sanitaires) et réentrer sans voir son ticket définitivement rejeté.
* **La Solution :** Développement d'un registre d'état dynamique en mémoire vive (`DEDANS` / `DEHORS`). Le système n'efface pas le code, mais alterne son état, interdisant simplement deux entrées successives ou deux sorties successives (protection anti-passback).