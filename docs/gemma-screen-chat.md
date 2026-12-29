# Screen Chat pour Automate

Flow Automate de questions sur capture d’écran, utilisable avec `llama-server`, l’API Mistral ou un endpoint Chat Completions personnalisé. Le fichier reste nommé `gemma-screen-chat` pour conserver la compatibilité avec les liens existants.

## Comportement

1. Au démarrage, le flow charge sa configuration persistante et demande la source de modèle.
2. Un court avertissement rappelle où la capture sera envoyée, puis un bouton flottant apparaît.
3. Un clic sur ce bouton capture immédiatement l’application sous-jacente, avant l’ouverture de toute fenêtre de chat.
4. Le flow extrait les textes et content descriptions en excluant les vues marquées `android:password="true"`, puis demande une question.
5. La capture, le texte UI, la question et un historique limité à 8 000 caractères sont envoyés à la source active.
6. La réponse s’ouvre toujours dans un dialogue, quelle que soit l’application au premier plan. Les notifications servent à la progression et aux erreurs.
7. Le menu final permet de refaire une capture, copier la réponse, effacer l’historique ou quitter.

L’historique de conversation reste en mémoire dans la fibre en cours et repart de zéro si le flow est arrêté puis redémarré. Cette version est volontairement **en lecture seule**.

## Sources de modèle

| Source | Réglages par défaut | Format de capture |
|---|---|---|
| **Local** | `http://127.0.0.1:8080/v1/chat/completions`, modèle vide, timeout 240 s | `file://screen.png`, lu par `llama-server` |
| **Mistral** | `https://api.mistral.ai/v1/chat/completions`, `ministral-3b-latest`, timeout 120 s | Data URI `data:image/png;base64,…` |
| **Personnalisé** | URL et modèle à saisir, timeout 120 s | Data URI Base64 |

Le modèle Local peut rester vide pour utiliser celui chargé par `llama-server`. Mistral exige une clé API ; les clés Local et Personnalisé sont facultatives et n’ajoutent l’en-tête `Authorization: Bearer …` que si elles sont renseignées.

Le modèle Mistral par défaut accepte les images et les sorties structurées. Tu peux le remplacer par un autre modèle **compatible vision** dans la configuration. Voir la [documentation Vision de Mistral](https://docs.mistral.ai/inference/conversations/vision) et la [liste des modèles](https://docs.mistral.ai/models).

## Configuration et persistance

Au démarrage :

- choisis directement **Local**, **Mistral** ou **Personnalisé** ;
- choisis **Configurer une source** pour modifier l’URL, le modèle et la clé API ;
- après l’enregistrement, la source configurée est activée automatiquement ; si elle est incomplète, son éditeur rouvre directement au lieu de revenir au menu ;
- laisse la clé vide lors d’une édition pour conserver la clé existante ;
- choisis **Annuler** pendant une saisie pour revenir au menu principal, ou **Réinitialiser** pour effacer les URL, modèles et clés enregistrés.

La saisie de la clé utilise le clavier en mode mot de passe et n’est jamais réaffichée. La configuration est stockée dans une **variable atomique Automate**, séparément pour chaque flow :

- elle survit aux arrêts et relances ;
- elle est effacée lorsque le flow est modifié ou réimporté ;
- elle n’est pas partagée entre Screen Chat et Screen Agent ;
- elle ne doit pas être considérée comme un stockage de secret chiffré. Utilise une clé dédiée, verrouille l’appareil et réinitialise le flow après usage si nécessaire.

Le `.flo` publié contient uniquement les valeurs par défaut vides, aucune clé personnelle.

## Installation avec llama-server

Dans Termux :

```bash
termux-setup-storage
```

Puis lance le serveur sur la boucle locale avec le dossier de capture :

```bash
llama-server \
  --model ~/models/gemma-4-e2b/gemma-4-E2B_q4_0-it.gguf \
  --mmproj ~/models/gemma-4-e2b/gemma-4-E2B-it-mmproj.gguf \
  --ctx-size 4096 \
  --host 127.0.0.1 \
  --port 8080 \
  --api-key-file ~/.llama-api-key \
  --media-path "$HOME/storage/dcim/AutomateGemma"
```

Dans Automate, importe `gemma-screen-chat.flo`, puis configure **Local** avec la clé contenue dans `~/.llama-api-key` si le serveur en exige une. Accorde l’affichage superposé, l’accessibilité, les notifications, la capture et l’écriture dans `DCIM/AutomateGemma`.

Le flow est généré au format 115, correspondant à Automate 1.54. Une adaptation peut être nécessaire avec une autre version.

## Test avec l’API Mistral

1. Importe le flow et démarre-le.
2. Choisis **Configurer une source → Mistral**.
3. Conserve `https://api.mistral.ai/v1/chat/completions` et `ministral-3b-latest`, ou saisis un autre modèle compatible vision.
4. Saisis ta clé API : **Mistral** est activé automatiquement et le flow démarre.
5. Lance une capture sur un écran non sensible.

La capture PNG est lue en `ISO-8859-1`, convertie en hexadécimal puis en Base64 sans retours à la ligne. Les variables contenant le binaire, le Body JSON et la data URI sont vidées après usage. Mistral accepte les PNG jusqu’à **20 Mo par image** ; voir ses [limits connues](https://docs.mistral.ai/resources/known-limitations#vision).

## Confidentialité et limites

- La capture est enregistrée dans `/storage/emulated/0/DCIM/AutomateGemma/screen.png`, un stockage partagé. Elle est écrasée à la capture suivante mais reste présente entre deux utilisations.
- **Local :** la capture est lue par ton serveur sur `127.0.0.1`. N’utilise pas `0.0.0.0` et n’expose pas ce serveur publiquement.
- **Mistral / Personnalisé :** la capture et le texte UI quittent le téléphone et sont envoyés au provider configuré. Ne les utilise pas sur un écran de connexion, une conversation privée ou un écran bancaire.
- L’exclusion des champs de mot de passe ne concerne que le texte UI : la capture peut malgré tout contenir des informations sensibles.
- Le contenu de l’écran est présenté au modèle comme une donnée non fiable afin de limiter les injections de prompt.
- Android peut demander une confirmation système avant une capture ; le flow ne cherche pas à la contourner.

## Dépannage

- **HTTP 401** : vérifie la clé et l’URL de la source active.
- **HTTP 400 avec Mistral** : vérifie que le modèle accepte les images et que l’URL est bien `/v1/chat/completions`.
- **HTTP 429** : quota ou limite de débit du compte API atteint.
- **Timeout** : 120 s pour Mistral/Personnalisé et 240 s pour Local ; vérifie le réseau, le serveur et les logs du provider.
- **Erreur `file://screen.png` en Local** : vérifie `termux-setup-storage` et `--media-path`.
- **Configuration revenue aux valeurs par défaut** : c’est le comportement attendu après modification ou réimportation du flow, qui efface les variables atomiques.
- **Texte UI vide** : certaines applications n’exposent pas leurs textes ; la capture image reste envoyée.

## Validation effectuée

Le YAML a été validé puis compilé avec `automate-flo-yaml` : **77 blocs, zéro erreur et zéro avertissement**. Une décompilation suivie d’une recompilation produit un fichier binaire identique. Ce contrôle est statique ; le fonctionnement reste à tester sur ton Pixel avec ta version d’Automate et tes providers.
