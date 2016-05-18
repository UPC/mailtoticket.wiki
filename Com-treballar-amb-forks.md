La forma de treballar a aquest repositori es tenir forks i després fer pull requests de les branques

Quan tenim una pull request que no es pot acceptar directament perque hi ha hagut canvis a master amb posterioritat als canvis de la branca, s'ha de sincronitzar de la següent forma.

Suposarem que el repositori original es diu "upc" i el nostre, "origin"

Primer, aconseguim tenir el master igual que al repositori upc

```
git fetch upc
git reset --hard upc/master
```

Llavors, fem un rebase i tornem a pujar la branca amb un force

```
git checkout meva-branca
git rebase master
git push --force
```

I amb aixo ja veurem que github agafa els canvis i considera que es poden aplicar directament 