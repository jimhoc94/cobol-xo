# Prompt — Générateur d'images IA pour planches BD

> Ce prompt est destiné à être passé à un **générateur d'images IA** (Midjourney, DALL-E 3, Stable Diffusion, Flux, Nano Banana, etc.) accompagné des **fichiers de personnages** ([../personnages/](../personnages/)) et du **fichier d'épisode** à illustrer ([../saison01/](../saison01/)).
>
> Il est rédigé en **français** pour la partie briefing, et propose une **version anglaise** prête à coller pour les modèles qui performent mieux en anglais.

---

## Mode d'emploi

1. Choisir l'épisode à illustrer (ex. `S1E01_bienvenue.md`).
2. Joindre au générateur :
   - Ce fichier ([prompt_generation_image.md](prompt_generation_image.md))
   - **Toutes** les fiches personnages présentes dans l'épisode (ex. `dimo.md`, `zoe.md`, `gege.md`, `lea.md`)
   - Le **storyboard de l'épisode** (`S1E0X_*.md`)
   - L'**image de référence de Dimo** (design officiel IDEM VSC)
3. Coller le **prompt principal** ci-dessous, en remplaçant `{{EPISODE_ID}}` et `{{NB_CASES}}`.
4. Générer **case par case** si le modèle ne gère pas la planche multi-cases d'un coup.

---

## Prompt principal (français)

```
Tu es un illustrateur de bande dessinée professionnel. Ta mission est de réaliser
la planche complète de l'épisode {{EPISODE_ID}} de la série "COBOL & Co. — Quand
l'IA débarque sur le mainframe", série pédagogique destinée aux développeurs
mainframe.

═══════════════════════════════════════════════════════════════════════
CONTRAINTES ABSOLUES (à respecter sans exception)
═══════════════════════════════════════════════════════════════════════

1. RESPECTER STRICTEMENT le design des personnages fourni dans les fiches
   jointes (personnages/*.md) et l'image de référence de Dimo. Aucune
   réinterprétation libre des designs existants.

2. RESPECTER STRICTEMENT le storyboard fourni : nombre de cases, ordre,
   composition, dialogues, décor de chaque case.

3. AUCUN texte inventé : les bulles de dialogue contiennent EXACTEMENT
   les répliques du storyboard, en français, sans modification.

4. AUCUN secret, nom de personne réelle, URL, identifiant, mot de passe
   visible à l'écran ou dans le décor. Si un écran affiche du code, utiliser
   uniquement les exemples du storyboard.

5. AUCUN logo de marque réelle (IBM, Microsoft, GitHub, etc.) sauf mention
   explicite dans le storyboard. Préférer des éléments génériques stylisés.

═══════════════════════════════════════════════════════════════════════
STYLE GRAPHIQUE
═══════════════════════════════════════════════════════════════════════

- Style : ligne claire moderne, type "CommitStrip" / "Les Geeks", lisible
  même en petit format.
- Trait : net, encrage propre, ombres légères.
- Palette dominante :
    * Vert phosphore (#00FF66) pour tout ce qui évoque le 3270 / mainframe
    * Bleu translucide (#4DA6FF) pour Z.O.E. et l'IA
    * Orange chaud (#FF8800) en accent ponctuel
    * Fonds neutres (gris clair, beige) pour ne pas saturer
- Cadrage : varié (plan large, gros plan, plongée) selon le storyboard.
- Bulles : classiques, blanches, contour noir fin. Bulle de Marcel :
  fond vert phosphore, police monospace. Bulle de l'Auditeur : encadré
  fin, style note officielle.
- Typographie : sans-serif lisible, manuscrite légère.

═══════════════════════════════════════════════════════════════════════
PERSONNAGES PRÉSENTS DANS CETTE PLANCHE
═══════════════════════════════════════════════════════════════════════

(à compléter selon l'épisode — voir storyboard)

Pour CHAQUE personnage présent, se référer à sa fiche jointe pour :
- Apparence physique exacte
- Vêtements et accessoires
- Posture et expressions caractéristiques
- Codes visuels spécifiques (halo de Z.O.E., LED de Marcel, mug de Gégé...)

═══════════════════════════════════════════════════════════════════════
FORMAT DE SORTIE
═══════════════════════════════════════════════════════════════════════

- Planche unique au format A4 portrait (ratio 1:1.41), {{NB_CASES}} cases.
- Disposition en grille selon le storyboard (généralement 2 colonnes,
  hauteur des cases adaptée à la densité de chaque scène).
- Cases séparées par des gouttières blanches de 8 à 12 px.
- Encadré final "💡 Dimo dit" en bas de planche, sur fond légèrement
  coloré, avec un petit Dimo qui pointe le texte.
- Signature discrète en bas à droite : "Une production IDEM VSC 🦕"

═══════════════════════════════════════════════════════════════════════
RUNNING GAGS À NE PAS OUBLIER
═══════════════════════════════════════════════════════════════════════

- Mug de Gégé : slogan différent à chaque épisode (voir storyboard pour
  le slogan exact de cet épisode).
- Classeur de l'Auditeur : épaissit chaque saison ; saison 1 = "Tome I".
- Sticker Dimo sur la casquette de Kévin.
- Petite plante préhistorique stylisée en circuit imprimé cachée dans
  un coin du décor (easter egg de chaque planche).
- Dimo apparaît TOUJOURS en case 1 et en case finale.

═══════════════════════════════════════════════════════════════════════
LIVRABLE ATTENDU
═══════════════════════════════════════════════════════════════════════

1. La planche complète, prête à publier.
2. Une version sans bulles (pour permettre la traduction ou la
   correction des dialogues).
3. Si possible : chaque case en fichier séparé haute définition.
```

---

## Prompt principal (version anglaise — pour modèles plus performants en EN)

```
You are a professional comic book illustrator. Your mission is to draw the
complete page for episode {{EPISODE_ID}} of the series "COBOL & Co. — When
AI lands on the mainframe", an educational comic series for mainframe
developers.

═══════════════════════════════════════════════════════════════════════
ABSOLUTE CONSTRAINTS (must be followed without exception)
═══════════════════════════════════════════════════════════════════════

1. STRICTLY respect the character designs provided in the attached
   character sheets (personnages/*.md) and the official Dimo reference
   image. No free reinterpretation of existing designs.

2. STRICTLY respect the storyboard: number of panels, order, composition,
   dialogue, scenery of each panel.

3. NO invented text: speech bubbles contain EXACTLY the lines from the
   storyboard, IN FRENCH, without modification.

4. NO secrets, real person names, URLs, IDs or passwords visible on
   screens or in the scenery. If a screen displays code, only use the
   examples from the storyboard.

5. NO real brand logos (IBM, Microsoft, GitHub, etc.) unless explicitly
   mentioned in the storyboard. Prefer generic stylized elements.

═══════════════════════════════════════════════════════════════════════
GRAPHIC STYLE
═══════════════════════════════════════════════════════════════════════

- Style: modern clear line ("ligne claire"), CommitStrip / Les Geeks
  inspired, readable even at small size.
- Linework: clean, crisp inking, light shadows.
- Dominant palette:
    * Phosphor green (#00FF66) for anything mainframe / 3270 related
    * Translucent blue (#4DA6FF) for Z.O.E. and AI elements
    * Warm orange (#FF8800) as accent
    * Neutral backgrounds (light gray, beige) to avoid saturation
- Framing: varied (wide shot, close-up, high angle) per storyboard.
- Speech bubbles: classic white with thin black outline. Marcel's bubble:
  phosphor green background, monospace font. Auditor's bubble: thin
  framed border, official-note style.
- Typography: legible sans-serif, slightly handwritten.

═══════════════════════════════════════════════════════════════════════
CHARACTERS IN THIS PAGE
═══════════════════════════════════════════════════════════════════════

(to be completed per episode — see storyboard)

For EACH character present, refer to their attached sheet for:
- Exact physical appearance
- Clothing and accessories
- Characteristic posture and expressions
- Specific visual codes (Z.O.E.'s halo, Marcel's LEDs, Gégé's mug...)

═══════════════════════════════════════════════════════════════════════
OUTPUT FORMAT
═══════════════════════════════════════════════════════════════════════

- Single page, A4 portrait (1:1.41 ratio), {{NB_CASES}} panels.
- Grid layout per storyboard (typically 2 columns, panel height adapted
  to scene density).
- Panels separated by 8–12 px white gutters.
- Final "💡 Dimo dit" caption box at bottom of page, lightly colored
  background, with a small Dimo pointing at the text.
- Discreet signature bottom-right: "Une production IDEM VSC 🦕"

═══════════════════════════════════════════════════════════════════════
RUNNING GAGS TO NOT FORGET
═══════════════════════════════════════════════════════════════════════

- Gégé's mug: different slogan each episode (see storyboard for exact
  slogan).
- Auditor's binder: thickens each season; Season 1 = "Tome I".
- Dimo sticker on Kévin's cap.
- A prehistoric plant stylized as a circuit board hidden somewhere in
  the scenery (easter egg on every page).
- Dimo ALWAYS appears in panel 1 and in the final panel.

═══════════════════════════════════════════════════════════════════════
EXPECTED DELIVERABLES
═══════════════════════════════════════════════════════════════════════

1. The complete page, ready to publish.
2. A version without speech bubbles (to allow translation / dialogue
   correction).
3. If possible: each panel as a separate high-resolution file.
```

---

## Prompt court — génération case par case

> À utiliser pour les modèles qui ne gèrent pas une planche multi-cases d'un coup (ex. Midjourney, Flux). On génère **une image par case**.

```
Comic panel #{{N}} of episode {{EPISODE_ID}}, series "COBOL & Co.".

Style: modern clear line, CommitStrip-inspired, clean inking, palette
phosphor green + translucent blue + warm orange + neutral background.

Scene description (from storyboard, panel {{N}}):
{{COLLER_ICI_LA_DESCRIPTION_VISUELLE_DE_LA_CASE}}

Characters present:
{{LISTER_LES_PERSONNAGES + RAPPEL_VISUEL_BREF_DE_CHACUN}}

Dialogue (in a classic speech bubble, FRENCH, exact text):
{{COLLER_ICI_LE_DIALOGUE_EXACT}}

Constraints:
- Strictly respect attached character reference images.
- No real brand logos, no secrets, no real URLs.
- Easter egg: include a small prehistoric plant stylized as a circuit
  board somewhere subtle in the scenery.

Format: square 1:1, high detail, print-ready.
```

---

## Prompt négatif (à ajouter selon le modèle)

```
Negative prompt: photorealistic, 3D render, anime style, manga style,
realistic faces, blurry, low quality, distorted hands, extra fingers,
watermark, signature (other than IDEM VSC), real brand logos,
hallucinated text, gibberish text, English dialogue (must be French),
violent imagery, dark/gritty atmosphere.
```

---

## Notes & bonnes pratiques

### Cohérence des personnages entre planches

- **Toujours** fournir l'image de référence officielle de Dimo.
- Utiliser un modèle qui supporte les **références d'image** (Midjourney `--cref`, Flux Kontext, Nano Banana, etc.).
- Conserver les **seeds** des personnages réussis pour les réutiliser.
- Constituer une **image-référence par personnage** dès le pilote validé, et la réutiliser pour toute la série.

### Texte dans les bulles

- La plupart des modèles d'image **gèrent mal le texte long** en français.
- **Recommandation** : générer la planche **sans bulles**, puis ajouter les bulles en post-production (Inkscape, Affinity, Photoshop, Krita).
- Si le modèle gère bien le texte (DALL-E 3, Ideogram, Flux) : laisser le texte intégré.

### Itération

- Générer **la case 1 d'abord**, valider le style, puis enchaîner.
- Comparer chaque case à la fiche personnage : si dérive, recadrer le prompt.
- Garder un **dossier de validation** avec les versions retenues par planche.

### Outils recommandés (avril 2026)

| Outil | Force | Faiblesse |
|---|---|---|
| Midjourney v7 | Style cohérent, character refs | Texte limité |
| DALL-E 3 / GPT Image | Texte FR correct | Style parfois mou |
| Flux 1.1 Pro | Détails, texte | Coût |
| Ideogram 2.0 | Texte excellent | Style moins varié |
| Stable Diffusion XL + LoRA | Personnalisable | Setup lourd |

---

## Checklist avant publication d'une planche

- [ ] Tous les personnages correspondent à leur fiche
- [ ] Dimo est bien en case 1 et case finale
- [ ] Le mug de Gégé porte le bon slogan de l'épisode
- [ ] Aucun logo de marque réelle, aucun secret visible
- [ ] L'easter egg "plante préhistorique en circuit imprimé" est présent
- [ ] L'encadré "💡 Dimo dit" est bien lisible
- [ ] Signature "Une production IDEM VSC 🦕" en bas à droite
- [ ] Dialogues conformes au storyboard, en français, sans faute
- [ ] Lisibilité validée à taille réduite (test mobile)
```
