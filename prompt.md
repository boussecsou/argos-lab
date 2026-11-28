Nous continuons le développement du premier Argo expérimental dans le repository privé **ArgoLab** :

`argo-prod-article`

Tu as déjà effectué une recherche sur les Skills publics disponibles.

Nous allons maintenant construire le véritable member set de cet Argo.

Avant toute modification :

1. inspecte l’état actuel du repository ;
2. inspecte `argo-prod-article/` s’il existe déjà ;
3. ne supprime aucun travail existant sans nécessité ;
4. vérifie les sources et licences des Skills tiers avant de les copier ;
5. ne commit et ne push rien sans demande explicite.

# 1. Participation semantics

`argo-prod-article` est volontairement notre premier **Flexible Argo** expérimental.

Cela doit être explicite dans le root `SKILL.md`.

Flexible signifie :

* aucun member Skill n’est automatiquement obligatoire ;
* le runtime / AI system choisit les Skills pertinents pour la tâche concrète ;
* un ou plusieurs Skills peuvent être utilisés ;
* un Skill inutile pour la tâche doit pouvoir être ignoré ;
* aucun ordre fixe d’exécution n’est imposé ;
* la Destination reste le critère principal de réussite.

Exemple :

Si l’utilisateur fournit déjà un article documenté et demande uniquement de le transformer pour LinkedIn, l’Argo peut utiliser `linkedin-adaptation` et `editing` sans exécuter `research`, `brainstorming` ou `writing`.

Ajoute une petite section explicite dans le root :

```markdown
# Participation

This is a Flexible Argo.

Select only the member Skills that materially contribute to the concrete task and its working Destination. No member is required by default, and this package does not prescribe a fixed execution order.
```

Cette section est **expérimentale** : elle sert à tester les semantics Flexible/Hard avec un vrai Argo. Ne la présente pas comme une exigence générale de la spec v0.

# 2. Member set

Nous voulons pour cette première version les capacités suivantes :

```text
research
brainstorming
writing
editing
x-adaptation
linkedin-adaptation
substack-adaptation
zero-ai-slop
```

Chaque Skill doit rester **indépendamment réutilisable** hors de cet Argo.

Chaque plateforme possède son propre Skill. Ne crée pas un gros `platform-adaptation` contenant toutes les plateformes.

# 3. Research — créer un Skill original

Crée un Skill `research` original et portable.

Ne copie pas le Skill `drader/research` sous CC BY-NC 4.0.

Utilise seulement les bonnes idées méthodologiques identifiées pendant la recherche, sans reprendre son texte.

Le Skill doit être capable de conduire une recherche sérieuse pour des articles généralistes, techniques, scientifiques ou professionnels.

Il doit notamment couvrir :

* définition du problème et du périmètre ;
* formulation des research questions ;
* identification des informations réellement nécessaires ;
* préférence pour les primary sources lorsque pertinent ;
* distinction primary / secondary / tertiary sources ;
* recherche d’informations récentes lorsque la temporalité est importante ;
* vérification croisée des claims importants ;
* citations traçables ;
* séparation claire entre fact, inference et uncertainty ;
* identification des contradictions entre sources ;
* signalement des informations manquantes ;
* évaluation de la crédibilité et des limites des sources ;
* niveau de vérification proportionné à l’importance du claim.

Il ne doit pas :

* imposer cinq sub-agents ;
* imposer des checkpoints artificiels ;
* être limité au monde universitaire ;
* nécessiter une architecture particulière ou un outil spécifique.

Il doit décrire une **capability**, pas un workflow rigide.

# 4. Brainstorming — créer un Skill éditorial original

Crée un Skill `brainstorming` spécifiquement destiné à l’idéation éditoriale.

Je ne veux pas un simple :

> Generate 10 ideas.

Le Skill doit réfléchir méthodiquement avant de proposer des angles.

Il doit pouvoir poser ou résoudre des questions précises telles que :

* Quel est exactement le sujet ou problème ?
* Quelle est la question centrale ?
* Quel public doit comprendre ou trouver utile le contenu ?
* Que sait probablement déjà ce public ?
* Quel changement de compréhension voulons-nous produire ?
* Quelle thèse pourrait être défendue ?
* Quelles hypothèses sont cachées derrière cette thèse ?
* Quelles preuves seraient nécessaires ?
* Quel serait le meilleur contre-argument ?
* Quelles incertitudes doivent être reconnues ?
* Quels angles sont évidents et lesquels sont moins explorés ?
* Qu’est-ce qui rendrait un angle réellement original ?
* Quel angle possède suffisamment de matière et de preuves pour devenir un bon article ?

Lorsque pertinent, applique une logique proche du raisonnement scientifique :

```text
question
→ hypothèses
→ evidence needed
→ competing explanations
→ counterarguments
→ uncertainty
→ viable angles
```

Puis générer plusieurs angles éditoriaux réellement différents.

Évalue ensuite les meilleurs angles selon :

* relevance ;
* originality ;
* evidence availability ;
* audience fit ;
* usefulness ;
* ability to sustain a complete article.

Le Skill doit pouvoir transmettre son résultat à Writing, mais rester utilisable seul.

# 5. Writing — réutiliser et adapter le candidat choisi

Nous avons choisi comme base :

`content-and-copy`

Source :

`rampstackco/claude-skills`

Upstream Skill :

`skills/content-and-copy/SKILL.md`

Licence identifiée : **MIT**.

Vérifie de nouveau la source et la licence avant intégration.

Utilise-le comme base du member Skill `writing`.

Cependant, dans cet Argo, Writing doit rester centré sur :

* compréhension du brief ;
* audience ;
* objectif ;
* structure ;
* argumentation ;
* développement des idées ;
* transformation des research materials en prose ;
* rédaction d’un draft complet.

Évite qu’il absorbe entièrement la responsabilité du member `editing`.

Tu peux adapter le Skill pour réduire ce chevauchement si nécessaire.

Toute modification d’un Skill tiers doit être explicitement déclarée dans **ce Skill lui-même**.

# 6. Editing — réutiliser et adapter le candidat choisi

Nous avons choisi comme base :

`copy-editing`

Source :

`coreyhaines31/marketingskills`

Upstream Skill :

`skills/copy-editing/SKILL.md`

Licence identifiée : **MIT**.

Vérifie de nouveau avant intégration.

Ce member doit :

* travailler principalement sur un draft existant ;
* améliorer clarté ;
* précision ;
* cohérence ;
* structure ;
* répétitions ;
* rythme ;
* lisibilité ;
* ton ;
* qualité finale ;

tout en préservant le sens et la voix du texte lorsque possible.

Le Skill upstream semble parfois orienté marketing.

Adapte uniquement ce qui est nécessaire pour qu’il fonctionne également pour :

* article technique ;
* article scientifique ;
* article éducatif ;
* article professionnel ;
* essai éditorial.

# 7. Platform Skills

Crée **trois Skills indépendants**.

## x-adaptation

Spécialisé uniquement dans X.

Il doit comprendre les formes pertinentes de publication sur X, par exemple :

* post ;
* thread lorsque nécessaire.

Il doit savoir adapter :

* hook ;
* densité ;
* longueur ;
* structure ;
* rythme ;
* lisibilité ;
* segmentation ;
* call-to-action lorsqu’approprié.

Fonde les règles sur les sources actuelles disponibles, en privilégiant la documentation officielle de X.

Ne transforme pas des suppositions sur l’algorithme en règles permanentes.

Toute règle volatile doit pouvoir être vérifiée ou présentée comme telle.

## linkedin-adaptation

Spécialisé uniquement dans LinkedIn.

Il doit pouvoir raisonner sur les formats pertinents, notamment selon le besoin :

* posts ;
* articles ;
* newsletters.

Il doit adapter :

* hook ;
* structure ;
* lisibilité mobile ;
* densité ;
* audience professionnelle ;
* ton ;
* segmentation ;
* conclusion ;
* CTA lorsque pertinent.

Recherche les recommandations officielles actuelles de LinkedIn et utilise-les comme sources principales.

## substack-adaptation

Spécialisé dans le **vrai contenu Substack**, pas uniquement Substack Notes.

Il doit couvrir principalement :

* articles ;
* newsletters ;
* publication email + web.

Il doit comprendre :

* relation titre / subject line ;
* ouverture ;
* structure longue ;
* rythme ;
* lisibilité email ;
* sections ;
* rapport auteur–lecteur ;
* abonnement / continuation ;
* adaptation au contexte Substack.

Base-toi en priorité sur les Creator Resources et autres ressources officielles actuelles de Substack.

# 8. Zero AI Slop

Avant de créer ce member, effectue une nouvelle recherche ciblée.

Cherche les meilleurs Skills publics dont l’objectif réel est d’améliorer une prose générée par AI en supprimant les patterns typiques de **AI slop**, par exemple :

* generic filler ;
* artificial enthusiasm ;
* repetitive conclusions ;
* unnecessary headings ;
* formulaic transitions ;
* empty abstractions ;
* fake profundity ;
* excessive signposting ;
* repeated contrast structures ;
* generic corporate language ;
* unnecessary repetition ;
* unnatural rhythm ;
* phrases qui semblent générées plutôt qu’écrites naturellement.

Cherche notamment des Skills décrits comme :

* humanizer ;
* natural prose ;
* anti-AI-slop ;
* writing cleanup ;
* prose editing ;
* AI writing patterns removal.

Mais ne recommande pas un Skill seulement parce qu’il s’appelle `humanizer`.

Lis réellement son `SKILL.md`.

Évalue :

* qualité méthodologique ;
* portée ;
* indépendance ;
* overlap avec `editing` ;
* licence ;
* provenance ;
* dépendances ;
* portabilité.

Si un excellent candidat avec licence permissive existe, utilise-le.

S’il n’existe aucun candidat suffisamment bon ou juridiquement clair, crée un Skill original `zero-ai-slop` à partir de principes généraux observés pendant la recherche, **sans copier du contenu non licencié**.

Le rôle de ce Skill doit rester distinct de `editing` :

```text
editing
→ improve the quality of the text

zero-ai-slop
→ detect and remove stylistic patterns that make the text feel generic, synthetic, formulaic, or machine-written
```

# 9. Provenance and licensing

Nouvelle règle Argos :

**Provenance and licensing follow the member Skill.**

Ne crée PAS de registre global de licences dans le root `SKILL.md`.

Pour chaque Skill tiers intégré ou adapté, son propre package doit permettre de retrouver au minimum :

```markdown
## Provenance

- Upstream: ...
- Source: ...
- License: ...
- Modified: yes/no
```

Ce format précis est encore expérimental ; utilise-le ici comme convention locale pour l’expérience.

Si le Skill a été modifié, indique brièvement la nature générale de l’adaptation.

Conserve également dans le dossier du Skill tout fichier `LICENSE`, copyright notice ou attribution que la licence upstream exige de redistribuer.

Exemple :

```text
skills/
└── writing/
    ├── SKILL.md
    └── LICENSE
```

Ne place pas ces informations dans le root Argo.

# 10. Architecture cible

La structure visée est approximativement :

```text
argo-prod-article/
├── SKILL.md
└── skills/
    ├── research/
    │   └── SKILL.md
    ├── brainstorming/
    │   └── SKILL.md
    ├── writing/
    │   ├── SKILL.md
    │   └── LICENSE            # si requis
    ├── editing/
    │   ├── SKILL.md
    │   └── LICENSE            # si requis
    ├── x-adaptation/
    │   └── SKILL.md
    ├── linkedin-adaptation/
    │   └── SKILL.md
    ├── substack-adaptation/
    │   └── SKILL.md
    └── zero-ai-slop/
        └── SKILL.md
```

Des `references/` peuvent être ajoutés à un Skill lorsque cela améliore réellement le progressive disclosure, notamment pour les règles de plateforme qui peuvent évoluer.

Ne crée pas de fichiers inutiles uniquement pour remplir une architecture.

# 11. Root Argo

Mets ensuite à jour le root `SKILL.md`.

Il doit déclarer chaque member avec uniquement son rôle dans cette composition et son Path.

Exemple conceptuel :

```markdown
## brainstorming

- **Role:** Explores and evaluates viable editorial angles before or during article development.
- **Path:** `skills/brainstorming/SKILL.md`
```

Le root ne doit pas copier les instructions internes des Skills.

# 12. Boundaries

Ne crée pas de workflow rigide.

Ne définis pas :

```text
brainstorming → research → writing → editing → platform → zero-ai-slop
```

comme séquence obligatoire.

Cette chaîne peut être pertinente dans certains cas, mais le runtime doit pouvoir choisir une autre composition.

Exemples légitimes :

```text
research + writing
```

```text
brainstorming + writing + linkedin-adaptation
```

```text
editing + zero-ai-slop
```

```text
substack-adaptation only
```

selon le contexte utilisateur.

# 13. Validation avant de terminer

Après création :

1. vérifie chaque `Path` du root ;
2. vérifie que chaque Skill possède son propre `SKILL.md` ;
3. vérifie que chaque Skill reste compréhensible hors de l’Argo ;
4. vérifie les licences des Skills tiers ;
5. vérifie qu’aucune licence/provenance tierce n’a été perdue ;
6. vérifie qu’aucune instruction interne de Skill n’a été inutilement copiée dans le root ;
7. vérifie qu’aucune séquence obligatoire n’a été introduite ;
8. vérifie que `editing` et `zero-ai-slop` restent distincts ;
9. vérifie que les trois Platform Skills ne se dupliquent pas inutilement.

À la fin, donne-moi :

* le final file tree ;
* la liste exacte des sources tierces utilisées ;
* leurs licences ;
* les modifications apportées aux Skills tiers ;
* le Skill choisi pour `zero-ai-slop` et pourquoi ;
* les éventuelles décisions ou ambiguïtés que tu as rencontrées.

Ne commit et ne push rien.
