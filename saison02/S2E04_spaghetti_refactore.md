# S2E04 — *Le spaghetti refactoré*

> **Thème** : Refactoring d'un paragraphe COBOL spaghetti par l'IA.

## Métadonnées

- **Saison / Épisode** : S2E04
- **Message clé** : L'IA propose des refactos lisibles. **Mais** : tester avant/après. Le sens métier prime sur l'esthétique.
- **Format** : 1 planche, 7 cases
- **Personnages** : Dimo 🦕, Gégé, Léa, Z.O.E. ✨

## Storyboard

### Case 1 — Intro Dimo
**Visuel** : Dimo face caméra, plat de spaghettis fumant à côté.
**Dimo** : *"Salut ! Aujourd'hui : du COBOL **spaghetti**. Et un coup de fourchette IA."*

### Case 2 — Le code horrible
**Visuel** : Écran VS Code, paragraphe COBOL avec 12 GO TO et 4 niveaux d'IF imbriqués. Léa horrifiée.
**Léa** : *"Gégé… c'est qui qui a écrit ça ?"*

### Case 3 — Gégé rit jaune
**Visuel** : Gégé regarde les commentaires. Mug *"Git blame is cheating"*.
**Gégé** : *"…C'était moi. En 2003. J'étais jeune."*

### Case 4 — Z.O.E. propose
**Visuel** : Z.O.E. présente une version refactorée à côté. Plus lisible, sans GO TO.
**Z.O.E.** : *"J'ai isolé 3 paragraphes : VALIDATE-INPUT, COMPUTE-RATE, WRITE-OUTPUT."*

### Case 5 — Vérification
**Visuel** : Gégé compare les deux versions, doigt qui pointe.
**Gégé** : *"Attends. Cette branche-là, elle gère le cas du compte clos. Elle est où chez toi ?"*
**Z.O.E.** *(halo qui pâlit)* : *"…dans VALIDATE-INPUT, ligne 12. Mais à vérifier."*

### Case 6 — Tests
**Visuel** : Léa lance les tests unitaires. Tous verts.
**Léa** : *"Les 23 tests passent. Avant ET après."*

### Case 7 — Outro Dimo
**Visuel** : Dimo, fourchette levée, plat de spaghettis vide.
**Dimo** : *"Refactor IA + **tests** + **œil expert** = code lisible **et** sûr."*

## Encadré final

> 💡 **Dimo dit** : Refactorer sans tests, c'est marcher sur un fil sans filet. **Tests d'abord**, refacto ensuite.

## Easter egg

Mug *"Git blame is cheating"*. Sur l'écran : un commentaire `* TODO: refactorer en 2003` (rebaptisé `* TODO: refactorer un jour`).
