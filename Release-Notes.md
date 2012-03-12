# Release Notes
## Release 1.0.0 (In Progress)

This release is focused on testing and bug fixes.

### New Features

The following features have been added and tested for this release:

* 

### Bug Fixes

* 

### In-Flight Features

* None

### Known Bugs

The following bugs are known and will be fixed in future releases:

* The author value for the feed is not displayed

----
## Release 0.11.0 (3/2/2012)

This release is mainly focused on adding the read oldest entry ID functionality to the Atom Hopper code, testing and bug fixes.

### New Features

The following features have been added and tested for this release:

* Added the ability to get the oldest entry from the feed data
* Modified the RPM build to not overwrite existing configuration files
* Documented how to setup Atom Hopper with multiple databases with multiple feeds
* Log4j.properties file is now read from **/etc/atomhopper** and the log file stores to **/var/log/atomhopper.log**
* General RPM clean-up (several scriptlets removed)
* Update parent POM with latest H2 release

### Bug Fixes

* (FIXED) Issue with forward paging not ordering the entries correctly
* (FIXED) Issue with the current marker not being present in backward paging

### In-Flight Features

* None

### Known Bugs

The following bugs are known and will be fixed in future releases:

* The author value for the feed is not displayed

----

## Release 0.10.1 (2/14/2012)

This release is mainly focused on testing and bug fixes.

### New Features

The following features have been added and tested for this release:

* Changed the file permissions on the RPM build to 644 from 755

### Bug Fixes

* Issue when using the same feed name with differing namespaces has been fixed

### In-Flight Features

* None

### Known Bugs

The following bugs are known and will be fixed in future releases:

* The author value for the feed is not displayed

----

## Release 0.10.0 (2/3/2012)

This release is mainly focused on packaging updates and bug fixes.

### New Features

The following features have been added and tested for this release:

* Added a clean up script to remove old entries
* GitHub ReadMe and Wiki were updated with latest information

### Bug Fixes

* (FIXED) The self referencing ATOM entry link doesn't support HTTPS configurations

### In-Flight Features

* None

### Known Bugs

The following bugs are known and will be fixed in future releases:

* The author value for the feed is not displayed

----
## Release 0.9.13 (1/24/12)

This release is mainly focused on packaging updates and bug fixes.

### New Features

The following features have been added and tested for this release:

* Moved the application.context.xml file to /etc/atom-hopper to keep all config files in a consistent location.

### Bug Fixes

* None

### In-Flight Features

* None

### Known Bugs

The following bugs are known and will be fixed in future releases:

* The author value for the feed is not displayed
* The self link doesn't support HTTPS configurations

----
## Release 0.9.9 through Release 0.9.12 (1/11/2012 through 1/24/2012)

These releases involved changes and testing for the build.

----
## Release 0.9.8 (1/11/2012)

Release 0.9.8 is mainly focused on packaging updates and bug fixes.

### New Features

The following features have been added and tested for this release:

* Updated dependencies with the latest versions
* Added documentation back into build
* Synched POM versions (for Jenkins build machine)

### Bug Fixes

* None

### In-Flight Features

* None

### Known Bugs

The following bugs are known and will be fixed in future releases:

* The author value for the feed is not displayed

----

## Release 0.9.7 (1/6/2012)

Release 0.9.7 is mainly focused on removing the ascending feed order configuration (not compliant with the ATOM spec) and getting the RPM ready for field testing.

### New Features

The following features have been added and tested for this release:

* Removed ASC order configuration
* Modified the RPM to match the custom built Apache Tomcat 7 RPM

### Bug Fixes

* None

### In-Flight Features

* None

### Known Bugs

The following bugs are known and will be fixed in future releases:

* The author value for the feed is not displayed

----
## Release 0.9.6 (1/5/2012)

Release 0.9.6 is mainly focused on bug fixes.

### New Features

The following features have been added and tested for this release:

* No new features are planned for this release.

### Bug Fixes

* FIXED: Changing the servlet URL Pattern value from the default of /\* causes the ATOM entry self links to be incorrect
* FIXED: When getting the feed page from the Hibernate data adapter there was no query criteria on the feed name (affects scenarios with multiple feeds)
* FIXED: Criteria to query on feed name was not being applied to the getFeedPage method

### In-Flight Features

* None

### Known Bugs

The following bugs are known and will be fixed in future releases:

* The author value for the feed is not displayed

----
## Release 0.9.5 (12/19/2011)

Improved database read/write speed of Atom entries.&nbsp; Tested against H2, MySQL and Postgresql databases.&nbsp; Some [preliminary benchmarks](https://github.com/rackspace/atom-hopper/wiki/Testing-and-Performance-Metrics) have been completed.

### New Features

* None

### Known Bugs

The following bugs are known and will be fixed in future releases:

* The author value for the feed is not displayed
* Changing the Servlet URL Pattern value from the default of /\* causes the ATOM entry self links to be incorrect

----
## Release 0.9.4 (11/23/2011)

----
## Release 0.9.3 (11/1/2011)

Updates: made category search case insensitive, debian package build, browser UI, and minor bug fixes.
 
----
## Release 0.9.2 (10/7/2011)

Updates: Minor issue fixed with a single operator on the query string but no search criteria specified, added C3P0 connection pooling to Hibernate.

----
## Release 0.9.1 (9/30/2011)

Updates to Release 0.9. Includes: bug fixes, weak eTag support, the ability to add categories and query/filter on those categories, ordering the ATOM feed (LIFO, FIFO), support for JSON feed returns, and the update of the default Jetty server (for the standalone version) to the final Jetty 8.x release.

----
## Release 0.9.0 (9/16/2011)

Updates to Release 0, includes bug fixes.

----
## Release 0 (9/5/2011)

Release 0, used for initial testing.

# Version Number Methodology

The version numbers consist of three parts: major.minor.patch

**Major** The major number is the first integer in the version string. Changes in the major number typically indicate a
    significant change in the code base and/or end-user
    functionality. Major changes are not necessarily backwards compatible.

**Minor** new features, feature improvements.
**Patch** Bug: bug releases.