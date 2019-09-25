How to use markdown [Markdown guide](https://guides.github.com/features/mastering-markdown/)

Steps: 
* Create empty github project
* Create project in Intellij (With Spring initializer)
* Link spring project to the created github project
  * In Intellij -> VCS -> Git -> Remote
  ![git remote](../images/git_remote.png)
  * add the github url as origin remote
* In the project terminal execute 
 ```
       git branch --set-upstream-to=origin/master master
 ```
* git pull & git push