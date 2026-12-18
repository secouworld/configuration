# configuration

🟩 **Catégorie :** Autre  
📁 **Secteur :** Nouvelles catégories consolidées — Configuration  
🔗 **Dépôt :** https://github.com/secouworld/configuration

## Objectif

Documentation et modèles de configuration système à adapter. Le dépôt fournit une première ressource vérifiée et un exemple inoffensif; il n’installe ni n’applique automatiquement de configuration.

## Contenu

- [`RESSOURCES.md`](RESSOURCES.md) : projet de référence officiel `chezmoi`, licence du code MIT vérifiée et limites d’utilisation.
- [`docs/categorie-concernee.md`](docs/categorie-concernee.md) : périmètre et pistes du dépôt.
- Exemple ci-dessous : configuration Git avec valeurs fictives.

## Exemple de configuration Git

Remplacez les valeurs avant usage. Ne publiez jamais de jetons, mots de passe, clés privées ou autres secrets.

```ini
[user]
    name = Your Name
    email = you@example.com

[core]
    editor = code --wait
    autocrlf = true
```

Le projet [`chezmoi`](https://github.com/twpayne/chezmoi) (MIT) documente la gestion des fichiers personnels de configuration. Examinez les changements avant application; une licence libre ne rend pas les dotfiles sûrs à publier.

## Statut et licence

Le guide de démarrage et la fiche de contrôle sont disponibles; les outils
métier supplémentaires restent à développer. Le dépôt est sous licence MIT —
voir [`LICENSE`](LICENSE). La licence des logiciels et contenus référencés
reste distincte.

## Guide pratique

- [Gérer ses configurations avec chezmoi](TUTORIEL.md)
- [Fiche de contrôle dotfiles](docs/fiche-dotfiles.md)

Le guide recommande de relire chaque diff avant application et de ne jamais
publier de secrets.
