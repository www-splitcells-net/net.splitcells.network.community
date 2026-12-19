# Weekly update dependencies
* Issue number: [\#10](https://codeberg.org/splitcells-net/net.splitcells.network.community/issues/10)
# Task Description
Ensure, that the dependencies of all program code (i.e. Java) is up to date.
# Service
* Update `net.splitcells.network.bom` via `bin/repos.dependencies.update` (this is done via the daily CI atm).
* Check for new Java versions and update to it about 3 month after the official release date: https://www.java.com/releases/ and https://jdk.java.net/
* Check for new Maven versions: https://maven.apache.org/docs/history.html
* Test desktop application.
# Tasks
* [ ] Add automatic dependency updates for distro repo as well.
    * [ ] See if toolbox does this for all plugins already.
    * [ ] What about plugins, that are implicitly used as these are used by Maven by default (i.e. the plugin cleaning the workspace)?
* [ ] [Migrate to Maven 4](./2025-09-03-t65-migrate-to-maven-4.md)
* [ ] Add automatic updates for all Maven plugins by adding the plugins to the bom.
    * [ ] `net.splitcells.pom.java.defaults`
    * [ ] `net.splitcells.pom.java.minimal`
    * [ ] `net.splitcells.network.distro`
    * [ ] `net.splitcells.network.distro.java`
    * [ ] `net.splitcells.network.distro.swt`
* [ ] Check if no versions are present in POM-XMLs.
* [ ] Check in program if Java version is new enough. This is relevant, in order to detect vulnerable JVM version.
    * [ ] Establish single source of minimal required JVM version. Provide this version in to Java program.
    * [ ] Check currently used JVM version to the required one.
* [ ] Backup binaries of dependencies, in order to have fall backs in case of
  internet or security problems. For instance, check if version is affected by Java4shell. 
* [ ] Analyze image with AI for security vulnerability.
# Done Tasks
* [x] Make incremental updates work: https://github.com/maveniverse/toolbox/issues/442
* [x] Update JVM version on live server, because of Java4shell.
* [x] Try out toolbox to update all dependencies and plugins: https://maveniverse.eu/docs/toolbox/plugin-documentation/versions-mojo.html
  -> Toolbox is adapted.
    * [x] It does not work: https://fosstodon.org/@splitcells/117496062417701589
    * [x] Using the default selector fixes it.
* [x] Upgrade vert.x manually as it causes errors in daily CI. Is it really trying to just increment vert.x version?
* [x] Update Maven plugins automatically as well.
    * [o] Plugins can be updated by adding these also to the dependency management while using the same property for the plugin version. Verify this with the daily CI.
    * [o] Add all plugins to the dependency management and link these to properties.
    * [x] Consider updating plugins via https://maveniverse.eu/docs/toolbox/plugin-documentation/versions-mojo.html
      This way it could maybe ensure, that properties based versions are updated incrementally as well.
      Currently, these are updated to the latest version. -> Toolbox does not support incremental updates, but it is easier to update plugin this way,
      so I am using it.
* [x] Auto update via the daily CI is not working. -> The git change detector after the Maven update did not work correctly.
* [x] [Migrate to Java 25](https://openjdk.org/projects/jdk/25/)
    * [x] Update Java in container.
    * [x] Update Java in Maven. -> Do this starting with July 2026, as otherwise this new JDK version is harder to get by on personal computers.
    * [o] Note that Java 25 features can now be used. -> There is no explicit note needed for this.
* [x] Update of dependencies and Maven plugins does not seem to work, if the version is determined by a property.
* [x] Note why automatic update is only updating by one version increment for each dependency.
* [x] Create automatic command via `https://www.mojohaus.org/versions/versions-maven-plugin/index.html` and create a daily workflow for that.
  That daily workflow updates the dependencies, does an extensive test and if everything was successfully,
  the dependency update is pushed to the public Codeberg server.
  Maybe this could be done during the already [existing daily workflow](../maintenance/weekly-t32-process-project-status-weekly.md).
    * [x] Test update in daily workflow.
    * [x] Commit update in BOM after update test.
    * [x] Push commit to Codeberg.
* [o] Rename `net.splitcells.network.bom` to `net.splitcells.dem.bom`, in order to correctly show subproject interdependencies.
  with a very specific commit message, that can be used, in order to easily filter such commits.
  -> This does not need to be done, as there are dependencies for the whole project and not just `net.splitcells.dem`.
* [x] Keep Playwright version in network BOM and network execute in syn,
  by parsing the BOM's version in the network execute command,
  in order to set the version in the POM template.
    * [x] Make Playwright version a template parameter.
    * [x] Test generated Playwright version.
    * [x] Parse Playwright dependency from BOM repo.
    * [x] Parse Playwright version from BOM repo.
    * [o] Disable Playwright parsing during tests, so these do not have to be changed all the time.
      -> The resulting POM for the container is compared to a regex instead.
    * [x] Insert parsed Playwright into container POM.
    * [x] Test parsed Playwright version.
    * [x] Test inserted Playwright version by replacing the default version during test.
* [x] Retry splitting bom project into a bom base and a bom log project, as it may be easier, than one thinks.
  An optional build check could check, if the update did its job completely in the bom log
  therefore completely fix the code duplication issue.
    * [x] Create `net.splitcells.network.bom.base` project as a duplicate of `net.splitcells.network.bom`.
    * [x] Transform `net.splitcells.network.bom` into the bom log repo, that updates `net.splitcells.network.bom.base`
      and has `net.splitcells.network.bom.base` as a dependency.
    * [x] Test the split.
    * [x] Update README.
    * [x] Remove Eclipse dependencies, as Eclipse is not suitable for this project.
* [x] Create command for all weekly tasks, that can be automated or semi-automated. -> `repos.dependencies.update` is used for now.
  * [x] Check dependency update status via `mci -Dare-dependencies-up-to-date=true`. -> `test.extensive` is used for that.
* [x] Note why `net.splitcells.network.bom` is not split into `net.splitcells.network.bom` and `net.splitcells.network.bom.base`.
  * [x] Hard to update BOM of BOM automatically and without human error.
  * [x] The BOM repo has not that many dependencies yet and therefore not that many commits.
* [o] Split `net.splitcells.network.bom` into `net.splitcells.network.bom` and `net.splitcells.network.bom.base`.
  The latter only has commits regarding, why a dependency is used or not.
  The former is only used to update the versions of the latter and
  thereby avoid mixing processing data and real source code.
  -> Split is not done, as it makes things harder and the split is not needed for now.