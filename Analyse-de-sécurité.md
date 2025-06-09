
# 🛡️ Analyse de sécurité de l’infrastructure


---

## 1. Identification des biens

1. Notre VPS. Nous voulons en protéger l'accès, ainsi que la disponibilité qui sont cruciaux car il est responsable de :
2. Notre infrastructure, principalement composée des services exécutés par docker (DNS, Nginx, PHP, MariaDB, Mail), dont la disponibilité et la fiabilité dépend grandement de celles du VPS. Cette infrastructure repose sur :
3. Nos données, hébergées sur notre VPS. Par exemple :
  - Les fichiers HTML servis par nginx
  - Les données contenues dans la base de données
  - Les données de notre serveur mail
  - Les RRs DNS
  - Les clés privées, notamment pour le certificat de zone, la chaine de confiance DNS ainsi que l'identification SSH. Ce type de données est particulièrement sensible car la sécurité et l'intégrité de toute notre infrastructure en dépend.

## Schema d'infrastucure

![schema_reseau (1)](https://github.com/user-attachments/assets/58169db1-e637-4f46-a475-d9b8c4f9e6aa)



---

## 2. Vulnérabilités, menaces et CIA affecté

| Bien | Vulnérabilité | Menace | CIA impacté |
|------|----------------|--------|-------------|
| VPS | Accès SSH non restreint, pas de MFA | Intrusion par force brute, compromission complète | C / I / D |
| Docker | Isolation faible, images non vérifiées | Évasion de conteneur, escalade de privilèges | C / I / D |
| Web (nginx + PHP) | Injections SQL, TLS expiré | Défaçage, vol de données, interception | C / I / D |
| BDD | Mots de passe faibles, pas de chiffrement | Accès non autorisé, altération des données | C / I |
| Mail | SPF/DKIM mal configurés, ports mal protégés | Spoofing, interception, spam | C / I / D |
| DNS | DNSSEC absent, AXFR non filtré | Empoisonnement, redirection | I / D |
| Clés privées | Stockées en clair, pas de rotation | Vol de clés, compromission des connexions | C / I |

---

## 3. Analyse des risques

| # | Bien | Menace | CIA impacté | Probabilité | Impact | Risque | Contre-mesure proposée |
|---|------|--------|-------------|-------------|--------|--------|------------------------|
| 1 | VPS | Compromission SSH | C/I/D | Moyenne | Très élevé | Élevé | MFA, fail2ban, SSH par clé uniquement, root désactivé |
| 2 | Clés privées | Fuite de clé TLS/SSH | C/I | Faible | Très élevé | Moyen-Élevé | Stockage chiffré, accès restreint, rotation trimestrielle |
| 3 | Docker | Évasion de conteneur | C/I/D | Moyenne | Élevé | Élevé | Conteneurs rootless, profils AppArmor, réseaux isolés |
| 4 | Web | Injections, failles XSS | C/I/D | Moyenne | Élevé | Élevé | Validation stricte, WAF, entêtes HTTP de sécurité |
| 5 | DNS | Empoisonnement de cache | I/D | Faible | Élevé | Moyen | DNSSEC, résolveurs internes restreints |
| 6 | Mail | Spoofing, relai abusif | C/I | Moyenne | Moyen | Moyen | SPF/DKIM/DMARC configurés, filtrage SMTP entrant |
| 7 | Certificats TLS | Expiration, oubli de renouvellement | C/I | Moyenne | Moyen | Moyen | Renouvellement auto, monitoring via cron |

---

## 4. Contre-mesures

### 4.1 Mesures techniques

- **SSH sécurisé** : accès par clé uniquement, port non standard, fail2ban (`sudo fail2ban-client status sshd`)
- **Pare-feu UFW** : règles spécifiques restreintes (`ufw status verbose`)
- **TLS** : Certificats Let’s Encrypt + renouvellement automatique (`certbot renew --dry-run`)
- **DNSSEC** : vérifiable via `dig +dnssec`, présence RRSIG et enregistrement DS
- **Docker sécurisé** : scan d’images (`trivy`), `user: non-root`, volumes `read-only`
- **Chiffrement** : volumes LUKS, base de données avec MariaDB + TLS, serveur mail SMTPS/IMAPS
- **Logs immuables** : `rsyslog` + `chattr +a` appliqué aux logs critiques

### 4.2 Mesures organisationnelles

- **Principe du moindre privilège** : comptes restreints, `sudo` sur autorisation explicite
- **Formation continue** : sessions internes de simulation d’attaque (phishing, conteneur vulnérable)
- **Documentation de sécurité** : PRA, contacts d’urgence, procédures de redéploiement (Git privé)
- **Journal de validation** : signature manuelle après chaque test de contre-mesure

---

## 5. Validation des contre-mesures

| Contre-mesure | Validation initiale | Vérification périodique |
|---------------|----------------------|--------------------------|
| MFA SSH | Test de connexion MFA | Tous les 3 mois |
| TLS auto-renew | `certbot renew --dry-run` | Script cron + log expir TLS |
| DNSSEC actif | `dig +dnssec` sur domaine | Après chaque modif de zone |
| Sauvegardes chiffrées | Restauration testée sur VPS miroir | Bimensuel avec fichier témoin |
| WAF / Nginx | Scan OWASP ZAP | Trimestriel ou post-déploiement |
| Réseaux Docker | `docker network inspect` | À chaque mise à jour d’image |

---

## 6. Risques résiduels et réaction

| Risque | Description | CIA concerné | RPO / RTO |
|--------|-------------|--------------|-----------|
| 0-day sur service | Failles inconnues dans Nginx, Docker, SSH | C/I/D | 1h / 2h |
| Panne VPS | Problème chez hébergeur ou corruption disque | D | 1h / 2h |
| Altération silencieuse de données | Backups altérés non détectés | I | 1h / 2h |

### Réaction en cas d’incident

- **Détection** : Outils de surveillance comme auditd et logwatch pour analyser les accès, modifications système et comportements anormaux
- **Réaction** : arrêt ciblé, déconnexion réseau, déclenchement du plan de reprise
- **Récupération** : restauration via `docker-compose` + volumes sauvegardés (cron `rsync`), DNS failover possible via TTL bas

---

## 7. Amélioration continue

| Fréquence | Activité |
|-----------|----------|
| Hebdomadaire | CVE, check logs |
| Mensuel | Vérification des permissions sur les fichiers sensibles, audit des comptes utilisateurs |
| Trimestriel | Rotation des clés, test complet de PRA |
| Bimensuel | Simulation d’incident (attaque web ou crash) |
| Continu | Documentation versionnée, journal de validation |

> Chaque mesure est testée, validée et documentée dans un processus structuré de sécurité continue, dès la conception et tout au long du cycle de vie des services.
