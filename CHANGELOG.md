
## Change log
----------------------

Version 2.7-SNAPSHOT
-------------

ADDED:

- GeoHashExtensions#isValid(String) checks a geohash without an exception: true if every method
  that takes a geohash accepts it, false if it is null, empty or contains an invalid character

CHANGED:

- GeoHashExtensions throws an IllegalArgumentException with the offending character and its index
  for a geohash with a character outside the geohash alphabet, instead of a NullPointerException
  in decode or an ArrayIndexOutOfBoundsException in getAdjacent (#37)
- GeoHashExtensions#getAdjacent no longer returns a wrong cell for a geohash with an invalid
  character before the last one, it throws an IllegalArgumentException
- GeoHashExtensions#getAdjacent throws an IllegalArgumentException that lists the valid directions
  for an unknown direction, instead of a NullPointerException (#37)
- GeoHashExtensions#getAdjacent(String, String...) validates the geohash also when no direction is
  given, and throws an IllegalArgumentException for a null directions array
- geohash arguments are case insensitive everywhere: decode, decodeAndRound, getLatitude,
  getLongitude and new GeoHashPoint(String) accept upper case like getAdjacent already did
- the message for a null or empty geohash is "Argument geohash should not be null or empty." in
  all methods
- new GeoHashPoint(String) decodes the geohash once instead of twice
- javadoc of GeoHashExtensions documents the IllegalArgumentException of every method that takes a
  geohash
- Travis CI removed (.travis.yml and its badges), the CI runs on GitHub Actions; the coverage for
  the Codecov badge is uploaded from GitHub Actions now
- dead badges and links in README.md: Coveralls removed (never set up), the OSSRH and
  maven-badges.herokuapp.com badges replaced with Maven Central badges, the javadoc.io badges ask
  for jgeohash-core and jgeohash-geoip instead of the nonexistent artifact jgeohash
- CI caches the Gradle distribution and dependencies between runs, and uses actions/checkout
  v7.0.1 instead of v2
- jgeohash-geoip no longer puts testng on the runtime classpath of its users (jcommons-lang
  declared it as a compile dependency), and lifts commons-lang3 to 3.18.0, commons-io to 2.14.0
  and commons-beanutils to 1.11.0, which jcommons-lang pulled in with known vulnerabilities
- known vulnerable transitive dependencies of the tests (jackson, classgraph, commons-beanutils)
  and of the build plugins (xstream, plexus-utils, spring-core) lifted to fixed versions that run
  on JDK 8; update of testng version to 7.5.1

Version 2.6
-------------

ADDED:

- gradle as build system
- new barcode images for several crypto addresses

CHANGED:

- removed maven related files
- changed project nature from maven to gradle nature
- update of jcommons-lang version to 5.2.2
- update of test-objects version to 5.3
- update of silly-collections version to 8.4
- dependency jobject-evaluate replaced with jobj-contract-verifier
- new launch scripts for ide intellij created

Version 2.5.2
-------------

CHANGED:

- update of parent version to 4.4
- update of jcommons-lang version to 5.1
- update of jobject-extensions version to 2.5
- update of silly-collections version to 5
- update of silly-collections version to 5
- update of dependency test-objects version to 5
- removed exclusions from dependency jcommons-lang

Version 2.5.1
-------------

CHANGED:

- update of parent version to 4.2
- update of jcommons-lang version to 5
- update of jobject-extensions version to 2.3
- update of silly-collections version to 4.35
- moved dependencies from parent to the specific jgeohash-geoip project
- added exclusions to unneeded transitive dependencies from dependency jcommons-lang

Version 2.5
-------------

ADDED: 

- new test dependency of test-objects
- new test dependency of silly-collections

CHANGED:

- update of parent version to 3.11
- removed unneeded .0 at the end of version
- unit tests extended for improve code coverage

Version 2.4.0
-------------

ADDED: 

- Note section added

CHANGED:

- update of java parent version
- moved changelog to its own file

Version 2.3.0
-------------
- Created new module projects. jgeohash-core and jgeohash-geoip

Version 2.0.0
-------------
- JDK version upgraded to version 8.

Version 1.4.6
-------------
- Added project to sonatype repository.
- Added project to continous integration: https://travis-ci.org/astrapi69/jgeohash
- Added project to flattr.com: https://flattr.com/thing/4067696/astrapi69jgeohash-on-GitHub

Version 1.4.5
-------------
Gets the geohash from the given ip address
added dependency for geoip-api

Version 1.4.3
-------------
Extend functionality to calculate distance from two Points, Positions, coordinate values(latitude, longitude) or two geohash values in meters.
Created a new class for keeping data of the neighbors cells from the given geohash to cardinal directions for the first and second ring region.


Version 1.4.2
-------------
Added new interface Position for the class Point.

Created new class that calculates distance from two Points or two geohash values in km or miles.


Version 1.4.1
-------------

Added method to get getAdjacent from multiply directions.

Added functionality for get first and second ring neighbors from a geohash cell.


