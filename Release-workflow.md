### Initial release
Once we start our first release, this will be version 0.2.0 ALPHA. This will go as follows.
- Create a branch named 0.2.0-ALPHA that will then be deployed live.
- If any hotfixes are needed, the developers will make a branch off of this named version. Deploying hotfixes will increase the version number to 0.2.1 etc.
- We will then pick a batch of features that will be developed for the next release, in a new project in this github. Some bugfixes may be added into the project where needed (and not require hotfix), and some minor features may be added if they are easy to add or necessary for the goal. Everything else extra will be added to the backlog for future releases.
- When this project is finished, all will be packaged up into the next version (0.3.0), fixed into a branch and deployed. Then the process repeats.

### Important
Once the project is released, all migrations are final. There will be no more fresh migrations and subsequent seeds will no longer be run. Within a project I will allow migration changes under certain conditions (it's better if migration changes are done before a user story is finished), but all migrations need to be finalized before the project is finished.

### Checklist
To ease this process, I will create a checklist in every project to ensure this all gets done. Before deployment:
- [ ] Finish up all migrations.
- [ ] Change the version number in both `en.json` and `package.json`.
- [ ] Create a new branch with the new version number as the branch name, from working development.
- [ ] Run tests if available to make sure everything still works.
- [ ] Write up a changelog with all additions, changes and bugfixes. Include information relevant to developers at the bottom.
- [ ] Create a new project for the new version and pick the user stories that will fit an appropriate timeframe.