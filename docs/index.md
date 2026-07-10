# Système de Contrôle d'Accès Autonome — Concerts & VIP

Bienvenue sur la plateforme de documentation technique officielle de **Nautilus SARL**. Ce guide décrit l'implémentation de notre solution d'automatisation des entrées pour événements majeurs et accès VIP.

L'objectif est de déployer un dispositif robuste, fluide et entièrement autonome (sans aucune intervention humaine aux barrières).

<div style="text-align: center; margin: 30px 0;">
    <p style="font-size: 0.95em; color: #666; margin-bottom: 12px;">💡 Vous souhaitez analyser ou déployer ce projet sur votre machine ?</p>
    <a href="images/tourniquet_project.zip" class="md-button md-button--primary" style="font-weight: bold; padding: 10px 24px; border-radius: 6px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); transition: all 0.3s ease;" download>
        📥 Télécharger le projet complet (.zip)
    </a>
</div>

### 📐 Architecture Globale du Système

Le flux logique d'autorisation s'articule autour de quatre composants interconnectés :

![Architecture Globale du Système](images/architecture_systeme.png)

### 📹 Démonstration Vidéo du Fonctionnement
Voici une courte séquence vidéo illustrant le processus complet : scan du QR code, traitement instantané par le serveur Flask, et impulsion électrique déclenchant l'ouverture physique du tourniquet.

<video width="100%" height="auto" controls style="border-radius: 8px; box-shadow: 0 4px 10px rgba(0,0,0,0.15);">
  <source src="images/WhatsApp Video 2026-07-10 at 11.24.21.mp4" type="video/mp4">
  Votre navigateur ne prend pas en charge la lecture de vidéos HTML5.
</video>

---

* **Le Scanner :** Capture instantanément les tickets QR codes présentés par les spectateurs.
* **La Centrale Cloud+ :** Reçoit la trame brute, interroge le serveur applicatif distant, et pilote l'ouverture physique.
* **Le Serveur Logiciel :** Valide la légitimité du ticket grâce à notre algorithme anti-fraude d'état.
* **Le Tourniquet :** Actionne son bras mécanique suite à l'impulsion électrique du relais.