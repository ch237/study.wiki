** check git commit history: git log
* check branch: git branch
* go to branch changweih: git branch changweih
* revert commit: 

git revert (commit id checked by "git log")

git commit -m "revert commit"

git push origin changweih (push to the changweih branch)

* keep update of certain files in last commit after reverting

git checkout 9f8393f138d6a5a889b8ced8a36fa9d444ea6950 src/main/scala/com/yahoo/data_science/TumblrBKD/data/Join_AgeData_TumblrCumulative.scala

git commit -m "comment"

git push origin changweih




