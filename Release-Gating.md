_ACG Hands-On GitOps, Lesson "Continuous Delivery vs. Continuous Deployment"_

We need three branches: master, release-candidate, and the feature branch

Make app source code changes in your feature branch, make code changes to workflows yaml file by tagging the container with a sub-release number, and then make a pull request to merge with release-candidate from feature branch.

A new instance of our workflow will start up and then shut down in order to create a container image with the new tag name. 

Check release-candidate branch for app source code changes after merge is confirmed. Delete the feature branch.

At this point, changes are not merged to master. Changes are only in the release-candidate branch and a new container has been built that we can use to push to a test server, test the changes, and then eventually merge to master. 