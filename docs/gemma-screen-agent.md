# Gemma Screen Agent pour Automate

Flow Automate de contrôle itératif du téléphone avec Gemma 4 E2B, Termux et `llama-server`.

## Principe

```text
Capture + texte UI + éléments numérotés
                ↓
       Gemma renvoie un action JSON
                ↓
 Automate valide l’état, l’action et la cible
                ↓
 Confirmation si nécessaire, puis Interact/Delay
                ↓
       Nouvelle capture et observation du résultat
                ↓
 Reprendre, demander une précision, réussir ou échouer
```

Le flow s’arrête lorsque le modèle déclare `done` ou `failed`, lorsque l’utilisateur annule, lorsqu’une erreur bloquante survient ou lorsque la limite de **12 étapes** est atteinte. Un échec d’`Interact` est enregistré comme observation et le modèle peut proposer une autre action jusqu’à cette limite.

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

Le modèle ne peut pas exécuter de shell, fournir des coordonnées libres, lancer une intention arbitraire ou cibler un champ marqué `android:password="true"`. Les cibles sont limitées aux **16 premiers éléments** clickable, scrollable ou editable de chaque capture. Leurs indices sont générés par Automate à partir de 1 puis revérifiés avant l’interaction.

Les cibles contenant notamment des termes comme `send`, `envoyer`, `buy`, `acheter`, `pay`, `payer`, `delete`, `supprimer`, `call`, `appeler`, `publish`, `publier` ou `password` demandent une confirmation. Ce filtre ne remplace pas la surveillance : ne lance pas l’agent sur un écran bancaire, un paiement, une conversation privée ou un écran de connexion.

## Format échangé avec le modèle

La requête utilise `response_format` avec un schéma JSON. Exemple de réponse :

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

## Notifications et dialogues

La notification de la fibre est mise à jour sans relancer de son à chaque transition :

1. capture de l’écran ;
2. analyse par Gemma ;
3. prochaine action et justification ;
4. demande de précision éventuelle ;
5. résultat final.

Les dialogues sont affichés avec `startActivity: true` : l’autorisation **Affichage par-dessus les autres applications** est donc indispensable. Le dialogue de résultat final apparaît quelle que soit l’application au premier plan.

## Installation

1. Dans Termux, autorise le stockage avec `termux-setup-storage`.
2. Arrête le serveur avec Ctrl+C, puis relance-le avec un contexte de **8192** et le dossier de capture :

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
4. Dans le bloc `init_api_key`, remplace `REMPLACER_PAR_TA_CLE_API` par ta clé locale.
5. Accorde à Automate les privilèges d’affichage superposé, d’accessibilité, de notification, de capture et d’écriture dans `DCIM/AutomateGemma`.
6. Démarre le flow, ouvre un écran non sensible et clique sur le bouton flottant. La capture a lieu avant la demande d’objectif.

**Ne partage pas le flow après y avoir inscrit ta clé API : elle y serait stockée en clair.**

## Limites et confidentialité

- `init_max_steps` limite la boucle à 12 étapes ; modifie ce bloc si nécessaire.
- Le texte UI est limité à 1 500 caractères, les éléments à 8 000 caractères et l’historique à 4 000 caractères pour tenir dans le contexte.
- La capture est enregistrée dans `/storage/emulated/0/DCIM/AutomateGemma/screen.png`, puis écrasée à l’étape suivante. Elle reste présente entre deux exécutions.
- Le texte UI exclut les vues marquées comme mot de passe, mais la capture peut contenir des informations sensibles.
- Le contenu de l’écran est présenté comme non fiable pour limiter les injections de prompt.
- Pour interrompre l’agent, arrête le flow depuis Automate. Ne laisse pas une boucle de contrôle sans surveillance sur un écran sensible.
- Le serveur reste sur `127.0.0.1` ; ne l’expose pas publiquement.

## Dépannage

- **Échec de décodage JSON** : vérifie que le serveur est récent et accepte `response_format` avec `json_schema`.
- **Indice cible invalide** : le modèle a choisi un élément absent de la liste ; relance et demande une action plus simple.
- **`Interact` renvoie NO** : l’élément a disparu ou n’est pas actionable ; le modèle reçoit l’échec et peut proposer une autre action.
- **Contexte insuffisant** : conserve `--ctx-size 8192`, réduis `init_max_steps` ou diminue les limites de texte dans le YAML.
- **Dialogue invisible** : vérifie le privilège d’affichage superposé d’Automate.
- **Erreur `file://screen.png`** : vérifie `termux-setup-storage` et `--media-path`.

## Validation effectuée

Le YAML a été validé puis compilé avec `automate-flo-yaml` : **93 blocs, zéro erreur et zéro avertissement**. Ce contrôle est statique ; les interactions réelles restent à tester prudemment sur ton Pixel, en commençant par une cible sans conséquence.
