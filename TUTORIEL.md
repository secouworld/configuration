# Tutoriel : gérer des fichiers de configuration avec chezmoi

chezmoi suit des fichiers personnels de configuration et permet de comparer
les changements prévus avant de les appliquer. Ce guide commence en local et
n’envoie aucun fichier vers un hébergeur.

**Coût :** chezmoi est un logiciel libre gratuit; les services et dépôts
distants éventuels ont leurs propres conditions.  
**Vérification des liens et licence :** 2026-12-18.

## 1. Installer et créer un espace local

1. Lire la [page d’installation officielle](https://www.chezmoi.io/install/).
   Sur Windows, elle documente WinGet; si vous utilisez cette option, vérifier
   l’identifiant exact puis lancer :
   `winget install --id twpayne.chezmoi --exact`
2. Vérifier la commande avec `chezmoi --version`.
3. Créer le dépôt local source avec `chezmoi init`. Ne pas ajouter de remote
   lors de ce premier essai.
4. Choisir un seul fichier sans données privées ou sensibles pour apprendre.
   Une configuration contenant des jetons, mots de passe, clés ou données
   personnelles ne doit pas être publiée.

## 2. Ajouter un fichier et examiner les changements

1. Ajouter un fichier de configuration existant avec `chezmoi add <chemin>`.
   La commande copie son état dans l’espace source chezmoi; vérifier la
   [documentation `add`](https://www.chezmoi.io/reference/commands/add/)
   pour la syntaxe du système.
2. Modifier la copie gérée avec `chezmoi edit <chemin>`.
3. Examiner l’état avec `chezmoi status`, puis les différences avec
   `chezmoi diff`.
4. Afficher les changements potentiels sans les appliquer :
   `chezmoi -n -v apply`
5. Si un fichier inattendu, une suppression ou une valeur sensible apparaît,
   arrêter et corriger la source. Une recherche de mots comme `token`,
   `password`, `secret` ou `private_key` peut aider, mais ne détecte pas tous
   les secrets.
6. Après sauvegarde et vérification humaine du diff, appliquer seulement les
   changements attendus avec `chezmoi apply`. Ne pas utiliser `init --apply`
   sur une machine contenant déjà des configurations à préserver.

## 3. Sauvegarder et synchroniser prudemment

- Garder une sauvegarde indépendante des fichiers d’origine.
- Revoir le contenu géré avant chaque commit; l’outil ne peut pas décider si
  une donnée est publiable.
- Pour une synchronisation distante, lire la documentation officielle
  [d’utilisation de Git](https://www.chezmoi.io/quick-start/) et choisir un
  dépôt privé si nécessaire. Même un dépôt privé ne remplace pas un stockage
  chiffré de secrets.
- Ne jamais committer de mot de passe, jeton d’accès, clé privée ou
  configuration de production. Si un secret est déjà publié, le révoquer ou
  le renouveler; supprimer le commit seul ne suffit pas.
- Pour comparer un second ordinateur, commencer par `chezmoi diff`; ne pas
  appliquer un dépôt inconnu ou un changement non relu.

Utiliser la [fiche de contrôle dotfiles](docs/fiche-dotfiles.md) avant de
suivre ou partager une configuration.

## Limites et sources

chezmoi modifie des fichiers de la machine lorsque `apply` est exécuté. Le
mode aperçu réduit le risque, sans remplacer la sauvegarde ni la lecture du
diff. Le code est sous licence MIT; les configurations, scripts et secrets
gérés restent sous vos propres conditions.

- [Installation officielle](https://www.chezmoi.io/install/) — consultée le 2026-12-18.
- [Démarrage rapide officiel](https://www.chezmoi.io/quick-start/) — `init`, `add`, `diff`, `apply` et dépôt local, consulté le 2026-12-18.
- [Vue d’ensemble des commandes](https://www.chezmoi.io/user-guide/command-overview/) — `status`, `diff` et mode aperçu, consultée le 2026-12-18.
- [Dépôt chezmoi](https://github.com/twpayne/chezmoi) — licence MIT vérifiée dans `RESSOURCES.md` le 2026-12-17.
