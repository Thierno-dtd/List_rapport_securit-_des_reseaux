# Sécurité des Réseaux — Travaux pratiques (IAI Gabon, 2025-2026)

Rapports de travaux pratiques réalisés dans le cadre du cours de **Sécurité des Réseaux** du cycle Ingénieur de conception (niveau 2) à l'**Institut Africain d'Informatique (IAI Gabon)**.

Chaque TP a été mené dans un laboratoire virtualisé isolé (réseaux Host-only, VMs Debian 13), de l'installation jusqu'aux tests de validation, avec les captures d'écran des résultats obtenus.

| # | TP | Thèmes | Technologies |
|---|----|--------|--------------|
| 1 | [Reverse proxy HAProxy avec load balancing](./01-haproxy-load-balancing) | Répartition de charge, health checks, persistance de session, failover, rate limiting | HAProxy 3.0, Nginx, Keepalived, Apache Bench, socat |
| 2 | [Déploiement complet DNSSEC](./02-dnssec) | Signature de zone, ZSK/KSK, NSEC3, chaîne de confiance, simulation d'altération | BIND9, dnssec-keygen, dnssec-signzone, dig |
| 3 | [Pipeline CI/CD observability-driven](./03-cicd-observability-grafana) | Quality gate automatique, tests de charge, métriques, annotations et alertes de régression | GitLab CI, Docker, Prometheus, Pushgateway, Grafana, Locust, Flask |

---

## Structure du dépôt

```
.
├── 01-haproxy-load-balancing/
│   └── Rapport_TP_HAProxy.pdf
├── 02-dnssec/
│   └── Rapport_TP_DNSSEC.pdf
├── 03-cicd-observability-grafana/
│   └── Rapport_TP_CICD_Grafana.pdf
└── README.md
```

---

## 1. Reverse proxy HAProxy avec load balancing

**Objectif :** placer un HAProxy en point d'entrée unique devant trois serveurs Nginx identiques et vérifier la continuité du service en cas de panne.

**Architecture :** 1 VM HAProxy (`10.0.0.1`) + 3 VMs Nginx (`10.0.0.11-13`) sur un réseau interne isolé `10.0.0.0/24`.

**Ce qui a été mis en place :**
- Algorithme `leastconn` avec health checks HTTP sur un endpoint `/health`
- Persistance de session par cookie `SERVERID` (`insert indirect nocache`)
- Dashboard de statistiques (port 8404) et inspection via le socket d'administration
- Test de failover par arrêt d'un backend
- Test de charge avec Apache Bench (10 000 requêtes, 100 concurrentes)
- Pistes complémentaires : haute disponibilité avec Keepalived (VIP), rate limiting par `stick-table`

---

## 2. Déploiement complet DNSSEC

**Objectif :** signer une zone DNS de laboratoire (`uob.ga`) et observer le comportement de DNSSEC face à une falsification.

**Architecture :** un serveur BIND9 autoritaire (`192.168.131.141`) et un client de test (`192.168.131.142`) en réseau Host-only.

**Ce qui a été mis en place :**
- Création de la zone et génération des clés ZSK (2048 bits) et KSK (4096 bits)
- Signature de la zone avec NSEC3 (protection contre l'énumération) et sel aléatoire
- Vérification des enregistrements DNSKEY, RRSIG, NSEC3 et NSEC3PARAM
- Simulation d'altération d'un enregistrement A sans re-signature
- Génération de l'enregistrement DS (étape simulée : domaine non délégué)
- Procédure de rotation des clés et script de re-signature automatique

---

## 3. Pipeline CI/CD observability-driven avec Grafana

**Objectif :** construire un pipeline capable de détecter automatiquement une régression de performance et de bloquer sa mise en production.

**Pipeline GitLab CI en 5 étapes :** `lint` → `test` → `build` → `staging` → `prod`

**Ce qui a été mis en place :**
- Analyse statique (flake8, pylint avec seuil à 7/10) et tests unitaires avec mesure de couverture
- Application Flask instrumentée avec `prometheus_client` (histogramme de latence, compteurs de requêtes et d'erreurs)
- Tests de charge Locust (50 utilisateurs, 2 minutes) sur trois versions : référence, optimisée et régression simulée
- Publication des résultats vers le Pushgateway, collecte par Prometheus
- Quality gate en Python interrogeant l'API Prometheus (seuils : P95 ≤ 500 ms, erreurs ≤ 1 %)
- Annotations automatiques des déploiements via l'API Grafana
- Deux dashboards Grafana et trois règles d'alerte (P95, taux d'erreurs, dégradation relative entre versions)

| Version | Profil | P95 | Débit | Erreurs |
|---------|--------|-----|-------|---------|
| v1 | Référence | 200 ms | 59,7 req/s | 0 % |
| v2 | Optimisée | 110 ms | 66,5 req/s | 0 % |
| v3 | Régression simulée | 690 ms | 38,6 req/s | 0 % |

---

## Limites constatées et pistes d'amélioration

Ces rapports ont été rédigés pendant le semestre. En les relisant, certains résultats ne correspondent pas entièrement à ce qui était attendu :

- **DNSSEC :** les réponses observées viennent du serveur autoritaire lui-même, qui ne valide pas ses propres zones. Le rejet `SERVFAIL` après altération et le flag `AD` ne peuvent donc pas apparaître dans cette configuration. Pour les observer, il faudrait un résolveur validant séparé (par exemple Unbound sur le client) avec la clé de la zone déclarée comme trust anchor.
- **CI/CD :** lors des exécutions manuelles, la quality gate n'a pas trouvé les métriques dans Prometheus (`nan`) et a laissé passer la version au lieu de la bloquer. Le script devrait considérer l'absence de données comme un échec, et le nom des métriques interrogées doit correspondre à celles publiées par le Pushgateway.
- **HAProxy :** le test de persistance a été réalisé alors qu'un backend était hors service, ce qui a provoqué une redistribution des requêtes. Il serait à refaire avec les trois backends actifs.

Ces environnements sont des laboratoires pédagogiques. Les mots de passe qui apparaissent dans les rapports n'ont été utilisés que sur ces machines virtuelles.

---

## Auteur

**Thierno David DOUTHE** — [LinkedIn](https://www.linkedin.com/in/david-douthe-76b161247) · [Portfolio](https://portfolio-dtd.netlify.app)

Ces TP ont été réalisés en binôme dans le cadre du cours.

**Encadrant :** M. Brice ONDJIBOU — Institut Africain d'Informatique, Libreville (Gabon)
