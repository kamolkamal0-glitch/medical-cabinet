╔══════════════════════════════════════════════════════════════╗
║               CABINET MÉDICAL — Guide d'utilisation         ║
╚══════════════════════════════════════════════════════════════╝

── CONTENU DU DOSSIER ─────────────────────────────────────────
  medical-cabinet.html   → L'application
  server.js              → Le serveur local (Node.js)
  start.bat              → Lancer sur Windows  (double-clic)
  start.sh               → Lancer sur Mac/Linux
  README.txt             → Ce fichier

── PRÉREQUIS ──────────────────────────────────────────────────
  Node.js (gratuit) : https://nodejs.org  → version LTS

── DÉMARRAGE ──────────────────────────────────────────────────
  Windows  : double-clic sur  start.bat
  Mac/Linux: double-clic sur  start.sh
             ou dans terminal : ./start.sh

  L'application s'ouvre automatiquement sur :
  http://localhost:8080

── DONNÉES ────────────────────────────────────────────────────
  Vos données sont stockées dans le navigateur (IndexedDB).
  Elles sont INDÉPENDANTES du fichier HTML.
  Même si vous remplacez medical-cabinet.html, vos données
  restent intactes.

── SAUVEGARDE ─────────────────────────────────────────────────
  Dans l'application → Paramètres → Sauvegarde & Restauration
  → Exporter : génère cabinet-backup-DATE.json
  → Importer : restaure depuis un fichier backup.json

  ⚠️  Faites une exportation régulière sur clé USB !

── PARTAGE VERS UN AUTRE PC ───────────────────────────────────
  1. Exporter les données → cabinet-backup.json
  2. Copier tout le dossier + backup.json sur l'autre PC
  3. Lancer start.bat sur l'autre PC
  4. Importer le backup.json dans Paramètres

╔══════════════════════════════════════════════════════════════╗
║  Pour arrêter le serveur : fermer la fenêtre noire          ║
╚══════════════════════════════════════════════════════════════╝
