---
title: "Initiation to HTML & CSS"
description: "Comprends le fonctionnement d'une page web, distingue HTML et CSS et publie ta première page sur GitHub Pages."
show_toc: true
---

Bienvenue dans cette introduction aux formats HTML et CSS. Cette ressource te permettra de créer ta toute première page web. Elle sera évidemment très basique. Le but est simplement d'en comprendre le fonctionnement.

![](images/page-web-html-css.jpg)

## Objectifs

- Comprendre le fonctionnement d'une page web
- Comprendre la distinction entre HTML et CSS
- Réaliser sa première page web

## Différence entre HTML et CSS

**HTML**  
HTML est l'acronyme de HyperText Markup Language. Une page HTML est ce qui sous-tend le web : c'est ce format qui sera lu par ton navigateur web.  
Une page HTML est constituée :

- du contenu de la page, c'est-à-dire le texte à afficher sur l'écran
- d'un ensemble de **balises** pour indiquer le "rôle" de chaque élément texte. Par exemple, si cette phrase est un titre, une citation, du corps de texte, un sous-titre, une note de bas de page, etc...

Les balises HTML sont toujours entre les caractères `<` et `>`. Le contenu sera inséré entre des balises dites "ouvrantes" et des balises fermantes. Les balises fermantes sont préfixées par le caractère `/`.  
Par exemple, un titre ressemblera à cela :

```html
<h1> Title of my first web page </h1>
```

Chaque contenu peut lui-même contenir d'autres balises, et ainsi de suite. Mais attention, il faudra toujours refermer les balises dans l'ordre de leur ouverture, comme des parenthèses en mathématiques. Par exemple :

```html
<body>
    <p>This is the first paragraph.</p>

    <p>This is the second paragraph.</p>
</body>
```

Aucune indentation n'est obligatoire techniquement, mais l'indentation et les retours à la ligne sont très fortement conseillés afin de laisser le code lisible.

Parfois, certains développeurs peuvent vouloir débattre si HTML est un langage ou non. En effet, le HTML n'est pas un langage de programmation car il n'est pas "dynamique" : il n'y a pas de possibilité de définir des fonctions, de faire des boucles, etc...  
Et pourtant, le "L" de HTML est pour "Language". Alors bon débat à tous ! (Mais reste plutôt concentré sur la ressource, c'est plus pertinent)
{:.alert-info}

**CSS**  
CSS est l'acronyme de Cascading Style Sheets. Ces fichiers vont décrire la présentation d'une page, c'est-à-dire sous quelle forme le contenu sera affiché.

Par exemple, une feuille CSS peut décrire pour une page :

- un titre doit apparaître de manière centrée, en gras, souligné avec une police Arial
- un paragraphe doit apparaître aligné à gauche, en bleu foncé en police Times

Par exemple, cette feuille CSS indique que les titres de type `h1` doivent être en bleu sur fond jaune. Et les paragraphes en rouge sur fond jaune. (oui ça doit être moche...)

```css
h1 {
  color: blue;
  background-color: yellow;
}

p {
  color: red;
  background-color: yellow;
}
```

**Le concept à retenir ici est la dissociation de la forme et du fond.** Le fichier HTML contient le fond, c'est-à-dire le contenu. Et la feuille CSS contient la forme. C'est beaucoup plus simple pour mettre à jour une charte graphique. Par exemple, si tu décides que tous les titres de toutes tes pages web doivent maintenant être en vert sur fond jaune, tu n'as que la feuille CSS à modifier. Et toutes les pages HTML de ton site s'actualiseront.

Exemple concret : sur de nombreux sites, tu peux choisir entre le mode light et le mode dark. Concrètement, seule la feuille CSS va être modifiée, et tout le site change d'apparence. Les pages HTML n'existent pas en deux versions light et dark. Seule une version existe, mais la mise en forme appliquée est différente.
{:.alert-info}

{% capture quiz_data_1 %}
[{"question": "Le fichier CSS contient le texte qui sera affiché sur une page web :", "options": ["Vrai", "Faux"], "correct": 1}, {"question": "Le fichier HTML contient le texte qui sera affiché sur une page web :", "options": ["Vrai", "Faux"], "correct": 0}, {"question": "On indique dans le fichier HTML si une phrase doit être en gras:", "options": ["Vrai", "Faux"], "correct": 1}, {"question": "On indique dans le fichier HTML si une phrase est un titre:", "options": ["Vrai", "Faux"], "correct": 0}, {"question": "On indique dans le fichier CSS si une phrase est un titre:", "options": ["Vrai", "Faux"], "correct": 1}, {"question": "On indique dans le fichier CSS si un titre doit être en gras:", "options": ["Vrai", "Faux"], "correct": 0}]
{% endcapture %}
{% include quiz.html data=quiz_data_1 %}

## Ressources

**Cheatsheet HTML**

[https://www.olivier-dommange.ch/lib/files/HTML-Sheet.pdf](https://www.olivier-dommange.ch/lib/files/HTML-Sheet.pdf)
{:.alert-info}

**Cheatsheet CSS**

[https://www.olivier-dommange.ch/lib/files/CSS-Sheet.pdf](https://www.olivier-dommange.ch/lib/files/CSS-Sheet.pdf)
{:.alert-info}

## Challenge

C'est à toi de jouer maintenant. Tu vas réaliser ta première page web en utilisant un fichier HTML et une feuille CSS.

Avant de commencer, assure-toi de disposer d'un éditeur de texte avec coloration syntaxique, par exemple [Sublime Text](https://www.sublimetext.com/).

1. Sur ton ordinateur, commence par créer un dossier que tu appelleras comme tu le souhaites. Ouvre ton éditeur de texte, et crée un nouveau fichier que tu enregistreras dans le dossier créé. Tu appelleras ce fichier `index.html`. Puis crée un second fichier que tu appelleras `style.css`.

2. Dans le fichier `index.html`, insère le code suivant :

   ```html
   <!DOCTYPE html>
   <html>
   <head>
   <link rel="stylesheet" href="style.css"/>
   <title> Le titre qui apparaitra dans le navigateur </title>
   <meta charset="UTF-8">
   </head>

   <body>
   <h1> Ici le titre principal </h1>
   <p> Et voilà le texte de la page</p>
   <h2> On peut créer jusqu'à six niveaux de titres en HTML </h2>
   <p> Et voici un autre paragraphe </p>
   </body>
   </html>
   ```

   En ligne 4, nous indiquons comment s'appelle notre feuille de style CSS. Si tu appelles ton fichier différemment, pense à bien l'indiquer, pour que le lien soit correctement effectué.
   {:.alert-info}

   Tu peux ouvrir le fichier `index.html` dans ton navigateur pour voir ta page HTML. Pour l'instant, la mise en forme est celle par défaut de ton navigateur, car nous n'avons rien renseigné dans la feuille CSS.
   {:.alert-info}

3. Dans le fichier `style.css`, insère le code suivant, et enregistre ton fichier.

   ```css
   h1{
   font-size: 30px;
   text-align: center;
   color: #de7471
   }

   p{
   font-size: 20px;
   text-align: left;
   font-family: Helvetica, sans-serif;
   }

   body {
   background-color: #007471;
   }
   ```

   Les indentations n'ont pas d'importance en CSS et en HTML. Mais c'est nettement plus lisible de bien les utiliser.
   {:.alert-info}

   Tu peux actualiser le fichier `index.html` dans ton navigateur pour voir ta page HTML mise en forme.
   {:.alert-info}

4. C'est à toi de jouer : **personnalise le contenu et la mise en forme pour en faire une page intéressante et élégante**. Essaie d'intégrer des liens grâce à la balise `a`.  
   Par exemple :

   ```html
   <a href= "http://www.wildcodeschool.com"> titre du lien </a>
   ```

   Essaie aussi d'intégrer une image grâce à la balise `img`, comme par exemple :

   ```html
   <img src= "https://res.cloudinary.com/wildcodeschool/image/upload/c_fill,h_50/v1/static/irjoy97aq0eol8bf6959">
   ```

5. Ton but est maintenant de rendre accessible ta page au plus grand nombre. Pour cela, tu vas l'héberger sur github.  
   Pour publier sur github, tu peux faire très simple, car tu découvriras github plus en détail par la suite. Voici les étapes à suivre :

    - Connecte-toi à github (ou crée-toi un compte si tu n'en as pas, c'est gratuit)
    - Crée un nouveau `repository` (c'est comme un dossier principal sur github) que tu appelleras **du même nom que ton compte** github (c'est très important) + `.github.io` (c'est très important également). Tu laisseras bien ce repository en public.

      ![](images/github-nouveau-repository.png)

    - Va dans ton repository fraîchement créé, puis upload tes 2 fichiers (HTML + CSS) dans ce repository. Tu peux cliquer via l'interface sur "upload", puis tu pourras faire un glisser déposer. (Tu apprendras un jour à te servir de Git dans un usage plus concret. Pour l'instant, restons sur l'interface web par simplicité)

      ![](images/github-upload-fichiers.png)

Et c'est tout ! Ta page est maintenant accessible à l'adresse `https://username.github.io` (en remplaçant évidemment `username` par ton compte github).

Pour vérifier ta publication, ouvre l'adresse `https://username.github.io` : ta page doit s'afficher. L'adresse `https://github.com/username`, elle, renvoie vers l'interface github, pas vers ta page.
{:.alert-warning}

Tu pourras te resservir de ces fichiers HTML et CSS pour les ressources github à venir.
{:.alert-info}

### Critères de réussite

- L'adresse `https://username.github.io` affiche bien ta page HTML avec sa mise en forme CSS
