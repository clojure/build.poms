org.clojure parent POMs
========================================

This project defines a parent Maven Project Object Model (POM) for
projects contributed to Clojure.


What does this POM do?
========================================

The pom.xml file of this project defines a common configuration
baseline for libraries contributed to Clojure, including:

* Build properties
  * `clojure.version` defined to be the most recent release of Clojure
    * This may be an alpha or beta release
    * This may be changed on the Maven command line to test with different versions
  * `clojure.warnOnReflection` sets the `*warn-on-reflection*` flag during compilation
    * Defaults to false
    * This may be changed on the Maven command line to test with `*warn-on-reflection*` true
  * `clojure.source.dir` and `clojure.testSource.dir` default to `src/main/clojure` and `src/test/clojure`
  * `project.build.sourceEncoding` set to UTF-8
  * `project.build.outputTimestamp` set to the last git commit time for reproducible builds
* License set to EPL 1.0
* Build plugin configuration
  * maven-source-plugin
    * Generates and attaches a sources JAR
  * build-helper-maven-plugin
    * Adds src/main/clojure to the source and resource directories for the project
    * Adds src/test/clojure to the test source and test resource directories for the project
    * Ensures sources will be recognized by other plugins and copied to the output JAR
  * com.theoryinpractise:clojure-maven-plugin
    * AOT-compiles all .clj sources as a syntax check
    * Does *not* include any AOT-compiled .class files in the output JAR
    * Runs tests defined with clojure.test
    * Does *not* AOT-compile test .clj sources
  * maven-compiler-plugin
    * Sets Java source and target version to 1.8
    * Sets Java source file encoding to UTF-8
  * maven-release-plugin
    * Prevents tags and other changes from being pushed to Git when a release build fails
    * Tags releases as `v<version>`
  * central-publishing-maven-plugin
    * Deploys to Maven Central via the Sonatype Central Portal (auto-publishes)
  * git-commit-id-maven-plugin
    * Captures git commit info (used for `project.build.outputTimestamp`)
    * Writes `git.properties` into the build output directory
  * maven-gpg-plugin (in the `sign` profile)
    * Sign artifacts prior to deployment
* Dependencies
  * Adds dependency on a Clojure release defined by the `clojure.version` property


What do contrib projects need to do?
========================================

Unless they have special build requirements such as `gen-class`,
contrib projects should only require three things:

* Clojure sources in `src/main/clojure/`
* Test sources using clojure.test in `src/test/clojure/`
* A pom.xml file that looks like example-project-pom.xml
