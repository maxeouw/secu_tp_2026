# TP2 — Surface d'attaque ACME — Gay Edward
 
> Passerelles mises de côté (interfaces de ma Kali, pas des serveurs ACME) : `172.21.0.1`, `172.22.0.1`.
 
## Carte des cibles
 
| IP | Port/proto | Service | Produit / version | Rôle supposé |
|----|-----------|---------|-------------------|--------------|
| 172.21.0.10 | 80/tcp | http | Apache httpd 2.4.69 (Unix) | Serveur web (DMZ) |
| 172.21.0.11 | 22/tcp | ssh | OpenSSH 8.9p1 Ubuntu 3ubuntu0.18 | Accès SSH / administration (DMZ) |
| 172.21.0.13 | 6379/tcp | redis | Redis 7.4.11 | Cache / base clé-valeur (DMZ) |
| 172.21.0.14 | *aucun port ouvert trouvé (scan TCP par défaut)* | — | **non identifié** | Hôte vivant mais discret (DMZ) |
| 172.22.0.12 | 3306/tcp | mysql | MySQL 8.0.43 | Base de données (LAN) |
| 172.22.0.13 | 139/tcp, 445/tcp | smb | Samba smbd 4.x | Serveur de fichiers (LAN) |
| 172.22.0.14 | 161/udp | snmp | Cisco IOS 15.7(3)M3 (routeur 2901 simulé) | Équipement réseau (LAN) |
 
**Limites du scan :** `-sV` par défaut = sélection de ports TCP seulement (pas l'UDP, pas les 65535). « Hôte vivant » ≠ « aucun port » (cas de `172.21.0.14`). SNMP (161/udp) n'apparaît qu'en `-sU`.
 
---
 
## Constat 1 — Secret de sauvegarde stocké en clair (chaîne SMB → MySQL)
 
- **Preuve (deux sources qui se recoupent) :**
  1. SMB, partage `public` **en invité** → `policy.txt` nomme le compte de sauvegarde **`adminservice`**.
  2. SMB, partage `staff` **avec le compte `jdoe`** → `staff_roster.txt` précise que le mot de passe `adminservice` *« should NOT be stored in the MySQL `system_config` table »*.
  3. MySQL, **compte root fourni** → `select * from system_config;` →
     `backup_user = adminservice`, **`backup_pw = BaK-2024-c0ld!`** (en clair).
     `select * from salaries;` → salaires + **IBAN** marqués `confidential` (ex. CISO M. Harrison, 240 000 €, `GB29-NWBK-6016-1331-0001`).
- **Condition d'accès :** nom du compte = **invité** ; pointeur vers MySQL = **compte `jdoe`** ; secret lui-même = **compte root fourni**. (Distinction importante : pas « sans authentification ».)
- **Risque :** mot de passe `adminservice` directement **réutilisable** sur un autre service ; exposition de données RH (salaires, comptes bancaires).
- **Recommandation :** ne pas stocker de secret en clair (coffre / gestionnaire — le document le dit lui-même), **retirer** le mot de passe de `system_config`, **le changer** (il est désormais exposé), moindre privilège sur les tables RH.
  - **Non prouvé / limites :** lu **en root** (compte fourni) → ne prouve **pas** qu'un invité y accède ; `BaK-2024-c0ld!` **pas testé** sur un autre service.
 
## Constat 2 — Community SNMP `public` : tout le profil de l'équipement (172.22.0.14)
 
- **Preuve :** `snmpwalk -v2c -c public 172.22.0.14 1.3.6.1.2.1.1` →
  `sysDescr` = Cisco IOS **15.7(3)M3** (routeur 2901, compilé 2018), `sysName` = `enum-edge-router-01`,
  `sysContact` = `noc@enum.lab`, `sysLocation` = `HQ Datacenter - Rack 12 - Edge Rack`.
  Branche interfaces (`...1.2`) → `Gi0/0`, `Gi0/1`, `Serial0/0/0` (lien WAN T1), MAC, débits.
- **Condition d'accès :** community **`public`** — secret partagé **trivial**, **non chiffré**, lecture seule.
- **Risque :** modèle + **version IOS exacte** (2018) → recherche de CVE ; **emplacement physique** + **contact NOC** → ingénierie sociale ; topologie réseau révélée.
- **Recommandation :** passer en **SNMPv3** (authentification + chiffrement), supprimer/renommer `public` en secret fort, restreindre par ACL/filtrage.
  - **Accès légitime à préserver :** la supervision (monitoring) → la migrer vers SNMPv3 plutôt que couper SNMP.
  - **Non prouvé :** lecture seule montrée ; écriture (community RW) non testée.
 
## Profil SNMP (172.22.0.14)
 
| Champ (OID) | Valeur |
|---|---|
| sysDescr (.1.1) | Cisco IOS 15.7(3)M3, ENUM-2901, compilé 2018 |
| sysObjectID (.1.2) | `iso.3.6.1.4.1.9.1.1045` (Cisco) |
| sysUpTime (.1.3) | ~79 jours |
| sysContact (.1.4) | `noc@enum.lab` |
| sysName (.1.5) | `enum-edge-router-01` |
| sysLocation (.1.6) | HQ Datacenter - Rack 12 - Edge Rack |
| Interfaces (.2) | Gi0/0, Gi0/1, Serial0/0/0 (WAN T1 ~1.544 Mbps), Null0 |
 
---
 
## Autres observations (mission 1)
- **Redis 172.21.0.13:6379 sans authentification** : `nmap -p6379 --script redis-info` renvoie toute la config **sans mot de passe** (`Role: master`, `Bind: *`). Condition : accès réseau au port. Reco : `requirepass` + `bind` + filtrage.
- **172.21.0.14 vivant sans port trouvé** : « vivant » ≠ « sans service » (scan par défaut ≠ exhaustif ; à confirmer par `-p-` + UDP).
 
## Défenses (récap)
| Exposition | Condition | Protection |
|---|---|---|
| Partage SMB `public` lisible en invité (nomme `adminservice`) | invité | ne publier que du non-sensible, droits par partage |
| Partage `staff` | compte `jdoe` | moindre privilège, droits par groupe |
| Secret de sauvegarde en clair dans MySQL `system_config` | compte root fourni | pas de secret en clair (coffre), rotation, droits |
| Données RH (salaires + IBAN) | compte root fourni | moindre privilège, chiffrement/segmentation |
| Community SNMP `public` en clair | secret trivial, non chiffré | SNMPv3 (auth + chiffrement), community forte, ACL |
| Redis sans auth | accès réseau | `requirepass`, `bind`, filtrage |
 
## Conclusion
**À corriger en premier : le secret en clair `adminservice` / `BaK-2024-c0ld!`** — c'est le plus directement exploitable (réutilisable immédiatement). Actions : changer le mot de passe exposé, le sortir de `system_config` vers un coffre. **Vérifier sans casser l'usage utile :** après rotation, `select * from system_config;` ne doit plus contenir de mot de passe **et** la sauvegarde nocturne du compte `adminservice` doit toujours réussir (tester une sauvegarde/restauration). En second : SNMPv3 (en gardant le monitoring) et `requirepass` sur Redis.
 
---
 
## Reste à faire
- [ ] **2d — capture PCAP** (30 s) montrant la community `public` en clair + un paquet de scan.
- [ ] **1c — `-sS` vs `-sT`** sur 172.21.0.11 (comparaison de méthode, à garder pour la fin).
- [ ] **Capture avec matricule** : `echo "TP2 - MON_MATRICULE"` avant de rejouer une commande marquante (ex. `select * from system_config;` ou le `snmpwalk`).
- [ ] Sauvegarder les outputs (`~/tp2-traces/`) et le PCAP, puis copier dans le dépôt perso ; zip → Moodle.
 
