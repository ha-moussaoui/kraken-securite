# Kraken — Sécurité réseau d'une plateforme CTF

> **Projet SAE S5 · BUT Informatique 3e année, parcours DACA · IUT d'Amiens (UPJV) · 2025–2026**
> Mon rôle : **responsable réseau et sécurité** dans une équipe de 4.

Kraken est une plateforme de **Capture The Flag** hébergée à l'Université de Picardie Jules Verne. Les étudiants y lancent leur propre défi (web, crypto, forensic) dans un conteneur isolé, trouvent un flag unique à leur compte et montent au classement.

Une plateforme CTF fait **tourner volontairement du code vulnérable** et invite les gens à l'attaquer. Mon travail était de garantir trois choses :
- un joueur ne peut pas sortir de son défi ;
- le site résiste aux attaques web ;
- l'infrastructure reste surveillée.

Code complet de la plateforme (travail d'équipe) : [MathieuLecointre/ctf](https://github.com/MathieuLecointre/ctf)

---

## Architecture

![Architecture](docs/architecture.png)

Deux machines virtuelles Ubuntu 24.04, avec des rôles séparés :

| | VM1 — le site | VM2 — les défis |
|---|---|---|
| Rôle | Site, API, base de données, supervision | Conteneurs des défis des joueurs |
| Exposition | Port 443 (HTTPS), port 80 qui redirige vers 443, SSH réservé à l'admin | **Aucune** : joignable uniquement par VM1 |
| Lien | Tunnel **WireGuard** chiffré, à sens unique : VM1 → VM2 autorisé, VM2 → VM1 bloqué | |

**Principe : tout est fermé par défaut.** On n'ouvre que le strict nécessaire, et seulement pour celui qui en a besoin.

---

## Ce que j'ai mis en place

### 1. Une seule entrée, filtrée en plusieurs couches
- **Pare-feu nftables** sur les deux VM (politique `drop`) : seuls les ports 443, 80 (redirection 308 vers HTTPS) et 22 sont ouverts. Le port 22 n'accepte que l'IP de l'admin, avec une clé SSH et un code TOTP.
- **Traefik** en reverse proxy :
  - termine le TLS et accepte seulement le réseau de l'université ;
  - limite à 50 requêtes/s (pic de 100) ;
  - route vers le front Vue ou l'API FastAPI.
- **WAF CrowdSec AppSec** avec les règles **OWASP CRS** : il bloque les injections SQL et les XSS avant qu'elles n'atteignent l'application.

### 2. Un lien privé et authentifié entre les VM
- **Tunnel WireGuard** entre VM1 et VM2. VM2 n'a aucun port ouvert vers l'extérieur.
- L'orchestrateur des conteneurs (port 8443) exige un **certificat client (mTLS)** : sans certificat, la connexion est refusée.

### 3. Des défis isolés
Chaque joueur obtient son propre conteneur. Il est exécuté par **gVisor (runtime `runsc`)**, qui intercepte les appels système avec un noyau simulé. Le conteneur est aussi :
- lancé avec un utilisateur non-root et un disque en lecture seule ;
- limité à 128 Mo de RAM et 128 processus, sans aucune capacité Linux ;
- **privé de tout accès sortant** (Internet, VM1, réseau de l'université). Chaque tentative est bloquée et journalisée.

### 4. Supervision et alertes
- **Prometheus + Grafana** : état des deux VM, CPU, RAM, conteneurs actifs, trafic du tunnel.
- **Alertes Slack** en temps réel quand le WAF détecte une attaque.
- **Sauvegardes** de la base chiffrées (age), clé privée hors du serveur, restauration testée.

---

## Preuves : les attaques que j'ai lancées

Chaque protection a été testée par une vraie attaque.

| Test | Résultat |
|---|---|
| Requête normale / injection SQL / XSS | **200 / 403 / 403** — le WAF bloque les attaques |
| Rafale de 400 requêtes simultanées | **192 acceptées, 208 refusées (429)** — la limite tient |
| VM2 essaie de joindre VM1 | **100 % des paquets perdus** — sens unique respecté |
| Connexion à l'orchestrateur sans certificat | **Refusée** — avec certificat : acceptée, runtime `runsc` |
| Un défi essaie de sortir vers Internet, VM1, l'université | **BLOQUÉ** sur les trois, tentatives journalisées |
| Attaque réelle sur le site | **Alerte Slack** reçue avec l'IP et le type d'attaque |

<details>
<summary>Voir les captures</summary>

**Pare-feu web**
![WAF](preuves/01-pare-feu-web.png)

**Limite de requêtes**
![Limite](preuves/02-limite-requetes.png)

**VM2 ne peut pas joindre VM1**
![VM2 vers VM1](preuves/03-vm2-vers-vm1-bloque.png)

**VM1 joint bien VM2**
![VM1 vers VM2](preuves/04-vm1-vers-vm2-ok.png)

**mTLS**
![mTLS](preuves/05-mtls.png)

**Isolation d'un défi**
![Isolation](preuves/06-isolation-conteneur.png)

**Supervision Grafana**
![Grafana](preuves/10-grafana-tableau-complet.png)

**Alerte Slack**
![Slack](preuves/12-alerte-slack.png)

</details>

---

## Technologies

`Ubuntu 24.04` `nftables` `WireGuard` `Traefik v3` `CrowdSec AppSec` `OWASP CRS` `Docker` `gVisor` `mTLS` `Prometheus` `Grafana` `age` `Slack`

## Ce que j'en retiens
- Penser la sécurité **en couches** : si une protection lâche, la suivante prend le relais.
- **Prouver** chaque protection par un test, plutôt que la supposer.
- Connaître ses limites : les bannissements automatiques de CrowdSec sont décidés mais pas encore appliqués (prochaine étape : un *bouncer*). Le certificat n'est pas public, car le domaine est interne.

## L'équipe
| Membre | Rôle |
|---|---|
| **Hamza Moussaoui** | Réseau, sécurité, infrastructure |
| Mathieu Lecointre | Front-end Vue 3 |
| Ethan Ferreira Baudin | API FastAPI, orchestrateur, double authentification |
| Abdellah Hadj Abderrahmane | Base de données PostgreSQL / Redis |
