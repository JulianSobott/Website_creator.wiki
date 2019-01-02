To set up a new project follow these steps:
1. Create an empty folder and cd to it *
2. `$ init {--git} t=[template_name] {name=[website_name]}`

**template_name:**

There are predefined templates available. These templates define the project structure and add some useful files. To view all available templates: `$ t=?` add `--structure` to see the full templates structures.

**name:**

In some templates are files where the website name can be automatically set at creating. If name is not set, it is set to a default value and can be changed manually later on.

**--git**

Creates your project as a local git repository. (Essentially calling `git init` before creating other files)


*It is not necessary, that the folder is empty. It is only a matter of clarity.