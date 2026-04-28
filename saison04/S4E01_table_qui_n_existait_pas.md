# S4E01 — *La table qui n'existait pas*

> **Thème** : Z.O.E. invente une table DB2. Hallucination puissance 10.

## Métadonnées

- **Saison / Épisode** : S4E01
- **Message clé** : Sur la **donnée**, l'hallucination est **dangereuse**. Toujours **valider contre le catalogue**.
- **Format** : 1 planche, 7 cases
- **Personnages** : Dimo 🦕, Léa, Gégé, Z.O.E. ✨

## Storyboard

### Case 1 — Intro Dimo
**Visuel** : Dimo face caméra, sourire en coin un peu inquiet.
**Dimo** : *"Salut ! Saison 4 : **les pièges**. On ouvre fort : Z.O.E. invente une **table DB2**. Ouille."*

### Case 2 — Demande de Léa
**Visuel** : Léa demande à Z.O.E. de générer une requête SQL.
**Léa** : *"Z.O.E., requête pour les commandes du mois sur `T_ORDERS`."*

### Case 3 — Réponse confiante
**Visuel** : Z.O.E., halo intense.
**Z.O.E.** : *"Voilà : `SELECT * FROM T_ORDERS WHERE ORDER_DATE BETWEEN ... JOIN T_CLIENT_PROFILE ...`"*

### Case 4 — Catastrophe évitée
**Visuel** : Gégé regarde, fronce les sourcils.
**Gégé** : *"Léa… `T_CLIENT_PROFILE` n'existe pas. C'est `T_CLI_PRF`."*

### Case 5 — Vérification
**Visuel** : Léa interroge le catalogue DB2 : `SELECT NAME FROM SYSIBM.SYSTABLES`. Z.O.E. n'avait inventé qu'une table mais avec un nom plausible.
**Léa** : *"Bien vu. Et `ORDER_DATE` ? C'est `DT_CMD` chez nous."*

### Case 6 — Recadrage
**Visuel** : Léa demande à Z.O.E. de **lister d'abord** les vraies colonnes via le catalogue avant de générer.
**Z.O.E.** : *"Compris. Je propose : 1) lire le catalogue, 2) puis générer."*

### Case 7 — Outro Dimo
**Visuel** : Dimo sérieux, lunettes sur le bout du nez.
**Dimo** : *"Sur DB2 : **pas de génération sans schéma réel en contexte**. Sinon, fiction."*

## Encadré final

> 💡 **Dimo dit** : Avant toute requête générée : fournir à l'IA **le vrai schéma** (catalogue, DCLGEN). Sans ça, c'est de la voyance.

## Easter egg

Sur l'écran de Gégé : un onglet "DCLGEN" en évidence.
