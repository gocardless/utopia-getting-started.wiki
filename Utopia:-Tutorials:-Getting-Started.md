[404]: https://github.com/gocardless/utopia-getting-started/wiki/404-Not-found
[docker]: https://www.docker.com/resources/what-container
[kubernetes]: https://kubernetes.io/
[google-load-balancing]: https://cloud.google.com/load-balancing/docs/load-balancing-overview

> This is a snapshot of GoCardless' internal Getting Started tutorial,
> open-sourced as an example of a full infrastructure stack.
> 
> See the associated blog post here: https://medium.com/gocardless-tech/gocardless-getting-started-infrastructure-tutorial-ab857aa91c9e

This tutorial deploys an application to GoCardless infrastructure, automatically
configuring the service for worldwide access via Google's [Cloud Load
Balancers][google-load-balancing].

Once complete, you'll have deployed an application and be able to make requests
to your server at a URL like https://alice-playground.playground.gocardless.dev/.

This tutorial assumes you have:

- Read [Why Jsonnet][404], and completed the [Jsonnet tutorial][404]
- Followed the [Environment Setup][404] guide for all
  GoCardless engineers, installing the `anu` and `utopia` commands
- Can run `anu version` and `utopia --version` on your local developer machine

Let's get going.

# 1. Update to the latest version of anu

The `anu` tool is bundled with several dependencies, such as the `utopia`
binary, `argocd` and more.

You should make it a habit to upgrade your anu version regularly, to ensure your
tools are compatible with the latest infrastructure.

```console
$ brew update
$ brew upgrade anu
$ utopia config setup
```

You may get errors from the last step regarding access to certain clusters (e.g
`prd-vault` and others). This doesn't mean that the setup has failed, don't
worry! You can just continue the tutorial. 

# 2. Create a repo with Appetiser

You need a place to write the code that powers your application. We use GitHub
for managing our source code, so you'll need to create a new GitHub repository
before we can deploy your application.

We use a tool called [Appetiser][404] to create GitHub repos with sensible
defaults. Visit [Appetiser][404] and fill out the form to create a new GitHub
repo with template code.

We suggest using the following field values:

> *From now on, this tutorial assumes your name is Alice, and all examples will
> name resources like so. This means when we create a repository, we’ll create
> gocardless/alice-playground. When you create your resources, make sure to
> change Alice for your GC canonical email/username. Eg. if your GC email is
> bob@gocardless.com, your repository would be gocardless/bob-playground.*

> *If you are not sure what is your GC canonical email/username you can use
> `utopia config whoami` to find out.*

- What's the name of your app? `<gc-cannocial-username>-playground`
- Please briefly describe your app? `Utopia app playground`
- What team does this repository belong to? `<your-team>`
- Is this a production service? `Yes`
- What language are you going to use? `playground`

[[images/utopia/getting-started/appetiser-create.png]]

**Please keep in mind it might take a few minutes for your repository to appear
and then it might take a few more minutes for the playground application to be
added.**

Click the appetiser `here` link to go-to the new repository. Your repository
should be available at https://github.com/gocardless/alice-playground, but
with your GC cannocial username instead of alice.

While `playground` isn't actually a language, selecting this option will
install the getting started template server, which allows you to follow this
tutorial.

The template server is a small Golang app that hosts a server, and can be
configured to do things via a cron. You can see what this server does by
checking your README, or viewing the [source in appetiser][404].

When you load your new repo, you should see a:

- `Dockerfile`, for building a [Docker (see Life of a container)][404] image
  that is used to deploy your application to production. Our
  [container-builder][404] service builds a new image every time you push a
  change to your repo
- `main.go`, containing the code that powers the server. It is well commented
  with explanations of why it behaves as it does, and it follows the [GoCardless
  application specification][404] exactly

[[images/utopia/getting-started/github-repo-splash-page.png]]

If you have Go installed, you should be able to run the app with `go run`:

```console
$ git clone git@github.com:gocardless/alice-playground.git
$ cd alice-playground
$ go run main.go
usage: echo-server [<flags>] <command> [<args> ...]

Echo messages

Flags:
  --help   Show context-sensitive help (also try --help-long and --help-man).
  --debug  Enable debug logging
  --metrics-listen-address="0.0.0.0:4567"
           Expose metrics on this address

Commands:
  help [<command>...]
    Show help.

  serve [<flags>]
    Run a webserver that echos response bodies

  shout --endpoint=ENDPOINT [<flags>]
    Shout (send) a message to a configured endpoint

  work --endpoint=ENDPOINT [<flags>]
    Continuously send messages to a configured endpoint
```

Now we have a working app, we need to create our service deployment
configuration.

# 3. Create service configuration directory

So far we've created a repository with sample code that can power a server. Now
we need to create the config that tells our infrastructure what this code is,
along with where and how to deploy it.

Service configuration lives in [anu/utopia/services][404], where each service
has a separate config directory. Open a terminal and change into `anu/utopia`,
then:

* Make sure to change `alice` to match your GC canonical email/username,
* Put you're team's name instead of `<your-team>` (the `--team` flag tab
  completes or you can get team names from the registry with `$ utopia registry
  | jq -r '.teams[].spec.name' | sort` ,
* Put your team's default alerts channel for `<slack-channel>`. However if your
  team doesn't have an alerts channel, you can use `playground-alerts`. You can
  get a list of known alert channels with `$ utopia registry | jq -r
  '.services[].spec.environments[].spec.alertsChannel' | sort | uniq`
* For most services you wouldn't provide a `--path` however for the playground
  services we want them all grouped under the playground directory.

```console
$ git clone git@github.com:gocardless/anu
$ cd anu/utopia
$ git checkout -b alice-playground
Switched to a new branch 'alice-playground'
$ utopia config generate \
  --ingress \
  --service alice-playground \
  --team <your-team>\
  --repository gocardless/alice-playground \
  --path playground \
  --alerts-channel <slack-channel>

creating new service directory at ~/anu/utopia/services/playground/alice-playground
rendering template Makefile -> Makefile
rendering template README.md.tmpl -> README.md
rendering template app/app.libsonnet.tmpl -> app/app.libsonnet
rendering template metadata.jsonnet.tmpl -> metadata.jsonnet
rendering template pipelines.yaml -> pipelines.yaml
success! generated new service directory ~/anu/utopia/services/playground/alice-playground
```

**Note that the optional `--ingress` flag here sets up a public and
unauthenticated ingress to your application. Internal production services will
not require this or should instead use the [iap-proxy][404] for restricted
access.**

This has created a new directory, `utopia/services/playground/alice-playground`,
that will contain all our service configuration. It includes a `README.md` with
placeholder text for your service, along with a few other files, and an
application template that provisions a server, exposed via a Kubernetes ingress.

Take a moment to browse these files, to understand what has been created. Each
file is documented by the [services README.md][404], describing purpose and
linking to reference documentation for each entry.

The next step is to customise them for our service.

# 4. Configure an environment

Now we have our service configuration template, we need to configure it for our
service. Open a terminal and change to your service directory
(`anu/utopia/services/playground/alice-playground`). You should see a file called
`metadata.jsonnet`, which looks like this:

[[images/utopia/getting-started/service-metadata-jsonnet.png]]

`metadata.jsonnet` defines the service, along with associated metadata (like
owning team, alert channel) and service environments. The [service registry
(Explanation: Registry)][404] is built from each `metadata.jsonnet`, and various
tools use the registry to provision service resources, like Kubernetes
namespaces.

> These files tell our infrastructure about your service, and you won't be able
> to deploy anything you haven't defined here!

Our service should deploy to a single environment, which we call `playground`. The
registry needs to know about this environment, including details like where the
environment is deployed. The service data model is:

- [**Services**][404] have many environments
- [**Environments**][404] have many deployment **targets**
- [**Targets**][404] are deployable units, defining a deployment strategy and location

The default utopia deployment strategy is `argo`, which means your target
deploys using [ArgoCD (Explanation: ArgoCD)][404]. We want to deploy our
`playground` environment to the `lab` Kubernetes cluster.

> Message the #core-infrastructure Slack channel if you are unsure about what
> Kubernetes cluster (context), namespace, or release to use.

Open the `metadata.jsonnet` file and replace the commented environments with
this information:

```jsonnet
// anu/utopia/services/playground/alice-playground/metadata.jsonnet
service.new('alice-getting-started', 'gocardless/alice-playground') +
service.mixin.withTeam('<your-team>') +
service.mixin.withChannels(alerts='<slack-channel>') +
service.mixin.withEnvironments(
  environment.map(
    environment.mixin.rbac.withAdmins('<your-team>'),
    function(environment) [
      environment.new('playground', [
        argo.new(context='lab', namespace='alice', release='playground'),
      ]),
    ],
  )
)
```

Next, configure the `playground` instance...

# 5. Configure an instance

Now you've added an environment with a deployment target to the
`metadata.jsonnet` file, re-run `utopia config generate` inside the service
directory:

```console
$ cd utopia/services/playground/alice-playground
$ utopia config generate
service exists, generating service instances from metadata.jsonnet
generating service instance instances/lab/alice/playground.jsonnet
```

Now `metadata.jsonnet` defines a deployment target, `utopia config generate` can create a
file that defines this instance. This template is created at
`instances/lab/alice/playground.jsonnet` (remember to see
[anu/utopia/services][404] for documentation on directory structure).

The template instance file looks something like this:

```jsonnet
// instances/lab/alice/playground.jsonnet
local app = import '../../../app/app.libsonnet';

app {
  _config+:: {
    release: 'playground',
    namespace: 'alice',
    environment: 'playground',
    envvars+: {
      ENVIRONMENT: 'playground',
    },
  },

  resources+: {
    // Dummy server created by utopia config generate, with an override for the
    // replica-count.
    server+: {
      spec+: {
        replicas: 1,
      },
    },
  },
}
```

This file inherits from the base template, `app/app.libsonnet`, and overrides
parameters that are specific to this release. In this example, we override the
`replicas` parameter on the server resource, though you might also configure an
environment name, GCP project, etc. Setting replicas to 1 tells Kubernetes to
deploy a single pod to run the `echo-server` command.

To understand what this configuration does, run `make` in the service directory.
Several files in utopia are auto-generated from jsonnet templates, and running
`make` will regenerate them. These files are:

### Jsonnet snapshots

To help verify jsonnet files, the makefile generates snapshots of the Kubernetes
manifests generated from each service instance file, creating a `.yaml` file of
the same name next to each instance jsonnet. You can see this in `instances`:

```
$ tree instances
instances
└── lab
    └── alice
        ├── playground.jsonnet
        └── playground.yaml      << snapshot of playground.jsonnet
```

Looking for our server deployment, we'll see a Kubernetes `Deployment` called
`alice-playground` with `1` replicas:

```console
$ make
...
$ grep -A20 -B1 Deployment instances/lab/alice/playground.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: alice-playground
    component: default
    environment: playground
    part-of: alice-playground
    release: playground
    role: server
  name: playground-server-default
  namespace: alice
spec:
  replicas: 1
  revisionHistoryLimit: 3
  selector:
    matchLabels:
      app: alice-playground
      component: default
      environment: playground
      part-of: alice-playground
```

### `utopia/services/index.jsonnet`

`make` also modifies `utopia/services/index.jsonnet`, which loads all
`metadata.jsonnet` files from every utopia service.

If you diff `index.jsonnet`, you'll see the `metadata.jsonnet` is now loaded:

```diff
 [
   (import './cluster/metadata.jsonnet') {
      spec+: {
              path: 'utopia/services/cluster',
      },
+  (import './alice-playground/metadata.jsonnet') {
+      spec+: {
+              path: 'utopia/services/playground/alice-playground',
+      },
   (import './frontier/metadata.jsonnet') {,
      spec+: {
              path: 'utopia/services/frontier',
      },
 ]
```

This index is loaded by the [service registry (Explanation: Registry)][404].
Adding our `metadata.jsonnet` informs the global registry of our service, and
other systems use this data to generate related resources.

Some of these systems produce snapshots, just like your service. You'll see this
reflected in the final modified file:

### `utopia/services/cluster/instances/lab.yaml`

`utopia/services/cluster/instances/lab.yaml` has been modified, as the cluster
service creates resources for everything in the registry.

Now we've added an entry for `alice-playground`, the lab cluster will try
creating core resources like Kubernetes namespaces. You can see that in the
`lab.yaml` snapshot file:

> What is produced may change as we evolve utopia.
>
> As an example, we might add GCP service accounts and IAM permissions to all
> services in future, which would be managed in services/cluster.

```diff
diff --git a/utopia/services/cluster/instances/lab.yaml b/utopia/services/cluster/instances/lab.yaml
index e69de29bb..ab20814c5 100644
--- a/utopia/services/cluster/instances/lab.yaml
+++ b/utopia/services/cluster/instances/lab.yaml
@@ -0,0 +1,20 @@
+---
+apiVersion: v1
+kind: Namespace
+metadata:
+  annotations: {}
+  labels:
+    istio-injection: enabled
+    logstash: production
+    theatre-envconsul-injector: enabled
+  name: alice
+---
+apiVersion: v1
+kind: ResourceQuota
+metadata:
+  name: default
+  namespace: alice
+spec:
+  hard:
+    cpu: "8"
+    memory: 12Gi
```

That's it! You've made all your config changes. Next step is committing them...

# 6. PR your changes

So far, you have:

- Created a new service directory at`utopia/services/playground/alice-playground`
  using `utopia config generate`
- Defined a service environment called `playground`, that deploys a single target
  to the `lab` Kubernetes cluster, in the `alice` namespace, released with the
  name `playground`
- Configured the instance with a single deployment replica
- Registered the `alice-playground` service with the global registry

Commit all your work, then push it to anu and open a PR:

```console
$ git status
On branch alice-playground
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   utopia/services/cluster/instances/lab.yaml
        new file:   utopia/services/playground/alice-playground/Makefile
        new file:   utopia/services/playground/alice-playground/README.md
        new file:   utopia/services/playground/alice-playground/app/app.libsonnet
        new file:   utopia/services/playground/alice-playground/instances/lab/alice/playground.jsonnet
        new file:   utopia/services/playground/alice-playground/instances/lab/alice/playground.yaml
        new file:   utopia/services/playground/alice-playground/metadata.jsonnet
        new file:   utopia/services/playground/alice-playground/pipelines.yaml
        modified:   utopia/services/index.jsonnet
        modified:   utopia/services/pipelines.jsonnet
$ git commit -m "utopia/services/playground/alice-playground"
$ git push origin alice-playground
Enumerating objects: 16, done.
Counting objects: 100% (16/16), done.
Delta compression using up to 8 threads
Compressing objects: 100% (10/10), done.
Writing objects: 100% (11/11), 2.06 KiB | 703.00 KiB/s, done.
Total 11 (delta 5), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (5/5), completed with 5 local objects.
remote:
remote: Create a pull request for 'alice-playground' on GitHub by visiting:
remote:      https://github.com/gocardless/anu/pull/new/alice-playground
remote:
To github.com:gocardless/anu
 * [new branch]          alice-playground -> alice-playground
```

Create a new PR with your changes, which will tag the Core Infrastructure team
for review. Go to the #core-infrastructure Slack channel and message a link to
your PR, tagging the Core Infrastructure FR, to ask them to review your changes.

> Deploying new services can be dangerous, especially if the service is deployed
> to the wrong place. Use the SRE team to validate your configuration and catch
> any mistakes.

> After your PR is approved and merged into master, our script picks up the new
> changes and automatically syncs your new resources on the registry in
> [ArgoCD][404], as long as the service is being deployed into a non-privileged
> cluster such as `lab` (if this is not the case, then an SRE must manually sync
> the registry to initially provision the application).

# 7. Deploy the service

The [ArgoCD (Explanation: ArgoCD)][404] tool continuously pulls service
configuration from utopia, then uses the `utopia jsonnet show` command to
generate Kubernetes manifests from your service instance files. It compares
these manifests to whatever is in the cluster, and provides the ability to
'sync' the changes, by making the resources in the cluster look like has been
produced from the configuration files.

Your service now exists, and has been created in ArgoCD. You'll be able to find
it by searching for your service name from our ArgoCD homepage. Your playground
ArgoCD application should be 'out-of-sync', and the resources it wants to create
will be 'missing':

[[images/utopia/getting-started/argocd-getting-started-missing.png]]

While we've configured the infrastructure to know about this environment, we
haven't yet deployed `playground` - that's why our resources are missing. To fix this,
we'll use the `anu` tool to trigger a deployment for this environment. We'll
deploy our service using the master branch of the template repository we created
in step (1):

```console
$ anu deployments create --repo alice-playground --env playground --revision master
INFO[0000] Creating Github deployment...                 env=playground repo=gocardless/alice-playground revision=7137a9b3951c40d60f37ebfaff66d841b42f1efc source="trigger.go:85"
INFO[0001] Triggering Buildkite pipeline...              deployment=248371610 source="trigger.go:92"
INFO[0002] No Buildkite pipeline to trigger              source="trigger.go:114"
INFO[0002] Log output for deployment hooks can be seen in Kibana with filter kubernetes.labels.deployment:248371610  source="trigger.go:126"
```

This command triggers a deployment, which will get picked-up by our continuous
deployment system, [dispatcher][404]. The dispatcher will act on this deployment
and you'll see a Slack notification go to the #deploys channel:

[[images/utopia/getting-started/slack-deploy-notification.png]]

If you click the 'Progress Log' link, you'll be taken to a view of the
deployment pipeline in Tekton, which looks like this:

[[images/utopia/getting-started/deploys-pipeline-view.png]]

You should see the pipeline contact ArgoCD and issue a sync for our application,
showing the resources that are out-of-sync and how they'll be changed. Once the
deployment completes, returning to your ArgoCD application page should show that
everything is now successfully synced:

[[images/utopia/getting-started/argocd-getting-started-synced.png]]

As every resource is green, and the app is healthy, you know things are
successfully deployed. It might take some time to go green, especially with the
ingress and certificate chain - this process involves registering an SSL
certificate with Let's Encrypt, and updating [Google Cloud Load
Balancers][google-load-balancing], which takes anywhere up to 15m to complete.

The `playground` environment has now been deployed, and your service should be
available publicly. You will be able to access the health check endpoint at
https://\<service-name\>.playground.gocardless.dev, for example:

```console
$ curl -v https://alice-playground.playground.gocardless.dev/health_check
healthy
```

Or open the splash pages in your browser:

[[images/utopia/getting-started/getting-started-splash-page.png]]

We encourage that you keep your playground around, it would be useful for
other utopia tutorials and how-tos and also for small experimentation.
