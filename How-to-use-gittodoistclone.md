The idea behind `gittodoistclone` is that the developer has created issues in Github repositories.  The developer then wants to see those issues in [todoist](https://todoist.com/) as a way to track them.

The preferred way to use `gittodoistclone` is for a developer to group his/her issues via releases.   `gittodoistclone` creates a project in todoist with a name that matches the repository name.  For each release, that has issues gittodoistclone creates a subproject by the name of the release.  The issues then are tasks in the todoist subproject.

If the developer just does not want to do the above, `gittodoistclone` has an "_All_" category;  Selecting from "_All_" simply copies the tasks directly the the newly created todoist project