Il est possible via l'utilisation de variable CSS de modifier l'apparence de votre instance.

# Le logo

Le logo de l'établissement en pied de page est encapsuler dans un div dont il est possible de jouer sur la propriété `backgound-image` pour indiquer celui que l'on désire.

En jouant avec les propriétés CSS vous pouvez ajuster celui-ci comme vous l'entendez.
Voici un exemple :

```css
footer div#etablissement {
    /** positionnement du logo **/
    position: relative;
    top: 50px;
    display: inline-block;
    height:85px;
    width:160px;
    /** lien et propriétés basiques **/
    background-repeat: no-repeat;
    background-image: url('../img/logo-universite.png');
    /** redimensionnement **/
    background-size: 160px 60px;
}
```

# La couleur

# Les polices de caractères

# Changements au fil des versions

4.4.8 
- Le fichier `logo.css` semblait redondant avec le fichier `local.css`, les deux ont été fusionnés dans `local.css`