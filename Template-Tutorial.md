# Tutorial
During this tutorial, we will be making a new template for the
[Red](https://github.com/red/red) programming langauge. First,
make sure you've checked out the Proyo git repo and are 

## Add Folder

Let's first get started by creating a folder under `proyo/templates/create` called `red-app`.
In it, let's create a file called `main.red`:

```red
Red [
    Title: "Simple hello world script"
]
print "Hello World!"
```

Congratulations! You've just created your first template. Use it like this:
```bash
proyo create red-app my-red-app
```

## Variables

Every file in the templates folder gets parsed and expressions wrapped in
`{{double-braces}}` get evaluated in Python. Variables from the argument parser
are injected into this mini Python environment. Every command has a `project_folder`
argument which is the name of the project that is being generated. We can use this
like so:

```red
Red [
    Title: "{{project_folder.title()}} script"
]
print "Hello, from {{project_folder}}!"
```

## Conditionals

When generating a file, often times we only want to generate certain chunks if a
condition is true. For this purpose, any lines starting with `# ~` indicate preprocessing
code and will be evaluated in Python. For example, we could write the following in a file, `speech.txt`:
```
# ~ president = 'lincoln'
Today, I'd like to begin this speech with a quote from our great president, {{president}}.

# ~ if president == 'lincoln':
Four score and seven years ago our fathers brought forth on this continent, a new nation.
# ~ #
# ~ if president == 'george_washington':
Among the vicissitudes incident to life no event could have filled me with greater anxieties than that of which the notification was transmitted by your order, and received on the 14th day of the present month.
# ~ #

This quote outlines exactly what I'm here to speak about today.
```
As you can see, `# ~ #` (aka. a single `#` after `# ~`) indicates a de-indent.



