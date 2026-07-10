# Étape 1 : Installation et Câblage Matériel

Cette section détaille le raccordement physique des composants à l'intérieur du châssis en inox.

### 1. Vue d'ensemble du Châssis Interne
L'intégration comprend les disjoncteurs magnétothermiques de protection, les blocs d'alimentation à découpage (24V DC pour la motorisation, 12V DC pour la logique) et la centrale Cloud+.

![Châssis Interne](images/WhatsApp Image 2026-07-10 at 00.49.44 (2).jpeg)

### 2. Schéma de câblage officiel de la carte moteur (DS-T-V1-2032)
La commande physique d'ouverture des bras s'effectue par des signaux à contact sec envoyés depuis la centrale Cloud+ vers la borne **14 (Open Signal Access Control)** :
* **OP-L** : Signal d'ouverture Gauche (Entrée)
* **COM** : Commun de commande
* **OP-R** : Signal d'ouverture Droite (Sortie)

L'alimentation de puissance de cette carte est raccordée en 24V DC sur la borne **16**.

![Schéma Officiel](images/cablage.jpeg)

### 3. Implantation des moteurs et du lecteur de QR Code
Le mécanisme supérieur comprend les moteurs pas-à-pas de verrouillage, le bandeau LED d'indication visuelle d'état et l'intégration du lecteur optique.

![Moteurs et Capteurs](images/WhatsApp Image 2026-07-10 at 00.49.44 (1).jpeg)

Le dispositif une fois assemblé et prêt pour le déploiement sur site se présente sous la forme d'un totem autonome moderne :

![Dispositif Complet](images/WhatsApp Image 2026-07-10 at 00.49.44.jpeg)