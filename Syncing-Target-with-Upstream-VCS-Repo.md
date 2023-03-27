_ACG Hands-On GitOps, Lessons "Synchronizing Target Platforms with Upstream VCS Repos" and "Application Build and Deployment Automation"_

Two ways to synchronize: push and pull

Push is when you setup a webhook in Github and run a workload to build the app itself, then performs the calls necessary to push or apply the changes to the target. This could be Github Actions or Jenkins in the pipeline. The event of a commit initiates a push.

Pull is when software within the environment pulls changes in from the VCS repo. Flux does this using a pull interval to make a call to the Git API to see if there are any commits that need to be applied. Usually looks at K8s manifest file and only pulls in changes that happened since the last call. 

We will use Github for VCS repo, AMI for machine images, K8s manifests for Config management, and docker containers for Workload images

The goal is to perform a sync to one of three K8s clusters setup: dev, test, and ops

# 1. Go into workflows, change the semantic numbering of the image to 1.2.2

# 2. Go into QA folder > hello.yaml

It's the K8s yaml that actually deploys a container so we'll change that to reference the container we created. 

We're working in the QA folder so only the QA cluster will get this change. 

Make sure that the 1.2.2 container has been deployed to Dockerhub from the release gating step

# 3. Configure flux on QA environment

`export GHUSER=algoodin`

`kubectl create namespace flux`

    fluxctl install \
    --git-user=${GHUSER} \
    --git-email=${GHUSER}@users.noreply.github.com \
    --git-url=git@github.com:${GHUSER}/content-gitops \
    --git-path=namespaces,qa \
    --namespace=flux | kubectl apply -f -

_Set the git-path to QA_

`kubectl get deployments --all-namespaces`

`kubectl get pods --all-namespaces`

The flux pod is not synced because we have to give it the identity to be able to talk to our Github repo. we do this by exporting the environment variable so you don't have to specify the flux namespace with every fluxctl command

`export FLUX_FORWARD_NAMESPACE=flux`

`fluxctl identify`

copy id to clipboard, go to Github > Settings > Deploy Keys > add deploy key for QA

_You can have multiple clusters pointing at teh same repo but have their own key_

`fluxctl sync`

`kubectl get pods --all-namespaces`

_we should see hello running in namespace lasample_

`fluxctl list-workloads --all-namespaces`

now we can see that hello is running and it came from the correct image within dockerhub and has the 1.2.2 tag



Deployment to production would be similar to how it was deployed in QA in that we would specify the path when installing flux. If it has been previously installed, everything would be unchanged except for the path

You'll need to go into the workloads folder and update the yaml to show the correct container version before flux pulls it in

    fluxctl install \
    --git-user=${GHUSER} \
    --git-email=${GHUSER}@users.noreply.github.com \
    --git-url=git@github.com:${GHUSER}/content-gitops \
    --git-path=namespaces,production \
    --namespace=flux | kubectl apply -f -


`fluxctl sync`

`fluxctl list-workloads --all-namespaces`
