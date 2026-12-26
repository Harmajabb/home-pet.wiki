# Charte graphique de VeillePatte
 
*26 décembre 2026*
 
## 1. Problème
 
Quand Julie ouvre VeillePatte, elle doit se sentir rassurée. S'inscrire est une étape un peu stressante : elle doit imaginer qu'il lui arrive quelque chose, qu'elle ne rentre pas chez elle et que son animal, dont le quotidien est perturbé, ne comprend pas ce qui se passe.
 
J'ai donc évité les couleurs vives et tout ce qui évoque l'urgence. Le rouge évoque l'urgence et le danger. Je le réserve aux boutons de suppression, pour avertir l'utilisateur avant qu'il efface des données importantes, comme la fiche de son animal ou de son vétérinaire, et aux erreurs de formulaire, pour signaler ce qu'il doit corriger.
 
L'alerte, elle, n'est jamais rouge : la personne de confiance est déjà dans une situation stressante, et je ne veux pas la faire paniquer.
 
## 2. Options et choix
 
J'ai comparé deux palettes sur les mêmes écrans :
 
- **A :** beige sable et bleu pétrole ;
- **B :** prune et tilleul.
 
J'ai demandé à 7 testeurs quelles émotions ils ressentaient en premier, quelle palette ils choisiraient et pourquoi.
 
**Les 7 ont préféré la version A.** Les raisons données :
 
- il y a moins de couleurs à gérer en même temps ;
- les couleurs sont plus neutres et vont mieux avec le contexte de l'application ;
- dans la version B, les contrastes étaient fatigants pour les yeux, et le violet et le vert n'allaient pas ensemble.
 
### Palette retenue (thème clair)
 
| Couleur | Code | Rôle |
| --- | --- | --- |
| Beige sable | `#F6F0E6` | fond des pages |
| Bleu pétrole | `#1F5660` | boutons, liens, navigation active |
| Miel | `#E0A34A` | logo et illustrations, par petites touches |
| Violet | `#654A86` | pense-bête du nouvel inscrit |
| Rouge | `#A3242F` | suppressions et erreurs de formulaire |
 
### Couleurs des statuts de l'alerte
 
| Statut | Couleur | Pourquoi |
| --- | --- | --- |
| `ok` | vert | tout va bien |
| `checking` | ambre | une réponse est attendue |
| `trusted_person_pending` | terre cuite | la situation est sérieuse, mais la personne doit rester calme |
| `holiday_mode` | bleu | l'alerte est en pause |
 
### Et pour les personnes daltoniennes ?
 
Des testeurs pensaient que la version A convenait mieux aux personnes daltoniennes. Une simulation montre que certains statuts se ressemblent, même si leurs contrastes respectent les WCAG. La couleur ne suffit donc pas à les distinguer.
 
![test couleur daltonisme](https://i77.servimg.com/u/f77/19/56/54/71/daltot10.png)
 
*Simulation réalisée avec l'aide d'une IA, à partir des couleurs de la charte et du modèle de Machado (2009). Les noms des statuts sur l'image sont des exemples.*
 
| Vision simulée | Statuts qui se ressemblent |
| --- | --- |
| Protanopie (rouge) | `ok`, `checking` et `trusted_person_pending` |
| Deutéranopie (vert) | surtout `checking` et `trusted_person_pending` |
| Tritanopie (bleu) | `ok` et `holiday_mode` |
 
## 3. Accessibilité
 
**Couleurs.** Une couleur ne porte jamais une information seule (RGAA, critère 3.1). Chaque statut a aussi un texte et une icône. C'est le même principe que pour un lien : on le reconnaît grâce au soulignement, pas seulement grâce à sa couleur.
 
**Contrastes.** Les textes respectent au moins 4,5:1 avec leur fond, et les contours de champs 3:1 ([WCAG](https://developer.mozilla.org/fr/docs/Web/Accessibility/Understanding_WCAG/Perceivable/Contraste_de_la_couleur), niveau AA).
 
**Polices.** Lexend sert au logo et aux titres, Atkinson Hyperlegible Next à tout le reste. J'ai choisi Atkinson parce qu'elle aide à distinguer les caractères qui se ressemblent, comme `I`, `l` et `1`, ou `O` et `0`. Pendant une alerte, la personne de confiance est stressée : elle doit pouvoir lire un traitement ou une adresse sans se tromper et sans relire plusieurs fois.
 
**Taille des textes.** Le texte courant est à 18 px, et aucun texte n'est sous 16 px.
 
**Taille des boutons.** Les boutons font au moins 44 px de haut et de large, parce qu'un bouton trop petit provoque des erreurs. Par exemple, la personne de confiance pourrait appuyer sur « Refuser » alors qu'elle voulait accepter : l'utilisateur n'aurait alors plus personne à prévenir en cas d'alerte. Les WCAG demandent [au moins 24 px](https://www.w3.org/WAI/WCAG22/understanding/target-size-minimum.html) au niveau AA. J'ai choisi 44 px, la valeur du niveau AAA.
 
## 4. Limites
 
- **Tests utilisateurs :** la charte n'a pas encore été testée par des personnes malvoyantes, daltoniennes ou dyslexiques, ni par des personnes qui ont des tremblements, par exemple à cause de la maladie de Parkinson.
- **Daltonisme :** la simulation porte seulement sur la version A. Je n'ai pas comparé avec la version B.
- **Police :** Atkinson a été pensée pour les personnes malvoyantes, pas pour la dyslexie.
- **Conformité :** les contrastes sont calculés, mais cela ne prouve pas que l'application est accessible. La navigation au clavier, le zoom et le lecteur d'écran seront à tester sur l'application terminée.
- **Thème sombre :** ses couleurs sont définies, mais les écrans ne sont pas encore dessinés.
- **Logo :** sa source et sa licence restent à vérifier. S'il vient d'une banque d'images, d'autres projets peuvent utiliser le même.
 
## 5. Question ouverte
 
- Si la personne de confiance appuie sur « Refuser » par erreur, comment peut-elle corriger son choix ?