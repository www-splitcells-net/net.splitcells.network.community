# Maintain Code via AI
* Issue number: \#73
* Start Date: 2026-09-08
# Task Description
Ensure that the Claude code setup works and maintain the code with it.
Data between tools, workflows an AI is shared via `net.splitcells.network.log` and `net.splitcells.network.community`.
# Service Tasks
* Ensure that `Help improve Claude` is disabled.
* `bin/maintain.via.claude.code.sh`
* Check subscription usage: https://claude.ai/new#settings/usage
# Tasks
* [ ] Find good tasks for first test.
    * [ ] Creating unit tests, in order to improve code coverage.
        * [ ] Use JaCoCo reports to guide AI.
            * [x] Create unique names for all jacoco.exec files.
            * [ ] During CI copy these exec file into one folder and upload this to network.log -> There is a bug. The files are somehow never copied into network.log.
            * [ ] Download these files and use it via the AI.
    * [x] Generalize command naming of `ai.maintain.project.sh` and `ai.prompt.sh`, as its arguments are not agent specific.
    * [x] Ask AI how it likes the design/architecture of the software.
    * [x] Search for security vulnerabilities in source code.
    * [x] Check if changelogs are complete according to git commits.
    * [x] Improve texts like the ones in the Symbiosis Project. -> Use this only for the `net.splitcells.network` repo for now.
    * [o] Log real live server error logs in private network log repo and let it analyze by Claude Code. -> There are not enough use cases for that, right now.
    * [x] Review a random source code file for inconsistency and other problems.
    * [x] Create a single command for all tasks. -> maintain.via.claude.code.sh
    * [x] Ask if source code corresponds to the projects guidelines or public guidelines.
    * [x] Ask if code has bugs.
    * [x] Ask if code inspire new ideas.
    * [x] Check if code is intuitive.
    * [o] Check if items of weekly tasks are located in the correct weekly task. 
    * [x] Wait between tasks, until there are no uncommited changes.
    * [x] Consider creating weekly CI workflows for that. Let these create pull requests.
        * [x] Set this up as a manual workflow, that is executed via a bash script on the local machine.
        * [o] Create PR requests in Codeberg for each task, if anything was done. -> Pull request management would not save time for now.
        * [o] Use one persistent session, in order to save on token usage. In order to do that, the sessions files of `~/.claude/sessions` have to be stored.
          -> This does not save tokens really. Prompt caching also does not work, as this relates to a weekly workflow.
        * [o] Do this in a new weekly CI workflow. -> Pull request management would not save time for now.
        * [o] Consider logging token usage per run and creating a graph for that, in order to control cost. -> There is not enough usage for now.
        * [o] Execute tasks in weekly workflows, so you do not have to wait on them locally, which also blocks local development.
          -> This is not important, as most tasks are small. Furthermore, we want to get a feeling about the AIs capability and some things need to be done interactively.
        * [x] Consider create single prompt for daily CI with a dedicated skill, to execute all defined AI prompts.
          Create a big report and dedicated branch out of it and at the beginning state, what things is required to be done.
          Also order all things, that could be done, according to their priority. -> The weekly manual prompt command `ai.maintain.weekly.sh` was created for that.
    * [x] Create `ARCHITECTURE.md`.
        * [x] Link to `ARCHITECTURE.md` in general AI skill.
        * [x] Link to project guidelines to have guidelines inventory. State guideline scope for each link.
        * [x] List file/project structure overview, where each project gets a very short one line description. See https://architecture.md/
        * [x] Note that `ARCHITECTURE.md` should be usable for humans and AI. Make this file a short as possible and consider it more of a starting point and not a complete architecture description.
    * [x] Create a base skill, that requires the AI to consider, if there are any open questions, to check if the prompt was understood and to check if there is something incorrect with the prompt itself.
    * [x] Create a weekly prompt to review the commits of the last 7 days.
* [ ] How to best trigger/organize work? That's what agents are probably for. Are there any programs for this, that can be used for workflows?
  Consider integrating this into `ai.prompt.sh`. -> Use https://enclave.eclipse.dev/ with `.claude/agents/<name>.md`.
    * [ ] The `ai.prompt.sh` calls in `ai.maintain.project.sh` should probably be replaced by `.claude/agents/<name>.md` with a fitting start command.
      Maybe something like `ai.agent.execute.sh <name>`.
    * [ ] Consider making agent config portable via `.agents/skills.json` etc.
* [ ] How to ensure, that Claude Code does not copy secrets? -> Use https://enclave.eclipse.dev/
* [ ] Create guidelines for all languages, data formats and project structure. Let them use these by skills.
* [ ] Create a project skill, that requires the AI agent to do certain things to complete a project: define what and why something needs to be done. Create tests, that map to what part of the project. Cover all parts of the project's new code with tests. Define and limit start/scope/end of project.
* [ ] Create prompt to this issue, that checks, whether the code guidelines fit to the source code and vice versa.
* [ ] Create AI guidelines.
    * [ ] AI's primary goal for now, is to make things consistent.
    * [ ] Check like double book accounting for all skills, prompts, issues, docs, commits and source code,
      if they are consistent to each other.
    * [ ] In this context, double book accounting is also a balancer regarding all concerns.
    * [ ] Check if double book accounting check is complete.
* [ ] Use net.splitcells.network.community repo.
* [ ] Execute workflow in container, in order to manage permissions for local executions?
* [ ] Execute AI workflows on local computer in parallel in a separate copy of the repos, if needed.
* [ ] Consider searching performance problems with Claude Code.
* [ ] Consider using local hardware.
    * [ ] Maybe wait for https://chatjimmy.ai/ hardware for consumers.
    * [ ] Check if local AMD card could be used.
* [ ] Ask Claude Code to improve prompts.
* [ ] Add detailed code guidelines regarding things that deviate from public common defaults.
* [ ] Should every issue here be a persistent agent?
* [ ] State how much effort should be put in a task and for which parts of it.
* [ ] Extend task format, so that sub-tasks can get their own chapter each. This would be helpful for long-running issues.
  Especially, where AI creates a lot of relevant context text.
* [ ] Try letting Claude Code doing the next task in an issue of this community repo, in order to get a feeling for Claude Code's performance.
* [ ] Use roles, so that AI agent knows to look for things, that the prompter did not know and also are not noted in the skill files.
* [ ] Consider speech to text for the shell project via Claude Code or Whisper.
* [ ] Can JetBrains MPC be used, so that AI can debug the code?
* [ ] Check project guideline links in `ARCHITECTURE.md` via code like a Maven plugin.
* [ ] Add `ARCHITECTURE.md` to website.
* [ ] Create a user manual as a counterpart to `ARCHITECTURE.md`.
* [ ] Create a project overview via a folder tree structure in `README.md` of `net.splitcells.network.hub` as well.
* [ ] Maintain folder tree structure in `README.md` of `net.splitcells.network.hub` via Maven plugin.
* [ ] Check news regarding security vulnerabilities and check if these are relevant to the project.
    * [ ] Access to a browser is required for that. Didn't Anthropic release something relevant regarding this? This way one could avoid using a personal browser with personal data.
* [ ] Check news regarding German and EU laws and check if these are relevant to the project (see Impressum, Privacy Policy and annotation for AI generated content).
  MCP is required for this.
* [ ] Check the news of used dependencies.
# Done Tasks
* [x] Create an AI community where `net.splitcells.network.log` and `net.splitcells.network.community` is the main exchange between these. -> This is done for now, by requiring the AI to create issues for each task in that repo.
* [x] Learn via complete material how to use Claude Code.
    * [x] https://claude.com/resources/articles/skills-explained
    * [x] https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf
* [x] Setup Claude account and app. -> In order to use Claude Code a subscription is needed.
* [x] Try out free version first. -> Coding is not possible with the free version.