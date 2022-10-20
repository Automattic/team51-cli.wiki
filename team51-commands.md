Console Tool
============

* [`add-branch-protection-rules`](#add-branch-protection-rules)
* [`create-development-site`](#create-development-site)
* [`create-production-site`](#create-production-site)
* [`create-repository`](#create-repository)
* [`delete-branch-protection-rules`](#delete-branch-protection-rules)
* [`dump-commands`](#dump-commands)
* [`front-create-export`](#front-create-export)
* [`front-get-export`](#front-get-export)
* [`help`](#help)
* [`jetpack-enable-sso`](#jetpack-enable-sso)
* [`jetpack-module`](#jetpack-module)
* [`jetpack-module-list`](#jetpack-module-list)
* [`jetpack-sites-with`](#jetpack-sites-with)
* [`list`](#list)
* [`php-errors`](#php-errors)
* [`plugin-list`](#plugin-list)
* [`pressable-call-api`](#pressable-call-api)
* [`pressable-generate-token`](#pressable-generate-token)
* [`pressable-grant-access`](#pressable-grant-access)
* [`pressable-sftp-user`](#pressable-sftp-user)
* [`remove-user`](#remove-user)
* [`site-list`](#site-list)
* [`triage`](#triage)
* [`update-repository-secret`](#update-repository-secret)

`add-branch-protection-rules`
-----------------------------

Adds predefined branch protection rules to a given GitHub repository.

### Usage

* `add-branch-protection-rules [-c|--contractor] [--] <repo-slug>`

Allows adding branch protection rules to a GitHub repository..

### Arguments

#### `repo-slug`

Repository name in slug form (e.g. client-name)?

* Is required: yes
* Is array: no
* Default: `NULL`

### Options

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`create-development-site`
-------------------------

Creates a new development site (on Pressable).

### Usage

* `create-development-site [--site-id SITE-ID] [--temporary-clone] [--label LABEL] [--branch BRANCH] [-c|--contractor]`

This command allows you to create a new development site.

### Options

#### `--site-id`

The site ID of the production Pressable site you'd like to clone.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--temporary-clone`

Creates a temporary clone of the production site for short-term development work. The site created is meant to be deleted after use.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--label`

Used to name the Pressable instance. If not specified, time() will be used.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--branch`

The GitHub branch you would like to the development site to use. Defaults to 'develop'.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`create-production-site`
------------------------

Creates a new production site (on Pressable).

### Usage

* `create-production-site [--site-name SITE-NAME] [--connect-to-repo CONNECT-TO-REPO] [--zone-id ZONE-ID] [--template-id [TEMPLATE-ID]] [-c|--contractor]`

This command allows you to create a new production site.

### Options

#### `--site-name`

This is root name that will be given to the site. Think of it as really the project name. No need to specify "prod" or "development" in the naming here. The script will take care of that for you -- no spaces, hyphens, non-alphanumeric characters, or capitalized letters.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--connect-to-repo`

The repository you'd like to have automatically configured in DeployHQ to work with the new site. This accepts the repository slug.
Only GitHub repositories are supported and they must be in the a8cteam51 organization, otherwise the script won't have access.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--zone-id`

The datacenter zone to be setup on Pressable and DeployHQ. Can be EU or US. By default it's US Central. Additionally, you can use US-East or US-West

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--template-id`

The template that will be used while creating the project on DeployHQ. By default the DEPLOYHQ_DEFAULT_PROJECT_TEMPLATE config param is used.

* Accept value: yes
* Is value required: no
* Is multiple: no
* Default: `NULL`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`create-repository`
-------------------

Creates a new GitHub repository on github.com in the organization specified with GITHUB_API_OWNER.

### Usage

* `create-repository [--issue-repo-only] [--repo-slug REPO-SLUG] [--production-url PRODUCTION-URL] [--development-url DEVELOPMENT-URL] [--repo-description REPO-DESCRIPTION] [--custom-theme-slug CUSTOM-THEME-SLUG] [--custom-plugin-slug CUSTOM-PLUGIN-SLUG] [--create-production-site] [-c|--contractor]`

This command allows you to create a new Github repository.

### Options

#### `--issue-repo-only`

Is this a repository to track project issues only with no associated code?

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--repo-slug`

Repository name in slug form (e.g. client-name)?

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--production-url`

The hostname of the intended production site (do not include http/https, e.g. example.com).

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--development-url`

The hostname of the intended development site (do not include http/https, e.g. development-example.com).

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--repo-description`

A short, human-friendly description for this project.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--custom-theme-slug`

If this project involves us building a custom WordPress theme, pass the theme-slug with --custom-theme-slug=theme-slug.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--custom-plugin-slug`

If this project involves us building a custom WordPress plugin, pass the plugin-slug with --custom-plugin-slug=plugin-slug.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--create-production-site`

This script can optionally create a new Pressable production site and configure it in DeployHQ by passing --create-production-site.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`delete-branch-protection-rules`
--------------------------------

Delete branch protection rules for a given GitHub repository.

### Usage

* `delete-branch-protection-rules [-c|--contractor] [--] <repo-slug>`

Allows deleting branch protection rules for a GitHub repository..

### Arguments

#### `repo-slug`

Repository name in slug form (e.g. client-name)?

* Is required: yes
* Is array: no
* Default: `NULL`

### Options

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`dump-commands`
---------------

Dumps information about all commands

### Usage

* `dump-commands [-f|--format FORMAT] [--save] [-d|--destination DESTINATION] [-c|--contractor]`

This command allows you to dump a list of all commands with their description and help.
For more details on using this to update the CLI documentation, check here: https://github.com/Automattic/team51-cli/wiki

### Arguments

#### `command`

The command to execute

* Is required: yes
* Is array: no
* Default: `NULL`

### Options

#### `--format|-f`

The format to use (md, txt, json, xml)

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `'md'`

#### `--save`

Save the output to a file

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--destination|-d`

The path to save the output to (Only applies if --save option is set)
If an extension isn't specified, it will be added automatically based on the format (e.g., 'dump-commands --format=json --destination=myfile' will output to myfile.json

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `'/Users/taco/code/team51-cli.wiki/team51-commands'`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`front-create-export`
---------------------

Creates an export request in Front for all messages or messages within a specific timeframe.

### Usage

* `front-create-export [--start-date [START-DATE]] [--end-date [END-DATE]] [-c|--contractor]`

This command creates an export request in Front. Exports take some time to process, use the `team51 front-list-exports` command to see all available exports and their statuses.

### Options

#### `--start-date`

The Start Date in YYYY-MM-DD format

* Accept value: yes
* Is value required: no
* Is multiple: no
* Default: `NULL`

#### `--end-date`

The End Date in YYYY-MM-DD format

* Accept value: yes
* Is value required: no
* Is multiple: no
* Default: `NULL`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`front-get-export`
------------------

Get the status and download link of a Front export.

### Usage

* `front-get-export [--export-id EXPORT-ID] [-c|--contractor]`

Use this command to get an export from Front. Use Command + Click on the filename to download the export.

### Options

#### `--export-id`

The export id.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`help`
------

Display help for a command

### Usage

* `help [--format FORMAT] [--raw] [-c|--contractor] [--] [<command_name>]`

The help command displays help for a given command:

  php /usr/local/bin/team51 help list

You can also output the help in other formats by using the --format option:

  php /usr/local/bin/team51 help --format=xml list

To display the list of available commands, please use the list command.

### Arguments

#### `command_name`

The command name

* Is required: no
* Is array: no
* Default: `'help'`

### Options

#### `--format`

The output format (txt, xml, json, or md)

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `'txt'`

#### `--raw`

To output raw command help

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`jetpack-enable-sso`
--------------------

Activates Jetpack SSO module and enables two-factor authentication.

### Usage

* `jetpack-enable-sso [-c|--contractor] [--] <site-domain>`

Use this command to enable the SSO module and two-factor authentication option in a single step. This command requires a Jetpack site connected to the a8cteam51 account.

### Arguments

#### `site-domain`

The domain of the Jetpack connected site.

* Is required: yes
* Is array: no
* Default: `NULL`

### Options

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`jetpack-module`
----------------

Enable/disable Jetpack modules for a site.

### Usage

* `jetpack-module [-c|--contractor] [--] <site-domain> <module> <setting>`

Use this command to enable/disable Jetpack modules. This command requires a Jetpack site connected to the a8cteam51 account.

### Arguments

#### `site-domain`

The domain of the Jetpack connected site.

* Is required: yes
* Is array: no
* Default: `NULL`

#### `module`

The desired Jetpack module.

* Is required: yes
* Is array: no
* Default: `NULL`

#### `setting`

enable/disable

* Is required: yes
* Is array: no
* Default: `NULL`

### Options

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`jetpack-module-list`
---------------------

Shows status of Jetpack modules on a specified site.

### Usage

* `jetpack-module-list [-c|--contractor] [--] <site-domain>`

Use this command to show a list of Jetpack modules on a site, and their status. This command requires a Jetpack site connected to the a8cteam51 account.

### Arguments

#### `site-domain`

The domain of the Jetpack connected site.

* Is required: yes
* Is array: no
* Default: `NULL`

### Options

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`jetpack-sites-with`
--------------------

Searches Team 51 sites for a specified Jetpack module based on its status.

### Usage

* `jetpack-sites-with [-c|--contractor] [--] <module-slug> [<module-status>]`

Use this command to find and show a list of sites where a particular Jetpack module is on or off. This command requires a Jetpack site connected to the a8cteam51 account. Usage Example: team51 jetpack-sites-with adwords on

### Arguments

#### `module-slug`

The slug of the Jetpack module to search for.

* Is required: yes
* Is array: no
* Default: `NULL`

#### `module-status`

The status of the Jetpack module to search for.

* Is required: no
* Is array: no
* Default: `NULL`

### Options

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`list`
------

List commands

### Usage

* `list [--raw] [--format FORMAT] [-c|--contractor] [--] [<namespace>]`

The list command lists all commands:

  php /usr/local/bin/team51 list

You can also display the commands for a specific namespace:

  php /usr/local/bin/team51 list test

You can also output the information in other formats by using the --format option:

  php /usr/local/bin/team51 list --format=xml

It's also possible to get raw list of commands (useful for embedding command runner):

  php /usr/local/bin/team51 list --raw

### Arguments

#### `namespace`

The namespace name

* Is required: no
* Is array: no
* Default: `NULL`

### Options

#### `--raw`

To output raw command list

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--format`

The output format (txt, xml, json, or md)

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `'txt'`

`php-errors`
------------

Pulls the 3 most recent fatal errors from the site's PHP error log.

### Usage

* `php-errors [--raw] [--table] [--limit LIMIT] [-c|--contractor] [--] <site-domain>`

Ex: team51 php-errors asia.si.edu --raw

### Arguments

#### `site-domain`

Site domain/URL (e.g. asia.si.edu).

* Is required: yes
* Is array: no
* Default: `NULL`

### Options

#### `--raw`

You can get an unprocessed dump to stdout of the entire php-errors log by passing --raw.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--table`

Print the results in a table by using --table.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--limit`

You can choose the number of distinct PHP fatals to display with (ex: --limit=10). Default is 3.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`plugin-list`
-------------

Shows list of plugins on a specified site.

### Usage

* `plugin-list [-c|--contractor] [--] <site-domain>`

Use this command to show a list of installed plugins on a site. This command requires a Jetpack site connected to the a8cteam51 account.

### Arguments

#### `site-domain`

The domain of the Jetpack connected site.

* Is required: yes
* Is array: no
* Default: `NULL`

### Options

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`pressable-call-api`
--------------------

Calls the Pressable API directly

### Usage

* `pressable-call-api [--query QUERY] [--method [METHOD]] [--data [DATA]] [--format [FORMAT]] [-c|--contractor]`

Refer to the API docs for more details: https://my.pressable.com/documentation/api/v1

### Options

#### `--query`

The query string for the request. This is everything after "https://my.pressable.com/v1/" in URL. (e.g., "sites/1234"

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--method`

The query type (GET, POST, etc.). Default is GET.

* Accept value: yes
* Is value required: no
* Is multiple: no
* Default: `NULL`

#### `--data`

A JSON string of the data to pass on. (e.g.: {"paginate":true}

* Accept value: yes
* Is value required: no
* Is multiple: no
* Default: `NULL`

#### `--format`

The format of the response output (text, json). Default is json. "text" will dump using the print_r() function.

* Accept value: yes
* Is value required: no
* Is multiple: no
* Default: `'json'`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`pressable-generate-token`
--------------------------

Generates a Pressable token based on Client ID and Client Secret, to be used on config.json

### Usage

* `pressable-generate-token [--client_id CLIENT_ID] [--client_secret CLIENT_SECRET] [-c|--contractor]`

Requires --client_id and --client_secret. This command allows you to generate a Pressable OAuth token for a given API Application Client ID and Client Secret. This allows outside collaborators to have access to Pressable functionality using Team51 CLI.

### Options

#### `--client_id`

The Client ID.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--client_secret`

The Client Secret.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`pressable-grant-access`
------------------------

Grants user access to a Pressable site

### Usage

* `pressable-grant-access [--email EMAIL] [--site [SITE]] [--search [SEARCH]] [-c|--contractor]`

Requires --email and --site. Grants access to a Pressable site, using site ID or site domain.

### Options

#### `--email`

The user email.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--site`

The Pressable site. Can be a numeric site ID or by domain.

* Accept value: yes
* Is value required: no
* Is multiple: no
* Default: `NULL`

#### `--search`

Search for any site by domain.

* Accept value: yes
* Is value required: no
* Is multiple: no
* Default: `NULL`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`pressable-sftp-user`
---------------------

Retrieves SFTP Username for a Pressable site.

### Usage

* `pressable-sftp-user [--email [EMAIL]] [-c|--contractor] [--] <site-id>`

In the future, this command will also be able to connect you directly via SSH or SFTP.

### Arguments

#### `site-id`

Site ID to check.

* Is required: yes
* Is array: no
* Default: `NULL`

### Options

#### `--email`

The email address to check. Defaults to site owner (usually concierge@wordpress.com

* Accept value: yes
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`remove-user`
-------------

Removes a Pressable collaborator and WordPress user based on email.

### Usage

* `remove-user [--email EMAIL] [--list] [-c|--contractor]`

This command allows you to bulk-delete from all sites a Pressable collaborator and WordPress user via CLI.

### Options

#### `--email`

The email of the user you'd like to remove access from sites.

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--list`

List the sites where this email is found.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`site-list`
-----------

Shows list of public facing sites managed by Team 51.

### Usage

* `site-list [--exclude [EXCLUDE]] [-c|--contractor] [--] [<export>]`

Use this command to show a list of sites and summary counts managed by Team 51.

### Arguments

#### `export`

Optional.
Exports the results to a csv or json file saved in the team51-cli folder as sites.csv or sites.json.
Example usage:
site-list csv-export
site-list json-export


* Is required: no
* Is array: no
* Default: `NULL`

### Options

#### `--exclude`

Optional.
Exclude columns from the export option. Possible values: Site Name, Domain, Site ID, and Host. Letter case is not important.
Example usage:
site-list csv-export --exclude='Site name, Host'
site-list json-export --exclude='site id,host'


* Accept value: yes
* Is value required: no
* Is multiple: no
* Default: `NULL`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`triage`
--------

Generates a Digest Post of what upcoming Triage issues we have.

### Usage

* `triage [-c|--contractor]`

Scans the triage column to find due dates in the near future.

### Options

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

`update-repository-secret`
--------------------------

Updates GitHub repository secret on github.com in the organization specified with GITHUB_API_OWNER. and project name

### Usage

* `update-repository-secret [--repo-slug REPO-SLUG] [--secret-name SECRET-NAME] [-c|--contractor]`

This command allows you to update Github repository secret or create one if it is missing.

### Options

#### `--repo-slug`

Repository name in slug form (e.g. client-name)?

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--secret-name`

Secret name in all caps (e.g. GH_BOT_TOKEN)?

* Accept value: yes
* Is value required: yes
* Is multiple: no
* Default: `NULL`

#### `--contractor|-c`

Use the contractor config file.

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--help|-h`

Display this help message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--quiet|-q`

Do not output any message

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--verbose|-v|-vv|-vvv`

Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--version|-V`

Display this application version

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--ansi`

Force ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-ansi`

Disable ANSI output

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`

#### `--no-interaction|-n`

Do not ask any interactive question

* Accept value: no
* Is value required: no
* Is multiple: no
* Default: `false`