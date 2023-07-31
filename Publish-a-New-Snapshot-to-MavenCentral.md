Build a new Snapshot
--------------------
1. Switch to master branch
2. git pull
3. gradlew check -> ensure no errors
4. gradlew publish -> pushes to MavenCentral snapshots
5. Get snapshot timestamp from MavenCentral: https://s01.oss.sonatype.org/content/repositories/snapshots/social/bigbone/bigbone/2.0.0-SNAPSHOT/

6. Create an annotaged tag on the commit to be used for the snapshot:
   
   git tag -a v2.0.0-20230530.130705 -m v2.0.0-20230530.130705 ff91c3f

7. Push tag to remote repository

   git push origin --tags


8. Create a new release
   - Identity previous release
   - Save release page
   - Generate release notes, set "prerelease"


Other notes:

   Delete local tag:
   git tag -d <tag name>

   Delete remote tag:
   git push --delete origin <tag name>