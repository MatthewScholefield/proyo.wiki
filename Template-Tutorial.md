# Tutorial
Let's start off by making a template for the [Red](https://github.com/red/red) programming langauge. First,
make sure you've checked out the Proyo git repo and used `pip install -e .` to link it to the git clone:

```bash
# Setup
git clone https://github.com/MatthewScholefield/proyo.git
cd proyo
python3 -m venv .venv/
.venv/bin/pip install -e .

# Run in each terminal
source .venv/bin/activate
```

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

## Scripts

Files named `_` or anything starting and ending with `_` are special scripts that are executed before processing any files in a folder. Suppose that we wanted to use `project_folder.title()` many times in multiple files. Instead of repeating it we could define a variable like so:

`red-app/_`:

```python
# ~~~
project_folder = ...
caps_project = project_folder.title()
... = caps_project
```
Now we can use `{{caps_project}}` in any file in the same folder
or a subfolder. The scripting language is Python code with the
following special syntactical rules:

 - Use `thing = ...` to import a variable from anywhere previously declared
 - Use `... = thing` to export a variable to all templates / scripts in or beneath the current directory
 - Use `# ~~~` as a separator between phases of a script (anything after `# ~~~` is ignored like a comment)

You can read about specific phases below, but in the specific
case above you would want to make sure to keep a single separator
above variables you declare that use parameters from the user
(like `project_folder`).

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

# Phases

When a script runs, it gets evaluated in four phases:
 1. **Parse phase**: All scripts are traversed to generated a proper command line parser
 2. **Run phase**: Scripts in the tree that the user selects are executed with `args` extracted from the users's cli arguments to the `ArgumentParser`
 3. **Post-run phase**: After templates are generated into the new folder, this phase runs to do things like install package managers etc.


# Arguments

So, to add arguments to the command line parser, we want to modify the parser
during Phase 1 in a script in the appropriate folder. Create a new folder called
`templates/create/bash-game`. We'll use it to generate code for a simple text
game written using Bash. To add some options, write the following script:

`bash-game/_`:
```python
parser = ...

parser.add_argument('levels', nargs='*')
parser.add_argument('--show-welcome', action='store_true')
```

Finally, we can write the actual template:

`bash-game/game.sh`:
```bash
# ~ if args.show_welcome:
echo "Welcome to {{project_name}}!"
# ~ #
echo "Levels: {{' '.join('"{}"'.format(i) for i in args.levels)}}"
```

Or, alternatively, we could add some more complex logic:

`bash-game/game.sh`:
```bash
#!/usr/bin/env bash
# A template for a random game written in Bash

# ~ if args.show_welcome:
echo "Welcome to {{project_name}}!"
# ~ #

# ~ if len(args.levels) > 0:
echo "Choose a level:"
# ~ levels = ' '.join('"{}"'.format(i) for i in args.levels)
n=1
for level in {{levels}}; do
    echo " $n. $level"
    n=$((n+1))
done

read level

while ((level >= n)) || ! ((level)); do
    echo "Invalid level. Enter a number between 1 and $((n-1))"
    read level
done

echo "You chose level $level"
# ~ #
```

Now we can generate a game with `proyo create bash-game --show-welcome "Tunnel of Death" "Ice Cavern" my-bash-game`.

# Macros

When a script file matches the name of a macro in the `proyo/macros` folder, the macro's code is copied into the file before anything in the script runs. So, you can place empty files with specific names to gain behaviors provided by macros.