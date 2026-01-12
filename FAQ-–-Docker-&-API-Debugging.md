# 🐳 FAQ – Docker & API Debugging

Cette page s’adresse aux **administrateurs** ou aux personnes à l’aise avec la ligne de commande.
👉 Si ce n’est pas votre cas, transmettez cette page à votre équipe support.

---

## 🚀 Démarrer la stack backend

Depuis la racine du repository :

```bash
cd Backend

cp Services/AuthService/.env.example Services/AuthService/.env
cp Services/ServiceService/.env.example Services/ServiceService/.env
cp Services/AreaService/.env.example Services/AreaService/.env

docker compose up -d --build
```

📌 Cette commande :
- Crée les fichiers d’environnement nécessaires
- Build les images Docker
- Démarre tous les services en arrière-plan

---

### 📦 Vérifier l’état des containers

Pour s’assurer que tous les services sont bien lancés :
```bash
docker compose ps
```

**Containers attendus** :
Les containers principaux devraient apparaître avec l’état `Up` :
- `gateway`
- `auth-service`
- `service-service`
- `area-service`
- `auth-db`
- `service-db`
- `area-db`

⚠️ Si un container est en état `Restarting` ou `Exited`, consultez les logs.

---

### 📄 Consulter les logs

Pour suivre les logs en temps réel :
```bash
docker compose logs -f gateway
```
Vous pouvez remplacer `gateway` par n’importe quel service :
```bash
docker compose logs -f auth-service
docker compose logs -f service-service
docker compose logs -f area-service
```
💡 Astuce : commencez toujours par le `gateway`, car il centralise les routes API.

---

### ❤️ Vérifier les endpoints de santé (health checks)

**Via le gateway (recommandé)** :
Cela permet de tester le chemin complet (gateway → service) :
```bash
curl http://localhost:8080/area_auth_api/health
curl http://localhost:8080/area_service_api/health
curl http://localhost:8080/area_area_api/health
```
Chaque endpoint doit répondre avec un statut `200 OK`.

**Accès direct aux services** (si les ports sont exposés) :
```bash
curl http://localhost:8083/health
curl http://localhost:8084/health
curl http://localhost:8085/health
```
📌 Utile pour isoler un problème entre le gateway et un service spécifique.

---

### 🛠️ Problèmes courants et solutions

| Problème                     | Solution                                                                 |
|------------------------------|--------------------------------------------------------------------------|
| ❌ Port déjà utilisé          | Identifiez le processus qui utilise le port concerné / Arrêtez-le ou modifiez le port dans le fichier `.env` |
| ❌ Erreurs de base de données | Si la base est dans un état incohérent, redémarrez avec un volume propre :<br>```bash<br>docker compose down -v<br>docker compose up -d --build<br>```<br>⚠️ Cette action supprime toutes les données locales. |
| ❌ Route API introuvable (404)| Vérifiez la documentation dans `Backend/GATEWAYS.md`<br>Contrôlez la configuration du service gateway<br>Assurez-vous que le service cible est bien démarré |

---

### 🆘 Quand demander de l’aide ?

Contactez le support ou un membre de l’équipe si :
- Un ou plusieurs services redémarrent en boucle
- Tous les endpoints `/health` échouent
- Les logs affichent des erreurs répétées que vous ne comprenez pas

**À fournir au support** :
- Les logs du ou des services concernés
- La commande exécutée
- Le message d’erreur exact

📌 Une bonne règle : **logs + endpoint health = 90 % des problèmes identifiés**.
