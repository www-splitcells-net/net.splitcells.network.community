# Ensure that the website design is accessible and good
* Issue number: [\#43](https://codeberg.org/splitcells-net/net.splitcells.network.community/issues/43)
# Task Description
Improve the design, accessibility and usability of the software.
Starting with [2025](https://www.golem.de/news/barrierefreiheit-deutsche-webseiten-sind-versetzungsgefaehrdet-2409-188655.html) public website should be barrierefrei.
Although, this law does not seem to apply to `splitcells.net`, this is an opportunity to consider this aspect.
# Service Tasks
* Check warnings and errors in the browser.
* Check static website with an analyzer: find public analyzer
# Tasks
* [ ] The main page and main menu things are irritating.
    * [x] Rename it to front page and main menu.
    * [x] Arrange this 2 points right next to each other, as the distance makes these more irritating as well.
        * [x] net-splitcells-website-server-config-menu-detailed
        * [x] Detailed menu in martins.avots.distro.
        * [x] Detailed section menu in martins.avots.distro.
        * [x] Main menu
        * [x] Use new file system API for custom files.
    * [x] `detailed-menu.xsl` are not actually used. -> It is used. There was just some cache issue.
    * [x] `window-menu.xsl` are not actually used. -> It is used. There was just some cache issue.
    * [ ] Deploy changes.
    * [ ] Adjust this on static website as well.
* [ ] README links of hub to live.splitcells.net should be transformed to localhost in DevDistro.
* [ ] Fix content of `https://splitcells.net/net/splitcells/network/legal/Developer_Certificate_of_Origin.v1.1.txt`.
* [ ] Merge `net.splitcells.network.hub` README into `net.splitcells.network`, as otherwise the core repo's README is quite empty.
    * [ ] Do not do this, because hub is an inventory for all repo and the README links to not core stuff like `net.splitcells.network.comunity`.
      Document this reasoning.
    * [ ] Improve README of `net.splitcells.network`.
* [ ] Maintain all project guidelines in `ARCHITECTURE.md`.
* [ ] Lists in texts does not look good compared to lists in the meta column.
* [ ] Fix JavaScript error regarding Fancytree in website.
* [ ] Privacy pop up does not work nicely with multiple lines of text and small display.
* [ ] Privacy pop up does not work on iPhone at all.
* [ ] Consider buying the cheapest Apple laptop, in order to test GUI via Safari.
* [ ] Rename `Front Menu` to `Intro Page`, as otherwise it is too hard to understand the difference to `Main Menu`.
* [ ] Ask ChatGPT how my website looks like. What could be improved? What is good or bad?
* [ ] JavaScript is not working on iPhone and Safari.
    * [x] Is it possible to execute Safari on Linux? -> There does not seem to be an easy way.
    * [ ] Maybe there is a developer mode/console on iPhone's Safari? -> Yes, via USB, but `Web Inspector` and `window.onerror` is better.
        * [x] Render error messages in meta column, via a hidden chapter, which can be viewed via a click on the error button.
        * [ ] Use `Web Inspector` from App store in iPhone instead, but maybe `window.onerror` is enough. -> `window.onerror` is not enough, as the errors are not visible in Safari. 
        * [ ] Document `Web Inspector` usage and `window.onerror` extension for this weekly task.
    * [ ] Make error button in header a link to the error log.
* [ ] Add grain effect to background color.
* [ ] The parent pages are not correct.
  See http://localhost:8443/net/splitcells/network/guidelines/inherently-broken-and-rotten-by-design.html .
* [ ] All rendered READMEs have the same content on the website.
* [ ] Not all READMEs are visible in the parent pages.
  See http://localhost:8443/net/splitcells/network/hub/README.html .
* [ ] In web layout add link from primary column to secondary column.
* [ ] Improve styling of low priority buttons of chapters.
* [ ] Consider using pastel color palette for none black and white colors.
* [ ] Consider add paper folding or origami as CSS style for background, as decoration.
* [ ] Consider using pure e4 without RCP as GUI instead of JavaFX,
  as this uses the operating system's browser,
  which is better than JavaFX's embedded Chromium.
  The Chromium has some strange icons and other differences.
  These are not game breakers, but make things more ugly.
* [ ] Force CSS reload, as users otherwise get old styling from the browser.
* [ ] Consider a more distinct look of link buttons and action buttons:
  The first one get additional drawn edges at the bottom left and top right.
  The second one get additional drawn edges at the top left and bottom right.
* [ ] Add a background effect to interactive elements, where the background around the mouse is highlighted by color or
  light.
* [ ] Ensure that all links are valid on source code level as well.
# Completed Tasks
* [x] Links should always be sans serif. This should also be the case for texts.
* [o] Consider Latvian style decorations for things like the footer bar. -> This is not relevant for now.
* [x] The websites logo does not work on iPhone. -> It now works, but I did not change anything.
* [x] Alternating line and list elements color is independent of priority level.
  The alternating color of lower priority items is too bright.
* [x] Make website more presentable.
    * [x] Check and fix links of both main READMEs.
    * [o] The download of the program does not work on the static site. -> In the future, there will be no application.
      See [weekly maintenance task](../maintenance/weekly-t32-process-project-status-weekly.md).
        * [o] The problem is, that the static version does not read `target/classes/[artifact id].[group id].resources`
          for a subproject's file system.
          Extend the developer interface accordingly.
    * [x] The downloadable Linux program does not run.
    * [x] Remove the downloadable Windows program, as it is not tested regularly.
      Maybe just deactivate the link and add an appropriate note.
    * [x] Better style news and notifications.
    * [o] Fix news and notifications links, as some link text do not correspond to the linked content.
      -> This error could not be recreated on the local machine, the live server or the static server.
* [x] Fix title of README on server: https://live.splitcells.net/net/splitcells/network/hub/README.html
* [x] Use darker red with a serif font for error messages. See error for missing Javascript.
* [x] Check static website with an
  analyzer: https://pagelocity.com/analyzer?url=https%3A%2F%2Fsplitcells.net%2Fnet%2Fsplitcells%2Fwebsite%2Fserver%2Ffront-menu.html
  -> https://pagelocity.com does not seem to be a good analyzer, as id does not find FAVICONs and does not state, what
  it is searching for.
    * [x] FAVICON not found. -> These are present and even the Iphone recognizes these
* [o] Buttons should be less bold than titles. -> As long as the titles are using a bigger font, everything is fine.
* [x] Check website with public internet services. -> The service task `Check static website with an analyzer` is
  created for that.
* [x] The meta menu bar does not feel like the start of a new distinct part of the website in view where all columns are
  vertically arranged and which is not the minimal view.
  -> An additional white structural bar at the top of the meta menu is used, in order to separate parts more distinctly.
* [x] Errors are present at the client side Javascript code.
  See http://localhost:8443/net/splitcells/network/guidelines/inherently-broken-and-rotten-by-design.html .
  -> The client side errors could not be found anymore.
* [x] Make rendering of TODOs prettier. -> The TODOs are now rendered more compactly, which make them look prettier.
  Thereby, it was noticed, that lists are incorrectly nested.
  This problem was not fixed.
* [x] Make white bold structural guidelines less thick, as these distract a bit too much.
* [x] Prefer using always darkest black color as text color,
  in order to improve contrast.
  -> The lower priority font colors where made more black and therefore readable.
