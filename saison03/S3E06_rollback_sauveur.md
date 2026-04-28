# S3E06 — *Le rollback sauveur*

> **Thème** : Un déploiement échoue, l'IA propose un rollback. Final S3.

## Métadonnées

- **Saison / Épisode** : S3E06 *(final S3)*
- **Message clé** : L'IA peut **proposer** un rollback, l'humain **décide**. Le plan B doit être **prêt avant** le déploiement.
- **Format** : 1 planche, 8 cases
- **Personnages** : Dimo 🦕, Kévin, Brigitte, Léa, Z.O.E. ✨, Marcel 🗄️

## Storyboard

### Case 1 — Intro Dimo
**Visuel** : Dimo face caméra, parachute sur le dos.
**Dimo** : *"Salut ! Aujourd'hui : un déploiement qui se passe **mal**. Et un sauvetage."*

### Case 2 — Le déploiement
**Visuel** : Pipeline en cours, jolie barre verte… qui devient **rouge**.
**Kévin** : *"Aïe. Erreurs en QA. Pas en sandbox."*

### Case 3 — Brigitte arrive
**Visuel** : Brigitte, post-its qui volent, calme mais pressée.
**Brigitte** : *"On a le sponsor en démo dans 1h. Options ?"*

### Case 4 — Z.O.E. analyse
**Visuel** : Z.O.E., halo concentré, propose 3 options sur un panneau.
**Z.O.E.** : *"Option A : rollback v2.4.1 (sûr, 5 min). B : hotfix (30 min, risqué). C : skip la démo."*

### Case 5 — Décision humaine
**Visuel** : Kévin, Brigitte, Léa autour de l'écran. Brigitte tranche.
**Brigitte** : *"Option A. On démo la v2.4.1. On reporte la nouvelle feature."*

### Case 6 — Rollback exécuté
**Visuel** : Pipeline `zsvc rollback --version 2.4.1`. Vert. Marcel en arrière-plan, LED stables.
**Marcel** : *"**Stable.**"*

### Case 7 — Post-mortem
**Visuel** : Léa note dans un fichier `POSTMORTEM.md` : *"Cause probable, manque de test sur le cas X, à corriger en sprint+1."*
**Léa** : *"Z.O.E., tu m'aides à rédiger ?"*
**Z.O.E.** : *"Avec plaisir. Les faits, pas les coupables."*

### Case 8 — Outro Dimo (final S3)
**Visuel** : Dimo, parachute rangé, l'équipe S3 derrière.
**Dimo** : *"Fin de la saison 3 ! On industrialise **avec** un filet. Saison 4 : **éthique et pièges**. À bientôt !"*

## Encadré final

> 💡 **Dimo dit** : Le rollback se prépare **avant** le déploiement. L'IA propose, **toi tu décides**.

## Easter egg

Sur le tableau : *"Règle de Marcel : toujours un plan B."*. Sticker Dimo sur la casquette de Kévin.
