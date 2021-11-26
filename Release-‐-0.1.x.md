## List of Commands
- [New](#new)
  - [Command](#command)
  - [Controller](#controller)
  - [Middleware](#middleware)
  - [Migration](#migration)
  - [Model](#model)
  - [Module](#module)
  - [Project](#project)
- [Version](#version)

## New
Used to create a new project or component:
- [command](#command)
- [controller](#controller)
- [middleware](#middleware)
- [migration](#migration)
- [model](#model)
- [module](#module)
- [project](#project)

**Flags**

| Flag     | Shorthand | Description     | Example | Required? (Y/N) |
|----------|-----------|-----------------|---------|-----------------|
| `--help` | `-h`      | Help for `add`. | `-h`    | N               |

**Examples**
```sh
xalwart new --help
```

### Command
Used to create a new command component.
Command files will have a snake case value of the `name` flag as names by default.

**Flags**

| Flag          | Shorthand | Description                      | Example          | Required? (Y/N) |
|---------------|-----------|----------------------------------|------------------|-----------------|
| `--file`      | `-f`      | Custom file name of new command. | `-f dump`        | N               |
| `--help`      | `-h`      | Help for `command`.              | `-h`             | N               |
| `--name`      | `-n`      | Name of a new command.           | `-n DumpModules` | Y               |
| `--overwrite` | `-o`      | Overwrite files if exist.        | `-o`             | N               |
| `--root`      | `-r`      | Root path for a new command.     | `-r ./commands`  | N               |

**Examples**
```sh
xalwart new command --name DumpModules
xalwart new command -n RunServer -f run -o
```

### Controller
Used to create a new controller component.
Controller files will have snake case `{name_flag}_controller` as names by default.

**Flags**

| Flag          | Shorthand | Description                         | Example            | Required? (Y/N) |
|---------------|-----------|-------------------------------------|--------------------|-----------------|
| `--file`      | `-f`      | Custom file name of new controller. | `-f index`         | N               |
| `--help`      | `-h`      | Help for `controller`.              | `-h`               | N               |
| `--name`      | `-n`      | Name of a new controller.           | `-n Products`      | Y               |
| `--overwrite` | `-o`      | Overwrite files if exist.           | `-o`               | N               |
| `--root`      | `-r`      | Root path for a new controller.     | `-r ./controllers` | N               |

**Examples**
```sh
xalwart new controller --name products
xalwart new controller -n Index -f index -o
```

### Middleware
Used to create a new middleware component.
Middleware files will have a snake case value of the `name` flag as names by default.

**Flags**

| Flag            | Shorthand | Description                                           | Example                     | Required? (Y/N) |
|-----------------|-----------|-------------------------------------------------------|-----------------------------|-----------------|
| `--class-based` | `-c`      | Add class-based middleware instead of function-based. | `-c`                        | N               |
| `--file`        | `-f`      | Custom file name of new middleware.                   | `-f test`                   | N               |
| `--help`        | `-h`      | Help for `middleware`.                                | `-h`                        | N               |
| `--name`        | `-n`      | Name of a new middleware.                             | `-n CustomExceptionHandler` | Y               |
| `--overwrite`   | `-o`      | Overwrite files if exist.                             | `-o`                        | N               |
| `--root`        | `-r`      | Root path for a new middleware.                       | `-r ./middleware`           | N               |

**Examples**
```sh
xalwart new middleware --name CustomExceptionHandler -c
xalwart new middleware -n Test -f index -o
```

### Migration
Used to create a new migration component.
Migration files will have a snake case value of the `name` flag as names by default.

Recommended migration name structure is `{number}_{ShortDescription}`, for example: `001_Initial`.
In this case, the migration class will have the `Migration{number}_{ShortDescription}` name.

**Flags**

| Flag          | Shorthand | Description                        | Example            | Required? (Y/N) |
|---------------|-----------|------------------------------------|--------------------|-----------------|
| `--file`      | `-f`      | Custom file name of new migration. | `-f migration_001` | N               |
| `--help`      | `-h`      | Help for `migration`.              | `-h`               | N               |
| `--initial`   | `-i`      | Mark migration as initial one.     | `-i`               | N               |
| `--name`      | `-n`      | Name of a new migration.           | `-n 001_Initial`   | Y               |
| `--overwrite` | `-o`      | Overwrite files if exist.          | `-o`               | N               |
| `--root`      | `-r`      | Root path for a new migration.     | `-r ./migrations`  | N               |

**Examples**
```sh
xalwart new migration --name 001_CreatedUser
xalwart new migration -n 001_Initial -f migration_001 -o -i
```

### Model
Used to create a new model component.
Model files will have a snake case value of the `name` flag as names by default.

**Flags**

| Flag                  | Shorthand | Description                                                                      | Example            | Required? (Y/N) |
|-----------------------|-----------|----------------------------------------------------------------------------------|--------------------|-----------------|
| `--file`              | `-f`      | Custom file name of new model.                                                   | `-f client_model`  | N               |
| `--help`              | `-h`      | Help for `model`.                                                                | `-h`               | N               |
| `--json-serializable` | `-j`      | Inherit from 'xw::IJsonSerializable' interface and implement 'to_json()' method. | `-j`               | N               |
| `--name`              | `-n`      | Name of a new model.                                                             | `-n Client`        | Y               |
| `--overwrite`         | `-o`      | Overwrite files if exist.                                                        | `-o`               | N               |
| `--root`              | `-r`      | Root path for a new model.                                                       | `-r ./models`      | N               |
| `--table`             | `-t`      | Custom name which will be used for table in SQL database.                        | `-t client_models` | N               |

**Examples**
```sh
xalwart new model --name Client
xalwart new model -n Product -f product_model -o -j
```

### Module
Used to create a new module component.
Module files will have `module` names by default and will be placed in the directory with snake case
name from the value of the `name` flag.

**Flags**

| Flag          | Shorthand | Description                     | Example                 | Required? (Y/N) |
|---------------|-----------|---------------------------------|-------------------------|-----------------|
| `--file`      | `-f`      | Custom file name of new module. | `-f module_config`      | N               |
| `--help`      | `-h`      | Help for `module`.              | `-h`                    | N               |
| `--name`      | `-n`      | Name of a new module.           | `-n api`                | Y               |
| `--overwrite` | `-o`      | Overwrite files if exist.       | `-o`                    | N               |
| `--root`      | `-r`      | Root path for a new module.     | `-r ./SuperProject/src` | N               |

**Examples**
```sh
xalwart new module --name Api
xalwart new module -n core -f config -o
```

### Project
Used to create a new project.

**Flags**

| Flag           | Shorthand | Description                                       | Example           | Required? (Y/N) |
|----------------|-----------|---------------------------------------------------|-------------------|-----------------|
| `--help`       | `-h`      | Help for `project`.                               | `-h`              | N               |
| `--key-length` | `-k`      | Length of secret key to be generated in settings. | `-k 50`           | N               |
| `--name`       | `-n`      | Name of a new project.                            | `-n TestProject`  | Y               |
| `--overwrite`  | `-o`      | Overwrite files if exist.                         | `-o`              | N               |
| `--root`       | `-r`      | Root path for a new project.                      | `-r ./middleware` | N               |
| `--use-orm`    | `-O`      | Use standard ORM, provided by framework.          | `-O`              | N               |
| `--use-server` | `-s`      | Use standard web server, provided by framework.   | `-s`              | N               |
| `--`           | `-`       |                                                   | `-`               | N               |

**Examples**

```sh
xalwart new project -n TestProject
xalwart new project -n SecondProject -k 64 -o -s false
```

## Version
Prints the current version of the CLI.

```sh
xalwart version
```
