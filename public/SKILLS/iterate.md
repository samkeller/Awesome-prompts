---
name: iterate
description: Une itération complète sur un projet - comprendre le code, proposer des évolutions ou des fixs, spécifier, valider avec l'utilisateur, développer, puis faire relire le diff avant un seul commit local.
argument-hint: "[sujet, fichier ou ticket - vide pour une revue ouverte]"
disable-model-invocation: true
---

# /iterate

Sujet demandé : $ARGUMENTS

Une session = un périmètre validé = un diff relu par l'utilisateur = un commit local.

## Règles

- Trois arrêts obligatoires : **choix du périmètre** (étape 3), **validation de la spec** (étape 4) et **relecture avant commit** (étape 7). Valider la spec n'autorise pas le commit.
- Aucun fichier du projet n'est modifié avant l'accord explicite de l'étape 4. Une question ou une remarque n'est pas un accord.
- Les conventions du projet (CLAUDE.md, README, code existant) priment sur les bonnes pratiques génériques.
- La spec reste dans la conversation. Ne crée pas de fichier de spec ou de plan dans le repo, sauf si le projet le fait déjà ou si l'utilisateur le demande ou l'évolution actuelle justifie d'initier ou modifier de la doc.
- Adapte la profondeur à l'enjeu : un petit fix se spécifie en quelques lignes.

## 1. Comprendre (lecture seule)

- Regarde `git status`. S'il y a des modifications en cours, signale-les à l'étape 2 et ne les touche pas.
- Lis CLAUDE.md, README, la configuration du projet et l'historique git récent.
- Avec un sujet : suis le code concerné de bout en bout, appelants et tests compris.
- Sans sujet : pars des points d'entrée et des fichiers qui changent le plus dans l'historique.
- Repère comment le projet se lance, se teste et se vérifie.

Vérifie chaque problème dans le code avant de le présenter. Si une exécution sans effet de bord peut le confirmer, fais-la.

## 2. Restituer

- **Compréhension** : ce que fait le projet ou la zone étudiée, en quelques phrases, pour que l'utilisateur puisse corriger.
- **Findings** : chacun avec `fichier:ligne`, la conséquence concrète, et s'il est vérifié ou supposé.
- **Propositions** : fixs et évolutions, fonctionnels ou techniques, classés par intérêt, avec l'effort (S/M/L) et le risque. Tu dois absolument inclure ta capacité personnelle à tester le dev une fois qu'il sera réalisé, cela permettra à l'utilisateur de savoir la part de test qu'il devra fournir.

Quelques propositions solides valent mieux qu'une longue liste. S'il n'y a rien d'important à changer, dis-le. Si l'utilisateur est arrivé avec une demande précise, concentre-toi dessus et ne mentionne le reste que brièvement.

## 3. Choisir le périmètre - ARRÊT

Recommande un périmètre qui tient dans un seul commit cohérent, et dis pourquoi. Si le choix est trop large, propose un découpage (par exemple mattpocock/wayfinder) et garde la suite pour d'autres sessions.

Demande ce qui entre dans cette itération, puis attends.

## 4. Spécifier - ARRÊT

Si un point change la solution et que le code n'y répond pas, pose la question d'abord. Commence par la plus structurante.

Présente ensuite :

- **Comportement attendu** : avant / après, cas limites, erreurs.
- **Solution technique** : approche, fichiers touchés, réutilisation de l'existant. Ne présente des alternatives que s'il y a un vrai arbitrage, avec ta recommandation.
- **Hors périmètre** : ce qui n'est volontairement pas fait.
- **Vérification** : comment on saura que ça marche. ce que tu peux tester toi, ce que l'utilisateur doit confirmer si nécessaire.

Discute et ajuste jusqu'à un accord explicite. Si la spec change sur le fond, représente la partie modifiée avant de continuer.

## 5. Développer

- Sur la branche par défaut, crée d'abord une branche nommée selon les conventions du repo. Sinon, reste sur la branche courante.
- Implémente ce qui est validé, rien de plus. Note les autres problèmes rencontrés pour le bilan.
- Ajoute ou adapte les tests si le projet en a. N'introduis pas de framework de test sans accord.
- Si la réalité contredit la spec, arrête-toi, explique et propose un ajustement.

## 6. Vérifier

- Lance les tests, le lint et le build existants, puis exerce réellement le comportement modifié quand c'est possible.
- Relis le diff complet : périmètre respecté, pas de code de debug, de secret ni de reformatage parasite.
- Si le changement est risqué ou touche plusieurs fichiers, fais relire le diff par un sous-agent neuf. Donne-lui la spec validée et le diff, pas tes conclusions. Vérifie ses remarques avant de les appliquer.
- Corrige les vrais problèmes, puis relance les vérifications concernées.

Si une vérification échoue et que tu ne peux pas la corriger dans le périmètre, ne commite pas : montre l'erreur et demande.

## 7. Faire relire - ARRÊT

Ne commite pas. Laisse les modifications dans l'arbre de travail et présente un bilan court :

- la branche et les fichiers modifiés ;
- ce qui change, et les écarts éventuels avec la spec ;
- ce qui a été vérifié, et ce qui ne l'a pas été ;
- les points à regarder en priorité à la relecture ;
- le message de commit proposé, dans le style du repo ;
- les propositions restantes pour une prochaine itération.

Demande à l'utilisateur de relire, puis attends. S'il demande des corrections, fais-les, revérifie et représente ce qui a changé. L'utilisateur peut te demander de commit ou le faire lui, cela dépend.
