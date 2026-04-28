# S2E07 — *Cherche l'aiguille*

> **Thème** : Recherche sémantique dans un gros corpus COBOL.

## Métadonnées

- **Saison / Épisode** : S2E07
- **Message clé** : L'IA trouve par **le sens**, pas seulement par le mot. Gain de temps massif sur le legacy.
- **Format** : 1 planche, 6 cases
- **Personnages** : Dimo 🦕, Léa, Z.O.E. ✨

## Storyboard

### Case 1 — Intro Dimo
**Visuel** : Dimo face caméra, loupe à la main, devant une montagne de fichiers.
**Dimo** : *"Salut ! 2 millions de lignes de COBOL. Léa cherche un calcul de TVA. Bonne chance !"*

### Case 2 — La recherche classique
**Visuel** : Léa lance un grep `TVA`. **0 résultats**.
**Léa** : *"Évidemment. Personne n'a écrit 'TVA' tel quel."*

### Case 3 — Recherche sémantique
**Visuel** : Léa demande à Z.O.E. *"Trouve les programmes qui calculent une taxe sur la valeur ajoutée."*
**Z.O.E.** : *"3 candidats : `CALC-TX01`, `RATE-COMP`, `FACT-PRC`."*

### Case 4 — Vérification
**Visuel** : Léa ouvre les 3, identifie le bon. Surligne la formule.
**Léa** : *"`RATE-COMP`. La variable s'appelle `WS-RATE-VAL`. Évidemment."*

### Case 5 — Mention de la source
**Visuel** : Z.O.E. affiche les **chemins exacts** et **numéros de ligne**.
**Z.O.E.** : *"Sources : `RATE-COMP.cbl` lignes 234-267. Toujours vérifier !"*

### Case 6 — Outro Dimo
**Visuel** : Dimo, loupe rangée, montagne de fichiers réduite à un seul.
**Dimo** : *"Recherche sémantique = trouver **le sens**, pas **les mots**. Bénédiction sur le legacy !"*

## Encadré final

> 💡 **Dimo dit** : Demande à l'IA de **citer fichier + lignes**. Pas de citation = pas confiance.

## Easter egg

Sur le mur : poster *"WS- = Working Storage. Encore."*.
