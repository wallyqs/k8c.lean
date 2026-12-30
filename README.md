<p align="center">
  <img src="assets/logo-lean.webp" alt="k8c for Lean logo" width="480">
</p>

# k8c for Lean

Kubernetes client and `k8c-kubectl` CLI. Requires Lean 4.37.1 (no package dependencies), a C compiler and the zlib headers. HTTPS loads the OpenSSL 3 library (`libssl.so.3`, or Homebrew's `openssl@3` on macOS).

Version 0.1.0 follows [client-go at cd977426cd2c](https://github.com/kubernetes/client-go/commit/cd977426cd2cf215e1437a2976dbba3e62e8ed29).

## Install

```sh
lake new pods exe
cd pods
cat >> lakefile.toml <<EOF

[[require]]
name = "k8c"
git = "https://github.com/wallyqs/k8c.lean"
rev = "v0.1.0"
EOF
```

Put the program below in `Main.lean`.

## List pods

Reads `./kubeconfig` and prints up to 10 pod names in `default` (pass an empty path for in-cluster config or default `KUBECONFIG` / `~/.kube/config` rules):

```lean
import K8c
import K8cTyped

open K8c

def main : IO Unit := do
  let config ← buildConfigFromFlags "" "./kubeconfig" .null FileSystem.os
  let client ← Client.new config
  let page ← client.coreV1.pods "default" |>.list (.withLimit {} 10)
  for pod in (← page.get).items.getD #[] do
    IO.println ((pod.metadata.bind (·.name)).getD "")
```

Run with `lake exe pods`.

## Examples

### Server-side apply

```lean
let config ← IO.ofExcept (newApplyCoreV1ConfigMap "app-config" "default" #[("data", .map #[("mode", "prod")])])
let result ← client.coreV1.configMaps "default" |>.apply config (.withFieldManager {} "my-controller")
let saved ← result.get
```

Typed methods return an `ApiResult`: local failures throw, and a Kubernetes `Status` is in `result.error` beside `code`, `warnings` and `body`. `result.get` returns the object or throws that error.

### Watch pods

Stream pod events with automatic reconnect and bookmark recovery:

```lean
let pods := client.coreV1.pods "default"
let list ← (← pods.list).get
let version := (list.metadata.bind (·.resourceVersion)).getD ""
let watch ← pods.retryWatch (.withResourceVersion {} version)
try
  for event in watch do
    if let some pod := event.object then
      IO.println s!"{event.type} {(pod.metadata.bind (·.name)).getD ""}"
finally watch.close
```

### Discovery and dynamic resources

Resolve any API kind or CRD at runtime and read paged lists:

```lean
let catalog ← client.discover
let mapping ← IO.ofExcept (restMapping catalog (.map #[("group", "apps"), ("kind", "Deployment")]))
let page ← client.dynamicPages mapping "default" (.map #[("page-size", 100)])
```

### Raw REST requests

Pass ordered `rest.Request` builder calls for endpoints outside the typed clients:

```lean
let version ← client.request (.list #[.list #["absolute", "/version"]])
```

### Offline kubeconfig

Parse, minify, redact, and serialize kubeconfigs without a cluster:

```lean
let config ← IO.ofExcept (kubeconfigParse rawYaml)
let small ← IO.ofExcept (kubeconfigMinify config)
let text ← IO.ofExcept (kubeconfigWrite (kubeconfigRedact small))
```

These functions are pure. Those that take a `FileSystem` or another host run in `IO`, and `FileSystem.os` is the operating system's.

## Notes for Lean programs

- `import K8cTyped` for the models and typed clients. `import K8c` alone builds much faster, and has `Client`, `Value` and every function.
- A wait for a stream, a queue or a lease blocks its thread. Give each its own with `IO.asTask (prio := .dedicated)`. Any task can call `close` to end the wait.
- Tasks can share a `Client`.
- `CC` names the C compiler if it is not `cc`.

## kubectl

Call `K8c.runKubectl`, or run `lake exe k8c-kubectl` in this package. Follows [kubectl at 30b3ecddc9bb](https://github.com/kubernetes/kubectl/commit/30b3ecddc9bbf43edf608ffc9c247da875278712). Run `k8c-kubectl help` to list commands and `k8c-kubectl COMMAND --help` for options.

```sh
# Offline manifests and kustomize
k8c-kubectl version --client
k8c-kubectl create deploy demo --image=web:1 --dry-run=client -oyaml
k8c-kubectl kustomize ./overlay

# Query, watch, and wait
k8c-kubectl api-resources -owide
k8c-kubectl get pods -A --sort-by=.metadata.name
k8c-kubectl wait --for=condition=Ready pod/web --timeout=30s

# Remote exec and TCP port forwarding (localhost by default)
k8c-kubectl exec pod/web -- date
k8c-kubectl port-forward pod/web 8080:80
k8c-kubectl port-forward service/web :http

# Verbose HTTP tracing (stderr) and profiling
k8c-kubectl get pods --watch -v=6 --log-flush-frequency=1s
k8c-kubectl get pods -v=9
k8c-kubectl get pods --profile=cpu --profile-output=/tmp/cpu.pprof

# Shell completion (registers `kubectl`) and plugins
k8c-kubectl completion bash
k8c-kubectl plugin list
```

- `exec`, `attach`, `cp`, and interactive `run`/`debug` require WebSocket v5 (`cp` needs `tar` in the container).
- `port-forward` negotiates SPDY over WebSocket with direct SPDY fallback via the bundled [spdy.dev 0.1.0 runtime](https://github.com/wallyqs/spdy.dev/commit/13b543646160c07688b24a7de5745ff9181e9ba2).
- `-v=9` logs masked headers, a curl command, and timings without payloads; review logs before sharing.
- `proxy` and `port-forward` expose your credentials to callers; keep listeners on localhost or a private Unix socket.
- Plugins, completions, `edit`, and `diff` run programs from `PATH`; use a trusted `PATH` and preview mutations with `--dry-run=client` or `--dry-run=server`.

## Features

- **Typed API**: 164 resources across 23 API groups (56 group versions), 2190 generated models, and 148 server-side apply builders
- **Config & auth**: YAML 1.1 kubeconfig load/merge/validate/minify/flatten/redact, in-cluster config, rotating token files, mTLS, impersonation, and cached exec plugins
- **REST transport**: TLS/mTLS, same-server redirects, warning headers, Kubernetes `Status` errors, throttling, and retries
- **Dynamic & discovery**: unstructured clients, API discovery, REST mapping, paged lists, and conflict retries
- **Watches & informers**: streaming responses, bookmark recovery, shared informers with per-handler resync, filtered events, and local listers
- **Controllers**: typed work queues with per-key rate limiting, Lease-based leader election, LeaseCandidate publication and renewal (`coordination.k8s.io/v1beta1`)

## Public functions

Every public function in the namespace `K8c`:

<details>
<summary>All 122 public functions</summary>

- **Kubeconfig**: `kubeconfigDecode`, `kubeconfigParse`, `kubeconfigEncode`, `kubeconfigWrite`, `kubeconfigWriteToFile`, `kubeconfigResolvePaths`, `kubeconfigRelativizePaths`, `kubeconfigMinify`, `kubeconfigShorten`, `kubeconfigRedact`, `kubeconfigFlatten`, `kubeconfigLoad`, `kubeconfigDefaultFilename`, `kubeconfigLoadingRules`
- **Config validation**: `isConfigEmpty`, `kubeconfigValidate`, `kubeconfigConfirmUsable`
- **REST config and overrides**: `parseTimeout`, `restConfig`, `clientNamespace`, `mergedRawConfig`
- **Authentication and exec plugins**: `validatePluginPolicy`, `execCredentialRequest`, `execCredentialDecode`, `execCredentialExpired`, `execCredentialError`, `authHeaders`, `loadExecCredential`, `loadExecCredentialFromEnv`
- **Clientcmd and in-cluster config**: `inClusterConfig`, `isEmptyConfigError`, `isContextNotFound`, `isConfigurationInvalid`, `emptyConfigError`, `missingConfigMessage`, `deferredRawConfig`, `deferredClientConfig`, `deferredNamespace`, `buildConfigFromFlags`, `buildConfigFromGetter`, `defaultPathOptions`, `pathOptionsView`, `loadingRulesStartingConfig`, `pathOptionsStartingConfig`, `removeNamespacesPrefix`, `authInfoLoad`, `authInfoComplete`, `authInfoMergeConfig`, `modifyConfig`, `newKubeconfigPart`
- **REST requests**: `pathSegmentErrors`, `defaultVersionedApiPath`, `defaultServerUrl`, `serverUrlFor`, `kubernetesUserAgent`, `restRequest`
- **Responses, warnings and retries**: `restRetry`, `restWarnings`, `restResult`
- **Client transport and state**: `copyClientConfig`, `loadTlsFiles`, `clientTls`, `cachedFileToken`, `urlBackoff`, `clientHeaders`, `redirectChain`, `clientDo`, `clientRaw`, `clientStream`, `clientThrottle`, `restClientInfo`
- **Kubernetes API objects and apply**: `apiObject`, `applyConfiguration`, `applyFields`, `apiTime`, `apiQuantity`
- **Typed request execution**: `eventSelector`, `typedRequest`, `typedDo`
- **Dynamic resources, paging and conflict retry**: `dynamicRequest`, `dynamicDo`, `dynamicPages`, `conflictDefaults`, `retryOnConflict`
- **API discovery and REST mapping**: `discoveryMedia`, `splitDiscovery`, `preferredResources`, `restMapping`, `discoveryRequest`, `discoveryGet`, `discover`
- **Streaming watches and bookmark recovery**: `watchEvents`, `watchStream`
- **Informer stores, indexes and listers**: `cacheKey`, `splitCacheKey`, `cacheStore`, `filterEvents`, `informerUpdate`, `informerSchedule`
- **Reflector list/watch snapshots**: `reflectorRead`
- **Rate-limited work queues**: `queueLimiter`, `workQueue`
- **Leader election and Lease records**: `leaseLock`, `leaseRecord`, `leaseSpec`, `leaderConfig`, `leaderElection`
- **Coordinated LeaseCandidate publication**: `candidateConfig`, `candidateController`
- **YAML**: `yamlParse`, `yamlText`
- **URLs**: `urlResolve`, `urlParse`
- **Paths**: `pathClean`, `pathDir`, `pathJoin`, `pathRel`, `pathResolve`, `pathMakeAbs`
- **kubectl argument parsing**: `kubectlParse`
- **kubectl**: `kubectlRun`, `kubectlRunClient`

</details>

## Acknowledgements

k8c's behavior is derived from [client-go](https://github.com/kubernetes/client-go) and [kubectl](https://github.com/kubernetes/kubectl), the work of the Kubernetes Authors and community. See `NOTICE` and `LICENSES/` for the full notices.

k8c is an independent project and is not affiliated with or endorsed by the Kubernetes project.
