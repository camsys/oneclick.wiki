# QA Release Process

Code freeze is COB on the second Tuesday of each sprint. At this point develop is branched into an isolated release branch.  For example, if we are preparing to release version 1.8.1, create a release branch called 1.8.1.

1. Create a release branch

     git checkout develop   # Make that you are on develop
     git checkout -b 1.8.1  # Create a new branch based on develop
     git push origin 1.8.1  # Push that branch to origin

2.