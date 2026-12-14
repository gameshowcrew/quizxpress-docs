# Résultats d'Analyzer – l'onglet Analyzer

Pendant et à la fin de chaque quiz, QuizXpress Live enregistre les résultats (joueurs, réponses et scores) dans un fichier de résultats, que vous ouvrez avec [Analyzer](../analyzer/index.md). Dans l'onglet Analyzer, vous choisissez où ce fichier est enregistré et quelles informations supplémentaires il contient.

![L'onglet Analyzer de Quiz Setup](../assets/images/setup-analyzer-tab.webp){ width="605" loading=lazy }

**Autre emplacement de fichier** – le dossier où les fichiers de résultats sont enregistrés. Cliquez sur ‘Parcourir’ pour choisir un dossier ; vous ne pouvez choisir qu'un dossier dans lequel vous avez le droit d'écrire. ‘Défaut’ rétablit le dossier standard, `%APPDATA%\QuizXpress\Scores`. Lorsque le dossier choisi n'existe pas sur cet ordinateur (par exemple après l'importation de paramètres depuis un autre ordinateur), le champ devient rouge et QuizXpress utilise le dossier standard.

**Préfixe du fichier de sortie** – texte placé devant le nom de chaque fichier de résultats. Le nom se compose du préfixe, du nom du quiz ainsi que de la date et de l'heure : un préfixe tel que ‘PubQuiz-’ ou le nom d'un lieu permet donc de distinguer facilement les fichiers.

**Analyzer métadonnées** – trois champs libres, ‘Valeur 1’ à ‘Valeur 3’, enregistrés dans chaque fichier de résultats. Utilisez-les pour des informations que les scores ne donnent pas, par exemple l'événement, le lieu ou le client.

**Inclure la géolocalisation (où le quiz a été joué)** – enregistre l'emplacement de l'ordinateur dans le fichier de résultats. Cela nécessite les services de localisation de Windows : lorsqu'ils sont désactivés, Quiz Setup vous le signale au moment où vous cochez l'option.
