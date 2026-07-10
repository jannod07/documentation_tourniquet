# Étape 3 : Analyse des Résultats et Logs du Terminal

La console du serveur web permet de valider le comportement nominal de l'ensemble du système en direct.

![Logs du Terminal](images/Capture d’écran du 2026-07-10 11-12-40.png)

### Interprétation des Scénarios Visibles à l'Écran :

#### 1. Activité de Veille (Heartbeat cyclique)
La centrale émet une requête réseau toutes les 5 secondes vers la route `/RequestStatus` afin de maintenir sa liaison active. Une réponse HTTP code `200` confirme la liaison.

```text
192.168.1.126 - - [08/Jul/2026 17:32:33] "POST /api/AcsDataApi/RequestStatus HTTP/1.1" 200 -
