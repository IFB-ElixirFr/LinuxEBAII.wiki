Welcome to the LinuxEBAII wiki!


## Construire le livre sur le cluster de l'IFB 

```
module load jupyter-book
jupyter-book build docs/
ghp-import -n -p -f docs/_build/html
```
