# Release Notes

## Release 0.9.8 (1/11/2012)

Release 0.9.8 is mainly focused on adding the ability to split reads/writes to database servers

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

Improved database read/write speed of Atom entries.&nbsp; Tested against H2, MySQL and Postgresql databases.&nbsp; Some [preliminary benchmarks|https://wiki.mosso.com/display/CT/Testing+and+Performance+Metrics] have been completed.

### New Features

* None

### Known Bugs

The following bugs are known and will be fixed in future releases:

* The author value for the feed is not displayed
* Changing the Servlet URL Pattern value from the default of /\* causes the ATOM entry self links to be incorrect
