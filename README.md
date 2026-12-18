# 🏫 Architecture réseau résiliente pour un campus universitaire

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![HSRP](https://img.shields.io/badge/Redondance-HSRP-blue)
![OSPF](https://img.shields.io/badge/Routage-OSPF-blue)
![RSTP](https://img.shields.io/badge/L2-RSTP%20%2B%20LACP-blue)
![Tests](https://img.shields.io/badge/Tests-12%2F12%20conformes-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

Projet intégrateur du cours *Architecture et conception des réseaux résilients* (Master ICIA, Université Polytechnique de Bingerville, 2025-2026).
Cas d'étude : le campus de l'Université Félix Houphouët-Boigny (UFHB), Cocody.

> **Résultat clé :** panne du routeur principal absorbée en ~3 s, 0 paquet perdu sur coupure d'un câble LACP, VLAN sensibles isolés par ACL. 12 tests, 12 conformes.

![Architecture](assets/architecture.png)

## 🎯 Problématique

Un réseau « plat » : un seul routeur, aucun lien redondant, aucune segmentation. Une panne d'équipement coupait tout le campus (Moodle, inscriptions, vidéosurveillance).

## 🧱 Architecture

Topologie hiérarchique à 3 couches, avec redondance à chaque niveau.

| Couche | Équipements | Mécanisme |
|---|---|---|
| Routage | 2 × Cisco 2911 (R1 Active, R2 Standby) | HSRP + OSPF Area 0 + router-on-a-stick |
| Distribution | 2 × Cisco 2960 | Rapid-PVST (Root 4096 / Backup 8192) + EtherChannel LACP |
| Accès | 4 × Cisco 2960 (1 par bâtiment) | Double uplink trunk, VLAN filtrés par bâtiment, PortFast + BPDU Guard |

**9 VLAN** : Direction (10), Secrétariats (20), Salles de cours (30), Labos (40), Bibliothèque (50), Recherche (60), Vidéosurveillance (70), Admin réseau (80), Serveurs centraux (90).

## 🔐 Sécurité

- **VLAN 60 (recherche)** : accessible depuis les VLAN 10, 50 et 80 uniquement.
- **VLAN 70 (vidéosurveillance)** : accessible depuis le VLAN 80 uniquement.
- ACL étendues appliquées en entrée sur **R1 et R2**, pour que la politique survive à un basculement HSRP.
- Matrice complète : [`1.3-matrice-flux-securite.pdf`](docs/01-conception/1.3-matrice-flux-securite.pdf)

## 📊 Résultats

| Test | Scénario | RTO mesuré | Cible | Statut |
|---|---|---|---|---|
| T1 | Panne R1 (HSRP) | ~3 s | ≤ 3 s | ✅ |
| T3 | Panne SW-DIST-1 (RSTP) | ~8 s | ≤ 10 s | ✅ |
| T4 | Coupure 1 câble LACP | 0 s | 0 s | ✅ |
| T5 | Coupure uplink d'accès | ~1 s | ≤ 2 s | ✅ |
| T6 | Coupure lien inter-routeurs (OSPF) | ~4 s | ≤ 5 s | ✅ |
| T7-T10 | Isolation VLAN 60 / 70 | 100 % bloqué / autorisé | n/a | ✅ |

Détail des 12 tests : [`3.2-metriques-resilience.pdf`](docs/03-tests-validation/3.2-metriques-resilience.pdf)

## 🌐 Plan d'adressage

Adressage uniforme en **/24 par VLAN** (choix de la Phase 1 : lisibilité et administration simplifiée). Convention commune à tous les VLAN : `.1` = IP virtuelle HSRP, `.2` = R1, `.3` = R2, hôtes statiques dès `.10`, pool DHCP `.50 – .200`.

| VLAN | Nom | Réseau | Postes / équipements | Attribution |
|---|---|---|---|---|
| 10 | Direction | 10.10.10.0/24 | 15 | DHCP |
| 20 | Secrétariats | 10.10.20.0/24 | 10 | DHCP |
| 30 | Salles de cours | 10.10.30.0/24 | 25 | DHCP |
| 40 | Labos informatiques | 10.10.40.0/24 | 30 | DHCP |
| 50 | Bibliothèque | 10.10.50.0/24 | 20 | DHCP |
| 60 | Serveurs recherche | 10.10.60.0/24 | 5 | Statique .10-.14 |
| 70 | Vidéosurveillance | 10.10.70.0/24 | 10 | Statique .10-.19 |
| 80 | Admin réseau | 10.10.80.0/24 | 5 | Statique .10-.14 |
| 90 | Serveurs centraux | 10.10.90.0/24 | 6 | Statique .10-.15 |
| — | Lien inter-routeurs R1–R2 | 192.168.255.0/30 | 2 | Infrastructure |

## ⚠️ Limites assumées

- **SPOF résiduel** : un seul switch d'accès par bâtiment.
- DHCP non redondant (un seul serveur, VLAN 90).
- Pas de QoS.
- Simulation Packet Tracer : HSRP utilisé à la place de VRRP (non supporté), temps RSTP supérieurs à ceux du matériel réel.
- **Adressage non optimisé (VLSM)** : choix de conception de la Phase 1 : des /24 uniformes pour simplifier la lisibilité et l'administration initiale. Seul le lien inter-routeurs OSPF est déjà dimensionné au plus juste (/30). **Perspective Phase 2 :** migration vers un plan VLSM dimensionné selon la population de chaque VLAN, avec marge de croissance (par exemple /26 pour le VLAN 40, /27 pour les VLAN 10, 30 et 50, /28 pour les VLAN 20, 60, 70, 80 et 90). Gain attendu : consommation d'adresses réduite, domaines de broadcast plus petits et surface d'exposition réduite.

## 🚀 Améliorations prévues

- Second switch d'accès par bâtiment, DHCP failover, QoS (DSCP), plan d'adressage VLSM, switches L3 en distribution, 802.1X, DHCP Snooping + DAI, supervision (Zabbix).

## 📂 Contenu du dépôt

| Phase | Livrable | Fichier |
|---|---|---|
| 1. Conception | 1.1 Schéma logique | [`.drawio`](docs/01-conception/1.1-schema-architecture-logique.drawio) |
| | 1.2 Analyse des SPOF | [`.pdf`](docs/01-conception/1.2-analyse-spof.pdf) |
| | 1.3 Matrice de flux | [`.pdf`](docs/01-conception/1.3-matrice-flux-securite.pdf) |
| 2. Implémentation | 2.1 Fichier Packet Tracer | [`.pkt`](docs/02-implementation/2.1-campus-resilient.pkt) |
| | 2.2 Guide de configuration | [`.pdf`](docs/02-implementation/2.2-guide-configuration.pdf) |
| | Configs des équipements | [`configs/`](docs/02-implementation/configs) |
| 3. Tests | 3.1 Plan de tests | [`.pdf`](docs/03-tests-validation/3.1-plan-de-tests.pdf) |
| | 3.2 Métriques de résilience | [`.pdf`](docs/03-tests-validation/3.2-metriques-resilience.pdf) |
| 4. Documentation | 4.1 Rapport technique | [`.pdf`](docs/04-documentation/4.1-rapport-technique.pdf) |
| | 4.2 Soutenance | [`.pptx`](docs/04-documentation/4.2-soutenance.pptx) |

## ▶️ Reproduire le projet

1. Installer [Cisco Packet Tracer](https://www.netacad.com).
2. Ouvrir `docs/02-implementation/2.1-campus-resilient.pkt`.
3. Suivre le [plan de tests](docs/03-tests-validation/3.1-plan-de-tests.pdf) (commandes de vérification : `show standby brief`, `show spanning-tree`, `show etherchannel summary`, `show ip ospf neighbor`).

## 🛠️ Technologies

Cisco Packet Tracer · Cisco IOS · HSRP · OSPF · Rapid-PVST · LACP (802.3ad) · VLAN 802.1Q · ACL étendues · DHCP relay · draw.io

## 👥 Équipe

- **Ahmadou BAKOUAN** : [LinkedIn](https://www.linkedin.com/in/ahmadou-bakouan) · [GitHub](https://github.com/ahmad-bkn)
- Encadrement : Dr. KONATE

## 📄 Licence

MIT, voir [LICENSE](LICENSE).