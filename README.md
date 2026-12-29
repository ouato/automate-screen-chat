# automate-screen-chat

Flows Automate de screen use avec un modèle local via Termux/`llama-server`, l’API Mistral ou un endpoint Chat Completions personnalisé.

Les noms de fichiers historiques `gemma-screen-*` sont conservés pour ne pas casser les liens existants.

## Flows disponibles

### Screen Chat — lecture seule

- [Flow importable](flows/gemma-screen-chat.flo)
- [Source YAML](flows/gemma-screen-chat.yaml)
- [Guide](docs/gemma-screen-chat.md)

Capture l’écran, pose une question et affiche **toujours la réponse dans un dialogue**, quelle que soit l’application au premier plan. Ne clique sur aucun élément et ne modifie aucun réglage.

### Screen Agent — contrôle itératif

- [Flow importable](flows/gemma-screen-agent.flo)
- [Source YAML](flows/gemma-screen-agent.yaml)
- [Guide et limites de sécurité](docs/gemma-screen-agent.md)

Boucle capture → action JSON validée → `Interact`/`Delay` → nouvelle observation jusqu’à `done`, `failed`, une annulation ou la limite de 12 actions. Notifications à chaque transition, dialogue pour les précisions et confirmations pour les saisies, appuis longs et cibles sensibles. Après chaque action, un délai de 2 s précède la capture ; une cible invalide ou un écran changé est journalisé puis recapturé sans arrêter immédiatement l’agent.

### Récupération guidée des flows

- [Flow de récupération importable](flows/screen-flow-updater.flo)
- [Source YAML](flows/screen-flow-updater.yaml)
- [Guide et limites](docs/screen-flow-updater.md)

Après une installation initiale manuelle, ce flow parallèle télécharge la dernière version de **Screen Agent** ou **Screen Chat** et ouvre directement son import dans Automate. Tu choisis le flow, vérifies le commit et la taille, puis confirmes : plus de téléchargement ni de sélection de fichier manuels. L’import ajoute un **nouveau flow** et sa configuration devra être refaite ; l’ancien n’est pas supprimé automatiquement.

## Configuration des modèles

Au démarrage, chaque flow propose **Local**, **Mistral**, **Personnalisé**, **Configurer une source** et **Réinitialiser**.

| Source | URL par défaut | Modèle par défaut | Image envoyée |
|---|---|---|---|
| Local | `http://127.0.0.1:8080/v1/chat/completions` | Vide : modèle chargé par `llama-server` | `file://screen.png` |
| Mistral | `https://api.mistral.ai/v1/chat/completions` | `ministral-3b-latest` | PNG encodé en Base64 |
| Personnalisé | À renseigner | À renseigner | PNG encodé en Base64 |

Dans **Configurer une source**, l’URL et le modèle sont modifiables. La clé API est saisie en mode mot de passe ; laisser le champ vide conserve la clé existante. **Réinitialiser** efface toute la configuration du flow, clés comprises.

Après l’enregistrement, la source configurée est **activée automatiquement** : le flow démarre si elle est complète, sinon son éditeur rouvre directement. **Annuler** pendant une saisie revient au menu principal.

La configuration utilise une variable atomique Automate : elle survit aux arrêts et relances, mais **elle est effacée si le flow est modifié ou réimporté**. Chaque flow possède sa propre configuration.

> **Sécurité :** la clé n’est pas écrite en dur dans le `.flo` publié, mais elle est conservée dans les données persistantes du flow Automate. Ce stockage de variables atomiques présente un risque de sécurité et ne doit pas être considéré comme un coffre-fort. Utilise une clé dédiée et restreinte, verrouille ton téléphone et réinitialise le flow lorsque la clé n’est plus nécessaire.

## Démarrage rapide avec Mistral

1. Importe le `.flo` souhaité dans Automate et accorde les privilèges demandés, notamment l’affichage superposé, l’accessibilité, les notifications, la capture et le stockage.
2. Démarre le flow, choisis **Configurer une source → Mistral**, vérifie l’URL et le modèle, puis saisis ta clé API Mistral. La source est activée automatiquement après l’enregistrement.
3. Ouvre un écran non sensible et clique sur le bouton flottant.

**En mode Mistral ou Personnalisé, la capture, le texte UI et les demandes sont envoyés au service distant.** Pour l’agent, cela inclut aussi l’objectif et l’historique des actions à chaque étape. L’API Mistral est facturée selon ton compte.

Pour le mode local, suis les guides du chat ou de l’agent : Termux doit autoriser le stockage et `llama-server` doit utiliser `--media-path "$HOME/storage/dcim/AutomateGemma"` sur `127.0.0.1`.

Pour l’agent, commence par une action sans conséquence et surveille la boucle : le filtrage des cibles sensibles ne remplace pas la supervision.
