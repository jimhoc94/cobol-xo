# S2E08 — *S0C7, mon ami*

> **Thème** : Un ABEND S0C7 expliqué et diagnostiqué par l'IA. Final S2.

## Métadonnées

- **Saison / Épisode** : S2E08 *(final S2)*
- **Message clé** : L'IA explique les ABEND, propose des pistes. Le diagnostic final reste **humain**.
- **Format** : 1 planche, 8 cases
- **Personnages** : Dimo 🦕, Gégé, Léa, Z.O.E. ✨, Marcel 🗄️ (caméo)

## Storyboard

### Case 1 — Intro Dimo
**Visuel** : Dimo face caméra, casque de pompier sur la tête.
**Dimo** : *"Salut ! Le grand classique : **S0C7**. Panique en prod. Au feu !"*

### Case 2 — L'incident
**Visuel** : Écran rouge avec : `ABEND S0C7 — DATA EXCEPTION — PROGRAM BATCH042 OFFSET +0F32`.
**Léa** : *"Gégé, ça veut dire quoi exactement ?"*

### Case 3 — Gégé explique (rapide)
**Visuel** : Gégé, mug *"S0C7 happens"*, café à la main.
**Gégé** : *"Donnée non numérique dans un champ qu'on traite comme numérique. Classique."*

### Case 4 — Léa demande à Z.O.E.
**Visuel** : Léa colle l'offset et le code.
**Léa** : *"Z.O.E., regarde l'offset +0F32 dans BATCH042."*

### Case 5 — Diagnostic IA
**Visuel** : Z.O.E. surligne une zone : `MOVE WS-CODE-CLIENT TO WS-NUM-CALC`. Halo.
**Z.O.E.** : *"Le champ `WS-CODE-CLIENT` est PIC X. Tu le copies vers PIC 9. **Si la valeur contient une lettre, boom**."*

### Case 6 — Hypothèse confirmée
**Visuel** : Léa ouvre le fichier d'entrée. Une ligne : `CODE: AB123`.
**Léa** : *"Bingo. Une lettre dans la donnée d'entrée."*

### Case 7 — Marcel valide
**Visuel** : Marcel en arrière-plan, LED qui clignotent.
**Marcel** : *"**Valider l'entrée. Toujours.**"*

### Case 8 — Outro Dimo (final S2)
**Visuel** : Dimo casque de pompier, l'équipe S2 derrière.
**Dimo** : *"Fin de la saison 2 ! Vous savez utiliser Z.O.E. **dans l'IDE**. Saison 3 : on l'emmène **dans la CI/CD** ! À bientôt !"*

## Encadré final

> 💡 **Dimo dit** : L'IA **accélère le diagnostic**. La validation des données reste **ta responsabilité**.

## Easter egg

Mug *"S0C7 happens"*. Sur le tableau : *"Règle de Marcel : valider l'entrée."*.
