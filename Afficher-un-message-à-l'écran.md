## Pour créer et afficher un texte à l'écran


* `displayNewMessage(monMessage)`<br> sert à affiche un texte directement dans le body

	Exemple:<br>
	`displayNewMessage("Couou")`


* `displayNewMessageIn(monMessage, selecteurCSS)` sert à afficher un texte dans un élément html (un div, un p ...)

	Exemple:<br>
	`displayNewMessageIn("Coucou", "#zoneDialogue")`

⚠️ Le nouvel élément créé par défaut est un `<p>`

Pour pourvoir choisr son nouvel élément d'affichage, il y a la syntaxe  

`displayNewElementIn('message', eltEnglobant, nouvelElt, doesItScrollIntoView) `

	Exemple:<br>
	`displayNewElementIn('coucou', '#zoneDialogue', 'h1', true) `




## Pour remplacer le contenu d'un élément 

	`displayMessageIn(message, elt)