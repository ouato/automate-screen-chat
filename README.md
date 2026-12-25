# automate-screen-chat

Flow Automate de screen use local avec Gemma 4 E2B, Termux et `llama-server`.

## Contenu

- [Flow Automate importable](flows/gemma-screen-chat.flo)
- [Source YAML du flow](flows/gemma-screen-chat.yaml)
- [Guide d’installation et de dépannage](docs/gemma-screen-chat.md)

## Démarrage rapide

1. Autorise Termux à lire les captures avec `termux-setup-storage`, puis relance `llama-server` avec `--media-path "$HOME/storage/dcim/AutomateGemma"`.
2. Importe `flows/gemma-screen-chat.flo` dans Automate.
3. Dans le bloc `init_api_key`, remplace `REMPLACER_PAR_TA_CLE_API` par ta clé locale.
4. Accorde à Automate les privilèges d’affichage superposé, d’accessibilité, de notification et d’écriture dans `DCIM/AutomateGemma`.
5. Démarre le flow et clique sur le bouton flottant depuis une application non sensible.

Le flow capture l’écran avant d’ouvrir le chat, puis affiche la réponse dans un dialogue ou une notification selon l’application au premier plan. Cette version est en lecture seule : elle ne modifie aucun réglage et ne clique sur aucun élément.

**Ne partage pas le flow après y avoir inscrit ta clé API : elle y serait stockée en clair.**
