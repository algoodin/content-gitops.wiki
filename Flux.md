Flux runs as a pod deployment within a K8s cluster and monitors the GIT repo. If you make changes to the K8s manifest or the app, it uses the Github API to sync the code within the GIT repo and apply changes / performs installations to the cluster using the K8s API. It fits in the automated deployment or continuous deployment section of the DevOps infinity cycle.

Hands-on GitOps explains how to install and configure Flux but is missing explanation about the K8s cluster or Docker Hub setup process. 

**Install Flux**

curl -s https://fluxcd.io/install.sh | sudo bash


**Check Version**
fluxctl version


**Create namespace for flux or else the --namespace=flux command will fail**
kubectl create namespace flux


**Export environment variables for flux**
export GHUSER=algoodin
env | grep GH


**Deploy flux to node**
$ fluxctl install \
--git-user=${GHUSER} \
--git-email=${GHUSER}@users.noreply.github.com \
--git-url=git@github.com:${GHUSER}/content-gitops \
--git-path=namespaces,workloads \
--namespace=flux | kubectl apply -f -

**Verify flux deployment to K8s node**
kubectl get pods --all-namespaces
kubectl -n flux rollout status deployment/flux

**Get flux RSA key to input into Github Settings > Deploy Keys**
kubectl identity --k8s-fwd-ns flux

#Name the key to match env 'qa' or 'prod'
#Check the Allow write access box

TROUBLESHOOTING

**Analyze the yaml used to install flux**
look in docs directory at flux_install_yaml.md

**Display the log produced by fluid**
kubectl -n flux logs deployment/flux

**Display details about the flux pod running**
kubectl -n flux get pods
copy the unique pod name to clipboard
kubectl -n flux describe pod [copied pod name]