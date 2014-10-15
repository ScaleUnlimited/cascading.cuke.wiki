1\. Make sure source is up to date
* `% git pull`

2\. Do a clean test
* `% ant clean test`

3\. Make sure there are no pending changes (if so, commit and push them)
* `% git status`

4\. Take one of three paths, depending on whether this is a pre-release, new minor version or update
* If this is a pre-release, you're all set - just use master
* If this is a new minor version, then create a branch for it
 * `% git checkout -b version-2.2`
* If this is a bug fix release, then switch to the minor version branch and merge in all changes from master
 * `% git checkout version-2.2`
 * `% git merge master`

5\. Edit version numbers (e.g 2.2.1, without any SNAPSHOT)
* `% bbedit pom.xml`
* `% bbedit build.properties`

6\. Build the release, then verify that the resulting (local) jar is valid:
* `% ant clean install`
* `% jar tvf build/cascading.cuke-0.1.1.jar`

7\. Commit your changes to your local git repository and the remote git repository 
* `% git commit -am "Releasing version 0.1.1"`
* And then either a simple push (from master) or push to the branch
 * `% git push`
 * `% git push -u origin version-2.2`

8\. Push the jar to conjars
* `% scp -i ~/.ssh/id_rsa-conjars pom.xml build/cascading.cuke-2.2.1.jar repo@conjars.org:`

9\. Test the uploaded jar [optional]
* `% rm -rf ~/.m2/repository/com/scaleunlimited/cascading.cuke/2.2.1`
* modify a project that uses cascading.cuke to use version 2.2.1
* build and verify the project

10\. Tag the release
* `% git tag -am "Tagging version 2.2.1" 2.2.1`
* `% git push --tags`

11\. Fix up version numbers.
* If you created a new minor version (e.g., 2.2)
 * Bump the version to the next one (e.g., 2.3-SNAPSHOT)
  * `% git checkout master`
  * `% bbedit pom.xml`
  * `% bbedit build.properties`
 * Push the new minor version number
  * `% git commit -am "Bumping minor version number after creating branch for previous one"`
  * `% git push`
* If you were releasing from a branch (e.g. 2.5.1)
 * Revert the version (e.g. back to 2.5-SNAPSHOT)
  * `% bbedit pom.xml`
  * `% bbedit build.properties`
 * Push the new minor version number
  * `% git commit -am "Reverting to SNAPSHOT version number after releasing from branch"`
  * `% git push`

12\. Send out email to Cascading list, internal users