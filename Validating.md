
## One-time setup

Organize your workspace like this:

- make a folder called `hmt` someplace convenient (maybe your Desktop or Documents folder)
- from a bash shell, `cd` into your `hmt` folder.  (Use `pwd` to verify that you're in the right place.)
- clone your editing repository


## Starting the Docker container

First make sure Docker is running.

From either a bash shell (Mac OS X) or from the Docker QuickStart Terminal (Windows), `cd` into your `hmt` folder (which in turn contains your editing repository), and run:

    docker run -ti --rm -v $(pwd):/work neelsmith/hmteditor:latest

This will start the Docker container and put you in a bash shell in the Docker environment.


## Running the validation script

- In your Docker container's bash shell, `cd` into your editing repository.
- Run `sbt console`
- In the `sbt console`, run `:load scripts/mom2020.sc`.  (Notice the leading colon!)
- Use the `validate` method to write validation reports. 
- In your host OS (Mac OS, Windows), read the validation reports, fix any errors, revalidate, until you have no remaining errors.

When you are done, type `:quit` to exit the `sbt console`. (Again, leading colon.)

Now you should be back at the bash shell in your Docker container.


## Exiting the Docker container

Type `exit`.  This will stop the Docker container, and put you back at either your Terminal (Mac) or QuickStart Terminal (Windows) prompt.
