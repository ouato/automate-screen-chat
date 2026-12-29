# Screen Agent pour Automate

Flow Automate de contrôle itératif du téléphone avec `llama-server`, l’API Mistral ou un endpoint Chat Completions personnalisé. Le fichier reste nommé `gemma-screen-agent` pour conserver la compatibilité avec les liens existants.

## Principe

```text
Capture + texte UI + éléments numérotés
                ↓
       Le modèle renvoie un action JSON
                ↓
 Automate valide l’état, l’action et la cible
                ↓
 Confirmation si nécessaire, puis Interact/Delay
                ↓
       Nouvelle capture et observation du résultat
                ↓
 Reprendre, demander une précision, réussir ou échouer
```

Le flow s’arrête lorsque le modèle déclare `done` ou `failed`, lorsque l’utilisateur annule, lorsqu’une erreur bloquante survient ou lorsque la limite de **12 actions** est atteinte. Un échec d’`Interact`, un indice hors liste ou une cible devenue illisible est enregistré comme observation, puis le modèle peut proposer une autre action jusqu’à cette limite. Après chaque action ou reprise, un délai de **2 secondes** laisse l’interface se redessiner avant la nouvelle capture.

## Actions autorisées

| Action JSON | Exécution Automate | Confirmation |
|---|---|---|
| `click` | `Interact` — Click sur l’élément numéroté | Si la cible semble sensible |
| `long_click` | `Interact` — Long click | Toujours |
| `scroll_forward` | `Interact` — Scroll forward | Selon la cible |
| `scroll_backward` | `Interact` — Scroll backward | Selon la cible |
| `set_text` | `Interact` — Set text avec `argX` | Toujours |
| `back` | `Interact` — action globale Back | Non |
| `home` | `Interact` — action globale Home | Non |
| `wait` | `Delay`, de 0 à 5 secondes | Non |
| `done` | Notification et dialogue de succès | Non |
| `failed` | Notification et dialogue d’échec | Non |
| `need_input` | Notification puis `Dialog input` | Réponse utilisateur requise |

Pour ouvrir une application, le modèle doit cliquer sur son icône visible, au besoin après avoir ouvert son dossier. L’action `home` est réservée aux cas où le retour à l’écran d’accueil est indispensable.

Le modèle ne peut pas exécuter de shell, fournir des coordonnées libres, lancer une intention arbitraire ou cibler un champ marqué `android:password="true"`. Les cibles sont limitées aux **16 premiers éléments** clickable, scrollable ou editable de chaque capture. Leurs indices sont générés par Automate à partir de 1 puis revérifiés avant l’interaction.

Les cibles contenant notamment des termes comme `send`, `envoyer`, `buy`, `acheter`, `pay`, `payer`, `delete`, `supprimer`, `call`, `appeler`, `publish`, `publier` ou `password` demandent une confirmation. Ce filtre ne remplace pas la surveillance : ne lance pas l’agent sur un écran bancaire, un paiement, une conversation privée ou un écran de connexion.

## Format échangé avec le modèle

Exemple de réponse :

```json
{
  "state": "continue",
  "action": "click",
  "target": 3,
  "text": "",
  "seconds": 0,
  "message": "J’ouvre le panneau Wi-Fi."
}
```

États possibles : `continue`, `done`, `failed`, `need_input`. Pour les trois derniers, `action` doit valoir `none` et `target` doit valoir `0`.

- **Local :** le schéma `response_format` historique est conservé, avec `chat_template_kwargs.enable_thinking = false`.
- **Mistral / Personnalisé :** le flow utilise `response_format.type = json_schema`, `strict = true` et `additionalProperties = false`, sans options propres à llama.cpp. Le endpoint personnalisé doit donc accepter ce format pour l’agent.

Voir la documentation Mistral sur les [sorties structurées personnalisées](https://docs.mistral.ai/inference/conversations/structured-output/custom).

## Sources et configuration

| Source | Réglages par défaut | Image |
|---|---|---|
| **Local** | `http://127.0.0.1:8080/v1/chat/completions`, modèle vide, timeout 240 s | `file://screen.png` |
| **Mistral** | `https://api.mistral.ai/v1/chat/completions`, `ministral-3b-latest`, timeout 120 s | PNG en Base64 |
| **Personnalisé** | URL et modèle à saisir, timeout 120 s | PNG en Base64 |

Au démarrage, choisis la source ou **Configurer une source** pour modifier URL, modèle et clé API. Après l’enregistrement, la source configurée est activée automatiquement ; si elle est incomplète, son éditeur rouvre directement au lieu de revenir au menu. **Annuler** pendant une saisie revient au menu principal. La clé est saisie en mode mot de passe ; un champ vide conserve la clé existante. **Réinitialiser** efface toute la configuration du flow.

La configuration est conservée dans une variable atomique Automate, propre à ce flow. Elle survit aux relances mais est effacée si le flow est modifié ou réimporté. Ce stockage persistant n’est pas un coffre-fort chiffré : utilise une clé dédiée, verrouille l’appareil et réinitialise le flow lorsque la clé n’est plus nécessaire. Le `.flo` publié ne contient aucune clé personnelle.

`ministral-3b-latest` est le défaut rapide et accepte texte, image et sorties structurées. Si la qualité de contrôle est insuffisante, essaie un modèle vision plus capable dans la configuration. Voir les [modèles Mistral](https://docs.mistral.ai/models) et la [documentation Vision](https://docs.mistral.ai/inference/conversations/vision).

## Notifications et dialogues

La notification de la fibre est mise à jour sans relancer de son à chaque transition :

1. capture de l’écran ;
2. analyse par la source active ;
3. prochaine action et justification ;
4. demande de précision éventuelle ;
5. résultat final.

Les dialogues utilisent `startActivity: true` : l’autorisation **Affichage par-dessus les autres applications** est indispensable. Le dialogue de résultat final apparaît quelle que soit l’application au premier plan.

## Installation avec llama-server

1. Dans Termux, autorise le stockage avec `termux-setup-storage`.
2. Lance le serveur avec un contexte de **8192** et le dossier de capture :

```bash
llama-server \
  --model ~/models/gemma-4-e2b/gemma-4-E2B_q4_0-it.gguf \
  --mmproj ~/models/gemma-4-e2b/gemma-4-E2B-it-mmproj.gguf \
  --ctx-size 8192 \
  --host 127.0.0.1 \
  --port 8080 \
  --api-key-file ~/.llama-api-key \
  --media-path "$HOME/storage/dcim/AutomateGemma"
```

3. Importe `gemma-screen-agent.flo` dans Automate.
4. Configure **Local** avec la clé de `~/.llama-api-key` si nécessaire.
5. Accorde l’affichage superposé, l’accessibilité, les notifications, la capture et l’écriture dans `DCIM/AutomateGemma`.
6. Démarre le flow, ouvre un écran non sensible et clique sur le bouton flottant. La capture a lieu avant la demande d’objectif.

## Test avec l’API Mistral

1. Choisis **Configurer une source → Mistral**, vérifie l’URL et le modèle, puis saisis ta clé API.
2. Après l’enregistrement, **Mistral** est activé automatiquement ; lance l’agent sur une action simple sans conséquence.
3. Surveille chaque notification et confirme uniquement les actions compris et sûres.

À chaque étape, la capture PNG est convertie en data URI Base64. Le Body JSON et les grandes variables temporaires sont vidés après la requête. Mistral accepte les PNG jusqu’à **20 Mo par image**.

**La capture, le texte UI, les éléments numérotés, l’objectif et l’historique sont envoyés à Mistral à chaque étape.** Cela peut exposer des données privées et générer des coûts API. N’utilise pas l’agent distant sur des écrans sensibles.

## Limites et confidentialité

- `init_max_steps` limite la boucle à **12 actions**, reprises sur cible invalide comprises ; un délai de 2 s suit chaque action.
- Le texte UI est limité à 1 500 caractères, les éléments à 8 000 caractères et l’historique à 4 000 caractères.
- La capture est enregistrée dans `/storage/emulated/0/DCIM/AutomateGemma/screen.png`, puis écrasée à l’étape suivante. Elle reste présente entre deux exécutions.
- Le texte UI exclut les vues marquées comme mot de passe, mais la capture peut contenir des informations sensibles.
- Le contenu de l’écran est présenté comme non fiable pour limiter les injections de prompt.
- Pour interrompre l’agent, arrête le flow depuis Automate. Ne laisse pas une boucle de contrôle sans surveillance.
- Le serveur Local reste sur `127.0.0.1` ; ne l’expose pas publiquement.

## Dépannage

- **HTTP 401** : clé API absente ou invalide pour la source active.
- **HTTP 400** : modèle non compatible vision ou `json_schema` strict refusé par le provider.
- **HTTP 429** : quota ou limite de débit API atteint.
- **Timeout** : 120 s pour Mistral/Personnalisé et 240 s pour Local ; vérifie le réseau et les logs du provider.
- **Échec de décodage JSON** : vérifie la réponse brute et la compatibilité du provider avec le schéma demandé.
- **Cible ignorée / élément illisible** : l’écran a changé ou l’indice est absent ; l’agent attend 2 s, enregistre l’observation et recapture. Si cela se répète, relance avec une action plus simple ou un modèle plus capable.
- **`Interact` renvoie NO** : l’élément a disparu ou n’est pas actionable ; le modèle reçoit l’échec et peut proposer une autre action.
- **Erreur `file://screen.png` en Local** : vérifie `termux-setup-storage` et `--media-path`.
- **Configuration effacée** : comportement attendu après modification ou réimportation du flow.
- **Dialogue invisible** : vérifie le privilège d’affichage superposé d’Automate.

## Validation effectuée

Le YAML a été validé puis compilé avec `automate-flo-yaml` : **140 blocs, zéro erreur et zéro avertissement**. Une décompilation suivie d’une recompilation produit un fichier binaire identique. Ce contrôle est statique ; les interactions réelles et les providers restent à tester prudemment sur ton Pixel, en commençant par une cible sans conséquence.
