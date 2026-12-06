(arguments)=

# Arguments

```{currentmodule} click
```

Arguments are:

* Are positional in nature.
* Similar to a limited version of {ref}`options <options>` that
  can take an arbitrary number of inputs
* Can take an optional `help` string shown in the `Positional arguments`
  section of the help page, or be {ref}`documented in the command docstring
  <documenting-arguments>`. One argument with a `help` makes the section list
  all the arguments of the command.

Useful and often used kwargs are:

* `help`: Help text for the argument.
* `default`: Passes a default.
* `nargs`: Sets the number of arguments. Set to -1 to take an arbitrary number.

## Basic Arguments

A minimal {class}`click.Argument` solely takes one string argument:
the name of the argument. This will assume the argument is required,
has no default, and is of the type `str`.

Example:

```{eval-rst}
.. click:example::

    @click.command()
    @click.argument('filename')
    def touch(filename: str):
        """Print FILENAME."""
        click.echo(filename)

And from the command line:

.. click:run::

    invoke(touch, args=['foo.txt'])
```

An argument may be assigned a {ref}`parameter type <parameter-types>`.
If no type is provided, the type of the default value is used if it is
recognized, otherwise {data}`STRING` is used. If no default value is
provided, the type is assumed to be {data}`STRING`. See
{ref}`type-inference` for the types that are recognized.

```{admonition} Note on Required Arguments
:class: note

   It is possible to make an argument required by setting
   `required=True`. It is not recommended since we think command line
   tools should gracefully degrade into becoming no ops. We think this
   because command line tools are often invoked with wildcard inputs
   and they should not error out if the wildcard is empty.
```

## Multiple Arguments

To set the number of argument use the `nargs` kwarg. It can be set to
any positive integer and -1. Setting it to -1, makes the number of
arguments arbitrary (which is called variadic) and can only be used
once. The arguments are then packed as a tuple and passed to the
function.

```{eval-rst}
.. click:example::

    @click.command()
    @click.argument('src', nargs=1)
    @click.argument('dsts', nargs=-1)
    def copy(src: str, dsts: tuple[str, ...]):
        """Move file SRC to DST."""
        for destination in dsts:
            click.echo(f"Copy {src} to folder {destination}")

And from the command line:

.. click:run::

    invoke(copy, args=['foo.txt', 'usr/david/foo.txt', 'usr/mitsuko/foo.txt'])
```

```{admonition} Note on Handling Files
:class: note

   This is not how you should handle files and files paths. This
   merely used as a simple example. See {ref}`handling-files` to learn
   more about how to handle files in parameters.
```

(optional-before-variadic)=

### Optional Arguments Before Variadics

Positional arguments do not have flag names, so Click assigns tokens to
arguments before a variadic (`nargs=-1`) argument strictly from left to right.
Placing an optional argument (one with `required=False` or a `default`) before
a variadic argument therefore introduces parsing ambiguity.

#### Before a Required Variadic Argument

An optional argument declared before a required variadic argument
(`nargs=-1, required=True`) is ambiguous to parse and is disallowed. Given
positional tokens on the command line, the parser cannot tell whether the
caller intended to set the optional argument or omit it and pass every token to
the variadic argument. Because preceding arguments are filled first from left to
right, the optional argument's default could never be used whenever the
variadic argument receives values.

```{versionchanged} 9.0
Declaring an optional argument before a required variadic argument raises
{exc}`TypeError` when parsing. Before Click 9.0, the optional argument consumed
the first token and the required variadic raised {exc}`MissingParameter` when
too few tokens remained.
```

Use an {ref}`option <options>` instead of an optional positional argument
whenever a parameter before a required variadic argument needs a default:

```python
# Disallowed: optional UNIT before required variadic CITIES...
@click.command()
@click.argument("unit", default="celsius")
@click.argument("cities", nargs=-1, required=True)
def weather(unit: str, cities: tuple[str, ...]) -> None: ...


# Recommended: use an option instead
@click.command()
@click.option("--unit", default="celsius")
@click.argument("cities", nargs=-1, required=True)
def weather(unit: str, cities: tuple[str, ...]) -> None: ...
```

#### Before an Optional Variadic Argument

An optional argument before an *optional* variadic argument (`nargs=-1`, the
default) is allowed because calling the command with no arguments uses the
optional argument's default and passes `()` to the variadic argument.

```{warning}
Use an optional argument before an optional variadic argument sparingly.
Because tokens before `nargs=-1` are always filled first from left to right,
passing *any* positional arguments assigns the first token to the optional
argument before the variadic argument can receive anything. Callers cannot
pass values to the variadic argument while keeping the optional argument's
default; use an {ref}`option <options>` instead when callers should be able
to omit it independently.
```

```{eval-rst}
.. click:example::

    @click.command()
    @click.argument("unit", default="celsius")
    @click.argument("cities", nargs=-1)
    def weather(unit: str, cities: tuple[str, ...]) -> None:
        click.echo(f"{unit}: {cities}")

And from the command line:

.. click:run::

    invoke(weather, args=[])
    invoke(weather, args=["kelvin"])
    invoke(weather, args=["kelvin", "paris", "london"])
```

## Argument Escape Sequences

If you want to process arguments that look like options, like a file
named `-foo.txt` or `--foo.txt`, you must pass the `--` separator
first. After you pass the `--`, you may only pass arguments. This is a
common feature for POSIX command line tools.

Example usage:

```{eval-rst}
.. click:example::

    @click.command()
    @click.argument('files', nargs=-1, type=click.Path())
    def touch(files):
        """Print all FILES file names."""
        for filename in files:
            click.echo(filename)

And from the command line:

.. click:run::

    invoke(touch, ['--', '-foo.txt', 'bar.txt'])
```

If you don't like the `--` marker, you can set
`ignore_unknown_options` to `True` to avoid checking unknown options:

```{eval-rst}
.. click:example::

    @click.command(context_settings={"ignore_unknown_options": True})
    @click.argument('files', nargs=-1, type=click.Path())
    def touch(files):
        """Print all FILES file names."""
        for filename in files:
            click.echo(filename)

And from the command line:

.. click:run::

    invoke(touch, ['-foo.txt', 'bar.txt'])
```

(environment-variables)=

## Environment Variables

Arguments can use environment variables. To do so, pass the name(s) of
the environment variable(s) via `envvar` in `click.argument`.

Checking one environment variable:

```{eval-rst}
.. click:example::

    @click.command()
    @click.argument('src', envvar='SRC', type=click.File('r'))
    def echo(src):
        """Print value of SRC environment variable."""
        click.echo(src.read())

And from the command line:

.. click:run::

    with isolated_filesystem():
        # Writing the file in the filesystem.
        with open('hello.txt', 'w') as f:
            f.write('Hello World!')
        invoke(echo, env={'SRC': 'hello.txt'})


Checking multiple environment variables:

.. click:example::

    @click.command()
    @click.argument('src', envvar=['SRC', 'SRC_2'], type=click.File('r'))
    def echo(src):
        """Print value of SRC environment variable."""
        click.echo(src.read())

And from the command line:

.. click:run::

    with isolated_filesystem():
        # Writing the file in the filesystem.
        with open('hello.txt', 'w') as f:
            f.write('Hello World from second variable!')
        invoke(echo, env={'SRC_2': 'hello.txt'})
```
