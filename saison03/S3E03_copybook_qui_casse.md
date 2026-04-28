# S3E03 — *Le copybook qui casse tout*

> **Thème** : L'IA détecte un risque de régression sur un copybook partagé.

## Métadonnées

- **Saison / Épisode** : S3E03
- **Message clé** : L'IA peut **alerter** sur l'impact d'un changement transverse.
- **Format** : 1 planche, 7 cases
- **Personnages** : Dimo 🦕, Léa, Gégé, Kévin, Z.O.E. ✨

## Storyboard

### Case 1 — Intro Dimo
**Visuel** : Dimo face caméra, gros nœud de câbles à côté.
**Dimo** : *"Salut ! Toucher un copybook partagé, c'est tirer un fil dans une pelote. Z.O.E. l'a vu venir."*

### Case 2 — Le changement
**Visuel** : Léa modifie `CPYCLI01` : ajoute un champ `EMAIL` PIC X(50).
**Léa** : *"J'ajoute un champ EMAIL au client. Petit changement."*

### Case 3 — Z.O.E. alerte
**Visuel** : Notification rouge dans la PR : *"Ce copybook est utilisé par **47 programmes**. 12 d'entre eux écrivent en **dataset à largeur fixe**."*
**Z.O.E.** : *"Léa, attention…"*

### Case 4 — Gégé déchiffre
**Visuel** : Gégé arrive, mug *"COPY REPLACING ftw"*. Lit l'alerte.
**Gégé** : *"Si tu rallonges la structure, tous les fichiers à largeur fixe vont déborder."*

### Case 5 — Stratégie
**Visuel** : Léa, Gégé, Kévin autour de l'écran.
**Kévin** : *"On crée `CPYCLI02` avec EMAIL. Les programmes migrent un à un."*
**Léa** : *"Bien vu."*

### Case 6 — Pipeline impact
**Visuel** : Le pipeline lance la matrice : 47 builds. **47 verts** (avec ancienne structure préservée).
**Léa** : *"On a évité la catastrophe."*

### Case 7 — Outro Dimo
**Visuel** : Dimo, pelote de câbles maintenant démêlée.
**Dimo** : *"L'IA ne fait pas le choix à ta place. Elle te **montre les conséquences**."*

## Encadré final

> 💡 **Dimo dit** : Avant un changement transverse, demande à l'IA : *"qui utilise ça ?"*. Tu vas être surpris.

## Easter egg

Mug de Gégé *"COPY REPLACING ftw"*. Schéma au tableau : nœud de câbles colorés étiquetés.
