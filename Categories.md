# Catégories de questions

Les questions du jeu sont classées par **levier de prompt engineering** : une catégorie
est une compétence à acquérir, et le sujet du monde réel n'en est que la variante.

Un levier se rejoue. Les questions 2 et 27 peuvent porter sur la même compétence et sur
deux documents différents — l'une sur un mail, l'autre sur du code. Un joueur qui a
compris « l'ancrage » se sert donc de cette compréhension toute la partie, sur des
matières qu'il ne reverra plus. C'est ce qui fait la progression : une compétence se
renforce en se réappliquant, pas en se rejouant à l'identique.

Chaque catégorie est présentée avec un exemple rédigé et expliqué, pour qu'on voie le
mécanisme à l'œuvre sur un cas réel.

Le didacticiel n'utilise que les catégories 1, 2, 3, 4 et 7, celles qui suffisent à
un premier passage. Les autres n'apparaissent qu'en jeu.

## 1. Contexte manquant

Ce que le modèle **ne peut pas deviner** et qu'il choisit à votre place si vous ne le
dites pas : le public, le niveau, l'usage, ce qu'on a déjà tenté, ce qu'on a le droit
d'utiliser.

Une demande d'une ligne n'est pas courte, elle est muette : elle nomme un sujet et
laisse tout le reste implicite. Le modèle ne pose pas de question de clarification, il
suppose — et il suppose juste en moyenne.

*Exemple.* « Résume ce mail » produit quatre lignes dans le registre d'un échange entre
collègues, mentions nom et pièce jointe comprises, sans que rien n'ait été raté. Le même
mail destiné à un dossier externe demande trois informations de plus — le
destinataire, le degré de formalism attendu, ce qui doit disparaître — et aucune des
trois ne se déduit du texte.

## 2. Rôle et point de vue

Un rôle ne dit pas quel ton employer, il dit **depuis quel poste on parle**. Le modèle
ne change pas de vocabulaire, il change de sélection : ce qui entre dans le point de
vue est jugé pertinent, le reste passe pour du bruit.

*Exemple.* Le même paragraphe de compte rendu rendu par un chef de projet et par un
journaliste garde les mêmes mots et pas la même moitié. Le chef de projet retient les
échéances et les risques ; le journaliste retient le quantifiable et écarte le
procédural. Changer de rôle, c'est donc changer de tri dans la même phrase.

## 3. Objectif, contrainte, format

Un objectif dit où l'on veut arriver ; une contrainte dit ce que la réponse a le droit
de faire. Ils ne se jugent pas de la même manière : l'objectif sur l'effet obtenu chez
le lecteur, la contrainte sans lire.

C'est la catégorie qui rend le résultat **mesurable**. Trois puces, une par ligne, se
vérifient en comptant ; un style « clair » ne se vérifie pas.

*Exemple.* « Explique la photosynthèse » rend un texte que deux élèves ne liront pas de
la même façon. « Explique la photosynthèse pour un élève de collège, en trois étapes
numérotées, sans développement » rend une réponse dont on peut juger la forme sans la
lire : on compte les étapes. C'est le seul critère qui survive à une notation croisée
entre joueurs qui n'ont ni le même niveau ni le même vocabulaire.

## 4. L'exemple (few-shot)

La forme la plus économique de précision : il dit ce que tu veux sans avoir à écrire la
règle générale qui le décrit. Son coût est connu — un exemple mal choisi sera imité à
l'identique, jusqu'à ses défauts — donc il se place **après** la consigne, jamais à sa
place.

*Exemple.* « Fais-moi un graphique comme celui de la figure 3 » n'est pas un prompt :
la figure 3 n'est pas dans la conversation, le modèle ne l'a jamais vue, il invente une
silhouette plausible. L'image donnée plus les axes nommés, l'unité et le format
demandé transmettent exactement la même information par un canal que le texte ne peut
pas emprunter.

## 5. Ancrage et non-invention

Ce que le modèle doit **s'interdire** : sortir une information absente de la source
fournie. Un modèle complète un silence, il ne le signale pas.

*Exemple.* « Corrige ce code » sur un extrait qui emploie une bibliothèque inconnue
produit une correction qui compile et qui appelle une fonction inexistante dans la
version installée. « Corrige ce code en n'utilisant que les fonctions déjà importées
dans le fichier, et signale toute API dont tu n'es pas sûr qu'elle existe » transforme
une erreur silencieuse en une liste de points à vérifier.

## 6. Vérification et contradiction

Faire **détecter** l'erreur au lieu de la subir. La question devient : qu'est-ce qui,
dans la sortie, est vérifiable, et comment le demander ?

C'est la catégorie qui confronte le modèle à son propre résultat, et elle a une
conséquence de jeu particulière : un modèle qui se trompe avec assurance enseigne la
mauvaise leçon : le joueur qui a douté à raison se fait tort tort, et le joueur qui a
accepté sans vérifier se sent illusions.

*Exemple.* Compter les « r » de *strawberry*. La réponse est fausse, et fausse d'un
seul chiffre : c'est le cas typique où une personne vérifie et où un modèle qui se
trompe donne raison à celui qui ne vérifie pas. Demander « compte, puis recompte par
une autre méthode et signale un désaccord » rend l'erreur visible même quand le
résultat est juste.

## 7. Post-prompt

Le deuxième tour. La réponse obtenue est une **entrée**, pas un verdict : on relit, on
nomme ce qui manque, on l'ajoute. C'est le seul moment où l'on voit l'écart entre ce que
le prompt voulait et ce que le modèle a compris.

*Exemple.* Le graphique est juste mais la palette est illisible. « Refais-le avec des
couleurs pastel contrastées, et assure-toi que les deux courbes restent distinguables
en niveaux de gris » corrige un point sans reprendre ce qui marchait. Réécrire le prompt
initial en plus long, lui, repart de zéro et perd le travail correct.

## 8. Décomposition et méta-prompt

Demander au modèle de **planifier**, ou d'évaluer à votre place : découper une tâche
complexe, produire un quiz sur un document, jouer le professeur.

Le levier change de nature : le modèle cesse d'être l'outil qui produit et devient celui
qui structure. C'est la catégorie la plus exigeante, parce qu'un mauvais découpage
produit une réponse inutilisable, et que l'élève ne voit pas que le découpage était le
problème.

*Exemple.* « Fais un quiz sur ce cours » choisit huit questions sur le chapitre 1,
parce que c'est le plus long. « Résume chaque partie séparément, puis génère un QCM de
cinq questions par partie avec le corrigé » change ce qui est couvert : la matière
courte, mal représentée par un tirage direct, y entre enfin.

## Ce que le jeu doit faire apparaître

Une question par catégorie fait sept fois sur huit la même chose : le joueur reconnaît
une catégorie déjà rencontrée et applique ce qu'il en a retenu. C'est le mécanisme de
rappel, et il est voulu. Ce qui n'est pas acceptable, c'est **la même question** deux
fois : deux énoncés proches sur la même catégorie.

Cinq questions par catégorie donnent quarante questions, soit cinq sessions complètes
sans répétition.

## Points ouverts

- **« Honnêteté de la réponse »** — demander au modèle de signaler son doute plutôt que
  de combler le vide est un cas particulier de la catégorie 5, mais assez distinct pour
  mériter sa place. Si elle sort, la catégorie 5 passe à quatre questions et le total
  reste à quarante.
- **Le tirage** — `quiz.py` tire aujourd'hui un échantillon de huit questions dans la
  banque. Passé quarante, ce code tirerait huit questions sur quarante au hasard, et
  trente-deux resteraient invisibles pour toute une partie. Un raccourcissement du
  didacticiel ou une banque par round restent à trancher avant d'écrire les questions.