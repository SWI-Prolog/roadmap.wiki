# Docker images

[Docker](http://docker.com) is a great tool for deploying servers.  It is particularly useful for SWI-Prolog as it allows us to distribute an up-to-date version that runs on any platform.  There is an _organization_ page at
https://hub.docker.com/u/swipl/, currently owned by Jan Wielemaker and Michael Hendricks.  The aim is
to collect relevant docker images there.  The question is how to organise that?

Michael has created `mndrix/swipl` on docker.com, which contains a complete default build of swipl-devel.git, updated after every release.  This is a nice basis and is now moved to [swipl/swipl](https://hub.docker.com/r/swipl/swipl/) with the following modifications:

  - Added `db`, `odbc` and `space` packages
  - Do not version the SWI-Prolog installation directory

My first aim is to have docker images for [ClioPatria](http://cliopatria.swi-prolog.org) and [SWISH](http://swish.swi-prolog.org).  There are many options for configuring these systems though and I'm unsure how to pursue with that:

  - Run services anonymously or authenticated.  In the latter case
    - Setup HTTPS, including certificates
    - Setup users and passwords
  - Add additional libraries/packs.  Some examples:
    - prosqlite
    - bio_db
    - rocksdb
    - HDT
    - regex
    - ...

## Providing packages

There are some options for providing packs:

  1. Have a plain version and an **XL** version that has many packs added.
  2. Create a docker image per packs or for a collection of packs that provide
     their pack directory as a _volume_ and use `--volumes-from` to add them.
  3. Provide merely a skeleton `Dockerfile` and let the user specify the
     desired packs and build a specific image.
   