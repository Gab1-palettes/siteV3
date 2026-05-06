# OXV — Site V5

## Ce que tu as

Trois fichiers, c'est tout :

- **`index.html`** — le site complet (HTML, CSS, JavaScript, Three.js dans un seul fichier)
- **`vercel.json`** — la configuration de déploiement Vercel
- **`README.md`** — ce fichier

Tout fonctionne en local : ouvre `index.html` dans Chrome ou Safari, le site marche déjà.

---

## Déployer en 10 minutes

### 1. Mettre le code sur GitHub

1. Va sur https://github.com et connecte-toi (crée un compte si besoin)
2. Clique sur le bouton vert **"New"** en haut à gauche
3. Nom du dépôt : `oxv-site`
4. Coche **"Public"**
5. Clique **"Create repository"**
6. Sur la page suivante, clique sur **"uploading an existing file"**
7. Glisse-dépose les 3 fichiers (index.html, vercel.json, README.md)
8. Tout en bas, clique **"Commit changes"**

### 2. Connecter Vercel

1. Va sur https://vercel.com et clique **"Sign up with GitHub"**
2. Une fois connecté, clique **"Add New..."** → **"Project"**
3. Trouve `oxv-site` dans la liste, clique **"Import"**
4. Laisse tous les réglages par défaut, clique **"Deploy"**
5. Attends ~30 secondes. Le site est en ligne.

### 3. Mettre à jour le site

À chaque modification du fichier `index.html` sur GitHub, Vercel redéploie automatiquement. Aucune intervention nécessaire.

### 4. Domaine personnalisé (optionnel)

Sur Vercel : `Settings > Domains > Add` puis `oxv-drive.com`. Vercel donne les enregistrements DNS à mettre chez ton registrar.

---

## Ce qui change dans la V5

### Direction artistique
- **Univers nuit profonde + crème os + cuivre patiné.** Référence éditoriale type magazine automobile (Octane, Road & Track), pas un site web standard.
- Typographie Fraunces (serif italique) en titres, Inter en texte, JetBrains Mono pour les détails.
- Mouvement subtil : ribbon Three.js en hero, tracé 3D fidèle Haute Saintonge sur home et page circuit.
- Bruit de pellicule très discret, halo cuivre, vignette : on est dans le luxe par la retenue, pas dans le clinquant.

### Copy commercial
- **Plus aucune mention publique** des chiffres internes (20 pilotes, split 4P+8S+8A) sur la home. La rareté est gérée par le compteur de places restantes lors de la réservation.
- **Promotion repositionnée** comme extension d'Access (et non plus de Signature) : pour celles et ceux qui veulent immortaliser le moment, chercher du contenu pour les réseaux ou attirer des partenaires de marque.
- Tarifs identiques V4 : Access 350 € · Signature 590 € · Promotion 890 € · RC circuit +35 €.
- Suppression de tout vocabulaire technique vendeur (caméras P4, modèles précis de matériel).

### Contenu
- Manifeste éditorial : *« Le pilotage n'est pas une affaire de chronos. C'est une affaire d'attention. »*
- Trois "signatures" éditoriales (sessions confidentielles · encadrement signé · données livrées).
- Anatomie du tracé en 3 sections (V1-V2 / V3-V5 / V6-V7), règlement en 3 points clés (bruit, briefing, assurance).
- Comparateur visuel des 3 offres en page Offres.

### Pages disponibles
1. **Accueil** — hero, manifeste, signatures, offres, circuit, Boardroom, CTA final
2. **Les offres** — détail des 3 + comparateur
3. **Le circuit** — portrait 3D, anatomie du tour, règlement
4. **Boardroom (B2B)** — argumentaire + formulaire devis
5. **Contact** — formulaire + coordonnées
6. **Réserver** — tunnel 4 étapes (offre → date → dossier → acceptations) avec gate connexion
7. **Mentions légales** · **CGV** · **CGU** · **Politique de confidentialité** (pages légales complètes RGPD)

### Pages volontairement non incluses
- **Espace pilote / Dashboard** : sera développé en V6 après validation visuelle, pour ne pas refaire deux fois si la DA évolue encore.
- **Leaderboard** : idem.

---

## Notes importantes

### Ce qui est réel sur ce site
- Tous les contenus textuels, le design, le tracé 3D Three.js, les formulaires (validation côté client), le routing entre pages, le tunnel de réservation, les pages légales RGPD.

### Ce qui est simulé
- **Authentification** : se connecte avec n'importe quel email/mot de passe (8 caractères mini), aucun backend.
- **Paiement Stripe** : le bouton "Confirmer & payer l'acompte" simule un succès après 1,4s.
- **Téléversement de fichiers** : les boutons "Téléverser" simulent un envoi.
- **Compteur de places restantes** : valeurs en dur dans le JS (variable `slotData`).

### Pour passer en production
Il faudra brancher un backend. La structure JavaScript est prête : tout passe par `window.OXVApi` (auth, sessions, telemetry). Il suffit de remplacer les fonctions simulées par de vrais appels API. C'est ce que ton agence pourra faire.

---

## Brief technique pour l'agence (à transmettre)

```
SITE OXV V5 — single-file HTML (index.html, ~3800 lignes)

Stack utilisée :
- HTML5 + CSS custom (variables CSS, pas de framework)
- Vanilla JS (pas de React/Vue)
- Three.js r160 via importmap CDN (jsdelivr)
- Google Fonts (Fraunces, Inter, JetBrains Mono)
- Hébergement : Vercel + Vercel CDN (config dans vercel.json)

Architecture :
- Single-page routing (fonction goTo() qui toggle la classe .active des div .page)
- API namespace prête : window.OXVApi.{user, sessions, telemetry}
- 10 pages publiques (home, offers, circuit, b2b, contact, booking,
  mentions, cgv, cgu, privacy)
- Tunnel de réservation 4 étapes avec validation consents RGPD/FFSA
- Modal d'authentification (login/register) avec consent RGPD
- Bandeau cookies localStorage

À développer :
- Backend (auth, paiement Stripe, dossier KYC, gestion des sessions)
- Espace pilote (dashboard, télémétrie, médias)
- Leaderboard communautaire
- Application mobile compagnon (tracking BLE RaceBox)

Conformité :
- Pages légales complètes (RGPD : CNIL, durées, droits, sous-traitants)
- Consentements distincts non pré-cochés (5 obligatoires + 1 optionnel
  au tunnel, plus consents RGPD sur tous les formulaires)
- Sous-traitants documentés : Vercel, AWS Paris, Stripe, Brevo,
  Position Assurance, RaceBox

Direction artistique :
- Palette : --night #0B1220, --cream #EFE6D2, --copper #B87333
- Typo : Fraunces (serif éditorial italique), Inter (sans), JetBrains Mono
- Bruit de pellicule discret, halo cuivre, vignette globale
- Three.js : ribbon abstrait en hero, tracé Haute Saintonge fidèle
  (haricot N–S, +9% en V2, triple gauche dévers V3-V5)

Compatibilité : navigateurs modernes (Chrome/Safari/Edge/Firefox).
WebGL requis pour les scènes Three.js (fallback gracieux : la page
fonctionne sans, juste sans la 3D).
```

---

## Notes de suivi (privé · ne pas mettre en ligne)

### Vendor / contraintes circuit
- Tarifs Haute Saintonge : ~4 750 € HT (privatisation), ~3 100 € HT (demi-journée), ~2 000 € HT (plafond négocié) selon mémo Bordeaux.
- Première journée potentiellement à perte : assumer comme acquisition stratégique.
- RC organisateur : 200-400 € HT par session selon volume.
- Pack moto : devis indicatif 1 750 € HT.

### Concurrence directe
Sprint Tracing, Moclubs, GTAO Drive, Ce Sports, Vitesse Performance.
Différenciation OXV : tracé Beltoise (héritage), petites jauges (confidentialité), pack data Signature, pack média Promotion (positionnement créateurs/marque).

### Structure légale recommandée
Asso 1901 (volet sportif/éducatif) + société (SAS / SARL pour les revenus commerciaux). Permet de cumuler statuts (FFSA, contrats commerciaux) et d'optimiser les flux.

### Adresse dépôt courrier
Le Petit Châtaignier, 17360 La Génétouze.

### Emails
- contact@oxv-drive.com — général
- b2b@oxv-drive.com — Boardroom
- presse@oxv-drive.com — médias
- privacy@oxv-drive.com — RGPD

---

Bonne route.
— Le doc privé ci-dessus n'est pas exposé sur le site, il est dans ce README pour ta gouvernance interne.
