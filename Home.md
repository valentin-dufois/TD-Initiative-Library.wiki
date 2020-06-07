# TD-Initiative-Library

> English version available [here](https://github.com/valentin-dufois/TD-Initiative-Library/)

La Bibliothèque TD-Initiative est une collection de projets TouchDesigner et de TOXs ayant pour objectif de simplifier la création de patchs et démontrer des techniques utiles.

Les nodes sont construits pour être utilisés tels quels, avec des paramètres customisés déjà préparés, mais nous encourageons les utilisateurs à se plonger à l'intérieur et à les adaptés à leurs besoins.

## Nodes & TOXs 

### COMP

**Set OP Color** (toi)

Permets de changer la couleur d'un node en le glissant ou en cliquant sur la couleur désirée. Les couleurs peuvent être personnalisées depuis l'intérieur du node.

Les couleurs de la ligne du bas correspondent aux couleurs par défaut des opérateurs de TouchDesigner ; ceci permet une meilleure intégration des COMPs dont la fonction est proche d'une famille d'opérateurs.
Les nodes fournis dans cette librairie sont colorés avec le SetOPColor.

### CHOP

**Duplicate** (tox)

Duplique et renomme les channels du CHOP fourni en entrée avec les noms désirés. Il permet de limiter l'encombrement des patchs avec des opérations simples.

**Placeholder**

Fourni des channels avec des valeurs par défaut si celles-ci sont manquantes en entrée.
Par exemple, un Midi In peut ne pas fournir toutes les channels attendues tant que l'utilisateur n'a pas interagi avec tous les contrôles, ceci peut causer des erreurs de référence dans le patch. Le Placeholder permet d'empêcher ce type de problème en introduisant les channels manquantes.

**TapTempo** (tox)

Le TapTempo utilise un pulse en entrée pour définir le tempo du projet et fournir le beat calculé en sortie. Il est possible d'arrondir automatiquement le tempo calculé ou de conserver la précision selon les besoins.
Ceci est très utile en performance live, car il permet d'ajuster le tempo d'un projet en fonction du tempo de la musique ambiante. Le pulse en entrée du TapTempo peut aussi bien venir d'un contrôle MIDI/OSC, d'un évènement du clavier, etc. L'utilisateur est libre de choisir la manière avec laquelle il souhaite interagir avec.

**ChannelController** (tox)

Permet de sélectionner tout ou partie des channels en entrée, de les rénover, d'y appliquer un comportement particulier, d'ajuster leur range, et d'appliquer du lag si désiré.
Ce node permet de faciliter le mapping de channels MIDI, OSC, Serial, etc. à un comportement précis. Un utilisateur peut vouloir changer le comportement d'un bouton momentané provenant de son controller MIDI en bouton à bascule (toggle).

**IndexCounter** (tox)
Prend deux CHOPs en entrée — idéalement des pulses normalisés — et les utilises pour incrémenter ou décrémenter l'index de son compteur. Utilisation suggérée : Naviguer facilement entre plusieurs sources vidéo. 

**CHOPDisplace** (tox)

Déforme son entrée TOP en fonction de son entrée CHOP. La channel CHOP déforme l'entrée selon son amplitude.

### DAT

**JSON** (tox)

Le DAT JSONToTable utilise une entrée en JSON et fournit chaque valeur contenue dans le JSON avec son chemin pour l'attendre dans un tableau à deux colonnes.

Le DAT TableToJSON utilise un tableau à deux colonnes avec des informations de chemins et de valeurs et produit une sortie JSON représentant les données fournies.

Ces node permettent de faciliter le traitement de données JSON provenant d'une source externe telle qu'une API.

### Filtres

**Delay**

Permets de retarder une entrée TOP du nombre d'effets désirés. Ceci est utile pour simuler un effet de latence par exemple. Ce filtre est très simple, nous vous encourageons à jeter un œil à son fonctionnement.

**Dual Tone**

Permets de modifier la teinte de l'image en entrée selon sa luminance. Les pixels avec une faible luminance ce verront assigné une teinte particulière et ceux avec une forte luminance une autre teinte. Ceci utilise les valeurs HSV de chaque pixel pour la conversion, permettant de conserver les valeurs de saturation et de valeur intactes.

**RGB Delay**

Retarde les couches rouges, vertes et bleues du TOP fourni en entrée. Il est possible de spécifier le retard entre chaque couche depuis les paramètres du node. Pour changer l'ordre du retard des couches, il est nécessaire de rentrer dans le node et de le faire manuellement.

**Jitter**

Ajoute un effet de tremblement et de duplication de l'image selon un bruit. Il est possible de contrôler sur quel axe l'effet est appliqué ainsi que le comportement du bruit directement depuis les paramètres.