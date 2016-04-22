# Pommes

Pommes is a project database tool. It's a command line tool with commands to
* crawl svn and add matching projects to the database
* search the database by coordinates, dependencies or svn location 
* perform bulk-svn operations, e.g. checkout all trunks

Pommes supports Maven projects with a pom.xml file and php projects with a composer.json file. Note that php support is very basic. The name Pommes stands for "many poms".

The database is a Lucene database.

## Setup

Prerequisites
* Java 8 or higher
* Linux or Mac

Install the application
* download the latest`application.sh` file from [maven central](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22net.oneandone%22%20AND%20a%3A%22pommes%22) 
* save it with name `setup-pommes` and make sure it's executable
* add 

        eval "`setup-pommes`" 

  to your shell initialization (e.g. `.bashrc`)
* restart your shell
* test it by running `pommes`, you should get a usage message listing available commands

Current Limitations
* multi-module projects are not handles properly: only the top-level pom is added to the database.

## Database commands

Pommes provides three commands to modify the database: `database-add` and `database-remove` to add/remove projects, and `database-clear` to remove all projects.

Use `pommes database-add https://svn.mycompany.org/some/path` to crawl the specified svn url and add the resulting projects to your database. After that, you're ready to use pommes on your machine. E.g. you can use `pommes find ""` to list all projects in the database. Note that `database-add` overwrites projects already in the database, so you don't get duplicate projects from duplicate add commands.

By default, database commands modify your local database only. In addition, you can setup a global database, so others can use it, too. In this case, define an environment variable `POMMES_GLOBAL` and point it to a zip file in a webdav location. Then run your database commands with the `-upload` option to modify both the local and the global database. Other users on other machines – with the same `POMMES_GLOBAL` environment variable – automatically initialize their local database from the global one.

You might want to setup a cron job to fill your database automatically every night. Alternatively, you can setup post-commit hooks to trigger `database-add` and `database-remove` calls after each committed pom.xml modification.

## Find Command

Pommes stores three fields for every project added to the database:
* origin: the svn url of the project file (pom.xml or composer.json)
* gav: groupId:artifactId:version coordinates of the project
+ dependencies: coordinates of all direct dependencies and the parent.

Start with `pommes find foo`, it lists all projects that have a `foo` substring in their origin or gav.

Next, you can search for specific fields:
* `pommes find @bar` lists projects with a `bar` substring in their origin
* `pommes find :baz` lists projects with a `baz` substring in their gav.
* `pommes find :-abc` lists projects with an `abc` substring in their dependencies or parent.

Finally, you can combine queries with `+`. For example
* `:-sushi+@/trunk/` lists trunk projects that have a sushi dependency. 
* `:=sushi+@trunk` same as before, but also matches projects with origins like `.../trunk-old/...`
* `:=sushi+trunk` same as before, but also matches projects whose coordinates contain `trunk`

## Mount commands

You can use mount commands to perform bulk-svn operations like checking out all trunks.

### fstab 

Before you can use mount commands, you have to create a file `~/.pommes.fstab` in your home directory. This file contains a list of mount points to configure where you want checkouts to show up on your disk. For example

    https://svn.first.org/some/path` /home/foo/pommes/first
    https://svn.second.com/other/path` /home/foo/pommes/second

configures Pommes to checkout projects from `https://svn.first.org/some/path` into the `first` directory, and checkouts from `https://svn.second.com/other/path` into the `second` directory. For example, a project in 'https://svn.first.org/some/path/apps/foo' would be checked out to `/home/foo/pommes/first/apps/foo`

You can edit this file manually, or – if you just want to add a new mount point – you can use `pommes fstab-add url directory`.

Pommes allows to have multiple mount points for that same svn url, as long as they point to different directories. However, it's forbidden to use the same directory or (direct or indirect) subdirectories already used in other mount points.

### Mount

`pommes mount @/trunk/` checks out all trunks. Note that you'll get an error message if you have matches without a mount point configured.

Before changing anything on your disk, the mount command presents a selection of the checkouts to perform, and you can pick one, multiple (separated with blanks) or all of them. Or you can abort.

If a checkout already exists on your disk, it is not touched. This is useful to checkout newly created projects by just re-running your mount command.

### Umount

The `umount` command is equivalent to removing checkouts from your disk with `rm -rf`, but it also checks for uncommitted changes before changing anything. Similar the 'mount' command, it asks before changing anything on your disk.

In addition, you can use the `-stale` option to remove only checkouts that have been removed from the database. For example, if you have all trunks checked out under `/home/foo/trunk`, you can run `pommes umount -stale /home/foo/trunk` to remove checkouts that are no longer used.

## Usage message

    $ pommes
    Project database tool. 
    
    Usage: 
      'pommes' ['-v'|'-e'] command sync-options args*
    
    search commands
      'find' ('-format' str)? query
                            print projects matching this query;
                            format string supports the following place holder:
                            %g gav   %o origin  %d dependencies  %c checkouts;
                            place holders can be followed by angle brackets to filter for
                            the enclosed substring or variables
      'users'
                            print projects that have a dependency to the current project;
                            same as 'pommes find -format "%g @ %o -> %d[%ga]" :-=ga=+@trunk 
    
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
      'goto' query          offer selection of matching project, check it out when necessary, 
                            and cd into the checkout directory
    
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
      dep       = ':-' STR        ; substring match in dependency or parent
      origin    = '@' STR         ; substring match in origin
      lucene    = '%' STR         ; Lucene Query Syntax
    and STR may contain the following variables:
      =gav=     = coordinates for current project
      =ga=      = group and artifact of current project
      =svn=     = svn location for current directory
    
    examples:
      pommes find :foo+@trunk                   # projects with foo in they gav and trunk in their origin
      pommes find :-slf4j                       # projects with a dependency to slf4j
      pommes find -format %g :-slf4j            # same, but only print gav of the matches
      pommes find -format %d[slf4j] :-slf4j     # same, but only print the matched dependency
    
    environment:
      POMMES_GLOBAL         url pointing to global database zip file
    