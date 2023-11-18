Pour commencer, il faut créer une page votreFichier.fg contenant le code que vous allez écrire. 


Ensuite vous créez une page html contenant dans l'ordre les scripts suivants : 

```
<script src="https://cdn.jsdelivr.net/gh/cl4cnam/funcSug@b3f8fb8eafcc4dac5a72d87018c743db42437226/libStd.fg" type="application/funcsug"></script>
<script src="https://cdn.jsdelivr.net/gh/cl4cnam/funcSug@b3f8fb8eafcc4dac5a72d87018c743db42437226/libDOM.fg" type="application/funcsug"></script>
<script src="votreFichier.fg" type="application/funcsug"></script>
<script src="https://cdn.jsdelivr.net/gh/cl4cnam/funcSug@b3f8fb8eafcc4dac5a72d87018c743db42437226/parser.js"></script>
<script src="https://cdn.jsdelivr.net/gh/cl4cnam/funcSug@b3f8fb8eafcc4dac5a72d87018c743db42437226/parserPy.js"></script>
<script src="https://cdn.jsdelivr.net/gh/cl4cnam/funcSug@b3f8fb8eafcc4dac5a72d87018c743db42437226/interpreter.js"></script>
<script src="https://cdn.jsdelivr.net/gh/cl4cnam/funcSug@b3f8fb8eafcc4dac5a72d87018c743db42437226/DOMloader.js"></script>
```
Attention de remplacer la ligne 3 `<script src="votreFichier.fg" type="application/funcsug"></script>` _"votreFichier.fg"_ par le nom de votre fichier.

Pour vos essais, vous pouvez utiliser le style CSS par défaut 
```
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/cl4cnam/funcSug@b3f8fb8eafcc4dac5a72d87018c743db42437226/lib.css">
```

[Un exemple avec ma page HelloWord.html](https://github.com/vbatcnam/tuto-funcSug/blob/main/helloWorld/helloWorld.html)

***

⏭️ Chapitre suivant : [Tester son code](https://github.com/vbatcnam/tuto-funcSug/wiki/Tester-son-code)