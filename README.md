# automate-screen-chat

Flows Automate de screen use local avec Gemma 4 E2B, Termux et `llama-server`.

## Flows disponibles

### Gemma Screen Chat — lecture seule

- [Flow importable](flows/gemma-screen-chat.flo)
- [Source YAML](flows/gemma-screen-chat.yaml)
- [Guide](docs/gemma-screen-chat.md)

Capture l’écran, pose une question et affiche **toujours la réponse dans un dialogue**, quelle que soit l’application au premier plan. Ne clique sur aucun élément et ne modifie aucun réglage.

### Gemma Screen Agent — contrôle itératif

- [Flow importable](flows/gemma-screen-agent.flo)
- [Source YAML](flows/gemma-screen-agent.yaml)
- [Guide et limites de sécurité](docs/gemma-screen-agent.md)

Boucle capture → action JSON validée → `Interact`/`Delay` → nouvelle observation jusqu’à `done`, `failed`, une annulation ou la limite de 12 étapes. Notifications à chaque transition, dialogue pour les précisions et confirmations pour les saisies, appuis longs et cibles sensibles.

## Démarrage rapide

1. Autorise Termux avec `termux-setup-storage`.
2. Relance `llama-server` avec `--media-path "$HOME/storage/dcim/AutomateGemma"` et `--ctx-size 4096` pour le chat, ou `8192` pour l’agent.
3. Importe le `.flo` souhaité dans Automate.
4. Dans son bloc `init_api_key`, remplace `REMPLACER_PAR_TA_CLE_API` par ta clé locale.
5. Accorde à Automate les privilèges d’affichage superposé, d’accessibilité, de notification, de capture et d’écriture dans `DCIM/AutomateGemma`.
6. Démarre le flow depuis un écran non sensible et clique sur le bouton flottant.

**Ne partage pas un flow après y avoir inscrit ta clé API : elle y serait stockée en clair.** Pour l’agent, commence par une action sans conséquence et surveille la boucle : le filtrage des cibles sensibles ne remplace pas la supervision.
