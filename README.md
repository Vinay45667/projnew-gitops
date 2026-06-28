# projnew-gitops

GitOps configuration repo for the ProjNew app. It holds the Kubernetes
manifests that describe how the app should run. Argo CD watches this repo and
keeps the cluster matching what is here - so a deployment becomes a Git commit.

Contents:
- deployment.yaml - runs the app (image, replicas, health checks)
- service.yaml    - exposes the app on a stable address

The app image it deploys: vinay2431/projnew:latest (on Docker Hub).

## Push this to GitLab

1. Create a new blank project on GitLab (no README), e.g. named "projnew-gitops".
   Copy its Git URL (https://gitlab.com/<your-username>/projnew-gitops.git).

2. From inside this folder:

       git init
       git add .
       git commit -m "Initial GitOps manifests"
       git branch -M main
       git remote add origin https://gitlab.com/<your-username>/projnew-gitops.git
       git push -u origin main

   Note: GitLab's default branch is usually "main". If yours is "master",
   use master in the last two commands.

## Use it manually first (sanity check)

In your Kubernetes cluster:

    kubectl apply -f deployment.yaml
    kubectl apply -f service.yaml
    kubectl get pods -w          # wait for READY 1/1
    curl localhost:30080/        # should return the app's home text

## Then point Argo CD at this repo (GitOps)

After installing Argo CD in the cluster, create an Application that points at
this repo. Example Application manifest (adjust repoURL and branch):

    apiVersion: argoproj.io/v1alpha1
    kind: Application
    metadata:
      name: projnew
      namespace: argocd
    spec:
      project: default
      source:
        repoURL: https://gitlab.com/<your-username>/projnew-gitops.git
        targetRevision: main          # or master
        path: .                       # manifests are at the repo root
      destination:
        server: https://kubernetes.default.svc
        namespace: default
      syncPolicy:
        automated:
          prune: true                 # delete resources removed from Git
          selfHeal: true              # revert manual cluster changes back to Git

## The GitOps moment

Once Argo CD is syncing this repo:
1. Edit deployment.yaml here, change `replicas: 1` to `replicas: 3`.
2. Commit and push.
3. Argo CD detects the change and scales the app to 3 pods - with no kubectl.
   That is GitOps: the Git commit IS the deployment.
