# Modélisation de la base de données (MERISE)
 
Cette partie explique comment j'ai conçu la base de données de l'application, étape par étape avec la méthode MERISE (niveau conceptuel puis niveau logique). Pour chaque choix important, j'écris les options que j'ai comparées, de ce que j'ai choisi et pourquoi.
 
Outil utilisé pour les schémas: Looping.
 
## 1. Méthode
 
1. **Dictionnaire de données** (tableur) : toutes les données de l'application, regroupées par entité, avec leur description, leur type générique, leur identifiant, leur caractère obligatoire ou non, leurs contraintes et de vrais exemples.
2. **MCD** (modèle conceptuel de données) : entités, relations, cardinalités, identifiants et contraintes.
3. **MLD-R** (modèle logique) et **script SQL** : générés depuis le MCD avec Looping, puis relus et remis aux normes selon le SGBD choisi.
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
| statut | texte | non | oui | `ok`, `checking`, `trusted_person_pending`, `holiday_mode` |
 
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
| code postal | texte | non | oui | |
| ville | texte | non | oui | |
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
- Un utilisateur peut avoir plusieurs personnes de confiance. Une personne de confiance n'existe pas sans l'utilisateur qui l'a ajoutée (identifiant relatif). Ainsi, Yolande, mère de deux utilisateurs, a une ligne pour chacun.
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
 
![Modèle Conceptuel de Données de HomePet](https://i77.servimg.com/u/f77/19/56/54/71/mcd_lo13.png)
 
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
 
![Modèle Logique de Données de HomePet](https://i77.servimg.com/u/f77/19/56/54/71/mld_lo13.png)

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
| `t_users` | `user_id` | `email_address` |
| `t_animals` | `animal_id` | (`user_id`, `animal_name`) |
| `t_trusted_persons` | `trusted_person_id` | (`user_id`, `trusted_person_phone_number`) |
| `t_veterinarians` | `veterinarian_id` | (`user_id`, `veterinarian_firstname`, `veterinarian_name`) |
| `t_consents` | `consent_id` | (`trusted_person_id`, `consent_date`) |
| `t_passwords_reset` | `password_reset_id` | (`user_id`, `password_token`) |
| `t_contact_messages` | `contact_message_id` | (`contact_email`, `contact_date`) |
| `t_types` | `type_id` | `animal_type` |
| `t_races` | `race_id` | (`type_id`, `race_name`) |
| `t_colors` | `color_id` | `color_name` |
| `t_animal_colors` | (`animal_id`, `color_id`) | sans objet (association) |

Avec les clés de substitution, la clé étrangère vers le vétérinaire ne contient plus l'e-mail, donc la contrainte "le vétérinaire d'un animal doit dépendre du même utilisateur" n'est plus garantie automatiquement. J'ai réglé ce problème au niveau physique (MPD) avec la clé étrangère composée (voir section 9).

## 7. Choix du SGBD : PostgreSQL

Le référentiel du titre n'impose aucun SGBD: il demande de concevoir et de mettre en place une base de données relationnelle (règles de nommage, intégrité des données, utilisateurs et droits, jeu d'essai). Le choix est donc le mien et je le justifie.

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
| Clé primaire `id` à générer | `user_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY` | Forme recommandée depuis PostgreSQL 10 (plutôt que `SERIAL`). `ALWAYS` empêche d'insérer un `id` à la main : il n'a aucun sens métier. |

### Utilisateurs et droits (PostgreSQL)

Je crée deux rôles dans la base, selon le principe du moindre privilège:

| Rôle | Droits sur les données (lignes) | Droits sur la structure (tables) |
|---|---|---|
| **Application** - `homepet_application` (utilisé par le backend Python) | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | aucun: il ne peut ni créer, ni modifier, ni supprimer une table |
| **Administrateur** - `homepet_admin` (moi, pour gérer la base) | tous | créer, modifier et supprimer les tables (`DROP`) |

Pourquoi: l'application doit pouvoir supprimer des lignes (une fiche animal, une personne de confiance, un token expiré), mais jamais supprimer une table ce qui serait irréversible. Les droits sont donnés avec `CREATE ROLE` et `GRANT`. Le droit de supprimer une table appartient **à tout propriétaire de l'objet, donc un propriétaire ou un superutilisateur** de la table, donc c'est le rôle administrateur qui crée les tables.

Sources consultées :
- [GRANT](https://www.postgresql.org/docs/current/sql-grant.html)
- [CREATE ROLE](https://www.postgresql.org/docs/current/sql-createrole.html)
- [Gestion des utilisateurs PostgreSQL (Linuxize)](https://linuxize.com/post/postgresql-user-management/)
- [Datetime PostgreSQL](https://docs.postgresql.fr/18/functions-datetime.html)
- [Logical operators](https://www.postgresql.org/docs/current/functions-logical.html)
- [ID](https://www.postgresql.org/docs/current/ddl-identity-columns.html)
- [Droit](https://docs.postgresql.fr/18/ddl-priv.html)

## 8. Passage au modèle physique (MPD): conventions

### Nommage
- Tables au pluriel avec le préfixe `t_` (`t_users`, `t_animals`...), colonnes en anglais et en minuscules.
- Clé primaire de substitution nommée d'après la table: `user_id`, `animal_id`, `race_id`, `veterinarian_id`... Dans les tables enfants, la clé étrangère garde **le même nom** que la clé primaire référencée (par exemple `user_id` dans `t_animals`). Ainsi chaque nom de colonne est lisible sans ambiguïté dans les jointures.
- Les **valeurs** stockées (statuts, rôles, sexe) sont des codes en anglais (`pending`, `accepted`, `ok`...). C'est l'interface qui les affiche en français.
- Chaque règle de validité est portée par la base elle-même (`NOT NULL`, `UNIQUE`, `CHECK`, clés étrangères), pas seulement par le backend.

### Formats vérifiés par la base
| Donnée | Règle | Pourquoi |
|---|---|---|
| Téléphone (utilisateur, personne de confiance, vétérinaire) | `CHECK` E.164 : `+`, puis 2 à 15 chiffres, sans espace | une forme unique stockée, l'affichage ajoute les espaces |
| Adresse e-mail de l'utilisateur | index unique sur `lower(email_address)` | `Tam@x.fr` et `tam@x.fr` sont la même adresse |
| Code postal du vétérinaire | `CHECK` : 4 ou 5 chiffres, ou `AD` suivi de 3 chiffres | couvre la France et ses voisins (BE, LU, DE, CH, IT, ES, MC, AD), sans espace |
| Rôle | `CHECK` : `user` ou `admin` | |
| Mot de passe | colonne `TEXT` | on stocke un **hash**, jamais le mot de passe en clair |

**Limite connue :** sans colonne "pays", la base ne peut pas distinguer un code belge `1000` d'un code français `01000` saisi sans son zéro. C'est acceptable pour l'instant et le pays pourra être ajouté plus tard. Le backend mettra le préfixe `AD` en majuscules avant l'enregistrement.

### Code postal et ville séparés
`code postal et ville` était une seule colonne. Je l'ai séparée en `veterinarian_postcode` et `veterinarian_city`, pour pouvoir chercher "les vétérinaires du 44" ou "de Nantes" et pour éviter les écritures différentes (`44100` / `44 100`).

## 9. La contrainte d'inclusion en SQL

Dans le MCD, un animal ne peut être suivi que par un vétérinaire qui dépend du **même utilisateur** que lui. Avec les clés de substitution, cette règle est garantie par une **clé étrangère composée** :

```sql
-- dans t_veterinarians : cible de la clé étrangère composée
CONSTRAINT uq_veterinarians_vet_user UNIQUE (veterinarian_id, user_id)

-- dans t_animals
CONSTRAINT fk_animals_veterinarian FOREIGN KEY (veterinarian_id, user_id)
    REFERENCES t_veterinarians (veterinarian_id, user_id)
    ON DELETE SET NULL (veterinarian_id)
```

- Une clé étrangère sur deux colonnes ne peut référencer qu'un **couple unique**: d'où la contrainte `UNIQUE (veterinarian_id, user_id)` dans `t_veterinarians`.
- Le vétérinaire est **facultatif** pour un animal (0,1). Quand une colonne d'une clé étrangère est `NULL`, PostgreSQL ne vérifie pas cette clé (`MATCH SIMPLE`, comportement par défaut): un animal sans vétérinaire est donc accepté.
- Dans ce cas, c'est la **deuxième** clé étrangère, simple (`user_id` vers `t_users`), qui garantit que le propriétaire existe et le `NOT NULL` sur `user_id` garantit qu'il y en a toujours un.
- Si le vétérinaire est supprimé, `ON DELETE SET NULL (veterinarian_id)` met seulement `veterinarian_id` à `NULL`: l'animal garde son propriétaire.

## 10. Règles de suppression (`ON DELETE`)

| Relation | Règle | Pourquoi |
|---|---|---|
| utilisateur -> animaux, personnes de confiance, vétérinaires, demandes de réinitialisation | `CASCADE` | ces données dépendent de l'utilisateur : si le compte est supprimé, elles n'ont plus de raison d'exister |
| personne de confiance -> consentements ; animal -> couleurs de l'animal | `CASCADE` | ils n'ont de sens que rattachés à leur parent |
| utilisateur -> messages de contact | `SET NULL` | le message est une trace figée (e-mail tel qu'il était ce jour-là): il reste, mais n'est plus relié à un compte |
| vétérinaire -> animaux | `SET NULL (veterinarian_id)` | l'animal reste, il perd seulement son vétérinaire |
| type -> races ; race -> animaux ; couleur -> couleurs des animaux | `RESTRICT` | ce sont des listes gérées par un administrateur: on refuse de supprimer une valeur encore utilisée, il faut d'abord gérer les lignes qui la référencent |

## 11. Conservation des données et suppression automatisée

- **Messages de contact :** je les conserve après la suppression du compte au titre de l'**intérêt légitime** (preuve du service rendu, défense en cas de litige). Ils contiennent l'e-mail et le texte, donc des données personnelles : leur conservation doit être **limitée dans le temps**. La durée sera fixée d'après les recommandations de la CNIL ([CNIL Source](https://www.cnil.fr/fr/passer-laction/les-durees-de-conservation-des-donnees)).
- **Autres données à durée de vie limitée:** les tokens de réinitialisation expirés.
- **Choix technique:** la suppression automatique est faite par une **tâche planifiée dans le backend Python**, pas dans la base. La logique de durée est plus facile à tester et à modifier, et elle reste **portable** si je change de SGBD (aucune extension propre à PostgreSQL). Cela suppose que le rôle "application" ait le droit `DELETE`.

## 12. Statut de l'alerte (`user_status`)

La colonne décrit l'alerte **en cours**. Quand elle est résolue, l'utilisateur revient à `ok` (je n'ai pas gardé d'états `checked` ni `trusted_person_checked`: ils n'auraient rien changé pour le backend et c'est cohérent avec mon choix de ne pas faire une table d'alerte pour le MVP).

| Code | Signification | Passe à l'état suivant quand... |
|---|---|---|
| `ok` | pas d'alerte en cours (**valeur par défaut**) | 48 h sans connexion > `checking` ; activation du mode vacances > `holiday_mode` |
| `checking` | SMS envoyé à l'utilisateur | il clique > `ok` ; pas de clic après un délai *(à définir)* > `trusted_person_pending` |
| `trusted_person_pending` | message envoyé à la personne de confiance | elle répond > `ok` |
| `holiday_mode` | alerte en pause | retour de vacances > `ok` |

Le statut du consentement (`consent_status`) est séparé : `pending`, `accepted`, `refused`. Une contrainte vérifie que "en attente" correspond bien à "pas de date de réponse".

## 13. Utilisateurs et droits : script et tests

### Les deux rôles

| Rôle | Utilisé par | Droits |
|---|---|---|
| `homepet_admin` | moi, pour gérer la structure | propriétaire de la base et de toutes les tables: il les crée et peut les modifier ou les supprimer (`DROP`) |
| `homepet_application` | le backend Python | `SELECT`, `INSERT`, `UPDATE`, `DELETE` sur toutes les tables, **sans aucun droit sur la structure** |

Le script de création est exécuté avec `postgres` (superutilisateur) pour créer la base et les rôles, puis avec `homepet_admin` pour créer les tables: c'est ce qui le rend **propriétaire** des tables. Le rôle `homepet_application` reçoit ses droits avec un seul `GRANT`, à la fin du script.

Le nom `homepet_application` remplace `homepet_member`: le rôle ne représente pas un membre du site mais le compte technique du backend.

### Qui gère les listes (type, race, couleur)?

Les listes sont gérées par un administrateur depuis l'application (voir la section 3). Or le backend se connecte à PostgreSQL avec **un seul rôle**, quel que soit l'humain qui utilise le site. PostgreSQL ne sait pas qui est "administrateur" de l'application: cette information est dans la colonne `user_role` de `t_users`, que seul le backend lit.

- *Option A :* donner au rôle `homepet_application` les droits d'écriture sur les trois listes et faire vérifier par le backend que l'utilisateur est bien `admin` avant d'autoriser la modification.
- *Option B :* créer un troisième rôle PostgreSQL, réservé à la gestion des listes.
- *Choix :* **option A.** L'option B ajoute un rôle à gérer pour un gain faible: c'est le même backend qui détiendrait les deux mots de passe, donc une personne qui détourne le backend aurait accès aux deux rôles.
- *Précaution:* le contrôle du rôle `admin` est fait **côté serveur** (backend), en plus de l'interface Angular car l'interface seule peut être contournée.

### Mots de passe

- Le script ne contient **aucun mot de passe**. Les rôles sont créés avec `LOGIN`, puis le mot de passe est saisi dans le terminal avec la commande psql `\password nom_du_rôle`: il n'est jamais écrit dans un fichier.
- Chaque personne qui clone le projet choisit ses propres mots de passe. Ils sont renseignés dans le fichier `.env` du backend, qui est dans le `.gitignore`. Le README explique les étapes.

### Tests des droits

Les tests sont exécutés en étant connectée avec `homepet_application`. Résultats obtenus sur PostgreSQL 18 :

| Test | Résultat attendu | Résultat obtenu |
|---|---|---|
| `INSERT`, `SELECT`, `UPDATE`, `DELETE` sur `t_users` | autorisé | `INSERT 0 1`, ligne retrouvée, `UPDATE 1`, `DELETE 1` |
| `INSERT`, `SELECT`, `UPDATE`, `DELETE` sur `t_types` | autorisé (gestion des listes) | `INSERT 0 1`, ligne retrouvée, `UPDATE 1`, `DELETE 1`, puis `count` à 0 |
| `CREATE TABLE t_test (...)` | refusé | `ERREUR: droit refusé pour le schéma public` |
| `DROP TABLE t_types` | refusé | `ERREUR: doit être le propriétaire de la table t_types` |
| `ALTER TABLE t_users ADD COLUMN ...` | refusé | `ERREUR: doit être le propriétaire de la table t_users` |
| `TRUNCATE t_users` | refusé | `ERREUR: droit refusé pour la table t_users` |

Ces tests montrent que le backend peut gérer les **données** (lignes) mais jamais la **structure** (tables), conformément au principe du moindre privilège.

**À savoir:** le compteur d'un `GENERATED ALWAYS AS IDENTITY` ne revient jamais en arrière, même après un `DELETE`. Après ces tests, le prochain `type_id` ou `user_id` n'est donc plus 1. Le jeu d'essai sera fait sur une base recréée à partir de zéro.

## 14. État du script

Le script de création (base, rôles, tables, droits) a été exécuté sur une base **PostgreSQL 18**, sans erreur: les 11 tables et les 5 index se créent, les contraintes refusent bien les cas incorrects (animal relié au vétérinaire d'un autre utilisateur, deux animaux de même nom pour un même propriétaire, statut ou téléphone invalide, consentement "en attente" avec une date de réponse) et les droits des deux rôles ont été testés (section 13).

## 14. Jeu d'essai

Le jeu d'essai remplit la base avec des données fictives. Il sert à vérifier que la base fonctionne et que mes choix de conception tiennent. Il est exécuté avec le rôle `homepet_application`, comme le fera le backend.

### Scripts et ordre d'exécution

| Fichier | Rôle utilisé | Contenu |
|---|---|---|
| `00-suppression.sql` | `postgres` | supprime la base `homepet` et les deux rôles (permet de repartir de zéro) |
| `01-creation-role-table.sql` | `postgres`, puis `homepet_admin` | crée la base, les rôles, les 11 tables et les droits |
| `02-jeu-essai.sql` | `homepet_application` | insère les données, les vérifie, puis tente des insertions qui doivent échouer |
| `03-verification-droit-table.sql` | `homepet_application` | prouve les droits du rôle (voir section 13) |

Le jeu d'essai est lancé **avant** la vérification des droits: la colonne `IDENTITY` ne revient jamais en arrière (section 13), donc les `id` du jeu d'essai commencent bien à 1.

### Données insérées

3 utilisateurs, 5 types, 12 races, 5 couleurs, 2 vétérinaires, 4 animaux, 5 liens animal-couleur, 1 personne de confiance, 2 consentements et 2 messages de contact. Les `id` sont générés par la base: le script ne les écrit jamais et retrouve chaque ligne par sa clé fonctionnelle (e-mail, nom...).

### Situations démontrées

| # | Situation | Données | Ce que ça prouve |
|---|---|---|---|
| 1 | Identifiant relatif | Marie et Léah ont chacune un chien « Rex » | le nom d'un animal n'est unique que chez un même propriétaire |
| 2 | Vétérinaire non partagé | le Dr Paul Garnier existe une fois pour Marie, une fois pour Léah, avec des notes différentes; chaque Rex est suivi par le Garnier de son propriétaire | la contrainte d'inclusion (section 9) |
| 3 | Plusieurs à plusieurs | Rex de Marie : noir + blanc; Rex de Léah: noir + marron; Mina: roux; Bulle: aucune | une couleur sert à plusieurs animaux ("noir": 2), un animal peut n'avoir aucune couleur |
| 4 | Liens facultatifs | Bulle, le poisson rouge de Yolande, n'a pas de vétérinaire; Claire, visiteuse sans compte, envoie un message de contact | `veterinarian_id` et `user_id` (dans `t_contact_messages`) acceptent `NULL` |
| 5 | Historique | Yolande demande à Marc d'être sa personne de confiance: refus le 3 novembre, puis acceptation le 10 novembre | plusieurs lignes dans `t_consents` pour une même personne de confiance |
| 6 | Race relative au type | "Croisé" existe pour le chien et pour le chat | une race est identifiée par son nom **et** son type |

La personne de confiance et sa première demande de consentement sont insérées dans une même **transaction** (`BEGIN` / `COMMIT`): on n'a jamais l'une sans l'autre (cardinalité 1,n du MCD).

### Cas refusés

Chacune de ces commandes doit échouer. Résultats obtenus sur PostgreSQL 18:

| # | Commande | Contrainte qui refuse |
|---|---|---|
| 1 | un 2ᵉ "Rex" pour Marie | `uq_animals_user_name` |
| 2 | relier le Rex de Léah au Dr Garnier de Marie | `fk_animals_veterinarian` (clé étrangère composée) |
| 3 | la même couleur deux fois pour le même animal | `pk_animal_colors` |
| 4 | un consentement "en attente" avec une date de réponse | `ck_consents_response` |
| 5 | un 2ᵉ "Croisé" pour le chien | `uq_races_type_race` |

### Encodage des caractères

Pendant les premiers essais, les accents étaient enregistrés abîmés: « Croisé » avait **7** caractères au lieu de 6. Sous Windows, ma session psql utilise par défaut l'encodage `WIN1252`, alors que la base (`server_encoding`) et mes fichiers sont en `UTF8`. Le serveur recevait donc des octets mal interprétés.

- **Correction :** `SET client_encoding = 'UTF8';` placé **juste après chaque connexion**. Il est écrit après le `\c`, car `\c` ouvre une nouvelle connexion qui repart des réglages par défaut.
- **Vérification :** `length('Croisé')` renvoie bien 6.
- **Limite :** certains terminaux Windows affichent encore mal les accents. Seul l'affichage est concerné, pas les données enregistrées.

## 15. État du script

Les quatre scripts (suppression, création, jeu d'essai, vérification des droits) ont été exécutés dans l'ordre sur une base **PostgreSQL 18**: les 11 tables, les contraintes, les droits des deux rôles et le jeu d'essai fonctionnent comme prévu.

**Reste à faire :**
- Fixer le délai avant l'envoi à la personne de confiance et les durées de conservation.
- Rédiger le README (ordre des scripts, `\password`, `.env`).
- parler de plusieurs personnes de confiance dans first step l'autre wiki