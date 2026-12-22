<h1><img src="assets/banniere.svg" alt="Evan De Abreu, ingénieur infrastructure, systèmes et production informatique" width="100%"></h1>

Profil junior, diplômé **Bac+5** en architecture des systèmes d'information, avec **près de cinq ans d'alternance en banque** : BNP Paribas (BP²I), Crédit Agricole d'Île-de-France, Banque de France. J'y suis passé du support utilisateur à l'administration middleware. Chez moi, j'exploite une infrastructure complète sous Proxmox VE.


<a href="https://portfolio.evan-home.fr/"><img src="assets/liens/portfolio.svg" alt="Portfolio" height="38"></a>
<a href="https://www.linkedin.com/in/evan-de-abreu-6a2459182"><img src="assets/liens/linkedin.svg" alt="LinkedIn" height="38"></a>
<a href="https://portfolio.evan-home.fr/identite/cv-evan-de-abreu.pdf"><img src="assets/liens/cv.svg" alt="CV au format PDF" height="38"></a>

## Expérience en banque

| Poste | Missions |
|---|---|
| **Ingénieur infrastructure Middleware**<br>BP²I, groupe BNP Paribas<br>*2024 – 2026, alternance* | Administration et maintien en condition opérationnelle d'IBM WebSphere et Liberty. Déploiement de fixpacks, remédiation des vulnérabilités, appui aux équipes de développement et de production. |
| **Administrateur systèmes**<br>Crédit Agricole d'Île-de-France<br>*2023 – 2024, alternance* | Installation, configuration et sécurisation des systèmes. Maintenance du réseau, assistance aux utilisateurs. |
| **Support informatique**<br>Banque de France<br>*2020 – 2022, alternance* | Masterisation et déploiement des postes. Gestion du parc et des droits applicatifs. |

## Projets phares

Trois projets personnels en service, présentés comme des études de cas techniques. Leur code source reste privé, dans ma forge Git.

### [Evan Infrastructure Center](https://github.com/evan-de-abreu/projets-infrastructure/blob/main/fiches/evan-infrastructure-center.md)

<img src="assets/etats/production.svg" alt="Production" height="20"> **Supervision unifiée en lecture seule.** Proxmox VE, sauvegardes, Docker, reverse proxy, DNS et NAS dans un seul tableau de bord : dix sources, toutes saines au relevé du 21/12/2026. La plateforme est conçue pour fonctionner en lecture seule sur ces sources, et chaque donnée affiche son âge.

### [Homelab Proxmox VE](https://github.com/evan-de-abreu/homelab-infrastructure)

<img src="assets/etats/production.svg" alt="Production" height="20"> **53 instances sur un hôte** (42 conteneurs LXC, 11 VM dont 2 modèles, relevé du 22/12/2026). DNS interne, reverse proxy TLS, authentification pour les services qui l'exigent, VPN, forge Git, journaux de sécurité avec alertes et sauvegardes vers un NAS, avec une restauration complète contrôlée.

### [Evan Knowledge Center](https://github.com/evan-de-abreu/projets-infrastructure/blob/main/fiches/evan-knowledge-center.md)

<img src="assets/etats/production.svg" alt="Production" height="20"> **Le contexte de mes projets, transmis d'une IA à l'autre.** Chaque agent rédige un rapport de fin de mission. Les autres assistants le lisent par un serveur MCP ou dans Google Docs, sans accès direct à mon coffre de notes. La validation humaine avant publication est en cours de qualification.

### Autres projets

| Projet | En bref | État |
|---|---|---|
| [Evan AI Studio](https://github.com/evan-de-abreu/projets-infrastructure/blob/main/fiches/evan-ai-studio.md) | Modèles IA locaux : service Linux relié à un poste GPU Windows sans port entrant | <img src="assets/etats/production.svg" alt="Production" height="20"> |
| [Agent Command Center](https://github.com/evan-de-abreu/projets-infrastructure/blob/main/fiches/agent-command-center.md) | Pilotage d'agents IA : serveur central, worker en mTLS, audit | <img src="assets/etats/production.svg" alt="Production" height="20"> |
| [Evan Job Center](https://github.com/evan-de-abreu/projets-infrastructure/blob/main/fiches/evan-job-center.md) | Collecte et qualification d'offres d'emploi IT | <img src="assets/etats/production.svg" alt="Production" height="20"> |
| [UGREEN Activity Center](https://github.com/evan-de-abreu/projets-infrastructure/blob/main/fiches/ugreen-activity-center.md) | Activité d'un NAS lue par SSH à commande forcée | <img src="assets/etats/production.svg" alt="Production" height="20"> |
| [Local LLM Quality Benchmark](https://github.com/evan-de-abreu/projets-infrastructure/blob/main/fiches/local-llm-benchmark.md) | Tests reproductibles de modèles IA locaux | <img src="assets/etats/qualification.svg" alt="Qualification" height="20"> |

## Exploitation et laboratoires

Des [études de cas pratiques](https://github.com/evan-de-abreu/laboratoires-infrastructure), avec leurs preuves et leurs limites.

| Étude | En bref | État |
|---|---|---|
| [Sauvegarde et restauration](https://github.com/evan-de-abreu/laboratoires-infrastructure/blob/main/fiches/sauvegarde-restauration-pbs.md) | Proxmox Backup Server, restauration contrôlée sur cible isolée | <img src="assets/etats/production.svg" alt="Production" height="20"> |
| [Centre de sécurité](https://github.com/evan-de-abreu/laboratoires-infrastructure/blob/main/fiches/centre-securite-openobserve.md) | Journaux du reverse proxy, WAF et alertes | <img src="assets/etats/production.svg" alt="Production" height="20"> |
| [Déploiements et incidents](https://github.com/evan-de-abreu/laboratoires-infrastructure/blob/main/fiches/deploiements-rollback-incidents.md) | Retour arrière partiel analysé, procédure corrigée | <img src="assets/etats/production.svg" alt="Production" height="20"> |
| [MCP Proxmox](https://github.com/evan-de-abreu/laboratoires-infrastructure/blob/main/fiches/mcp-proxmox-securise.md) | Un agent IA en lecture seule sur l'hyperviseur | <img src="assets/etats/production.svg" alt="Production" height="20"> |
| [DNS, proxy et TLS](https://github.com/evan-de-abreu/laboratoires-infrastructure/blob/main/fiches/architecture-dns-reverse-proxy-tls.md) | Point d'entrée unique et noms internes | <img src="assets/etats/production.svg" alt="Production" height="20"> |
| [Kali et VPN](https://github.com/evan-de-abreu/laboratoires-infrastructure/blob/main/fiches/kali-passerelle-vpn.md) | Segment dédié, sortie aux Pays-Bas | <img src="assets/etats/laboratoire.svg" alt="Laboratoire" height="20"> |
| [Automatisation DevOps](https://github.com/evan-de-abreu/laboratoires-infrastructure/blob/main/fiches/automatisation-devops.md) | Automatisation Ansible contrôlée, avec ou sans approbation | <img src="assets/etats/laboratoire.svg" alt="Laboratoire" height="20"> |

## Compétences

<img src="assets/badges/websphere.svg" alt="IBM WebSphere" height="28">
<img src="assets/badges/liberty.svg" alt="Liberty" height="28">
<img src="assets/badges/proxmox.svg" alt="Proxmox VE" height="28">
<img src="assets/badges/linux.svg" alt="Linux et Debian" height="28">
<img src="assets/badges/docker.svg" alt="Docker" height="28">
<img src="assets/badges/dns.svg" alt="DNS" height="28">
<img src="assets/badges/tls.svg" alt="TLS et mTLS" height="28">
<img src="assets/badges/ansible.svg" alt="Ansible" height="28">
<img src="assets/badges/powershell.svg" alt="PowerShell" height="28">
<img src="assets/badges/bash.svg" alt="Bash" height="28">
<img src="assets/badges/python.svg" alt="Python" height="28">
<img src="assets/badges/git.svg" alt="Git" height="28">

| Domaine | En entreprise | Sur mon infrastructure |
|---|---|---|
| Middleware | IBM WebSphere, Liberty | Nginx |
| Systèmes | Administration, sécurisation, déploiement de postes | Debian, systemd, comptes de service Windows |
| Virtualisation | | Proxmox VE, KVM, LXC, Docker |
| Réseau et sécurité | Maintenance réseau, remédiation de vulnérabilités | DNS, reverse proxy, TLS et mTLS, VPN, nftables, Authelia |
| Exploitation | Maintien en condition opérationnelle, fixpacks, support | Sauvegarde PBS et restauration testée, supervision, journaux et alertes, retour arrière |
| Automatisation | | Ansible, PowerShell, Bash, Python, n8n, Git |

<details>
<summary>Outils expérimentés ou étudiés, hors infrastructure active</summary>

- **Supervision et journaux** : Grafana, InfluxDB, Uptime Kuma, Zabbix, Checkmk, Loki
- **Sécurité** : Wazuh, pfSense, OPNsense, CrowdSec
- **Inventaire et automatisation** : NetBox, PatchMon, Semaphore, OpenTofu
- **Autres hyperviseurs abordés** : VMware, Nutanix, Hyper-V

</details>

## Ma méthode avec les assistants IA

Le code de mes projets est en grande partie produit avec des assistants IA. Je ne me présente pas comme développeur. Mon travail porte sur ce qui entoure ce code :

- **Architecture** : le besoin, le découpage et les choix techniques.
- **Sécurité** : les permissions, l'isolation et ce qu'un service n'a pas le droit de faire.
- **Intégration et qualification** : la relecture, les tests et la recette sur l'infrastructure réelle.
- **Exploitation** : le déploiement, la supervision, la sauvegarde et le retour arrière.

## Formation

| Diplôme | Période |
|---|---|
| **Bac+5** Architecte des systèmes d'information, INSTA Paris | 2024 – 2026 |
| **Bac+3** Administrateur d'infrastructures sécurisées, CFA INSTA Paris | 2023 – 2024 |
| **BTS SIO**, option SISR, CFA INSTA Paris | 2020 – 2022 |

---

Un poste en infrastructure, systèmes ou production ? [Écrivez-moi sur LinkedIn](https://www.linkedin.com/in/evan-de-abreu-6a2459182).
