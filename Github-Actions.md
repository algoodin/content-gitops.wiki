> We will be using Github Actions for our build workflow. It will build/compile our app source code, and send an image to Docker Hub. Once the image is in Docker Hub, the K8s manifest YAML can refer to the image that has been tagged, and flux can synchronize the manifest with the cluster. 

The Docker hub Link is: https://hub.docker.com/repository/docker/linuxacademycontent/gitops

You will need to fork the Linux Academy repo to your own GitHub Account. You will also need an account on Docker Hub to push container images to. For the workflow that has been setup to work properly, you will need to substitute your username into the workflow where the docker login command is done. You will also need to add a secret to your github repo for the Docker Hub password. It is suggested you add your dockerhub password as a secret named DOCKERPW in your github repo.

# 1. Enable Github Actions Workflow Within Forked Repo

> When you fork a repo that has workflow files already in it, you have to manually enable the workflow within Actions or else it will not catch the event whenever commits are made.

**Click on Actions and observe the following message:**
    
    Workflows aren’t being run on this forked repository
    Because this repository contained workflow files when it was forked, we have disabled them from running on this fork. Make sure you understand the 
    configured workflows and their expected usage before enabling Actions on this repository.

**Select the button to proceed**

# 2. Setup Docker Hub repo

**Login to your Docker Hub account and create a public repo named 'gitops'**

# 3. Edit /.github/workflows/pythonapp.yml to show the following:

    docker login --username=algoodin --password=${{ secrets.DOCKERPW }}
    docker image build -t algoodin/gitops:hellov1.0 .
    docker push algoodin/gitops:hellov1.0

# 4. Setup DOCKERPW in Secrets

Settings > Secrets > Add a new secret > give DOCKERPW as Name > input password into Value field > Save

# 5. Test Build Event

Make a simple change to the app source code and commit

View Actions tab to see new push event triggered

> At this point, we have a functioning application and workflow that triggers upon every new commit!

# 6. Change From Push to Pull Event

Within the pythonapp.yml workflow file, change 'push' to 'pull_request'

    on:
      pull_request:
        paths:
        - 'python/*'

**Create a feature branch**

On the main GitHub content-gitops page, click on the Branch master dropdown. Put feature branch in the text box, and click on Create branch: feature branch. We'll be dumped into that new branch.

Get into this branch's app.py and change it. Make that line with hello read like this now:

    return "Hello Silly Goose!"


**Commit the changes**

Now get back into the master branch, out in the main content-gitops directory, and we've got a new green button, Compare & pull request. 


**Click on it to start a pull request** 

On the next screen, there are a couple of dropdowns. The first is where we're pulling to, which we want to be our own master branch. The second should be the feature branch. As long as we get a green "Able to merge" note, we're good to go. Put a comment in there (something like Create Pull Request for Lab), and we can click on Create pull request.


**Confirm Merge**

Out in the Pull requests tab, once we have no conflicts and all tests have passed, we can click on Merge pull request, and then Confirm merge. We'll get a message telling us it's safe to delete the feature branch.

If we look up in our Actions tab, we'll see the pull request fired off the application build. Further, if we go look in our Docker Hub repository page (and refresh it), we'll see that the new build got updated.


# 7. Prepare for Flux

So far, what we've done is essentially set up communication between Github and a Docker Hub repositories. We configured Github to send a rebuilt app.py to Docker Hub in a couple of scenarios, a push or a pull request.

But our manager wants to use Flux, and we haven't touched it. We're not going to either, but we are going to get ready for it.

Let's head into the docs folder in our master branch. In there is a Sample_YAML.md. Click on that to get it open. Grab the code under the The following is a YAML file to create a deployment of the sample Python Application. line.

Now navigate to the repository's workloads directory. Click the Create new file button. Name it hello.yaml, and paste that code we copied. Now we can set our version number correctly. The last line of code ends in hellov1.0. Set that 1.0 to our current version and click Commit new file.

Flux, if it was set up and running, would see this new version, and then deploy the new container to a Kubernetes cluster.
