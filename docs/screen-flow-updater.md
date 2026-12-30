# Récupération guidée des flows

`screen-flow-updater` est un flow parallèle qui télécharge la dernière version de **Screen Agent** ou **Screen Chat** depuis le dépôt officiel, puis ouvre directement son import dans Automate. Il évite le téléchargement et la sélection manuelle du fichier, sans installer silencieusement du code distant.

## Installation initiale

Importe une première fois [screen-flow-updater.flo](../flows/screen-flow-updater.flo) dans Automate, puis accorde :

- l’accès au stockage pour écrire dans `Download/automate-screen-chat` ;
- l’affichage par-dessus les autres applications pour les dialogues ;
- l’accès réseau.

Cette première installation reste manuelle. Les récupérations suivantes se font depuis le flow installé.

## Utilisation

1. Lance **Screen Flow Updater** et choisis **Screen Agent** ou **Screen Chat**.
2. Vérifie le dépôt, le nom du fichier, le commit court et la taille affichés, puis touche **Télécharger**. **Annuler** arrête sans télécharger.
3. Le flow lit le commit de `main`, puis les métadonnées du fichier **à ce commit précis**.
4. Il télécharge le `.flo` en HTTPS depuis l’URL épinglée à ce commit, vérifie le code HTTP 200 et compare la taille reçue à celle annoncée par GitHub.
5. Automate ouvre l’import du fichier. Confirme l’import dans Automate, puis reconfigure le nouveau flow.
6. Supprime ou désactive l’ancien doublon après avoir vérifié que le nouveau flow fonctionne.

## Contrôles et limites

- Seuls `api.github.com` et `raw.githubusercontent.com` sont utilisés, pour le dépôt `ouato/automate-screen-chat`.
- Le commit est affiché avant le téléchargement et l’URL de téléchargement est épinglée à ce commit.
- La taille est limitée à **1 Mo** et doit correspondre exactement aux métadonnées. Ce contrôle détecte une troncature ou un changement de taille ; **ce n’est pas une signature cryptographique**. La confirmation utilisateur reste essentielle.
- Le fichier est enregistré dans `/storage/emulated/0/Download/automate-screen-chat/`, avec le commit complet dans son nom. Ces fichiers publics ne contiennent ni clé API ni secret.
- L’import ajoute un **nouveau flow** au lieu de remplacer l’ancien. La configuration atomique du nouveau flow est vide : URL, modèle et clé API doivent être ressaisis.
- Le flow ne supprime ni l’ancien flow, ni ses données, ni les anciens téléchargements.
- Il n’y a **aucune planification en arrière-plan** : lance le flow uniquement lorsque tu veux récupérer une version.
- Le flow de récupération lui-même doit être réimporté manuellement lorsqu’il change.
- Automate peut demander une confirmation supplémentaire lors de l’import. Le flow ne cherche pas à la contourner.

## Dépannage

- **HTTP 403 ou 429** : quota de l’API GitHub atteint ou accès refusé ; réessaie plus tard ou utilise le téléchargement manuel.
- **HTTP 404** : le fichier a été déplacé ou renommé dans le dépôt.
- **Taille incorrecte** : ne confirme pas l’import. Supprime le fichier incomplet du dossier `Download/automate-screen-chat`, puis relance.
- **Stockage refusé** : autorise l’écriture dans le stockage partagé pour Automate.
- **Import non ouvert / ActivityNotFoundException / SecurityException** : mets Automate à jour ou utilise le téléchargement manuel. Le bloc **Content view** utilise l’action View, le MIME `application/vnd.com.llamalab.automate.flow`, le package `com.llamalab.automate` et une URI `fileUri(..., "a")`.
- **« Failed to read flow » à l’import initial de l’updater** : télécharge à nouveau le `.flo` depuis `main`. Les versions antérieures au correctif encodaient le champ Action dans un type incompatible ; la version actuelle utilise `ContentView`. Si les autres flows échouent aussi, vérifie plutôt l’accès au stockage dans les privilèges d’Automate.
- **Deux flows portent le même nom** : c’est le comportement d’ajout à l’import. Garde le nouveau après validation et supprime ou désactive l’ancien.

## Validation effectuée

Le YAML a été validé puis compilé avec `automate-flo-yaml` : **38 blocs, zéro erreur et zéro avertissement**. La compilation correspond au `.flo` livré et une décompilation suivie d’une recompilation produit un fichier binaire identique. Un second parseur indépendant, validé avec Automate 1.54, lit aussi ce binaire et le réécrit à l’identique. Les contrôles statiques couvrent la confirmation, les URLs, le contrôle de taille, les types de champs et le bloc `ContentView`. Les deux URLs épinglées des flows Agent et Chat ont été téléchargées et comparées octet par octet aux fichiers du dépôt. L’import initial de cette version corrigée et l’ouverture de l’import restent à confirmer sur ton Pixel avec ta version d’Automate.
