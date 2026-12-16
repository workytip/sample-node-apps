# sample-node-apps

Two small Express apps used as the workload in my DEPI DevOps graduation project. Each one returns a page showing which app and host served the request, which makes Nginx load balancing between them visible.

Part of a three-repo project: [eks-terraform-infra](https://github.com/workytip/eks-terraform-infra) (Terraform for EKS), [k8s-applications](https://github.com/workytip/k8s-applications) (manifests and pipeline) and **sample-node-apps** (this repo).

| Path | What |
|---|---|
| `app1/`, `app2/` | Express server on port 3000 and a Dockerfile (`node:14-alpine`) |
| `Jenkinsfile` | Builds both images with Kaniko, pushes them to Docker Hub (`workytip/node-app1`, `workytip/node-app2`) and rolls them out on EKS |

## Build on EKS

Jenkins reads the `Jenkinsfile` from this repo, starts a build pod with Kaniko and kubectl containers, builds and pushes both images, then rolls them out:

![Jenkins build](docs/jenkins-build.png)

## Run locally

```bash
cd app1 && npm install && node server.js        # http://localhost:3000
docker build -t node-app1 app1 && docker run -p 3000:3000 node-app1
```
