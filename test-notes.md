# Notes de tests exploratoires - API Dolibarr /products

Environnement : Dolibarr 24.0.4 (Docker), API REST (Luracast Restler v3.1.0)
Date : 2026-12-14

## Résultats

| Cas | Requête | Code obtenu | Code attendu | Verdict |
|---|---|---|---|---|
| Liste vide | GET /products | 200 (`[]`) | 200 | OK |
| Création valide | POST /products | 200 | 200 | OK |
| Champ `label` manquant | POST /products | 400 | 400 | OK |
| `ref` en doublon | POST /products | 500 | 409 (ou 400) | DEFAUT |

## Défauts

### BUG-001 : POST /products renvoie 500 au lieu de 409 sur un doublon de `ref`
- Étapes : créer un produit `TEST-001`, puis renvoyer le même corps.
- Obtenu : 500, "Internal Server Error: Error creating product".
- Attendu : code 4xx (409 de préférence) avec un message clair.
- Gravité : moyenne.

### BUG-002 : le bloc `debug` expose des chemins de code sur les erreurs
- Constaté sur les erreurs 400 et 500 : le nom du fichier source et le numéro de ligne sont renvoyés.
- Attendu : aucune information interne dans les réponses d'erreur en production.
- Gravité : moyenne (fuite d'information).

## Observations de sécurité (en-têtes de réponse)

- access-control-allow-origin: * : à discuter selon le contexte d'usage.
- x-powered-by: Luracast Restler v3.1.0 : révèle la technologie et sa version.