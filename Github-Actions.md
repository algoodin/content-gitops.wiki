> We will be using Github Actions for our build workflow. It will build/compile our app source code, and send an image to Docker Hub. Once the image is in Docker Hub, the K8s manifest YAML can refer to the image that has been tagged, and flux can synchronize the manifest with the cluster. 

Refer to docs > Using Pull Requests for Release Gating