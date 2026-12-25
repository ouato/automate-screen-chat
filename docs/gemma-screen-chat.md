# Gemma Screen Chat pour Automate

Flow Automate de screen use local avec Gemma 4 E2B, Termux et `llama-server`.

## Comportement

1. Au démarrage, le flow affiche une courte consigne puis un bouton flottant.
2. Un clic sur ce bouton capture immédiatement l’application sous-jacente, avant l’ouverture de toute fenêtre de chat.
3. Le flow extrait aussi les textes et content descriptions de l’interface, en excluant les vues marquées `android:password="true"`, puis demande une question.
4. La capture, le texte UI, la question et un historique limité à 8 000 caractères sont envoyés à `http://127.0.0.1:8080`.
5. Si Automate est au premier plan et que l’écran est interactif, la réponse s’ouvre dans un dialogue. Sinon, une notification est publiée ; un tap ouvre la réponse complète et un dismiss réaffiche le bouton flottant.
6. Le menu final permet de refaire une capture, copier la réponse, effacer l’historique ou quitter.

L’historique est conservé en mémoire dans la fibre en cours et repart de zéro si le flow est arrêté puis redémarré.

Cette version est volontairement **en lecture seule** : elle ne clique sur aucun élément et ne modifie aucun réglage.

## 1. Autoriser Termux à lire les captures

Arrête le serveur avec Ctrl+C, puis dans Termux :

```bash
termux-setup-storage
```

Accepte l’autorisation de stockage, puis relance le serveur en ajoutant `--media-path` :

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

Le flow envoie l’image sous la forme `file://screen.png`, relative à ce dossier.

## 2. Importer et configurer le flow

1. Importe `gemma-screen-chat.flo` dans Automate.
2. Ouvre le bloc `init_api_key` et remplace `REMPLACER_PAR_TA_CLE_API` par la clé contenue dans `~/.llama-api-key`.
3. Dans les privilèges Automate, autorise :
   - l’affichage par-dessus les autres applications, pour le bouton flottant et les dialogues ;
   - l’accessibilité, pour `Inspect layout` ;
   - les notifications ;
   - l’écriture dans le dossier partagé `DCIM/AutomateGemma`.
4. Démarre le flow, ouvre une application non sensible, puis clique sur le bouton flottant.

Le flow est généré au format 115, correspondant à Automate 1.54. Si ta version d’Automate est différente, une adaptation peut être nécessaire.

**Après avoir inscrit ta clé dans le flow, ne partage plus son export : elle y serait stockée en clair.**

## Confidentialité et limites

- La capture est enregistrée dans `/storage/emulated/0/DCIM/AutomateGemma/screen.png`, un stockage partagé accessible à Termux. Elle est écrasée à la capture suivante, mais reste présente entre deux utilisations.
- Le texte UI exclut les vues marquées comme mot de passe, mais **la capture peut malgré tout contenir des informations sensibles**. Ne lance pas le flow sur un écran de connexion, une conversation privée ou un écran bancaire.
- Android peut demander une confirmation système avant une capture ; le flow ne cherche pas à la contourner.
- Le contenu de l’écran est présenté au modèle comme une donnée non fiable afin de limiter les injections de prompt.
- L’URL reste en `127.0.0.1` : ne remplace pas cette adresse par `0.0.0.0` et n’expose pas le serveur publiquement.

## Dépannage

- **HTTP 401** : vérifie le bloc `init_api_key` et le fichier `~/.llama-api-key`.
- **Erreur de lecture de `file://screen.png`** : vérifie l’autorisation de stockage Termux et l’option `--media-path`.
- **Écriture impossible dans DCIM** : vérifie le privilège de stockage d’Automate et le chemin du bloc `make_capture_dir` / `take_screenshot`.
- **Texte UI vide** : certaines applications ou surfaces custom ne l’exposent pas ; la capture image reste envoyée.
- **Réponse vide** : vérifie les logs de `llama-server` et essaie d’augmenter `--ctx-size` à 8192.

## Validation effectuée

Le YAML a été validé puis compilé avec `automate-flo-yaml` : 38 blocs, zéro erreur et zéro avertissement. Une décompilation suivie d’une recompilation produit un fichier binaire identique. Le fonctionnement reste à tester sur ton Pixel avec ta version d’Automate et ton installation de `llama-server`.
