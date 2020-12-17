C# et MonoGame étant des technologies cross-platform, le jeu est développable et jouable sur une multitude de plateformes (dont Windows et Linux). Toutes les autres plateformes ne sont pas considérées comme *supportées*, même si on estime que le résultat devrait être le même sur MacOS.

Si la marche à suivre est obsolète ou incomplète, merci de créer une [issue](https://github.com/CPNV-ES/tales-of-senylan/issues) ou de nous contacter.

# Linux

## [Ubuntu 20.04](https://releases.ubuntu.com/20.04/)

```bash
# Ajout du repository de Microsoft
wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O /tmp/packages-microsoft-prod.deb
sudo dpkg -i /tmp/packages-microsoft-prod.deb
sudo apt update

# Installation des packages .NET
sudo apt install apt-transport-https dotnet-sdk-3.1
```

### [JetBrains Rider](https://www.jetbrains.com/rider/)

**Note : Libre à vous d'extraire/déplacer/installer *Rider* à l'endroit de votre choix. La marche à suivre suivante essaie de suivre au mieux les conventions proposées.**

Après avoir téléchargé le fichier *.tar.gz* :

```bash
# Extraction de l'archive dans /usr/local/
sudo tar -C /usr/local/ -xf [emplacement du téléchargement du fichier susmentionné]
# Premier lancement de l'éditeur via le terminal, à exécuter depuis la destination d'extraction
./bin/rider.sh
```

Une fois *Rider* lancé pour la première fois, nous vous recommandons de créer une *Desktop Entry* pour lancer le programme de la même manière que les autres. Allez dans *Configure*, puis cliquez sur *Create Desktop Entry*. Vous pouvez fermer *Rider* et le relancer via votre lanceur d'applications habituel.