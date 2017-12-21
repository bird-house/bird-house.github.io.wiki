## Use the Baby-Bird Template

... this is in the making. Sorry.

## Start with an existing Bird

You can choose one of the existing Birds, fork it, and customize it to your own needs. 

The easiest Bird to choose is the Emu, it has minimal dependencies and shows all options in defining a WPS process.

1. create new repo on github/birdhouse black-swan
2. clone black-swan repo:

$ git clone git@github.com:bird-house/black-swan.git

3. add flyingpigeon as remote repo:

$ cd black-swan
$ git remote add flyingpigeon https://github.com/bird-house/flyingpigeon.git

4. fetch next branch:

$ git fetch flyingpigeon next

5. reset your branch to flyingpigeon/next:

$ git reset --hard flyingpigeon/next

6. push to origin on github:

$ git push -f origin master

7. Remove remote flyingpigeon if not needed (optional)

$ git remote -v
$ git remote remove flyingpigeon

8. Update the new bird to your needs ... for example change the bird name to "black-swan":

$ grep -ri flyingpigeon environment.yml
$ grep -ri flyingpigeon profiles/
$ grep -ri flyingpigeon setup.*


9. Rename your python module flyingpigeon to black-swan ... adapt imports in python modules.
