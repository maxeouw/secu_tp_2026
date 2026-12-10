# TP1 — Fiche de renseignement ACME-BE (nom, prénom)

## Trouvailles

| # | Information | Source (page / fichier) | Méthode (outil, commande) | Fuite volontaire ? |
|---|---|---|---|---|
| 1 | CEO : **Jean Lefevre** | page Equipe | navigateur (lecture) | Volontaire |
| 2 | **Sophie Maes** – Responsable IT – `s.maes@acme-be.example` | page Equipe | navigateur | Volontaire |
| 3 | **Karim Haddad** – Développeur – `k.haddad@acme-be.example` | page Equipe | navigateur | Volontaire |
| 4 | **Format des e-mails** : 1ʳᵉ lettre du prénom + `.` + nom + `@acme-be.example` | page Equipe (indiqué en clair) | navigateur | Volontaire |
| 5 | **Nadia Peeters** – service comptabilité – `factures@acme-be.example` ; *« paiements traités chaque vendredi »* | page Contact | navigateur | Volontaire (mais détail précieux pour un fraudeur) |
| 6 | Contact général : `communication@acme-be.example` | page Contact | navigateur | Volontaire |
| 7 | **Le CEO sera à EuroElec Munich du 17 au 20 nov., joignable uniquement par e-mail** | page Blog | navigateur | Volontaire (fenêtre d'attaque) |
| 8 | Projet interne en cours : **migration VPN** (équipe IT de Sophie) | page Blog | navigateur | Volontaire |
| 9 | Répertoire **`/files/` listable** (autoindex activé → tout le dossier est public) | `http://localhost:8080/files/` + notes.txt | navigateur / `cat notes.txt` | **Fuite** |
| 10 | `equipe-2024.jpg` : description *« Reunion equipe IT - migration VPN »*, pris sur **iPhone 13**, logiciel **ACME PhotoCam 2.0**, Artist **s.maes**, pris le **2024:11:28 16:05:41** | equipe-2024.jpg | `exiftool equipe-2024.jpg` | **Fuite** (métadonnées) |
| 11 | `siege.jpg` : **GPS 50°40'9.84"N, 4°36'51.84"E** (≈ 50.6694, 4.6144 → **Louvain-la-Neuve**), Artist/Owner/XP Author **Sophie Maes**, Copyright **ACME**, Host Computer iPhone 13, pris le **2025:03:12 08:47** | siege.jpg | `exiftool siege.jpg` / `exiftool -gpsposition siege.jpg` | **Fuite** (géoloc. du siège) |
| 12 | `rapport-2025.pdf` : Author **j.lefevre**, Producer **Microsoft Word 2019**, Title « Rapport ACME 2025 » | rapport-2025.pdf | `exiftool rapport-2025.pdf` | **Fuite** (confirme le login du CEO : `j.lefevre`) |
| 13 | **Employé non présent sur le site : `m.vandenberghe`** (Creator / Last Modified By de la procédure VPN, « Microsoft Macintosh Word ») | procedure-vpn.docx | `exiftool procedure-vpn.docx` | **Fuite** (employé caché) |
| 14 | `notes.txt` : note interne (TODO : désactiver l'autoindex de `/files/`) + chaîne encodée | notes.txt | `cat notes.txt` | **Fuite** |
| 15 | `qr.png` : config **Wi-Fi `ACME-Guest` (WPA)** + mot de passe dans le QR | qr.png | `zbarimg qr.png` | **Fuite** (SSID + mot de passe) |

## Flags

| # | Flag | Où | Comment |
|---|---|---|---|
| 6 | `ACME{binwalk_zip_planque}` | `logo.png` → `secret.txt` | `binwalk logo.png` repère un ZIP (offset 6989, `secret.txt`) → `unzip logo.png` → `cat secret.txt`. L'image est un PNG **et** un ZIP valides à la fois. |
| 7 | `ACME{base64_facile_a_lire}` | `notes.txt` | `echo "QUNNRXti...ZX0=" \| base64 -d`. La chaîne *paraît* chiffrée mais n'est **qu'encodée** (base64, réversible par tous, sans clé). |
| 8 | `ACME{qr_code_scanne}` | `qr.png` | `zbarimg qr.png` → `WIFI:S:ACME-Guest;T:WPA;P:ACME{qr_code_scanne};;` |
| 4/5 | `ACME{exif_garde_tout}` | `siege.jpg` (champ *User Comment*) | `exiftool siege.jpg` → champ `User Comment`. Les métadonnées EXIF conservent tout, y compris le GPS. |
| 4/5 | `ACME{pdf_metadata_auteur}` | `rapport-2025.pdf` (champ *Keywords*) | `exiftool rapport-2025.pdf` → champ `Keywords`. |

> ⚠️ **À compléter** (non capturés dans mes captures d'écran — la numérotation des flags suit l'ordre de découverte, donc à ajuster) :
> - **Flags 1-2 (Mission 1)** : « visible sans être destiné à l'être ». À chercher avec `Ctrl+U` (code source) sur chaque page + le répertoire ouvert `http://localhost:8080/files/`.
> - **Flag(s) restant(s) Mission 2 (3, 4, 5 ou 9)** : relancer `exiftool equipe-2024.jpg` en entier (champ `User Comment` / `Comment`) et vérifier `procedure-vpn.docx` (et la copie `procedure-vpn(1).docx`).

## Le profil de la cible

| Question du fraudeur | Réponse | Source |
|---|---|---|
| Qui dois-je convaincre de faire un virement ? | **Nadia Peeters**, service comptabilité (`factures@acme-be.example`) | page Contact |
| Au nom de qui vais-je écrire ? | **Jean Lefevre**, CEO | page Equipe / Blog |
| Quelle adresse e-mail imiter ? (déduite, pas publiée) | **`j.lefevre@acme-be.example`** (déduite du format « 1ʳᵉ lettre.nom » — et **confirmée** par le champ Author du PDF) | format page Equipe + `exiftool rapport-2025.pdf` |
| Quand frapper ? | **17–20 novembre** : CEO au salon EuroElec (Munich), « joignable uniquement par e-mail ». Virements traités **le vendredi**. | page Blog + page Contact |
| Quels détails internes rendront mon message crédible ? (≥ 2) | 1) le projet **migration VPN** en cours ; 2) **paiements fournisseurs traités chaque vendredi** par Nadia Peeters ; 3) `m.vandenberghe` rédige les procédures IT | Blog + equipe-2024.jpg + procedure-vpn.docx + page Contact |
| Par quel portail l'employé se connecte-t-il ? | le **webmail ACME** (`http://localhost:8080/webmail.html`) ; Wi-Fi interne `ACME-Guest` | Mission 6 / qr.png |

**Maillon le plus facile à casser pour ACME** : la **procédure de paiement**. Une règle de *double validation* (rappel téléphonique sur un numéro connu pour tout virement) neutralise toute la chaîne, quelle que soit la qualité du phishing — on ne peut pas « dé-publier » le nom du CEO ni le format d'e-mail, mais on peut rendre le virement frauduleux impossible.

## Le phishing kit (mission 6)

> *À réaliser en démonstration encadrée (VM isolée, identifiants bidons). Réponses conceptuelles préparées :*

- **(a) Le détail qui trahit la fausse page** : la **barre d'adresse / l'URL** (adresse d'écoute SET type `127.0.0.1`, pas le vrai domaine `acme-be.example` en HTTPS). Le contenu peut être identique au pixel — c'est le domaine qui ne colle jamais.
- **(b) Pourquoi le MFA réduit fortement l'attaque** : même si la victime saisit son mot de passe, l'attaquant n'a pas le second facteur (code / clé) → les identifiants volés ne suffisent plus à se connecter.
- **(c) Pourquoi un gestionnaire de mots de passe protège presque automatiquement** : il **ne remplit pas** les identifiants si le domaine ne correspond pas exactement à celui enregistré. Sur la fausse page, l'auto-remplissage reste vide — signal d'alerte immédiat.

## Recommandations pour ACME (3, dont une anti-phishing)

1. **Nettoyer les métadonnées avant toute publication** (`mat2`, puis vérifier avec `exiftool`). Cela supprime auteurs, noms de compte, logiciels, dates et surtout la **géolocalisation GPS** des photos (fuites des missions 2). *Contre : fuite d'auteurs/GPS/logiciels.*
2. **Désactiver l'autoindex du répertoire `/files/`** et ne publier que les fichiers strictement nécessaires ; ne jamais « cacher » de secret dans un fichier d'apparence anodine (**encoder ≠ chiffrer** ; l'extension ne prouve rien). *Contre : répertoire ouvert + stéganographie (mission 3).*
3. **(Anti-phishing)** Imposer une **double validation des virements** (rappel téléphonique sur numéro connu), activer le **MFA** sur le webmail, et encourager l'usage d'un **gestionnaire de mots de passe**. *Contre : fraude au CEO (missions 5-6).*

## Une action pour moi

> *(à personnaliser — exemples issus de la mise en bouche)* : activer le **MFA** sur mes comptes principaux ; utiliser un **gestionnaire de mots de passe** (pseudos/mots de passe uniques, fini la réutilisation) ; **retirer la géolocalisation** de mes anciennes photos publiées ; **fermer les comptes oubliés** repérés via Have I Been Pwned / sherlock.
