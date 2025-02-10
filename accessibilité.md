2. Accessibilité (Rendre le site facile à utiliser pour tout le monde)
L’accessibilité permet à tous les utilisateurs, y compris ceux avec des handicaps (visuels, auditifs, moteurs), de bien naviguer sur ton site.

Problème :
Une personne malvoyante utilise un lecteur d’écran qui lit le contenu d’une page. Si une image n’a pas de texte alternatif, elle ne comprendra pas ce que représente l’image.
Une personne ayant des difficultés à utiliser une souris aura besoin d'une navigation simple au clavier.
Solutions :
✅ Ajouter un texte alternatif aux images
Dans le fichier index.html, si tu as des images, ajoute un attribut alt :

html
Copier
Modifier
<img src="assets/image1.jpg" alt="Illustration d'une histoire mystérieuse">
✔️ Explication :
Le texte alt="Illustration d'une histoire mystérieuse" permet aux lecteurs d'écran de lire une description de l’image.

✅ S'assurer que la navigation fonctionne bien au clavier

Vérifie que tous les liens (<a> dans le menu) peuvent être sélectionnés avec la touche Tab du clavier.
Si tu utilises du JavaScript pour interagir avec des éléments, assure-toi qu'on peut les activer avec "Entrée" ou "Espace" et pas seulement avec la souris.