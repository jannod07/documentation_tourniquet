# Étape 2 : Configuration du Serveur Applicatif Flask

Le serveur de production est écrit en Python avec le framework Flask. Pour parer à toute tentative de fraude par partage de capture d'écran de QR code (Pass-Back), le script implémente une **Machine à États finis** (`DEDANS` / `DEHORS`).

Cette logique autorise les pauses sanitaires (pause pipi) ou aérations d'un spectateur sans détruire son ticket, tout en rendant impossible l'entrée de deux personnes simultanément avec le même identifiant.

### Code Source Complet (`serveur.py`)

```python
from flask import Flask, request, Response
import os
import json

app = Flask(__name__)

PORT = 9527
CODES_FILE = "codes.txt"

statut_utilisateurs = {}

def initialiser_statuts():
    global statut_utilisateurs
    statut_utilisateurs.clear()
    if os.path.exists(CODES_FILE):
        with open(CODES_FILE, "r") as f:
            for line in f:
                code = line.strip()
                if code:
                    statut_utilisateurs[code] = "DEHORS"
    print(f"=== [BASE DE DONNÉES] {len(statut_utilisateurs)} tickets initialisés ===")

initialiser_statuts()

@app.route('/api/AcsDataApi/RequestStatus', methods=['GET', 'POST'])
@app.route('/data/Acs.aspx', methods=['GET', 'POST'])
def handle_heartbeat():
    method = request.args.get('method', '')
    if method == 'SearchCardAcs':
        return handle_scan()
        
    received_key = request.args.get('Key', '') or "543210"
    response_data = {"Key": str(received_key)}
    
    json_string = json.dumps(response_data, separators=(',', ':'))
    return Response(json_string, mimetype='text/html')

@app.route('/api/AcsDataApi/RequestCardEvent', methods=['GET', 'POST'])
def handle_scan_old_route():
    return handle_scan()

def handle_scan():
    global statut_utilisateurs
    scanned_code = ""
    reader = "0"

    if request.is_json:
        data = request.get_json(silent=True) or {}
        scanned_code = data.get('Card', '').strip()
        reader = str(data.get('Reader', '0'))
    else:
        scanned_code = request.args.get('Card', '').strip()
        reader = str(request.args.get('Reader', '0'))

    if scanned_code not in statut_utilisateurs:
        print(f"\n[SCAN DETECTÉ] -> Code inconnu : {scanned_code} -> REFUSÉ")
        response_data = {"Card": scanned_code, "AcsRes": "0", "ActIndex": reader, "Time": "0", "Voice": "Ticket invalide"}
        return Response(json.dumps(response_data, separators=(',', ':')), mimetype='text/html')

    etat_actuel = statut_utilisateurs[scanned_code]

    if reader == "1":
        if etat_actuel == "DEDANS":
            print(f"\n[SORTIE] -> {scanned_code} sort temporairement.")
            statut_utilisateurs[scanned_code] = "DEHORS"
            response_data = {"Card": scanned_code, "AcsRes": "1", "ActIndex": "1", "Time": "3", "Voice": "Sortie enregistree"}
        else:
            response_data = {"Card": scanned_code, "AcsRes": "0", "ActIndex": "1", "Time": "0", "Voice": "Deja dehors"}
    else:
        if etat_actuel == "DEHORS":
            print(f"\n[ENTRÉE] -> {scanned_code} entre dans l'événement.")
            statut_utilisateurs[scanned_code] = "DEDANS"
            response_data = {"Card": scanned_code, "AcsRes": "1", "ActIndex": "0", "Time": "3", "Voice": "Bienvenue"}
        else:
            print(f"\n[TENTATIVE FRAUDE] -> {scanned_code} déjà marqué DEDANS !")
            response_data = {"Card": scanned_code, "AcsRes": "0", "ActIndex": "0", "Time": "0", "Voice": "Code deja utilise"}

    return Response(json.dumps(response_data, separators=(',', ':')), mimetype='text/html')

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=PORT, debug=False)