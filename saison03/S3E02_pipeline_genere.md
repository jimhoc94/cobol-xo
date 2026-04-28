# S3E02 — *Le pipeline généré*

> **Thème** : Génération d'un workflow GitHub Actions pour mainframe.

## Métadonnées

- **Saison / Épisode** : S3E02
- **Message clé** : L'IA génère du YAML rapidement. **Toujours** revoir les **secrets**, **permissions**, **triggers**.
- **Format** : 1 planche, 7 cases
- **Personnages** : Dimo 🦕, Kévin, Z.O.E. ✨, l'Auditeur 🕶️ (caméo)

## Storyboard

### Case 1 — Intro Dimo
**Visuel** : Dimo face caméra, fichier `.yml` géant à côté.
**Dimo** : *"Salut ! Aujourd'hui : un pipeline **zCI** pour compiler du COBOL, écrit par Z.O.E."*

### Case 2 — La demande
**Visuel** : Kévin, casquette, devant son écran.
**Kévin** : *"Z.O.E., un workflow GitHub Actions : déclencheur push, build via `zsvc build`, artefact publié."*

### Case 3 — Génération
**Visuel** : Pluie de YAML bien indenté.
**Z.O.E.** : *"Avec cache des dépendances et matrix sur deux environnements."*

### Case 4 — Kévin scrute
**Visuel** : Kévin scrolle, pointe une ligne.
**Kévin** : *"Wow, propre. Mais… `permissions: write-all` ? Non."*

### Case 5 — Caméo Auditeur
**Visuel** : L'Auditeur apparaît, classeur "Tome I" sous le bras.
**L'Auditeur** : *"Principe du moindre privilège. **`contents: read`** suffit ici."*

### Case 6 — Correction
**Visuel** : Kévin corrige, le pipeline tourne. Vert.
**Kévin** : *"5 minutes au lieu de 1h. Mais sans Z.O.E. **et** sans toi, j'aurais oublié les permissions."*

### Case 7 — Outro Dimo
**Visuel** : Dimo, fichier YAML maintenant rangé, signe vert.
**Dimo** : *"Génération IA = **brouillon**. Revue sécurité = **obligatoire**."*

## Encadré final

> 💡 **Dimo dit** : Sur un pipeline généré, **vérifie d'abord** : permissions, secrets, triggers, environnements.

## Easter egg

Classeur de l'Auditeur a un onglet *"Pipelines — règles d'or"*. Sticker Dimo sur la casquette de Kévin.
