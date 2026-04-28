# BD — *COBOL & Co.* avec Dimo

Série de bandes dessinées courtes pour expliquer l'**IA générative** aux **développeurs mainframe**, hostée par **Dimo**, la mascotte d'**IDEM VSC**.

## Concept

- **Format** : 1 planche / épisode, 6 à 8 cases.
- **Hôte** : Dimo 🦕 (enthousiaste, bienveillant, pédagogue).
- **Cadence cible** : 1 épisode toutes les 2 semaines.
- **Diffusion** : zPortal, Teams, écrans cafèteria, LinkedIn (à valider).

## Casting

| Perso | Rôle | Notes |
|---|---|---|
| **Dimo** 🦕 | Mascotte-hôte, esprit d'IDEM VSC | Apparaît en intro/outro, porte la morale |
| **Z.O.E.** ✨ | IA générative (hologramme) | Puissante mais faillible, à superviser |
| **Gégé** | Dev COBOL senior | Sceptique bienveillant, mug "I ❤ JCL" |
| **Léa** | Dev junior | Curieuse, traduit moderne ↔ legacy |
| **Marcel** 🗄️ | Le mainframe anthropomorphisé | Sage, lent, parle peu |
| **Kévin** | DevOps zCI | Casquette, café froid |
| **Brigitte** | PO | Post-its partout |
| **L'Auditeur** 🕶️ | Sécurité / conformité | Garde-fou |

## Règles d'écriture

1. Dimo **n'hallucine jamais**. Z.O.E. peut.
2. Toujours une **morale concrète** dans l'encadré final ("💡 Dimo dit…").
3. Humour bienveillant, **jamais** moqueur envers les anciens.
4. Pas de secrets, pas de noms de prod réels, pas d'URL inventée.
5. Une planche = une idée.

## Structure d'un épisode

```
Case 1   : Dimo introduit le thème (face caméra).
Cases 2-N: Scène avec les personnages.
Case N   : Dimo conclut + clin d'œil au lecteur.
Encadré  : 💡 Dimo dit : <morale en 1 ligne>
```

## Plan Saison 1 — *"C'est quoi cette IA ?"*

| # | Titre | Thème | Personnages |
|---|---|---|---|
| S1E01 | Bienvenue dans IDEM VSC | Présentation de Z.O.E. | Dimo, Gégé, Léa, Z.O.E. |
| S1E02 | Le stagiaire qui a tout lu | Qu'est-ce qu'un LLM ? | Dimo, Léa, Z.O.E. |
| S1E03 | Le bureau encombré | Tokens & fenêtre de contexte | Dimo, Gégé, Z.O.E. |
| S1E04 | Le copybook fantôme | Hallucination | Dimo, Léa, Gégé, Z.O.E., Marcel |
| S1E05 | On ne parle pas au JES2 comme à une IA | L'art du prompt | Dimo, Gégé, Z.O.E. |
| S1E06 | Le prompt qui fuit | Souveraineté & secrets | Dimo, Brigitte, l'Auditeur, Z.O.E. |

## Saisons suivantes (vue d'ensemble)

- **S2** — *"L'IA dans mon IDE"* : Copilot, génération JCL, refactor, tests, doc auto, ABEND.
- **S3** — *"L'IA dans la chaîne CI/CD"* : zCI, review PR, pipelines, zAudit, rollback.
- **S4** — *"Pièges, éthique & bonnes pratiques"* : biais, IP, secrets, "remplacement".
- **S5** *(bonus)* — *"Le futur"* : agents, fine-tuning corpus interne.

## Charte graphique (à compléter)

- **Style** : ligne claire, type *CommitStrip*.
- **Palette** : vert phosphore 3270 + bleu IA + accent orange.
- **Dimo** : design existant IDEM VSC, badge sur le poitrail, queue qui s'agite quand content.
- **Z.O.E.** : hologramme bleuté, parfois pixellisé quand elle hallucine.
- **Marcel** : armoire mainframe avec un visage discret (LED clignotantes = yeux).
- **Running gag** : le mug de Gégé change de slogan à chaque épisode.

## Production

1. Valider le pilote `S1E01_bienvenue.md`.
2. Écrire les 5 épisodes restants S1 (storyboards texte).
3. Illustrer le pilote → boucle de feedback (3 devs mainframe + 1 sceptique + 1 fan IA).
4. Itérer puis lancer la cadence bimensuelle.

## Arborescence

```
BD/
├── README.md                       (ce fichier)
├── personnages/
│   └── dimo.md                     (fiche Dimo)
└── saison01/
    ├── S1E01_bienvenue.md          (pilote)
    ├── S1E02_stagiaire_qui_a_tout_lu.md
    ├── S1E03_bureau_encombre.md
    ├── S1E04_copybook_fantome.md
    ├── S1E05_prompt_vs_jes2.md
    └── S1E06_prompt_qui_fuit.md
```
