# Tutorial
During this tutorial, we will be making a new template for the
[Red](https://github.com/red/red) programming langauge. First,
make sure you've checked out the Proyo git repo and are 

## Add Folder

Let's first get started by creating a folder under `proyo/templates/create` called `red-app`.
In it, let's create a file called `main.red`:

```
Red [
    Title: "Simple hello world script"
]
print "Hello World!"
```

Congratulations! You've just created your first template. Use it like this:
```
proyo create red-app my-red-app
```

## Variables

Every file in the templates folder gets parsed and expressions wrapped in
`{{double-braces}}` get evaluated in Python. Variables from the argument parser
are injected into this mini Python environment. Every command has a `project_folder`
argument which is the name of the project that is being generated. We can use this
like so:

```
Red [
    Title: "{{project_folder.title()}} script"
]
print "Hello, from {{project_folder}}!"
```

There's a lot more to the templating language, but for now that's all that's documented.
Feel free to check back for more info later.