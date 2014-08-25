# Pom Database

Pommes is a database for pom files. You usually setup automatic updates from svn and can then use `pommes` to projects and perform bulk-svn operations.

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

---+++ Mounting

Pommes maintains a list of mount points (in =~/.pommes.mounts=) to provide bulk-svn operations. 
Use the mounting commands =mount=, =umount= and =remount= to maintain this list and the corresponding checkouts.

---++ Usage message

    mhm@walter ~/Projects/sales/tools/pommes $ pomes
    Pom database. 
    
    Usage: 
      'pommes' ['-v'|'-e'] command args*
    search commands
      'find' substring      prints projects who's coordinates or scm url contains substring
      'query' query         prints projects matching the specified lucene query
      'users' gav?          prints projects that use the specified artifact (gav defaults to current project)
    mount commands
      'mount' ('-match' str)? url dir? 
                            adds a new mount point with checkouts of all trunks under the specified url;
                            dir default to current directory;
                            asks before changing anything on your disk
      'umount' dir?         removes all mount points and checkouts under dir (default is current directory)
                            asks before changing anything on your disk
      'remount' dir?        checks all mount points under dir (default is current directory) for projects
                            added to - or removed from - the registry and add - or removes - checkouts;
                            asks before changing anything on your disk
    svn commands
      'status' dir?         check checkouts under the specified directory against svn.
      'update' dir?         updates checkouts under the specified directory form svn
    database commands
      'database-clear'
                            creates a new empty database
      'database-add' url*
                            adds projects found under the specified urls to the database;
                            use '-' pattern to exclude from the url before;
                            (urls default to all ciso urls if not specified)
      'database-remove' url*
                            removes all documents prefixed with one of the specified urls
    
    update options (for all aearch and database commands:
      default behavior      one read update from global database per day, no write updates to the global database
      '-global'             perform read/write update from/to global database
      '-local'              neither read- nor write updates from/to global database
    
    environment:
      POMMES_GLOBAL         where to store the global database file.
    
    Home: https://github.com/mlhartme/pommes

