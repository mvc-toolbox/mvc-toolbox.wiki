# Prepare

Before doing a release, you should run this to verify your setup and 
the build works correctly:

    $ mvn -Prelease -Dgpg.executable=gpg2 clean install

# Release

Create local release branch: 

    $ git checkout master
    $ git pull
    $ git checkout -b release

Update the version:

    $ mvn versions:set versions:commit -DnewVersion=0.1
    $ git commit -am "Updating version for 0.1 release"

Do the release:

    $ mvn -Prelease -Dgpg.executable=gpg2 clean deploy

Log into Sonatype OSS Then "close" and "release" the staging repository.

If everything worked fine, tag the revision:

    $ git tag 0.1

Update the version:

    $ mvn versions:set versions:commit -DnewVersion=0.2-SNAPSHOT
    $ git commit -am "Preparing next development version"

Merge everything to master:

    $ git checkout master
    $ git merge release
    $ git branch -d release
    $ git push
    $ git push --tags

Finally update the versions on the "Installation" wiki page.