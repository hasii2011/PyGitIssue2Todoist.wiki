This is mainly a technology upgrade for PyGitIssue2Todoist.

* Upgraded to Python 3.11.9
* Upgraded to PyGithub 2.3.0
* Upgraded to todoist_api_python 2.1.5
* Upgraded configuration class to use standard "Configuration" base class from codeallybasic

* A minimal functionality upgrade is that 
  * once issues are moved from the Git list to the Todoist list
  * and the end user "creates" Todoist tasks
  * PyGitIssue2Todoist clears the Repository Issue list