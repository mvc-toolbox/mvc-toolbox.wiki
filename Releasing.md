# Prepare

Before doing a release, you should run this to verify your setup and 
the build works correctly:

    $ mvn -Prelease -Dgpg.executable=gpg2 clean install

# Release

Create local release branch (only for new major/minor releases)

    $ git checkout master
    $ git pull
    $ git checkout -b release/2.1.x

Update the version:

    $ mvn versions:set versions:commit -DnewVersion=2.1.0
    $ git commit -am "Updating version for 2.1.0 release"

Do the release:

    $ mvn -Prelease -Dgpg.executable=gpg2 clean deploy

Log into Sonatype OSS Then "close" and "release" the staging repository.

If everything worked fine, tag the revision:

    $ git tag -a -m "2.1.0" 2.1.0

Update the version to the next patch release:

    $ mvn versions:set versions:commit -DnewVersion=2.1.1-SNAPSHOT
    $ git commit -am "Preparing next development version"

Push to origin:

    $ git push -u origin release/2.1.x

Then update the version in the master branch:

    $ git checkout master
    $ mvn versions:set versions:commit -DnewVersion=2.2.0-SNAPSHOT
    $ git commit -am "Preparing next development version"

Finally, update the versions on the [[Installation]] page.