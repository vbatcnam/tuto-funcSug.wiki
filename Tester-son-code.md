Pour tester votre code sans serveur, voici un petit outil qui permet d'ouvrir un serveur local. 

Pour cela allez dans [tuto FuncSug](https://github.com/vbatcnam/tuto-funcSug), copier le fichier "http server.bat" dans votre dossier du programme.

Une fois que vous avez double cliqué sur ce fichier, un serveur local va s'ouvrir.

Ouvrez votre navigateur et taper l'adresse de votre serveur local : 

`http://127.0.0.1:8000/index.html` 


***

Pour activer votre serveur local sans mon fichier, vous pouvez faire ainsi : 


* Sous Windows : Ouvrir une ligne de commande et taper 
```
cd hereTypeThePathTohelloWorldProgramDirectory
py -m http.server 8000 --bind 127.0.0.1
```
* Sous linux
```
cd hereTypeThePathTohelloWorldProgramDirectory
python3 -m http.server 8000 --bind 127.0.0.1
```

***
⏭️  Chapitre suivant : [Hello word](https://github.com/vbatcnam/tuto-funcSug/wiki/Hello-word)