iloa can get and set values in the configuration file once it's been initialized. iloa uses the [dotty](https://github.com/deoxxa/dotty) library to allow dot notation for nested values. See the [FAQ](https://github.com/drawnepicenter/iloa/wiki/FAQ) for why I chose [noon](https://github.com/monsterkodi/noon) for the configuration file format.

iloa command: config

iloa subcommands:

- **init** - Creates configuration file in home directory (~/.iloa.noon)
- **get** - Gets a value for a given key. Accepts dot notation for nested values.
- **set** - Sets a given key to a given value. Accepts dot notation for nested values.

#### Examples

For single values like `verbose` you can just do `iloa config set verbose true`. For nested properties, use dot notation like so:

    $ iloa config get wordsmith.lang
    Option wordsmith.lang is english.

    $ iloa config set onelook.links true
    Set option onelook.links to true.

#### Saving flags

By default, the **merge** option is set to *true*, so CLI flags will be merged with the configuration from file. If you pass -s|--save with this, the config file will be overwritten with the current flags. If **merge** is set to *false*, the config file will always be used and --save won't work. To restore all defaults run `iloa config init --force`.

#### Editing

Refer to the [noon](https://github.com/monsterkodi/noon) syntax guide. When editing the configuration file manually, please remember that empty strings are denoted by two pipes: || and 2 or more spaces separate keys from values.
