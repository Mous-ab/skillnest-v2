# SkillNest V2

Application web de gestion de cours en ligne (catalogue, leçons, comptes apprenants/admin, inscriptions) construite avec **PHP 8.3**, **MySQL 8.4** et **Docker Compose**.

---

## 🚀 Démarrage rapide

### Prérequis
- Docker Desktop (ou Docker Engine + Compose v2)
- Git

### Lancer le projet

```bash
# Première fois (construction de l'image PHP + PDO)
docker compose up -d --build

# Vérifier que les deux services tournent
docker compose ps

# Voir les logs MySQL (attendre "ready for connections")
docker compose logs db

Le site est accessible sur : http://localhost:8080

Commandes utiles

# Ouvrir MySQL en interactif (mot de passe : root)
docker compose exec db mysql -u root -proot --default-character-set=utf8mb4

# Exécuter un fichier SQL (Git Bash / WSL)
docker compose exec -T db mysql -u root -proot --default-character-set=utf8mb4 -t < sql/queries.sql

# Recharger complètement la base (schema + seed)
docker compose down -v
docker compose up -d

skillnest-v2/
├── docker-compose.yml          # Services web (PHP/Apache) + db (MySQL 8.4)
├── Dockerfile                  # Image PHP 8.3 + extension pdo_mysql
├── sql/
│   ├── schema.sql              # Création des 5 tables
│   ├── seed.sql                # Données de test
│   ├── errors.sql              # Erreurs SQL provoquées et documentées
│   └── queries.sql             # Requêtes multi-tables (Jour 3)
├── src/                        # Pages PHP (Jours 4-5)
│   ├── config/database.php
│   ├── includes/
│   └── admin/
├── docs/
│   ├── cas-utilisation.png     # Diagramme de cas d'utilisation
│   ├── erd.png                 # ERD des 5 tables
│   └── etape10-ecart-inscrits.png
└── README.md


