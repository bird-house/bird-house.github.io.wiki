## Use the Birdhouse Cookiecutter Template (the easy way)

We have now a Cookiecutter template to create a new bird (PyWPS service). 
It is the **recommended**  and fastest way to get your own bird:

https://github.com/bird-house/cookiecutter-birdhouse

It is brand-new. Please give feedback and help to improve it. 

## Start with an existing Bird (the hard way ... don't do it)

You can choose one of the existing Birds, fork it, and customize it to your own needs. 

The easiest Bird to choose is the [Emu](https://github.com/bird-house/emu), it has minimal dependencies and shows all options in defining a WPS process.

### Use GitHub to create a Bird based on Emu

Follow step by step:

1. Create a new repo on GitHub for your Bird, for example **mybird**.

https://help.github.com/articles/create-a-repo/

2. Clone your **mybird** repo:
```
    $ git clone https://github.com/myaccount/mybird.git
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
   $ git remote remove emu
```

You will have now a new bird which is a _partial fork_ of the original bird.

### Change the Birds name

You need to update the birds name in various configuration files. Some hints:
```
$ grep -ri emu environment.yml
$ grep -ri emu profiles/
$ grep -ri emu setup.*
```
### Customize your new Bird

* Rename the Python module `emu` to `mybird` ... adapt imports in Python modules.
* Remove the code and dependencies you don't need.
* ...
