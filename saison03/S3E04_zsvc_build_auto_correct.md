# S3E04 — *zsvc build qui s'auto-corrige*

> **Thème** : zServices CLI + IA : un build qui détecte et corrige une erreur simple.

## Métadonnées

- **Saison / Épisode** : S3E04
- **Message clé** : L'IA peut tenter une **auto-correction** sur erreurs **bénignes**, dans des **garde-fous stricts**.
- **Format** : 1 planche, 7 cases
- **Personnages** : Dimo 🦕, Kévin, Léa, Z.O.E. ✨

## Storyboard

### Case 1 — Intro Dimo
**Visuel** : Dimo face caméra, casque de mécano.
**Dimo** : *"Salut ! Un build qui se répare tout seul ? Démonstration avec **zsvc build**."*

### Case 2 — Le build échoue
**Visuel** : Terminal : `zsvc build --module BATCH055 → FAIL : missing copybook CPYDATE01`.
**Léa** : *"Tiens, copybook manquant."*

### Case 3 — Proposition d'auto-fix
**Visuel** : Z.O.E. apparaît dans le terminal.
**Z.O.E.** : *"`CPYDATE01` est dans `LEGACY.COPY`, pas dans le path. Je propose d'ajouter le chemin. **OK pour appliquer ?**"*

### Case 4 — Validation humaine
**Visuel** : Léa lit, valide. Kévin par-dessus son épaule, hoche la tête.
**Léa** : *"OK, applique."*

### Case 5 — Build vert
**Visuel** : Terminal : `Build successful — artefact published`.
**Kévin** : *"Et la modif est en PR séparée pour traçabilité."*

### Case 6 — Limite
**Visuel** : Dimo, doigt levé, sérieux.
**Dimo** : *"Auto-fix OK pour : chemins, includes, formats triviaux. **PAS** pour la logique métier !"*

### Case 7 — Outro Dimo
**Visuel** : Dimo, casque sur le côté, signe OK.
**Dimo** : *"L'IA répare le **trivial**. L'humain garde la **logique**."*

## Encadré final

> 💡 **Dimo dit** : Toute auto-correction IA doit générer une **PR traçable**. Jamais de modif silencieuse.

## Easter egg

Terminal en arrière-plan : log `[zsvc] auto-fix proposed by Z.O.E. — awaiting human approval`. Sticker Dimo sur la casquette.
