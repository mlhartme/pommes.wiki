# Pommes

Pommes is a pom database tool. It's a command line tool with commands to
* crawl svn and add matching pom file to the database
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
* try running `pommes version`, it should print the version information
* define a shell `goto` shell function


      goto () 
      { 
          pommes goto $1 || return 1;
          source ~/.pommes.goto
      }


### Setup database

Use `pommes database-add https://svn.mycompany.org/` to add your poms to the database.
Now you're ready to use pommes on your machine.

Optionally, you can also setup a global database, so others can use it too. 
In this case, define an environment variable POMMES_GLOBAL pointing to zip file in a webdav location and run you database command with the `-upload` option to get the database automatically uploaded to this location. Other users on other machines automatically download this file and this share the same database.

You might want to setup a cronjob to run this automatically every night. You can also add post-commit hooks to trigger database-add call immediatly.

## Usage

### Searching

Find projects whose name contains =sushi=:

`pommes find sushi`

To list all projects in the database, you can use

`pommes find ""`

You can find all projects that use sushi as a dependency:

`pommes users net.oneondone:sushi`

All search commands have a =-checkout= option to print the location of the search result on your hard disk instead of it's coordinates.
E.g.

`pommes users -checkout net.oneondone:jasmin:3.0.7`

prints a list of directories. It yields an error if one of the search results is not on your disk. If you have multiple checkouts for a search result, all of them will be printed.

### Mounting

Pommes maintains a list of mount points (in =~/.pommes.mounts=) to provide bulk-svn operations. 
Use the mounting commands =mount=, =umount= and =remount= to maintain this list and the corresponding checkouts.

## Usage message

    mhm@walter ~/Projects/sales/tools/pommes $ pomes
    Pom database. 

    Usage: 
      'pommes' ['-v'|'-e'] command args*
    search commands
      'find' query          prints projects matching this query
      'users' '-all'? '-branch'? gav?
                            prints projects that use the specified artifact as a dependency of parent
                            use -branch to search in branch projects only
                            use -all to search all projects; default is to search trunk projects only
                            (gav defaults to current project)
    mount commands
      'mount' ('-match' query)? root?
                            mounts all matching projects under the specified root directory;
                            directory defaults to the current directory; skips existing checkouts;
                            asks before changing anything on your disk;
      'umount' '-stale'? root?
                            removes all or stale checkouts under the specified root directory;
                            fails for checkouts with uncommitted changed;
                            a checkout is stale if the project has been removed from the database;
                            asks before changing anything on your disk
      'status' root?        prints all checkouts under the specified directory, along C or ? markers
      'goto' query          prompts to select a matching project and checks it out when necessary
    database commands
      'database-clear'
                            creates a new empty database
      'database-add' url* '-withBranches'?
                            adds projects found under the specified urls to the database;
                            use '-' pattern to exclude from the url before;
                            (urls default to all ciso urls if not specified)
      'database-remove' url*
                            removes all documents prefixed with one of the specified urls

    update options (for all aearch and database commands:
      default behavior      one read update from global database per day, no write updates to the global database
      '-global'             perform read/write update from/to global database
      '-local'              neither read- nor write updates from/to global database

    query:
      gav?origin?           optional substring of groupId:artifactId:version 
                            optionally followed WITHOUT BLANK by origin.
      '%' string            for experts: Lucene query
    origin:
      '@' substring         substring in svn url of this project, default is trunk

    environment:
      POMMES_GLOBAL         where to store the global database file.