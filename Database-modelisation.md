# Modélisation de la base de données (MERISE)
 
Cette partie explique comment j'ai conçu la base de données de l'application, étape par étape avec la méthode MERISE (niveau conceptuel puis niveau logique). Pour chaque choix important, j'écris les options que j'ai comparées, de ce que j'ai choisi et pourquoi.
 
Outil utilisé pour les schémas: Looping.
 
## 1. Méthode
 
1. **Dictionnaire de données** (tableur) : toutes les données de l'application, regroupées par entité, avec leur description, leur type générique, leur identifiant, leur caractère obligatoire ou non, leurs contraintes et de vrais exemples.
2. **MCD** (modèle conceptuel de données) : entités, relations, cardinalités, identifiants et contraintes.
3. **MLD-R** (modèle logique) et **script SQL** : générés depuis le MCD avec Looping, puis relus et remis aux normes selon le SgBDD choisi.
Les vrais exemples dans le dictionnaire m'ont aidée à trouver des erreurs (redondances, mauvais types, identifiants qui n'étaient pas uniques).
 
## 2. Dictionnaire de données
 
À ce niveau, on utilise seulement des types génériques: texte, nombre, date, booléen. Les tailles viendront plus tard.
 
### UTILISATEUR
La personne qui utilise l'application et renseigne les informations sur son animal, sa personne de confiance et son vétérinaire.
 
| Donnée | Type | Identifiant | Obligatoire | Précisions |
|---|---|---|---|---|
| adresse e-mail | texte | **oui** | oui | unique par compte, sert à se connecter |
| prénom | texte | non | oui | |
| nom | texte | non | oui | |
| mot de passe | texte | non | oui | |
| numéro de téléphone | texte | non | oui | format E.164 (voir plus bas) |
| rôle | texte | non | oui | `user` ou `admin` |
| dernière connexion | date | non | oui | avec heures et secondes (nécessaire pour la règle des 48h) |
| statut | texte | non | oui | statut du SMS envoyé à l'utilisateur (exemples: envoyé, a répondu) |
 
### ANIMAL
| Donnée | Type | Identifiant | Obligatoire | Précisions |
|---|---|---|---|---|
| prénom | texte | **oui (relatif à l'utilisateur)** | oui | |
| sexe | texte | non | oui | femelle ou mâle |
| date de naissance | date | non | oui | peut être estimée par le propriétaire |
| particularité | texte | non | non | |
| date de dernière visite vétérinaire | date | non | oui | |
| vaccin | texte | non | oui | type de vaccin |
| vermifuge | booléen | non | oui | |
| maladie | texte | non | non | vide s'il n'y a pas de maladie |
| traitement | texte | non | non | vide s'il n'y a pas de traitement |
| localisation du carnet de santé | texte | non | oui | où la personne de confiance peut le trouver |
| habitudes | texte | non | non | |
| aime / n'aime pas | texte | non | non | |
| autres | texte | non | non | |
| photo | texte | non | non | |
 
Le type, la race et la couleur ne sont pas des propriétés d'ANIMAL: ce sont des relations avec d'autres entités (voir la partie 3).
 
### PERSONNE DE CONFIANCE
| Donnée | Type | Identifiant | Obligatoire | Précisions |
|---|---|---|---|---|
| numéro de téléphone | texte | **oui (relatif à l'utilisateur)** | oui | format E.164 |
| prénom | texte | non | oui | |
| nom | texte | non | oui | |
| lien | texte | non | oui | mère, voisin... |
| mail | texte | non | oui | |
 
### VÉTÉRINAIRE
| Donnée | Type | Identifiant | Obligatoire | Précisions |
|---|---|---|---|---|
| prénom | texte | **oui (relatif à l'utilisateur)** | oui | |
| nom | texte | **oui (relatif à l'utilisateur)** | oui | |
| téléphone | texte | non | oui | format E.164 |
| adresse | texte | non | oui | |
| code postal et ville | texte | non | oui | |
| spécialité | texte | non | non | |
| notes | texte | non | non | |
 
### CONSENTEMENT
| Donnée | Type | Identifiant | Obligatoire | Précisions |
|---|---|---|---|---|
| date de la demande | date | **oui (relatif à la personne de confiance)** | oui | avec heures et secondes |
| date de la réponse | date | non | non | vide tant que la personne n'a pas répondu |
| statut | texte | non | oui | en attente de réponse, accepté, refusé |
 
### MESSAGE DE CONTACT
| Donnée | Type | Identifiant | Obligatoire | Précisions |
|---|---|---|---|---|
| email | texte | **oui** | oui | |
| date | date | **oui** | oui | avec heures et secondes |
| sujet | texte | non | oui | |
| message | texte | non | oui | |
 
### RÉINITIALISATION MOT DE PASSE
| Donnée | Type | Identifiant | Obligatoire | Précisions |
|---|---|---|---|---|
| clé token | texte | **oui (relatif à l'utilisateur)** | oui | la clé envoyée dans le lien par mail |
| expiration | date | non | oui | date et heure auxquelles le token expire |
| création | date | non | oui | date et heure de la demande |
 
### TYPE, RACE, COULEUR (listes gérées par un administrateur)
| Entité | Donnée | Identifiant | Précisions |
|---|---|---|---|
| TYPE | type (chat, chien, lapin, rat, autre) | **oui** | liste fermée |
| RACE | nom | **oui (relatif au type)** | inclut « Croisé » et « Non spécifiée » pour chaque type |
| COULEUR | nom | **oui** | liste fermée |
 
## 3. Choix de conception et justifications
 
### Une seule table utilisateur avec un rôle
J'avais d'abord pensé à une table séparée pour l'alerte. C'était du surengineering pour un MVP donc j'ai gardé une seule table utilisateur avec un `rôle` (`user` ou `admin`).
 
### Identifiant de l'utilisateur: l'adresse e-mail
- *Options:* prénom + nom + date de naissance, un pseudo, ou l'e-mail.
- *Choix:* l'**adresse e-mail**.
- *Pourquoi:* deux personnes peuvent avoir le même nom ainsi que la même date de naissance et je ne demanderais pas la date de naissance seulement pour fabriquer un identifiant (minimisation des données, RGPD). Mon wireframe n'a pas de champ pseudo et l'utilisateur se connecte avec son e-mail qui ne peut pas être partagé entre deux comptes.

### Identifiant de l'animal : relatif au propriétaire
- L'identification officielle (ICAD) ne peut pas servir: ma cible, c'est toute personne qui a un animal (chat, lapin, poisson...) et tous les animaux n'en ont pas.
- La date de naissance n'est pas fiable non plus: les propriétaires l'estiment souvent (par exemple 01/01).
- Le prénom seul ne suffit pas: deux utilisateurs peuvent avoir chacun un « Tam ».
- *Choix:* l'animal est identifié par **son prénom et son propriétaire** (identifiant relatif, noté (R)). Le prénom n'est unique que parmi les animaux d'un même propriétaire.

### Personne de confiance: plusieurs par utilisateur, identifiée par son téléphone
- Un utilisateur peut avoir plusieurs personnes de confiance (je dois mettre à jour mon wiki sur ce point dans la partie First Steps). Une personne de confiance n'existe pas sans l'utilisateur qui l'a ajoutée (identifiant relatif). Ainsi, Yolande, mère de deux utilisateurs, a une ligne pour chacun.
- *Identifiant :* utilisateur + numéro de téléphone, car le téléphone est ce qui permet d'envoyer le SMS et de demander le consentement.
- **Format du téléphone :** E.164 (un `+`, l'indicatif du pays, puis le numéro, sans espaces ni `0` initial). Raison: quelqu'un qui habite près d'une frontière peut avoir un numéro belge, donc je dois garder l'indicatif, et `07 89 65 21 45` et `+33 7 89 65 21 45` doivent être le même numéro. On **stocke** le numéro propre et l'écran peut l'**afficher** avec des espaces. Dans le tableur j'écris `(+)` parce qu'Excel n'accepte pas un `+` au début.

### Vétérinaire: un par utilisateur, pas partagé
- *Options:* un vétérinaire partagé entre les utilisateurs ou un par utilisateur.
- *Choix:* **un par utilisateur** (le vétérinaire dépend de l'utilisateur, identifiant relatif: utilisateur + prénom + nom).
- *Pourquoi:* les notes (« il est sourd, il faut parler face à lui ») sont personnelles et chaque utilisateur peut modifier « son » vétérinaire sans toucher à celui des autres. Le prix à payer, ce sont des données dupliquées qui me paraissent acceptables pour un MVP.
- Un utilisateur peut avoir plusieurs vétérinaires (par exemple un pour le chat et un spécialiste NAC pour le lapin), donc chaque **animal** peut être relié à son vétérinaire. Ce lien est facultatif (un nouveau propriétaire n'en a peut-être pas encore) et un vétérinaire peut exister sans animal (l'utilisateur peut l'ajouter d'abord).
- **Contrainte:** le vétérinaire d'un animal doit dépendre du **même utilisateur** que celui qui possède l'animal. Les cardinalités ne peuvent pas l'exprimer, donc j'utilise une **contrainte inter-relations d'inclusion** (le cercle « I » dans le MCD).

### Consentement: une entité à part, avec plusieurs lignes
- Une entité séparée garde l'historique et sert de preuve (RGPD): plusieurs demandes peuvent être envoyées à la même personne de confiance (par exemple une deuxième sans réponse).
- *Identifiant:* personne de confiance + date de la demande **avec heures et secondes**, pour que deux demandes le même jour soient différentes.
- J'ai supprimé un booléen « réponse » : il était **redondant**, car une date de réponse vide veut déjà dire « pas encore de réponse ». Le statut donne : en attente, accepté ou refusé.
- La personne de confiance et sa première demande de consentement sont créées au même clic sur la page « ajouter une personne de confiance », donc une personne de confiance a toujours au moins un consentement (cardinalité 1,n).

### Message de contact: visiteur ou utilisateur
- Un visiteur n'a pas de compte et doit donner un e-mail pour qu'on lui réponde, donc l'e-mail est **toujours enregistré dans le message**, même pour un utilisateur connecté (le formulaire est pré-rempli). C'est la règle la plus simple et l'identifiant (e-mail + date avec heure) fonctionne pour tous les messages.
- L'e-mail du message reste tel qu'il était **ce jour-là** (comme une lettre envoyée). Pour retrouver le compte actuel de l'auteur, le message est aussi relié à l'utilisateur, de façon **facultative** (0,1) : un visiteur n'a pas de compte. Si l'utilisateur change d'e-mail plus tard, le lien le retrouve toujours.

### Réinitialisation du mot de passe: plusieurs demandes par utilisateur
- Un utilisateur peut avoir plusieurs demandes (mail reçu trop tard, token déjà expiré), donc l'identifiant est l'utilisateur + le token. Le token est ce que contient le lien dans le mail.
- J'ai nommé l'entité d'après ce que fait l'utilisateur (une demande de réinitialisation) et non d'après le token qui est un détail technique.

### Type, race, couleur: des entités, pas du texte libre.
- Les listes de valeurs sont gérées par un **administrateur** depuis l'application, donc ce sont des données et elles deviennent des entités. Une liste fermée évite aussi les fautes de frappe et les écritures différentes.
- **Race:** identifiée par son nom **et son type**, car « Croisé » pour un chien n'est pas « Croisé » pour un chat. La même logique donne une ligne « Non spécifiée » par type (5 lignes). Un animal a toujours exactement une race (cardinalité 1,1) et le propriétaire peut choisir « Non spécifiée » s'il ne la connaît pas: je ne veux pas forcer le propriétaire d'un poisson rouge à trouver une sous-espèce.
- J'ai aussi pensé à permettre plusieurs races par animal pour les croisés. J'ai gardé **une seule race** et « Croisé » comme valeur: c'est plus simple pour l'utilisateur et ça évite une table d'association. Ce pourrait être une évolution plus tard.
- **Couleur:** un animal peut avoir plusieurs couleurs ou aucune (certains animaux n'ont pas de pelage) et une couleur peut servir à beaucoup d'animaux (0,n des deux côtés).
- Une liste fermée de valeurs est aussi préférable à plusieurs valeurs dans une cellule (« marron, noir »): une propriété doit contenir une seule valeur.

### Dates
Toute date utilisée pour un identifiant ou une échéance (dernière connexion, demande de consentement, date du message, création et expiration du token) garde les **heures et les secondes**.
 
## 4. MCD
 
![Modèle Conceptuel de Données de HomePet](https://i77.servimg.com/u/f77/19/56/54/71/mcd_lo12.png)
 
| Relation | Entité A | Entité B | Remarques |
|---|---|---|---|
| posséder | UTILISATEUR (0,n) | ANIMAL (1,1)(R) | un animal dépend de son propriétaire |
| compter | UTILISATEUR (0,n) | PERSONNE DE CONFIANCE (1,1)(R) | |
| consulter | UTILISATEUR (0,n) | VÉTÉRINAIRE (1,1)(R) | |
| suivre | VÉTÉRINAIRE (0,n) | ANIMAL (0,1) | le vétérinaire est facultatif pour un animal |
| recevoir | PERSONNE DE CONFIANCE (1,n) | CONSENTEMENT (1,1)(R) | |
| demander | UTILISATEUR (0,n) | RÉINITIALISATION MOT DE PASSE (1,1)(R) | |
| écrire | UTILISATEUR (0,n) | MESSAGE DE CONTACT (0,1) | un visiteur n'a pas de compte |
| appartenir | ANIMAL (1,1) | RACE (0,n) | |
| déterminer | TYPE (0,n) | RACE (1,1)(R) | |
| avoir | ANIMAL (0,n) | COULEUR (0,n) | plusieurs à plusieurs |
 
**Contrainte d'inclusion (I):** si un animal est relié à un vétérinaire (« suivre »), ce vétérinaire doit être consulté par le même utilisateur que celui qui possède l'animal (« posséder » et « consulter »).
 
## 5. Modèle logique:
 
![Modèle Logique de Données de HomePet](https://i77.servimg.com/u/f77/19/56/54/71/mld_lo12.png)

Le MLD et le script SQL ont été générés avec Looping et correspondent au MCD (clés primaires et clés étrangères composées pour tous les identifiants relatifs, clés étrangères facultatives quand le lien est facultatif).

## 6. Clés primaires naturelles composites ou clés de substitution (`id`)

### Le problème
Dans mon MLD généré par Looping, les clés primaires sont les identifiants naturels du MCD. Beaucoup sont **composées** et se **propagent** dans les autres tables. Par exemple, `t_consents` a une clé primaire de 3 colonnes (`email_address`, `trusted_person_phone_number`, `consent_date`) et la clé étrangère vers `t_trusted_persons` en contient 2.

### Les options
1. **Garder les clés naturelles composites** comme clés primaires et étrangères.
2. **Ajouter une clé de substitution `id`** (entier incrémenté, sans sens métier) comme clé primaire, en gardant l'identifiant naturel dans la table avec un **index unique** et `NOT NULL`. Les clés étrangères pointent alors vers l'`id`.

### Les trois avantages de la clé de substitution (Cf: Conception et modélisation de bases de données relationnelles - Partie 2) appliqués à mon projet
- **Simplicité:** une clé simple remplace des clés composées. Dans `t_consents`, la clé étrangère vers la personne de confiance passe de 2 colonnes à une seule (`trusted_person_id`) et les jointures sont plus faciles à écrire et à lire.
- **Performance:** comparer des entiers est plus efficace que comparer des chaînes de caractères, surtout composées (par exemple un e-mail de 250 caractères).
- **Évolution:** si une clé naturelle change, l'impact reste limité à une seule table.

### Mon argument principal: le changement d'adresse e-mail
L'adresse e-mail, clé naturelle de `t_users`, est reprise dans **7 tables** (`t_animals`, `t_trusted_persons`, `t_veterinarians`, `t_consents`, `t_passwords_reset`, `t_contact_messages`, `t_animal_colors`). Si un utilisateur change d'adresse: **7 tables** seraient impactées. Avec un `id`, l'adresse change dans **une seule table** (`t_users`) et le lien avec toutes les autres reste intact.

### L'inconvénient et comment je le gère
Une colonne en plus par table (un peu de place) et il faut conserver l'unicité métier avec un index unique sur l'ancienne clé naturelle, sinon l'`id` seul n'empêcherait pas, par exemple, deux animaux « Tam » pour le même propriétaire.

### Ma décision
- **`id` + index unique sur la clé fonctionnelle** pour toutes les tables qui représentent un objet métier.
- **Pas d'`id` pour `t_animal_colors`**: c'est une table d'association, elle n'a pas d'identité naturelle comme le cours le précise. Sa clé primaire est la combinaison de ses deux clés étrangères.
- Pour les tables jamais référencées par une autre (`t_consents`, `t_passwords_reset`, `t_contact_messages`), je mets quand même un `id`: cela garde une convention homogène et permet à une évolution future (par exemple un administrateur qui désigne un message précis) de fonctionner sans modifier la structure.

| Table | Clé primaire | Index unique (clé fonctionnelle) |
|---|---|---|
| `t_users` | `id` | `email_address` |
| `t_animals` | `id` | (`user_id`, `animal_name`) |
| `t_trusted_persons` | `id` | (`user_id`, `trusted_person_phone_number`) |
| `t_veterinarians` | `id` | (`user_id`, `veterinarian_firstname`, `veterinarian_name`) |
| `t_consents` | `id` | (`trusted_person_id`, `consent_date`) |
| `t_passwords_reset` | `id` | (`user_id`, `password_token`) |
| `t_contact_messages` | `id` | (`contact_email`, `contact_date`) |
| `t_types` | `id` | `animal_type` |
| `t_races` | `id` | (`type_id`, `race_name`) |
| `t_colors` | `id` | `color_name` |
| `t_animal_colors` | (`animal_id`, `color_id`) | sans objet (association) |

Dans `t_animals`, la contrainte "le vétérinaire d'un animal doit dépendre du même utilisateur" reste à garantir, car la clé étrangère vers le vétérinaire ne contiendra plus l'e-mail: qui est une chose que je dois traiter au niveau physique (MPD).

## 7. Choix du SGBD : PostgreSQL

Le référentiel du titre ne impose aucun SGBD: il demande de concevoir et de mettre en place une base de données relationnelle (règles de nommage, intégrité des données, utilisateurs et droits, jeu d'essai). Le choix est donc le mien et je le justifie.

### Les trois raisons de mon choix
1. **Une compétence utile en entreprise.** Mon entreprise d'alternance est dans le secteur bancaire, avec plusieurs SGBD issus de fusions d'entreprises différentes. Ce qui compte pour moi, c'est de savoir écrire du SQL qui passe d'un SGBD à l'autre: les concepts restent les mêmes, seules des petites choses changent dans la syntaxe (types, auto-incrément, gestion des droits).
2. **Une association fréquente avec ma stack.** Mon application utilise Python côté serveur et Angular côté interface et PostgreSQL est souvent associé à ce type de projet.
3. **Une base que je connais déjà.** J'ai déjà pratiqué PostgreSQL et MySQL, ce qui me permet d'avancer sur le MPD et de me concentrer sur la conception.

### Les trois différences avec le script générique de Looping
Looping génère un script générique qui ne s'exécute pas tel quel dans PostgreSQL. Voici ce que j'ai adapté :

| Script générique de Looping | Équivalent PostgreSQL | Pourquoi |
|---|---|---|
| `LOGICAL` (colonne `animal_dewormer`) | `BOOLEAN` | `LOGICAL` n'existe pas en SQL standard, PostgreSQL a un vrai type booléen. |
| `DATETIME` | `TIMESTAMP WITH TIME ZONE` (`timestamptz`) | `DATETIME` n'existe pas dans PostgreSQL. `timestamptz` enregistre l'instant (converti en UTC) et l'affiche selon le fuseau de la session : utile pour dater de façon fiable les messages, les demandes et les consentements (preuve RGPD). |
| Clé primaire `id` à générer | `id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY` | Forme recommandée depuis PostgreSQL 10 (plutôt que `SERIAL`). `ALWAYS` empêche d'insérer un `id` à la main : il n'a aucun sens métier. |

### Utilisateurs et droits (PostgreSQL)

Je crée deux rôles dans la base, selon le principe du moindre privilège:

| Rôle | Droits sur les données (lignes) | Droits sur la structure (tables) |
|---|---|---|
| **Application** (utilisé par le backend Python) | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | aucun: il ne peut ni créer, ni modifier, ni supprimer une table |
| **Administrateur** (moi, pour gérer la base) | tous | créer, modifier et supprimer les tables (`DROP`) |

Pourquoi: l'application doit pouvoir supprimer des lignes (une fiche animal, une personne de confiance, un token expiré), mais jamais supprimer une table ce qui serait irréversible. Les droits sont donnés avec `CREATE ROLE` et `GRANT`. Le droit de supprimer une table appartient **à tout propriétaire de l'objet, donc un propriétaire ou un superutilisateur** de la table, donc c'est le rôle administrateur qui crée les tables.

Sources consultées :
- [GRANT](https://www.postgresql.org/docs/current/sql-grant.html)
- [CREATE ROLE](https://www.postgresql.org/docs/current/sql-createrole.html)
- [Gestion des utilisateurs PostgreSQL (Linuxize)](https://linuxize.com/post/postgresql-user-management/)
- [Datetime PostgreSQL](https://docs.postgresql.fr/18/functions-datetime.html)
- [Logical operators](https://www.postgresql.org/docs/current/functions-logical.html)
- [ID](https://www.postgresql.org/docs/current/ddl-identity-columns.html)
- [Droit](https://docs.postgresql.fr/18/ddl-priv.html)

**Points restant à régler :**
- `t_animals` a deux colonnes e-mail (le propriétaire et l'utilisateur du vétérinaire) qui doivent toujours être égales à cause de la contrainte d'inclusion: à fusionner dans le SQL (niveau physique).
- Questions ouvertes: séparer ou non « code postal et ville » et les valeurs exactes des deux colonnes `statut`.
 