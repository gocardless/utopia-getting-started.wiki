[jsonnet]: https://jsonnet.org/
[jsonnet-intro]: https://www.abhishek-tiwari.com/jsonnet-a-data-templating-language-from-google/
[helm]: https://helm.sh/
[404]: https://github.com/gocardless/utopia-getting-started/wiki/404-Not-found

GoCardless uses [Jsonnet][jsonnet] ([intro][jsonnet-intro]) to produce JSON
configuration. Notably, this include Kubernetes configuration, a collection of
JSON objects often called manifests.

Writing configuration is a big part of modern infrastructure development. As
configuration gets more complex, we need tools to help manage the complexity.
GoCardless uses Jsonnet to produce many different types of configuration- this
document explains why Jsonnet was chosen, and some of the problems it solves.

# What is Jsonnet

Jsonnet is a configuration language that can be evaluated, like any other
programming language, to produce JSON output. It extends JSON to enable
configuration reuse, and flexible modification.

It is best understood through examples, and by [practicing (Tutorials:
Jsonnet)][404]. But first, we should motivate why Jsonnet needs to exist.

# Kubernetes, the problem

Kubernetes is an amazing piece of software that is incredibly complicated. It
provides a great use case for Jsonnet because the manifests (config files) you
use to configure Kubernetes can get so large and intricate.

To create a website in Kubernetes, you need to write configuration for several
different resources:

- `Deployment`, create a template for your containerised server, exposing some
  ports and defining how many replicas you want
- `Service`, you must instruct Kubernetes to expose the deployment replicas
  behind a DNS entry in its virtual network, to load-balance requests to your
  server ports
- `Ingress`, open access to the service to the outside world (requests from
  outside the cluster)

## YAML

It's possible to write this config in plain YAML. An example of just the
`Deployment` and `Service` is:

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: welcome
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      release: welcome
  template:
    metadata:
      labels:
        release: welcome
    spec:
      containers:
        - name: server
          image: welcome-server
          command: ['serve', '--port', '8080']
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: welcome
  namespace: default
spec:
  type: NodePort
  selector:
    release: welcome
```

Notice that within the `Deployment` resource, we have some duplication. The
`.spec.selector.matchLabels` should match the labels we define in the
`.spec.template.metadata.labels`, or our deployment will be invalid.

Across both `Deployment` and `Service`, we see more related values: the
`.metadata.namespace` field of both resources must match, and the
`.spec.selector` of the `Service` must match the labels defined on the
deployment. This will apply for any other service Kubernetes resources, such as
the `Ingress` resource we have omitted for readability.

We can solve the duplication by using YAML anchors, though anchors only work in
the same file, are easy to get wrong and will fail silently. None of these
qualities are what you want from a configuration language.

Nor do anchors help solve reusability. If someone wants to reuse this
configuration but change the number of replicas on the deployment, there is no
YAML mechanism for loading or overriding fields from a source template.

This encourages duplicating the YAML file, to change just one value. If all of
GoCardless engineers do this, we'd have millions of lines of YAML that no one
could ever properly understand.

## Jsonnet

Recall that Jsonnet is a configuration language that can be evaluated to JSON,
just like YAML. We can rewrite the YAML in Jsonnet, and solve some of these
problems along the way.

JSON is valid Jsonnet, so we can load our YAML, output it as JSON and have valid
Jsonnet. What follows is the result of doing just that, then running
`jsonnetfmt` to adjust the formatting to match the Jsonnet style guide:

```jsonnet
// welcome.jsonnet
{
  deployment: {
    apiVersion: 'apps/v1',
    kind: 'Deployment',
    metadata: {
      name: 'welcome',
      namespace: 'default',
    },
    spec: {
      replicas: 1,
      selector: {
        matchLabels: {
          release: 'welcome',
        },
      },
      template: {
        metadata: {
          labels: {
            release: 'welcome',
          },
        },
        spec: {
          containers: [
            {
              command: ['serve', '--port', '8080'],
              image: 'welcome-server',
              name: 'server',
              ports: [
                {
                  containerPort: 8080,
                },
              ],
            },
          ],
        },
      },
    },
  },
  service: {
    apiVersion: 'v1',
    kind: 'Service',
    metadata: {
      name: 'welcome',
      namespace: 'default',
    },
    spec: {
      selector: {
        release: 'welcome',
      },
      type: 'NodePort',
    },
  },
}
```

# Duplication

Now we live in Jsonnet, we can easily solve the duplication concerns. Jsonnet
allows referencing other parts of the Jsonnet document, much like YAML anchors,
but will raise exceptions if we make mistakes.

```diff
 {
+  local namespace = 'default',
   deployment: {
     apiVersion: 'apps/v1',
     kind: 'Deployment',
     metadata: {
       name: 'welcome',
-      namespace: 'default',
+      namespace: namespace,
     },
     spec: {
       replicas: 1,
       selector: {
-        matchLabels: {
-          release: 'welcome',
-        },
+        matchLabels: $.deployment.spec.template.metadata.labels,
       },
       template: {
         metadata: {
@@ -41,12 +40,10 @@
     kind: 'Service',
     metadata: {
       name: 'welcome',
-      namespace: 'default',
+      namespace: namespace,
     },
     spec: {
-      selector: {
-        release: 'welcome',
-      },
+      selector: $.deployment.spec.selector.matchLabels,
       type: 'NodePort',
     },
   },
```

The `namespace` local variable is used in both `Service` and `Deployment`
resources, ensuring consistency. The `Deployment` can reliably reference the
template labels in its selector, as can the `Service`- this has effectively
solved the inconsistencies we previously managed by hand.

# Overrides

Recall that other engineers might want to reuse our config, with a few small
modifications. YAML would force us to copy-and-paste, whereas Jsonnet provides:

- `import` functionality, allowing us to load existing Jsonnet/JSON files
- Syntax for overriding fields

Jsonnet is lazily-evaluated, which enables a useful overriding behaviour where
any Jsonnet structure can be overriden at any level. If the
Jsonnet sample we defined above is saved in `welcome.jsonnet`, we can write:

```jsonnet
local welcome  = import './welcome.jsonnet';

welcome {
  deployment+: {
    spec+: {
      // Override the replicas field
      replicas: 3,
    },
  },
}
```

When we evaluate this file, Jsonnet overrides the deeply nested `replicas` field
from the `welcome` template, leaving everything else untouched. This mechanism
allows us to flexibly override any field or structure we import, opening the
possibility to fully reuse existing configuration.

# Wider context

Managing Kubernetes config is so complex that there are a number of
highly-active projects which claim to solve the problem.

Probably the most popular is [Helm][helm]. Helm introduces charts, a 'package'
of Kubernetes manifests that are templated using either Go templates or Lua.

Each chart specifies input parameters to the template that users can provide to
modify the output. In our example, the welcome `Deployment` would look like
this:

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: welcome
  namespace: default
spec:
  strategy:
    type: RollingUpdate
  replicas: {{ .Values.replicas }}
  ...
```

This template is evaluated with the user provides values in order to generate a
manifest. The template string `{{ .Values.replicas }}` is replaced with the user
provided value, allowing users to customise the manifest output.

All this works great until you, the user of the chart, needs to modify a
parameter that hasn't been templated. If you want to change the
`.spec.strategy.type` from `RollingUpdate` to `Replace`, you must first modify
the chart to template the parameter.

This becomes a major issue, as users often hit edge cases where they need this
flexibility. Couple this with the terrible experience of developing Helm charts
(templating is horrible, and testing almost non-existant) and people hate the
experience.

Jsonnet, via its [override](#Overrides) mechanism, totally eliminates this
problem. Consumers can control any aspect of the base template without ever
requiring an upstream change- this is the primary reason we moved from Helm to
Jsonnet.

# Summary

Jsonnet helps create reuseable config, balancing the complexity of additional
language features against potential mountains of duplication.

While the language is limited, and flawed, we've found success despite these
limitations and now use it across GoCardless infrastructure. Developers should
invest in educating themselves to read and make simple modifications to Jsonnet
config, to enable them to better manage their services.
