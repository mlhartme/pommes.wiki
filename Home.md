# Pommes

Pommes is a pom database tool. It's a command line tool with commands to
* crawl svn and add matching poms to the database
* search the database by coordinates, dependencies or svn location 
* perform bulk-svn operations, e.g. checkout all trunks

The database is a Lucene database.

## Setup

Prerequisites
* Java 7 or higher
* Linux or Mac

### Install the application

* download the latest`application.sh` file from [maven central](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22net.oneandone%22%20AND%20a%3A%22pommes%22) 
* save it with names `pommes` into a directory that's in your path; make sure it's executable
* test it by running `pommes version`, it should print the version information
* define a `goto` shell function

      goto () 
      { 
          pommes goto $1 || return 1;
          source ~/.pommes.goto
      }


### Setup database

Use `pommes database-add https://svn.mycompany.org/` to add your poms to the database.
Now you're ready to use pommes on your machine.

Optionally, you can also setup a global database, so others can use it too. 
In this case, define an environment variable POMMES_GLOBAL pointing to a zip file in a webdav location and run you database command with the `-upload` option. Other users (with the same POMMES_GLOBAL environment variable) on other machines automatically download this file and thus share the same database.

You might want to setup a cronjob to run this automatically every night. You can also add post-commit hooks to trigger database-add (and database-remove) calls after every pom.xml change.

## Usage

### Searching

Find projects whose coordinates or origin (i.e. svn location) contains =sushi=:

`pommes find sushi`

To list all projects in the database, you can use

`pommes find ""`

You can find all projects that use sushi as a dependency:

`pommes users net.oneondone:sushi`

### Mounting

Pommes maintains a list of mount points (in `~/.pommes.fstab`) to provide bulk-svn operations. 

## Usage message

    $ pommes
    Pom database.

    Usage:
      'pommes' ['-v'|'-e'] command sync-options args*

    search commands
      'find' query          print projects matching this query
      'users' '-all'? '-branch'? gav?
                            print projects that use the specified artifact as a dependency of parent;
                            use -branch to search in branch projects only
                            use -all to search all projects; default is to search trunk projects only
                            (gav defaults to current project)

    mount commands
      'mount' query         checkout matching projects; skips existing checkouts;
                            offers selection before changing anything on disk;
      'umount' '-stale'? root?
                            remove (optional: stale) checkouts under the specified root directory;
                            a checkout is stale if the project has been removed from the database;
                            offers selection before changing anything on disk;
                            checks for uncommitted changes before selection
      'list' root?          print all checkouts under the specified directory with status markers:
                            C - checkout url does not match url configured by fstab
                            ? - checkout has no configured url configured by fstab
      'goto' query          offer selection of matching project and checks it out when necessary

    database commands
      'database-clear'      creates a new empty database
      'database-add' url* '-noBranches'?
                            add projects found under the specified urls to the database;
                            overwrites projects with same origin;
                            use '-' pattern to exclude from the url before
      'database-remove' url*
                            remove all documents prefixed with one of the specified urls

    other commands
      'fstab-add' url directory
                            add an entry to fstab; create directory if it does not exist

    sync options            how to sync between global and local database
      default behavior      download global database once a day; no uploads
      '-download'           download global database before command execution
      '-noDownload'         no download of global database
      '-upload'             upload local database after command execution

    query syntax
      query     = term ('+' term)* | lucene
      term      = substring | gav | dep | origin
      substring = STR             ; substring in gav OR origin
      gav       = ':' STR         ; substring match in groupId:artifactId:version
      dep       = ':-' STR        ; substring match in dependnecy or parent
      origin    = '@' STR         ; substring match in origin
      context   = '^ DIR          ; prefix match in origin DIR
      lucene    = '%' STR         ; Lucene Query Syntax

    environment:
      POMMES_GLOBAL         url pointing to global database zip file

    Home: https://github.com/mlhartme/pommes
