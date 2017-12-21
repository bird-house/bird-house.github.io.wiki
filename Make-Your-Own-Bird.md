## Use the Baby-Bird Template

... this is in the making. Sorry.

## Start with an existing Bird

You can choose one of the existing Birds, fork it, and customize it to your own needs. 

The easiest Bird to choose is the [Emu](https://github.com/bird-house/emu), it has minimal dependencies and shows all options in defining a WPS process.

### Use GitHub to create a Bird based on existing one

Follow step by step:

1. Create a new repo on GitHub for your Bird, for example **mybird**.
2. Clone your **mybird** repo:
```
    $ git clone git@github.com:myaccount/mybird.git
```
3. Add Emu as remote repo:
```
    $ cd mybird
    $ git remote add emu https://github.com/bird-house/emu.git
```
4. Fetch `master` branch, **or any other branch** you want to build on:
```
    $ git fetch emu master
```
5. Reset your branch to `emu/master` (or to the other branch you have choosen):
```
   $ git reset --hard emu/master
```
6. Push to origin on GitHub:
```
   $ git push -f origin master
```
7. Remove remote Emu if not needed (optional)
```
   $ git remote -v
   $ git remote remove flyingpigeon
```
8. Update the new bird to your needs ... for example change the bird name to "black-swan":

$ grep -ri flyingpigeon environment.yml
$ grep -ri flyingpigeon profiles/
$ grep -ri flyingpigeon setup.*


9. Rename your python module flyingpigeon to black-swan ... adapt imports in python modules.
