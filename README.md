# Bot de commande de repas (Moneweb / Click & Collect Casier)

Ce projet commande automatiquement ton repas du midi sur **allresto.moneweb.fr**, tôt le matin, avant qu'il n'y ait plus de plats. Il tourne gratuitement sur GitHub Actions : tu n'as pas besoin de laisser ton ordinateur allumé.

Il fait, à ta place, le parcours habituel :
Réserver → service **CASIER LILLE : Wenov Euratech (midi)** → lieu **Casier Wenov** (pas la version PMR) → offre **Formules** → **Formule Click & Collect Casier** → un plat + deux desserts/périphériques selon tes mots-clés → Réserver → Valider et payer → Payer.

> **Deux comptes dans un seul dépôt.** Le workflow utilise une *matrice* : chaque compte tourne dans son propre job, avec ses propres identifiants, ses propres mots-clés et son propre anti-doublon. Si un compte échoue, l'autre n'est pas affecté. Pour ajouter un 3ᵉ compte, voir « Ajouter ou retirer un compte ».

## Ce qu'il te faut

- un compte **GitHub** ;
- un ou deux comptes **Moneweb** avec du solde (la formule coûte 1 € avec la carte étudiant) ;
- un compte **cron-job.org** (gratuit), qui déclenche le bot à l'heure exacte ;
- *(facultatif)* un compte **Gmail** pour recevoir un mail récapitulatif.

## Le contenu du dépôt

```
.
├── bot.py                          # le robot (Playwright) qui commande
├── mail_commande.py                # le mail récapitulatif (facultatif)
└── .github/workflows/commande.yml  # le workflow GitHub Actions (matrice des comptes)
```

## Installation

### 1. Créer ton dépôt

Crée un nouveau dépôt GitHub, **privé de préférence**, et mets-y les trois fichiers ci-dessus, avec cette arborescence. La branche principale doit s'appeler `main`.

### 2. Ajouter tes secrets

Dans ton dépôt : **Settings > Secrets and variables > Actions > New repository secret**.

| Secret | Contenu | Obligatoire |
|---|---|---|
| `BOT_USER` | identifiant Moneweb du compte 1 | oui |
| `BOT_PASS` | mot de passe Moneweb du compte 1 | oui |
| `BOT_USER_2` | identifiant Moneweb du compte 2 | si compte 2 utilisé |
| `BOT_PASS_2` | mot de passe Moneweb du compte 2 | si compte 2 utilisé |
| `MAIL_USER` | ton adresse Gmail d'envoi | non |
| `MAIL_PASS` | un **mot de passe d'application** Gmail (16 caractères) | non |
| `MAIL_TO` | l'adresse qui reçoit le mail du compte 1 (par défaut `MAIL_USER`) | non |
| `MAIL_TO_2` | l'adresse qui reçoit le mail du compte 2 (par défaut `MAIL_USER`) | non |

Pour le mot de passe d'application Gmail : https://myaccount.google.com/apppasswords (la validation en deux étapes doit être activée). **Ce n'est pas ton vrai mot de passe Gmail.** Utilise un mot de passe Moneweb que tu n'utilises pas ailleurs, et ne partage jamais ces valeurs.

### 3. Choisir les plats de chaque compte

Les mots-clés se règlent **par compte, dans `bot.py`**, dans le dictionnaire `PROFILS` (la clé doit être identique au nom `account` de la matrice du workflow) :

```python
PROFILS = {
    "compte1": {
        "plat": "Sandwich Poulet, Sandwich Thon, Pate",
        "dessert1": "Beignet, Donut, Banane",
        "dessert2": "Beignet, Donut, Banane",
    },
    ...
}

BLACKLIST_TEXTE = "Curry, Rosette"   # commune aux deux comptes
```

- Les mots-clés sont séparés par des virgules, **par ordre de priorité** : le premier qui correspond à un article disponible gagne.
- Un mot-clé de plusieurs mots correspond dès que **tous ses mots** sont dans le nom, dans n'importe quel ordre : `Sandwich Thon` reconnaît `SANDWICH THON`, `SANDWICH AU THON` et `SANDWICH THON MAYO`.
- La casse est ignorée, mais **pas les accents**. Sur le site, les noms sont en majuscules sans accent (`PATE JAMBON EMMENTAL`), donc mets `Pate` **et** `Pâte`.
- `BLACKLIST_TEXTE` : mots interdits, séparés par des virgules, **communs aux deux comptes**. Tout article dont la carte (titre + description) contient un de ces mots est ignoré, pour le plat comme pour les desserts. Avec `"Curry"`, `SANDWICH POULET CURRY` est écarté mais `SANDWICH POULET MAYO` reste choisi.
- Si aucun mot-clé ne correspond, le bot prend **le premier article disponible hors blacklist**. Si tout est blacklisté, la commande échoue (avec capture) plutôt que de prendre un article interdit.
- Un plat sans image se commande directement au clic, sans fenêtre de confirmation. Le bot gère les deux cas.

Astuce : le mail récapitulatif joint des captures de tous les plats et desserts disponibles, pratique pour affiner ta liste.

### 4. Créer un token GitHub pour cron-job.org

Le planificateur intégré de GitHub est souvent en retard, voire saute des exécutions. C'est donc cron-job.org qui lance le workflow à l'heure.

1. Va sur https://github.com/settings/personal-access-tokens/new (*Fine-grained token*).
2. Donne un nom, choisis une expiration (note la date : après, le bot s'arrête).
3. **Repository access** : *Only select repositories* puis ton dépôt, uniquement.
4. **Permissions > Repository permissions > Actions : Read and write**. Laisse le reste à « No access ».
5. Génère le token et **copie-le tout de suite** : il ne s'affiche qu'une fois.

### 5. Configurer cron-job.org

Crée un « cronjob » avec :

- **URL** : `https://api.github.com/repos/TON_PSEUDO/TON_DEPOT/actions/workflows/commande.yml/dispatches`
- **Méthode** : `POST` (onglet Avancé)
- **En-têtes** :
  - `Authorization` : `Bearer TON_TOKEN`
  - `Accept` : `application/vnd.github+json`
  - `Content-Type` : `application/json`
- **Corps** : `{"ref":"main"}`
- **Fuseau horaire** : `Europe/Paris`
- **Planning** (mode « Personnalisé ») : `2,20 6 * * 1,2` (6h02 et 6h20, lundi et mardi)

Un seul cronjob suffit pour les deux comptes : chaque lancement déclenche les deux jobs de la matrice.

Le second horaire sert de secours : si le premier a échoué, le bot réessaie. Pour chaque compte, si la commande est déjà passée, il ne fait rien.

Clique sur **Test de fonctionnement** : la réponse doit être **204**. Active aussi l'historique des réponses et les notifications d'échec.

> Les jours de commande se règlent à **deux endroits** : le planning de cron-job.org (`1,2` = lundi, mardi) et les lignes `cron:` de `commande.yml` (`1-2`). Change les deux si tu veux d'autres jours.

### 6. Tester

- **Le mail** : onglet **Actions > Commande Repas > Run workflow**, coche **uniquement `test_mail`**. Un mail de test est envoyé avec de faux choix, sans toucher au site.
- **Le déclenchement** : le test de cron-job.org doit répondre 204 et une exécution apparaît dans l'onglet Actions, avec deux jobs (`Commande compte1` et `Commande compte2`). Hors de la fenêtre 6h-10h, ils sortent aussitôt sans rien commander, c'est voulu.
- **Un vrai essai** : lance **Run workflow** avec **`force` coché**, et choisis dans la liste **`compte`** le compte à tester (`compte1`, `compte2` ou `tous`). **Attention : le bot commande et paie vraiment 1 € par compte lancé.** Ne le fais que si des plats sont disponibles et que tu veux le repas.

## Comment ça marche

1. cron-job.org appelle l'API GitHub à 6h02 (puis 6h20 en secours).
2. Le workflow lance un job par compte, en parallèle. Chacun vérifie qu'il est entre **6h et 10h à Paris** (les commandes ouvrent à 6h et ferment à 10h).
3. **Anti-doublon par compte** : si ce compte a déjà commandé avec succès aujourd'hui, un marqueur existe et son job s'arrête. Si le bot a échoué, il n'y a pas de marqueur et la tentative suivante recommence, sans toucher à l'autre compte.
4. Playwright (un navigateur sans écran) joue le parcours et prend des captures à chaque étape.
5. Si la commande réussit, un mail récapitulatif part avec les choix, le solde restant et les captures des plats disponibles. Son sujet commence par `[compte1]` ou `[compte2]`.

**Indépendance des comptes** : les jobs tournent sur des machines séparées (`fail-fast: false`). Un identifiant erroné, un solde insuffisant ou une rupture de plats sur un compte n'empêche pas l'autre de commander. La run apparaît en rouge dans l'onglet Actions, mais seul le job concerné est en échec.

Le bot ne sait pas si tu as commandé à la main. Dans ce cas, désactive la tâche cron-job.org ce jour-là, ou lance le workflow à la main pour l'autre compte seulement.

## Voir ce qui a été commandé

- le **mail récapitulatif** ;
- les **logs** de l'étape « Lancer la commande » de chaque job (lignes `Article choisi : …`) ;
- l'**artifact `captures-commande-compte1`** (ou `-compte2`) en bas de la page de la run : `10_9_Valider_et_payer.png` montre le panier avant paiement.

## Ajouter ou retirer un compte

1. Ajoute les secrets du nouveau compte (par exemple `BOT_USER_3`, `BOT_PASS_3`, `MAIL_TO_3`).
2. Dans `commande.yml`, copie un bloc de la `matrix` et change `account` (nom unique, sans espace), les noms de secrets et les mots-clés.
3. Ajoute le nom du compte dans la liste `options` de l'input `compte`.

Pour retirer un compte, supprime son bloc dans la `matrix` et dans la liste `options`.

## Réglages dans `commande.yml`

Dans l'étape « Mail récapitulatif » :

- `SEUIL_SOLDE: "1.00"` : en dessous de ce solde (en €), le mail contient un avertissement « à recharger » ;
- `MAIL_A_CHAQUE_COMMANDE: "true"` : mets `"false"` pour ne recevoir un mail que lorsque le solde est bas.

## Si tu n'es pas au même endroit

Le bot est écrit pour le service **Wenov Euratech (midi)**, le lieu **Casier Wenov** et la formule **Click & Collect Casier**. Pour un autre service, adapte les textes recherchés dans la fonction `commander()` de `bot.py` (`Wenov Euratech`, `Casier Wenov…`, `Formules`, `FORMULE CLICK & COLLECT CASIER`). Pour un autre serveur mail que Gmail, change `smtp.gmail.com` dans `mail_commande.py`.

## Problèmes fréquents

| Symptôme | Cause probable |
|---|---|
| cron-job.org répond **401** | token faux, expiré, ou `Bearer ` manquant devant |
| cron-job.org répond **404** | nom du dépôt ou du fichier workflow incorrect, ou fichier absent de `main` |
| cron-job.org répond **422** | la branche n'est pas `main` : corrige le corps de la requête |
| L'exécution dure 3 secondes et rien n'est commandé | hors fenêtre 6h-10h, ou déjà commandé aujourd'hui (voir les logs de « Vérifier la fenêtre horaire » et « Décider ») |
| Un seul des deux comptes a commandé | normal si l'autre a échoué ou avait déjà commandé : ouvre le job du compte en échec et regarde ses logs et son artifact |
| Les mots-clés du compte 2 sont ignorés | `bot.py` n'a pas été mis à jour (il doit lire `PLAT_PREFERE`, etc. dans l'environnement) |
| Erreur sur un clic (timeout) | plus de plats, déjà commandé (le site propose alors un choix de date), ou le site a changé. Regarde `99_ERREUR_SCREENSHOT.png` et `99_ERREUR_PAGE.html` dans l'artifact du compte concerné |
| Aucun mail reçu | secrets mail absents ou faux ; regarde aussi les spams et les logs de l'étape « Mail récapitulatif » |
| Plus aucune exécution après des semaines | sur un dépôt **public**, GitHub désactive les workflows après 60 jours sans activité : réactive-le dans l'onglet Actions. Le token a aussi pu expirer |

Quand un essai plante en cours de route, une réservation non payée peut rester ouverte sur le site : annule-la avec « Annuler la réservation ».

## À savoir

- Le bot **paie réellement** à chaque commande, sur chaque compte : surveille les soldes.
- Il dépend de la mise en page du site : si Moneweb change son interface, des sélecteurs devront être ajustés.
- N'utilise-le que pour **tes propres comptes** (ou avec l'accord de leur propriétaire), et à tes risques : renseigne-toi sur les conditions d'utilisation de ta plateforme.
- Ne publie jamais tes secrets, ton token, ni de capture qui les montre. Si l'un d'eux fuite, supprime-le et recrées-en un.