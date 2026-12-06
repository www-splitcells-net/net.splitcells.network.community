# Process project status weekly
* The issue number is [\#32](https://codeberg.org/splitcells-net/net.splitcells.network.community/issues/32).
# Task Description
Here automated tests are maintained and their results processed.

All workflows should be green for most of the time.
If a new automated workflow is being created, add it to the status badges only,
when it is green most of the time.
Alternatively, these should be executed by hand,
as otherwise it is hard to judge the status,
when it is stating failure all the time.
This does not apply for statuses, that show progress.
# Service Tasks
* Remove usage of Deprecations and afterward delete the unused deprecations. 
* Process status badges: https://codeberg.org/splitcells-net/net.splitcells.network.hub
* Improve test coverage.
    * Current JaCoCo report: https://splitcells.net/net/splitcells/martins/avots/website/jacoco-aggregate/index.html
    * Currently working on dem.api classes in coverage order: https://splitcells.net/net/splitcells/martins/avots/website/jacoco-aggregate/dem.api/net.splitcells.dem.lang.tree/Tree.html
    * Check test coverage on currently worked features
    * TODO When full coverage: do full UnitTest only test coverage as well.
* Static server status: http://localhost:8443/net/splitcells/network/status.html
* Check warnings like Maven warnings during `Build Reports` in Daily CI: https://codeberg.org/splitcells-net/net.splitcells.network.hub/actions
* Update Java knowledge: https://javaevolved.github.io/de/
* Set up project on fresh computer or at least user, to find bootstrapping issues, that cannot be found via CI.
    * [ ] Correct project registration for net.splitcells.network.hub and net.splitcells.network.
    * [ ] Execute the test with a reset script.
* Check random source code file for problems with AI.
# Tasks.
* [ ] `src/main/resources` should process any kind of file without the HTML prefix folder. The split into multiple folders has no advantage by default, but makes document organization a lot harder.
    * [x] Draft reading with html folder.
    * [ ] Check if http://localhost:8443/net/splitcells/dem/resource/FileSystemViaClassResourcesTest/testWalkRecursively/1/2/3/test.txt works.
* [ ] Move `gel.ext` and `gel.doc` into `gel.core`, in order to simplify the projects.
* [ ] Test and thereby enforce validity of all links via SystemCellTest.
* [ ] Use https://github.com/CodeIntelligenceTesting/jazzer to test website server.
    * [ ] Use fuzzy miner on tables, allocations and lookups, as nesting these can have and had subtle errors.
* [ ] Use https://github.com/spotbugs/spotbugs-maven-plugin
* [ ] [Search for security bugs via SpotBugs.](https://spotbugs.readthedocs.io/en/latest/maven.html)
* [ ] Use https://maven.apache.org/plugins/maven-pmd-plugin/examples/usingRuleSets.html
* [ ] Use https://checkstyle.sourceforge.io/
* [ ] https://spotbugs.github.io/
* [ ] https://dependencytrack.org/
* [ ] Establish test for all project commands (`bin/*`).
* [ ] Consider asking AI to find bugs for inspiration.
  Maybe there is an easy way to generate kind of complex queries for AI based source code,
  so that AI can think about, what is happening in the code?
  It would be interesting, how this would work for code without external dependencies.
  Could the AI analyse the semantics?
* [ ] Maybe just safe somewhere interesting frameworks, as using too many will just create problems:
    * https://github.com/cmu-pasta/mu2
    * https://github.com/rohanpadhye/JQF
* [ ] Consider [JSpecify](https://jspecify.dev/).
* [ ] Consider OWASP's dependency-check-maven for checking security vulnerabilities in dependencies.
* [ ] Ensure, that all scripts like Bash scripts are tested as well.
  Consider creating a coverage report for this ,too.
* [ ] Create distinct code coverage reports for unit tests, integration tests and functionality tests.
  It could be the case, that dedicated test build runs have to be done for that.
* [ ] Create and publish m2 snapshot builds to m2 packages in Codeberg or git repo.
    * [ ] Test generated artifacts.
    * [ ] Note, that this ensures, that artifacts are usable as well and thereby indirectly improves overhaul software quality.
# Done Tasks
* [x] Synchronize repos with Codeberg via one command. `repos.synchronize` should be the best, but a project command would be enough.
  Currently, `repos.pull.from.codeberg.sh && repos.push.at.all` is used.
    * [x] Which remotes does `repos.synchronize` act upon? -> The origin is synchonrized.
    * [x] Which branches does `repos.synchronize` act upon? -> The current one is synchronized.
    * [x] Set origin to Codeberg via command: `repos.remote.set 'ssh://git@codeberg.org/splitcells-net/${childRepo}.git'`
        * [x] Migrate the command to the new repos process command.
        * [x] Document variables in repos process command arguments.
    * [x] Use `repos.synchronize.sh` to synchronize with already configured remotes and repos.
    * [x] Adapt `repos.synchronize.with.py` to synchronize with all remotes.
        * [x] Use dedicate remote name for each, as this is much nicer and easier to understand. Furthermore, this avoids overriding the origin again and again.
          Just like `repos.push.at.all.py`.
          Create a dedicated `repo.remote.set2.py` command with 2 arguments based on `git remote set-url --push origin git@codeberg.org:splitcells-net/net.splitcells.network.hub.git || git remote add origin git@codeberg.org:splitcells-net/net.splitcells.network.hub.git`.
          -> The command is created.
        * [x] Adjust `repos.repair` to new repo.process.
        * [x] Test new command via `bin/repos.synchronize.sh` for Codeberg and GitHub and thereby finish repos.synchronize.with.
        * [o] Use `repos.synchronize.with.py` for private computers. See `cluster.nodes.sh` -> This will be done, when needed.

* [x] Use fixed runner id for daily CI, in order to not pollute the `network.log` with arbitrary runner ids.
    * [x] Use daily-test as a runner test for Codeberg's daily CI.
    * [x] Delete all performance records, that are not from splitcells-XPS-15-9570, raspberrypi-v2, net-splitcells-live and daily-test.
* [x] Fix `ANTLR Runtime version 4.11.1 used for parser compilation does not match the current runtime version 4.13.2`.
* [x] Improve developer bootstrap.
    * [o] Create a semi-automatic reset test for the developer bootstrap. -> This already done completely automatically in the daily CI.
    * [o] Temporary move or delete /home/mavo-stream/.local/state/net.splitcells.* in order to test the DevDistroCell. -> This is not relevant for now.
    * [x] Setup SSH cache.
* [x] Disallow `import java.util.concurrent.Semaphore;` in core code.
    * [x] Review the use of Keyword_JavaLegacy in Java grammar. consider removing it, as Java files containing this string should already be not checked by SourceCodeCheckMojo. -> One obsolete use was removed.
    * [x] Develop custom Semaphore interface via `net.splitcells.dem.resource.Semaphore`.
        * [x] Implement.
        * [x] Check if own Semaphore interface really fits the current usage.
        * [x] Test.
        * [x] Add Javadoc.
    * [x] Remove direct usage of Java's Semaphore in core code.
    * [x] Only allow custom Semaphore interface in core code.
* [o] Add helper method to combine Cell and config methods inside a Cell's accept method. -> This will be done, when such a use case is implemented.
* [x] Link for deletable does not work: https://splitcells.net/net/splitcells/network/guidelines/index.html
* [x] Fix `repos.pull.from Codeberg`.
* [x] Create project build, that copies the project somewhere and builds it.
  This allows the developer to submit a build and then to immediately continue the code editing with a smaller pause,
  than classic builds. Classic build require a wait until the compilation is done and only after that the code can be edited.
* [x] Remove .build and .codecov.yml from net.splitcells.network repo, as these are not used anymore.
* [x] Benchmarks and lambdas of require Throws are not covered in test coverage.
    * [x] Try excluding test classes from JaCoCo report.
* [x] Test developer bootstrapping.
* [x] Daily test repo process. -> This is already the case.
* [x] Also execute the shell project's test suite. -> This is already the case.
* [x] Test if Linux application is runnable.
    * [x] The application has to be built via `net.splitcells.network.distro` instead of `net.splitcells.network.distro.java`,
      as `net.splitcells.network.distro.java.jar` is required by the GUI app.
        * [x] Delete `net.splitcells.network.distro.java`'s app files after the migration.
* [x] Fix private repo synchronization.
    * [x] Repo process does not handle peer repos correctly.
    * [x] Create `developer.boostrap.sh`.
        * [x] Boostrap personal desktop.
    * [x] Test everything via the private hub repo, in order to ensure that **everything** works.
        * [x] repos.remote.set
        * [x] repos.push.at.all
        * [x] repos.push.at
        * [x] repos.repair
        * [x] repo.copy
        * [x] repos.synchronize.with
    * [x] Fix repo process, as its recursion does not work.
        * [x] Replace targetPath with a variable, that has the same content across old child processes of an execution.
          This way it gets way easier to make the code testable.
* [x] Let Tester test capability tests as well. -> This is already the case.
* [x] Check warnings during build and provide these to the website. -> The check is regularly done via the daily CI logs.
* [x] Make local app only provide a launcher and manager for the program and access the programm via the OS's native browser instead.
  The reason for that is, that JavaFX's browser is lacking of quality and using SWT as a browser is complicated on Linux, because of binding issues.
  RCP does not seem to have the same problem, even though it also uses SWT, but RCP is too hard to program for.
    * [x] Use `net.splitcells.network.distro.java`.
        * [x] Build app like the JavaFX version. Build only for Linux, as this is most easily tested.
            * [x] pom.xml
                * [x] Copy dependencies.
                * [x] Download suitable Java versions.
                * [x] Add assembly XML.
                * [x] Apply assembly plugin.
    * [x] Remove `net.splitcells.network.distro.javafx`.
    * [x] Document the reasoning in `net.splitcells.network.distro.java`.
        * [x] The browser in JavaFX is strange and too old and therefore `net.splitcells.network.distro.javafx` is avoided.
    * [x] Do not provide distro build for desktop use for now, as there are currently no users.
      Just write, that a distro could be provided again in the future and not tasks relevant for a future distro build.
    * [x] Provide download of Swing based app.
* [o] Try to make `net.splitcells.network.distro.swt` work and consider it an alternative to the current app. -> This does not need to be done right now.
* [x] Fix benchmark tests of DataTest.
    * [x] test_runtime_performance_difference_of_assignments_and_tables -> This test does not make sense to me.
    * [x] test_performance_difference_of_assignments_and_tables
* [x] Fix `CommitmentAdherenceTest#test`.
* [x] Fix `ConstraintTest#testArgumentation`.
* [x] Test with the help flag project commands of `net.splitcells.network` in daily CI.
* [x] Test `repo.process` in daily CI.
* [x] Fix missing top level file access in dev mode.
  -> Add target files to project file system, in order to have access to the top level files, as these are sometimes imported from different folders.
  See `net.splitcells.network.hub/projects/net.splitcells.network.hub`.
  This was tested on `gel.editor`. Now this has to be done for the rest as well.
    * [x] Use unified local file system integration provider and not 2 different version in DevDistroCell and personal website.
    * [x] Provide correct top level files. Currently, the README of the Dem project is the README of `network.hub` project. This only happened in none dev mode for now.
    * [x] Fix CONTRIBUTING etc.
    * [x] Remove copy of top level files at the jars' top level resources folder.
* [x] Disable GitHub's CI as it is not needed anymore.
* [o] Consider using SWT for Java application. The JavaFX version is broken, as Javascript does not seem to work anymore.
  -> SWT has binding issues in Linux, which require a certain Linux setup to work for and is therefore not acceptable.
* [x] Generate and Upload JavaDoc in daily CI. -> Generating JavaDoc is good enough for now, as there are no realistic JavaDoc consumers right now.
    * [x] Note, that upload to JavaDoc is only done for static site, as build JavaDoc takes a lot of time.
* [o] Generate JaCoCo report and SonarCloud report with one command. -> This does not work, as the JaCoCo reports are not present otherwise.
* [x] Add start and end date for all completed community tasks. -> Currently, processing folder `compatibility-portability-and-adaptability` of this repo.
* [x] Do SonarCloud scan in Codeberg and not in GitHub by applying the can just on the main `net.splitcells.network` repo.
    * [x] Sonarcloud integration does not work at network hub repo, as only the `net.splitcells.network` repo is known there.
    * [x] Move scan from GitHub to Codeberg: `mvn -B clean install org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=www-splitcells-net_net.splitcells.network -Dsonar.test.exclusions=src/main/java/** -Dsonar.organization=www-splitcells-net -Dsonar.host.url=https://sonarcloud.io # `-Dsonar.inclusions=src/main/**,bin/*` does not seem to work.`
    * [x] Disable GitHub based CI, as it has no use after that anymore.
* [x] Move as much of commands as possible from CI YML file to dedicated project commands,
  so these can be used anywhere and are therefore more standardized.
  For instance, the code coverage report could be uploaded from a developer computer.
    * [o] Setup Build -> These commands are purely Codeberg CI specific, so standardization is not required for that.
    * [x] Build
    * [x] Build Reports
    * [x] Upload Reports
* [x] Consider enforcing a minimal Maven version. -> pom-java-minimal already enforces the Maven minimal version 3.9.5.
* [x] Run each CI step via just one shell script, as things like `source [...]` and environment variables have unexpected side effects.
    * [x] Remove debugging commands.
* [x] Fix push CI.
    * [x] GitHub.
    * [x] Codeberg
    * [x] Enable E-Mail notification on the Codeberg CI.
      -> It is not possible to enable e-mail notifications just for CI.
      Therefore, it is not done, in order to avoid notification spamming regarding [CI requests](https://codeberg.org/Codeberg-e.V./requests/issues) etc. .
* [x] Enable `dominant management` for daily Codeberg workflow, in order to speed it up and lessen resource usage.
  -> This was already the case.
* [x] Execute tests of shell projects in daily CI as well. - This was already the case.
* [x] Enable site goal in daily test, in order to test everything that is part of the Maven build.
* [x] Fix mvn site error.
    * [x] Maybe it is caused by the Maven version 3.8.7-2 in the daily CI,
      as it works on my local PC with maven 3.9.5.
      This [Apache issue](https://issues.apache.org/jira/browse/MSITE-967) implies, that this is the problem.
      -> I could confirm on my PC, that the Maven version is causing the problem.
        * [x] Use [Maven Wrapper](https://maven.apache.org/tools/wrapper/), in order to set up correct Maven version.
* [x] Fix code coverage report.
    * This is done in the daily workflow: https://codeberg.org/splitcells-net/net.splitcells.network.hub/actions
    * [x] Do code coverage only on the main `net.splitcells.network` repo for now, as there is a problem with the distro repo.
      Note why code coverage is done this way.
    * [x] Check by hand if the aggregate test coverage report is correct.
    * [x] Re-enable codecov.io upload via Maven. See [\#30](../deployment/weekly-t30-deploy-tests.md) for current work on that. -> The upload does not work. -> Not it works magically without changing anything.
    * [x] Upload JaCoCo code coverage to website via sftp. Check this at https://splitcells.net/net/splitcells/martins/avots/website/jacoco-aggregate/index.html
    * [x] Do not echo private key for upload.
    * [x] Replace private key for SFTP upload.
    * [x] Clean up SFTP server for static site.
    * [x] Remove codecov upload in GitHub CI.
    * [x] Delete codecov integration.
    * [x] Add to daily Codeberg test a test coverage report generator and upload it to the website.
    * [x] Delete static website and reupload everything, in order to get rid of old and potentially manipulated data.
* [x] Move source code check to daily workflow, as it can otherwise be hard to fix anything in the grammar.
  See the protected keyword problem.
* [x] Skip Javadoc build, when site goal is not target during Maven command, in order to speed up developer builds.
    * [x] Move Javadoc build to site goal.
    * [x] Execute site goal in daily workflow.
    * [o] Is an explicit Javadoc plugin required in the parent POM in this case?
      -> This is not important for now.
      Stating the Maven plugin determines its version.
* [x] Make `net.splitcells.network.repos.license.check` successful and add it to the daily CI.
  Images are licensed under `CC BY-SA 4.0`. The appropriate guidelines and metadata will be handled [here](../documentation/2021-08-04-improve-licensing-practices.md).
* [x] Find a way for SoundCloud etc. to ignore certain things via an annotation and comment.
  I think, FindBug has something like that.
  * [x] Create guidelines for handling code scanning like how to handle default rules and its false positives.

# Note on SoundCloud and other static code analyzers

Consider disabling rules, if these cause problems in some cases,
as removing too many rules is better than the other way.
Rules that cause problems sometimes from experience seem to typically require a lot of time with limited benefits.
If all problems/warnings are solved one can consider to re-enable and solve these one at a time.

Adding code scanner specific annotations,
so that certain problems are ignored is acceptable,
as long as these are only located at the signature of things.
For now, these are not acceptable inside method bodies for instance,
as these can hinder readability quite a lot.
Before writing these notes, adding code scanner specific annotations to the source code was not acceptable,
in order to keep a more clean version control history of the source code.
