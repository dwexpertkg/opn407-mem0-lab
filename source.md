# Open source agent memory with Mem0

**OPN407 — complete participant guide for the December 3, 2026 event**

**Participant link: [tinyurl.com/OPN407Mem0Lab](https://tinyurl.com/OPN407Mem0Lab)**

Use this page for the entire Mem0 lab, from dependency preparation through the memory exercises, with optional cleanup at the end. It includes the two live-event workarounds at the steps where you need them, so you do not need to switch between the Workshop Studio Mem0 chapter and a separate patch page.

This guide uses the lab package already installed by the **existing Workshop Studio event build**. Keep that package and follow the commands below. You still build the lab's application image in **Validate and build**, as part of the original exercise; no new Workshop Studio content build or patched source download is required.

Run the commands in the event's **CodeEditor terminals**, using the provided workshop account and EKS cluster. Complete the event sign-in, CodeEditor access, Bedrock access, and cluster-access introduction first. No installation from an earlier lab is required.

### Follow this order

1. [Prepare lab dependencies](#prepare-lab-dependencies), with the Keycloak startup fix included in the preparation command.
2. [Validate and build](#validate-and-build).
3. [Configure identity and IAM](#configure-identity-and-iam).
4. [Deploy with Helm](#deploy-with-helm), then apply the included Travel Agent workaround before the first prompt.
5. [Exercise memory](#exercise-memory): all seven steps.
6. **Optional:** [Clean up the memory lab](#clean-up-the-memory-lab), when you are finished and no other lab still needs the Weather Agent.

**Already partway through?** Resume at your current section. If Helm deployment is already verified, go directly to [Step 4: Apply the Travel Agent live-event workaround](#step-4-apply-the-travel-agent-live-event-workaround), restart any existing Travel Agent port forward, and continue with the exercises. If a prompt is still in progress, stop that request with **Ctrl+C** before applying the patch. If you cleaned up and are starting again, follow [Restarting the lab](#restarting-the-lab).

## Before you begin

Open a command terminal in CodeEditor and load the workshop environment:

```bash
source ~/.bashrc.d/env.bash
: "${MEM0_LAB_DIR:?Workshop Mem0 package is not configured}"
: "${CLUSTER_NAME:?Workshop cluster is not configured}"
: "${AWS_REGION:?Workshop Region is not configured}"
: "${ECR_REPO:?Workshop ECR registry is not configured}"
: "${BEDROCK_MODEL_ID:?Workshop Bedrock model is not configured}"
test -d "$MEM0_LAB_DIR"
kubectl get nodes
```

The commands should complete without an error. If a required variable, the packaged lab directory, or cluster access is missing, ask a facilitator to check the base event environment before proceeding.

The cluster and application workloads use `us-west-2`. The embedding client uses `us-east-1`; the deployment command below sets that explicitly.

Keep a command terminal for setup and the exercises. During the exercises, you will also keep two port-forward terminals running, then add a third port forward when inspecting the Memory service.

## Lab overview

This is the workshop's Mem0 chapter. Before you add Mem0, the Travel Agent can coordinate with the Weather Agent, but each request starts with no knowledge of the authenticated traveler.

Alice tells the Travel Agent that she is visiting San Francisco and prefers museums and vegetarian restaurants. On a later request, including one in a new session, the agent should recall those durable preferences, combine them with current conditions from the Weather Agent, and create a personalized plan. Bob must never receive Alice's memories, even if he knows her session ID.

In this chapter, you build that experience without requiring any earlier lab installation:

- **Mem0 OSS** manages session, long-term, and agent procedural memory.
- **Qdrant OSS** stores vectors on an encrypted EBS volume in Amazon EKS.
- **Amazon Bedrock** runs Claude Haiku 4.5 for memory extraction and Amazon Nova Multimodal Embeddings for retrieval.
- **OpenID Connect (OIDC)** establishes the memory owner. This chapter runs its own Keycloak instance in `memory`, while the application code remains provider-neutral and can be pointed at Cognito or another provider.
- **A2A** remains the link from the memory-aware Travel Agent to the Weather Agent that the preparation script ensures is available.

The preparation script makes this chapter self-contained. It validates the base workshop environment, installs a missing Weather Agent, and deploys a dedicated Keycloak service for one OIDC client (`mem0-lab`) and two users. Keycloak, Mem0, and Qdrant all live in the `memory` namespace and are independent of the later MCP Gateway & Registry chapter.

The chapter uses three memory scopes:

- **Session memory** belongs to one authenticated user and one session. It keeps the exact exchanges from that conversation.
- **Long-term memory** belongs to one authenticated user across sessions. It keeps extracted facts such as Alice's dining and activity preferences.
- **Procedural memory** belongs to the Travel Agent and is shared across users. It gives the agent reusable operating guidance without exposing one traveler's personal memories to another.

### Component responsibilities

| Component                | Responsibility in the travel-planning use case                                                                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Keycloak                 | Authenticates Alice and Bob and issues signed OIDC access tokens. It does not store or authorize memories.                                                                                 |
| OpenID Connect (OIDC)    | Defines the token contract that carries the trusted issuer (`iss`) and user subject (`sub`). OIDC is a standard, not another deployed service.                                             |
| Travel Agent             | Receives the authenticated prompt, recalls relevant context, asks the Weather Agent for live information when needed, generates an answer, records the exchange, and returns the response. |
| Weather Agent            | Provides current weather, forecasts, and alerts over A2A. It is a stateless specialist and does not manage traveler identity or preferences.                                               |
| Mem0 Memory service      | Wraps Mem0 OSS with the chapter's authenticated API. It applies memory scopes, recalls relevant context, and extracts durable preferences from completed exchanges.                        |
| Qdrant                   | Persists and searches embeddings and their memory metadata. Mem0 decides what and how to remember; Qdrant provides vector storage and retrieval.                                           |
| Amazon Bedrock           | Runs Claude Haiku 4.5 for Travel Agent reasoning and Mem0 extraction, and Nova Multimodal Embeddings for semantic retrieval.                                                               |
| EKS Pod Identity and IAM | Authorize the Travel Agent and Mem0 pods to call the required Bedrock models. This AWS workload identity is separate from the OIDC identity that establishes who owns a traveler's memory. |

### Follow one request

1. Keycloak authenticates Alice and issues a signed OIDC access token.
2. Alice sends the token, a session ID, and her prompt to the Travel Agent.
3. The Travel Agent validates the token and forwards the same bearer token to the Mem0 Memory service with a recall request.
4. The Mem0 Memory service validates the token independently, derives Alice's memory owner from its trusted claims, and asks Mem0 for relevant context.
5. Mem0 searches Qdrant for Alice's current-session and long-term memories, plus the Travel Agent's shared operating procedure.
6. The Travel Agent adds the recalled context to its reasoning and, when the question needs current conditions, calls the Weather Agent over A2A.
7. The Travel Agent generates a personalized answer, then sends the completed exchange to the Mem0 Memory service.
8. Mem0 keeps the exact exchange in Alice's session memory, extracts useful long-term preferences, creates embeddings, and persists them in Qdrant for later requests.
9. After the memory write completes, the Travel Agent returns the answer to Alice.

**Why Keycloak?**

Mem0 does not require Keycloak. This chapter deploys a small, chapter-owned Keycloak service so the Alice and Bob isolation exercise has an open source OIDC identity provider without depending on another chapter or an external identity system. Accepting a caller-provided `user_id` would let a caller claim another traveler's memories. Instead, both services validate a signed token using Keycloak's public keys and derive the owner from its trusted claims.

The application depends on OIDC, not specifically on Keycloak. A compatible provider such as Amazon Cognito or an enterprise identity provider can replace it through the OIDC configuration described in **Configure identity and IAM**.

**Embedding Region exception**

The cluster, application services, Qdrant, and EBS volumes remain in `us-west-2`. Only embedding requests use the Bedrock endpoint in `us-east-1` because [Nova Multimodal Embeddings is available only in US East (N. Virginia)](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-multimodal-choose-approach.html). The Helm command in this guide keeps that embedding Region explicit.

### What you will do

| Section                    | Outcome                                                                     |
| -------------------------- | --------------------------------------------------------------------------- |
| Prepare lab dependencies   | Validate cluster access and deploy the chapter-owned application services   |
| Validate and build         | Run the pinned compatibility suite, build one image, and push it to ECR     |
| Configure identity and IAM | Add two Keycloak users and verify prepared Bedrock Pod Identity             |
| Deploy with Helm           | Install the Mem0 services and Qdrant into `memory`                          |
| Exercise memory            | Prove session recall, cross-session recall, user isolation, and persistence |

**No earlier lab installation required**

You can start here after **Introduction / Cluster Access**. The preparation script installs the application services this chapter needs when they are missing, so you do not need to complete Chapters 1 or 2 first.

### Chapter details

- **Target audience**: Platform engineers and ML engineers who want to run AI agents on Kubernetes
- **Duration**: Approximately 20 minutes for the exercises and setup on a ready environment; allow additional time for image builds, first startup, or new node and storage provisioning
- **Region**: The workshop runs in US West (Oregon) `us-west-2`; only Nova embedding calls use US East (N. Virginia) `us-east-1` because of model availability
- **Cost**: The event account is provided at no charge. To run this chapter in your own account, see [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/), [Amazon EC2 pricing](https://aws.amazon.com/ec2/pricing/), [Amazon ECR pricing](https://aws.amazon.com/ecr/pricing/), and [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/).

## Prepare lab dependencies

This chapter can be completed in sequence or started directly after **Introduction / Cluster Access**. It does not depend on an installation from any earlier lab.

Its only prerequisite is the shared workshop baseline established before every chapter: the EKS cluster and kubeconfig, workshop environment variables, ECR and Bedrock access, staged agent source, and the bootstrapped Weather MCP service. These are part of the base environment, not an earlier lab installation.

The Mem0 Travel Agent uses:

- a Weather Agent reached over A2A.
- a dedicated Keycloak service for standards-based OIDC identity.

The prerequisite script owns that preparation. It validates the base workshop environment, ensures a compatible Weather Agent is available, and deploys the identity service owned only by this chapter.

### Step 1: Check and prepare the dependencies

**Copy and run this entire block once in one CodeEditor command terminal.** It includes the Keycloak startup fix before dependency preparation waits for readiness. Keep this terminal open until it prints **Preparation complete; Keycloak startup fix verified.**

If an earlier preparation command is still running in this terminal, stop it with **Ctrl+C** first, then run this complete block.

```bash
(
  set -euo pipefail
  source ~/.bashrc.d/env.bash
  : "${MEM0_LAB_DIR:?Run this in the workshop CodeEditor terminal}"

  prepared_script="$(mktemp "$MEM0_LAB_DIR/scripts/.opn407-prepare.XXXXXX")"
  trap 'rm -f "$prepared_script"' EXIT

  python3 - "$MEM0_LAB_DIR/scripts/ensure-prerequisites.sh" "$prepared_script" <<'PY'
from pathlib import Path
import sys

try:
    original = Path(sys.argv[1]).read_text()
    start = original.index("ensure_identity_resources() {")
    end = original.index("\nrequire_command base64", start)
except (OSError, ValueError):
    raise SystemExit("Preparation script not recognized; ask a facilitator.")
identity = original[start:end]

changes = [
    (
        '  if identity_ready; then\n'
        '    echo "Mem0 Keycloak is already ready."\n'
        '    return\n'
        '  fi\n',
        '',
    ),
    (
        'spec:\n  replicas: 1\n  strategy:\n    type: Recreate\n',
        'spec:\n  replicas: 1\n  progressDeadlineSeconds: 1200\n'
        '  strategy:\n    type: Recreate\n',
    ),
    (
        '            timeoutSeconds: 10\n            failureThreshold: 60\n',
        '            timeoutSeconds: 10\n            failureThreshold: 180\n',
    ),
    (
        '              cpu: 500m\n              memory: 1Gi\n'
        '            limits:\n              memory: 2Gi\n',
        '              cpu: "2"\n              memory: 4Gi\n'
        '            limits:\n              memory: 4Gi\n',
    ),
    (
        '-n "$MEMORY_NAMESPACE" --timeout=600s; then',
        '-n "$MEMORY_NAMESPACE" --timeout=1200s; then',
    ),
    (
        '  if ! identity_ready; then\n',
        '  for attempt in $(seq 1 30); do\n'
        '    if identity_ready; then break; fi\n'
        '    sleep 2\n'
        '  done\n\n'
        '  if ! identity_ready; then\n',
    ),
]

if any(identity.count(old) != 1 for old, _ in changes):
    raise SystemExit(
        "The installed preparation script does not match this event guide. "
        "Stop here and ask a facilitator; do not run the unpatched script."
    )
for old, new in changes:
    identity = identity.replace(old, new, 1)

Path(sys.argv[2]).write_text(original[:start] + identity + original[end:])
print("Keycloak startup fix prepared; starting dependency preparation.")
PY

  bash -n "$prepared_script"
  bash "$prepared_script"

  kubectl get deployment mem0-keycloak --namespace memory -o json |
    jq -e '
      .spec.progressDeadlineSeconds == 1200
      and any(.spec.template.spec.containers[];
        .name == "keycloak"
        and .resources.requests.cpu == "2"
        and .resources.requests.memory == "4Gi"
        and .resources.limits.memory == "4Gi"
        and .startupProbe.failureThreshold == 180)
    ' >/dev/null

  echo "Preparation complete; Keycloak startup fix verified."
)
```

On a clean workshop environment, the block:

1. creates the encrypted `auto-ebs-sc` StorageClass when it is missing.
2. builds and deploys the Weather Agent when needed, or verifies the existing one.
3. deploys the chapter-owned Keycloak service with the startup fix already included, then waits for its readiness.

Expected ending:

```text
Keycloak startup fix prepared; starting dependency preparation.
...
Mem0 prerequisites are ready:
[ready] Weather Agent: weather-agent.agents:9000
[ready] Keycloak: mem0-keycloak.memory
[ready] StorageClass: auto-ebs-sc
Preparation complete; Keycloak startup fix verified.
```

<a name="keycloak-startup-patch-during-prepare-lab-dependencies"></a>
<a id="keycloak-startup-workaround-for-this-event-build"></a>

#### Keycloak startup settings included

The block reserves **2 CPUs and 4 GiB of memory** for Keycloak, sets its memory limit to **4 GiB**, gives the startup probe a nominal **15-minute** budget, and extends the deployment progress deadline and rollout wait to **20 minutes**. These settings apply before the first Keycloak readiness wait. EKS Auto Mode may add suitable node capacity.

The block runs a temporary copy of the installed preparation script. The original event package and compatibility tests stay unchanged. The temporary copy is removed when the command finishes. The existing Keycloak image, administrator Secret, realm data, PVC, and `Recreate` strategy are retained.

**For a retry or a fresh start after cleanup, rerun this same complete block.** It handles a new, partially prepared, or already-ready Keycloak deployment. There is no separate Keycloak patch step or second-terminal task. If it reports an unrecognized preparation script, stop and ask a facilitator.

**Allow time for first startup**

The direct-start path builds the Weather Agent, attaches storage, and starts Keycloak. This chapter does not install or depend on CloudNativePG, the Keycloak Operator, or PostgreSQL. The Registry, Gateway, Auth Server, their Keycloak instance, and their databases are not installed by this chapter.

**Workshop identity deployment**

This chapter uses Keycloak development mode with its `dev-file` database to keep the lab self-contained. The EBS volume preserves user subjects across pod restarts. For production, run Keycloak in production mode with TLS and a supported external database.

Continue to **Step 2: Verify the chapter services** below. The Travel Agent workaround is a separate block later, after Helm deployment verification.

### Step 2: Verify the chapter services

Confirm that the Weather Agent and the Memory-owned identity service are ready:

```bash
kubectl get deployment,service -n agents \
  -l app.kubernetes.io/name=weather-agent

kubectl get deployment/mem0-keycloak \
  service/mem0-keycloak \
  persistentvolumeclaim/mem0-keycloak-data \
  -n memory

kubectl get storageclass auto-ebs-sc -o name
```

The output is similar to the following:

```text
NAME                            READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/weather-agent   1/1     1            1           4m

NAME                    TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/weather-agent   ClusterIP   172.20.10.25   <none>        9000/TCP   4m

NAME                              READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/mem0-keycloak     1/1     1            1           3m

NAME                       TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/mem0-keycloak       ClusterIP   172.20.42.18   <none>        80/TCP    3m

NAME                                        STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
persistentvolumeclaim/mem0-keycloak-data    Bound    pvc-e2fcdd2a-05c0-48e6-a135-a02e96efb281   2Gi        RWO            auto-ebs-sc    3m

storageclass.storage.k8s.io/auto-ebs-sc
```

For another preparation attempt, rerun the complete Step 1 block. For a read-only check, use:

```bash
"$MEM0_LAB_DIR/scripts/ensure-prerequisites.sh" --check
```

The later **MCP Gateway & Registry** chapter installs and owns a separate identity stack. You can run or clean up either chapter without changing the other.

## Validate and build

The bootstrap placed the complete lab package in `$MEM0_LAB_DIR`. It contains the Python services, tests, setup scripts, and Helm chart:

```bash
source ~/.bashrc.d/env.bash
tree -L 3 "$MEM0_LAB_DIR"
```

The output begins with the packaged services, chart, scripts, and tests:

```text
/home/ec2-user/environment/mem0-memory
├── chart
├── scripts
├── src
├── tests
├── Dockerfile
├── pyproject.toml
└── uv.lock
```

### Step 1: Run the compatibility suite

The tests cover:

- Mem0 `2.0.18` on Python 3.13
- Qdrant storage and metadata filters
- the Nova Multimodal Embeddings request, response, purpose, Region, and vector-dimension contract
- session, long-term, and procedural memory scopes
- OIDC issuer, client, signature, and subject validation
- isolation between two trusted user identities
- exact dependency resolution from the committed `uv.lock`.

```bash
uv sync --project "$MEM0_LAB_DIR" --frozen
uv run --project "$MEM0_LAB_DIR" pytest \
  -c "$MEM0_LAB_DIR/pyproject.toml" \
  "$MEM0_LAB_DIR/tests"
```

The explicit configuration and test paths make this command safe to run from
any directory. Without them, the test runner may inherit settings from another
project in your current working directory.

The last line of the output is similar to the following:

```text
30 passed
```

The implementation pins Mem0 in both `pyproject.toml` and `uv.lock`. It uses Mem0 directly with a small Nova-aware Bedrock embedding adapter instead of the older `strands_tools.mem0_memory` helper.

### Step 2: Create an ECR repository

Create the repository only if it doesn't exist yet:

```bash
export ECR_REPO_MEM0_NAME=agents-on-eks/mem0-lab
export ECR_REPO_MEM0_URI="${ECR_REPO}/${ECR_REPO_MEM0_NAME}"

aws ecr describe-repositories \
  --repository-names "$ECR_REPO_MEM0_NAME" \
  --region "$AWS_REGION" >/dev/null 2>&1 ||
aws ecr create-repository \
  --repository-name "$ECR_REPO_MEM0_NAME" \
  --image-scanning-configuration scanOnPush=true \
  --region "$AWS_REGION"
```

If the repository already exists, the command prints nothing. Otherwise the output is similar to the following:

```text
{
    "repository": {
        "repositoryArn": "arn:aws:ecr:us-west-2:123456789012:repository/agents-on-eks/mem0-lab",
        "registryId": "123456789012",
        "repositoryName": "agents-on-eks/mem0-lab",
        "repositoryUri": "123456789012.dkr.ecr.us-west-2.amazonaws.com/agents-on-eks/mem0-lab",
        [...]
        "imageScanningConfiguration": {
            "scanOnPush": true
        },
        [...]
    }
}
```

### Step 3: Build and push the image

One image contains two entry points: `mem0-memory-service` and `mem0-travel-agent`. Kubernetes runs them as separate Deployments.

Refresh the ECR login immediately before pushing:

```bash
aws ecr get-login-password --region "$AWS_REGION" |
  docker login --username AWS --password-stdin "$ECR_REPO"

docker build "$MEM0_LAB_DIR" -t "${ECR_REPO_MEM0_URI}:latest"
docker push "${ECR_REPO_MEM0_URI}:latest"
```

**ECR authorization expired**

An ECR authorization token is valid for up to 12 hours. If the push returns `denied: Your authorization token has expired`, repeat only the `aws ecr get-login-password | docker login` command, then run the `docker push` again. You do not need to rebuild the image.

Confirm the image exists:

```bash
aws ecr describe-images \
  --repository-name "$ECR_REPO_MEM0_NAME" \
  --region "$AWS_REGION" \
  --query 'imageDetails[].imageTags'
```

The output is similar to the following:

```text
[
    [
        "latest"
    ]
]
```

## Configure identity and IAM

This lab separates application identity from AWS workload identity:

- **OpenID Connect (OIDC)** answers which traveler owns a memory.
- **EKS Pod Identity** grants the pods permission to call Bedrock.

Keycloak is the chapter's implementation of the OIDC identity provider; it is not a Mem0 component or requirement. The client obtains a token from Keycloak and sends it to the Travel Agent. The Travel Agent validates the token before accepting the prompt and forwards the unchanged bearer token with its memory requests. The Mem0 Memory service validates it again instead of trusting another service to assert the user.

### Step 1: Add workshop users to Keycloak

The setup script configures the chapter-owned `mem0` realm in `mem0-keycloak`, creates or updates an OIDC public client named `mem0-lab`, creates `mem0-alice` and `mem0-bob`, and stores their generated workshop passwords in a Kubernetes Secret. You can safely rerun it, but each run resets both users' passwords and updates the `mem0-lab-users` Secret. Mint fresh tokens using the exercise commands after rerunning it.

The public client and password grant keep this command-line workshop flow short. In production, use the authorization code flow with Proof Key for Code Exchange (PKCE) instead of collecting user passwords in a client.

```bash
"$MEM0_LAB_DIR/scripts/configure-keycloak.sh"
```

On the first run, the output is similar to the following:

```text
Keycloak realm, client, and two isolated workshop users are ready.
```

The services validate the token signature, expiry, issuer, and expected OIDC client ID. The `sub` claim is the identity provider's stable identifier for the authenticated user. You do not run the owner calculation: after validation, the services automatically derive an opaque memory owner as `SHA-256(issuer + separator + subject)`. Including the issuer prevents identical subjects from different providers from sharing an owner.

The hash creates a namespaced, pseudonymous owner identifier; it does not authenticate the request or encrypt the memory. Trust comes from validating the signed token before using its claims.

The adapter is designed to work with Cognito access tokens because it also understands the standard `client_id` claim. Changing providers requires new `OIDC_ISSUER`, `OIDC_JWKS_URL`, and `OIDC_CLIENT_ID` values and compatible issuer, subject, client, and signing claims. Because the owner hash includes both issuer and subject, changing providers creates new owner identifiers even when subject values stay the same. If existing memories must follow users, a production migration must explicitly map or migrate them to the new issuer-subject identities.

**Why two users?**

Alice and Bob let you prove that knowing a session ID is not enough to read another person's memory. Every Mem0 query is pinned to the identity derived from the validated token.

### Step 2: Check the prepared Bedrock Pod Identity

The memory service calls Bedrock for extraction and sends text to Nova Multimodal Embeddings in `us-east-1`. The Travel Agent calls Bedrock for reasoning from the workshop Region. Both use one Kubernetes ServiceAccount in the isolated `memory` namespace. Provisioning owns the AWS identity; this command verifies it and prepares Kubernetes objects:

```bash
"$MEM0_LAB_DIR/scripts/create-pod-identity.sh"
```

The `memory` namespace already exists from Step 1, so the output is similar to the following:

```text
Prepared Pod Identity verified: arn:aws:iam::123456789012:role/agentic-ai-on-eks-workshop-mem0-memory -> memory/mem0-memory
namespace/memory unchanged
serviceaccount/mem0-memory created
```

Verify the association:

```bash
aws eks list-pod-identity-associations \
  --cluster-name "$CLUSTER_NAME" \
  --namespace memory \
  --service-account mem0-memory \
  --region "$AWS_REGION"
```

The output is similar to the following:

```text
{
    "associations": [
        {
            "clusterName": "agentic-ai-on-eks-workshop",
            "namespace": "memory",
            "serviceAccount": "mem0-memory",
            "associationArn": "arn:aws:eks:us-west-2:123456789012:podidentityassociation/agentic-ai-on-eks-workshop/a-eaahy69j0xvy2tpfp",
            "associationId": "a-eaahy69j0xvy2tpfp"
        }
    ]
}
```

No AWS access keys are stored in the image, chart, or Kubernetes Secret. The role is scoped to the reasoning model resources and the Nova embedding foundation model used by this chapter.

## Deploy with Helm

The umbrella chart packages the two workshop services and pins the official Qdrant chart. Helm renders all of them as one release while Kubernetes still runs each component independently.

List the chart dependency:

```bash
helm dependency list "$MEM0_LAB_DIR/chart"
```

The output is similar to the following:

```text
NAME    VERSION REPOSITORY                              STATUS
qdrant  1.19.0  https://qdrant.github.io/qdrant-helm    ok
```

### Step 1: Set the image URI

If this is a new terminal, restore the variables from the build section:

```bash
source ~/.bashrc.d/env.bash
export ECR_REPO_MEM0_NAME=agents-on-eks/mem0-lab
export ECR_REPO_MEM0_URI="${ECR_REPO}/${ECR_REPO_MEM0_NAME}"
```

### Step 2: Install the release

The Pod Identity script already created the namespace and ServiceAccount, so tell the chart to use it:

```bash
helm upgrade --install mem0-memory "$MEM0_LAB_DIR/chart" \
  --namespace memory \
  --set image.repository="$ECR_REPO_MEM0_URI" \
  --set image.tag=latest \
  --set serviceAccount.create=false \
  --set aws.region="$AWS_REGION" \
  --set aws.embeddingRegion=us-east-1 \
  --set aws.bedrockModelId="$BEDROCK_MODEL_ID" \
  --wait --timeout 15m
```

The EKS workloads remain in `us-west-2`. The chart uses a separate Bedrock Runtime client in `us-east-1` for `amazon.nova-2-multimodal-embeddings-v1:0`, requests 1,024-dimension vectors, and stores them in the versioned `travel_memories_nova_v1` Qdrant collection. That prevents Nova vectors from being mixed with vectors from another embedding model. Nova supports multiple media types, but this exercise intentionally sends text only.

Allow a few minutes on first install. The output is similar to the following:

```text
Release "mem0-memory" does not exist. Installing it now.
NAME: mem0-memory
NAMESPACE: memory
STATUS: deployed
REVISION: 1
```

The chart:

- generates a Qdrant API key
- creates a 5 GiB encrypted EBS-backed PVC through `auto-ebs-sc`
- exposes Qdrant and Mem0 only as `ClusterIP` services
- adds a NetworkPolicy that allows Qdrant ingress only from the memory service
- adds a NetworkPolicy that allows memory-service ingress only from the memory-aware Travel Agent.

**What the NetworkPolicies do and don't cover**

A NetworkPolicy restricts traffic only when the cluster enforces NetworkPolicy. This lab doesn't verify enforcement on the EKS Auto Mode nodes that run these pods, so treat the two policies as declared intent rather than a tested boundary. The Travel Agent has no ingress policy: any pod in the cluster can reach it, and it relies on validating the OIDC access token on every request.

#### If Mem0 starts before Qdrant

The existing event build can start Mem0 before Qdrant is listening. Its logs may briefly show:

```text
qdrant_client.http.exceptions.ResponseHandlingException: [Errno 111] Connection refused
ERROR:    Application startup failed. Exiting.
```

Let the Helm command's `--wait --timeout 15m` finish. Kubernetes can retry Mem0 once Qdrant is ready. If Helm succeeds and every workload passes Step 3, continue to Step 4.

If Helm times out and Mem0 is still failing because Qdrant was unavailable, run:

```bash
kubectl rollout status statefulset/mem0-qdrant \
  --namespace memory \
  --timeout=600s

kubectl rollout restart deployment/mem0-memory \
  --namespace memory

kubectl rollout status deployment/mem0-memory \
  --namespace memory \
  --timeout=600s
```

Then rerun the **entire Helm install command in Step 2 above** so Helm records a successful release. Continue in order through **Step 3: Verify the deployment** and **Step 4: Apply the Travel Agent live-event workaround**. If another workload fails or either rollout still fails, ask a facilitator to inspect its pod logs and events.

### Step 3: Verify the deployment

List the pods, services, and volume claim, then wait for each workload to finish rolling out:

```bash
kubectl get pods,services,pvc -n memory
kubectl rollout status deployment/mem0-keycloak -n memory --timeout=1200s
kubectl rollout status deployment/mem0-memory -n memory --timeout=600s
kubectl rollout status deployment/memory-travel-agent -n memory --timeout=600s
kubectl rollout status statefulset/mem0-qdrant -n memory --timeout=600s
```

All four workloads should be ready. The output is similar to the following:

```text
NAME                                       READY   STATUS    RESTARTS   AGE
pod/mem0-keycloak-746b9c7dc7-g6mqk         1/1     Running   0          7m12s
pod/mem0-memory-79bcdddf67-zf8bb           1/1     Running   0          2m42s
pod/mem0-qdrant-0                          1/1     Running   0          2m42s
pod/memory-travel-agent-7dff9d95fc-c4pq6   1/1     Running   0          2m42s

NAME                           TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                      AGE
service/mem0-keycloak          ClusterIP   172.20.42.18     <none>        80/TCP                       7m12s
service/mem0-memory            ClusterIP   172.20.143.27    <none>        8080/TCP                     2m42s
service/mem0-qdrant            ClusterIP   172.20.88.161    <none>        6333/TCP,6334/TCP,6335/TCP   2m42s
service/mem0-qdrant-headless   ClusterIP   None             <none>        6333/TCP,6334/TCP,6335/TCP   2m42s
service/memory-travel-agent    ClusterIP   172.20.61.204    <none>        3000/TCP                     2m42s

NAME                                                 STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/mem0-keycloak-data              Bound    pvc-e2fcdd2a-05c0-48e6-a135-a02e96efb281   2Gi        RWO            auto-ebs-sc    <unset>                 7m12s
persistentvolumeclaim/qdrant-storage-mem0-qdrant-0   Bound    pvc-542f17cb-f148-4881-b81b-96a658fd1bc7   5Gi        RWO            auto-ebs-sc    <unset>                 2m42s
deployment "mem0-keycloak" successfully rolled out
deployment "mem0-memory" successfully rolled out
deployment "memory-travel-agent" successfully rolled out
partitioned roll out complete: 1 new pods have been updated...
```

**First startup takes longer**

Karpenter may add capacity, Keycloak and Qdrant must attach their EBS volumes, and Mem0 performs an initial Bedrock call to create the Travel Agent's procedural memory. Watch progress with `kubectl get pods -n memory -w`.

If a pod doesn't become ready, check its logs and events:

```bash
kubectl logs deployment/mem0-keycloak -n memory
kubectl logs deployment/mem0-memory -n memory
kubectl logs deployment/memory-travel-agent -n memory
kubectl describe pod -n memory -l app.kubernetes.io/name=mem0-memory
```

<a name="copy-and-run-this-entire-block"></a>

### Step 4: Apply the Travel Agent live-event workaround

**Run this block after Step 3 and before the first exercise prompt, even if you have not seen an error.**

In the existing event build, long Travel Agent requests can block the application event loop. The HTTP liveness check shares that event loop, so Kubernetes can restart a busy agent before the answer returns. Increasing the HTTP probe timeout alone does not reliably cover a long request.

This patch changes the live Travel Agent Deployment's **liveness probe to TCP**, which checks that its process is listening. **HTTP readiness remains unchanged**, and Kubernetes can temporarily mark the pod unready while it is busy. Authentication and memory behavior are retained.

Copy and run the entire block in your command terminal:

```bash
(
  set -euo pipefail

  namespace="memory"
  deployment="memory-travel-agent"

  kubectl get deployment "$deployment" \
    --namespace "$namespace" >/dev/null

  kubectl patch deployment "$deployment" \
    --namespace "$namespace" \
    --type=strategic \
    --patch '{
      "spec": {
        "template": {
          "spec": {
            "containers": [
              {
                "name": "travel-agent",
                "livenessProbe": {
                  "httpGet": null,
                  "tcpSocket": {
                    "port": "http"
                  },
                  "initialDelaySeconds": 20,
                  "periodSeconds": 10,
                  "timeoutSeconds": 5,
                  "failureThreshold": 6
                }
              }
            ]
          }
        }
      }
    }'

  kubectl rollout status "deployment/$deployment" \
    --namespace "$namespace" \
    --timeout=600s

  kubectl get deployment "$deployment" \
    --namespace "$namespace" \
    -o json |
    jq -e '
      .spec.template.spec.containers[]
      | select(.name == "travel-agent")
      | (.livenessProbe.tcpSocket.port == "http"
         and (.livenessProbe.httpGet == null))
    ' >/dev/null

  echo "Travel Agent live-event workaround is active."
  kubectl get pods \
    --namespace "$namespace" \
    --selector app.kubernetes.io/name=memory-travel-agent \
    -o custom-columns='NAME:.metadata.name,READY:.status.containerStatuses[0].ready,RESTARTS:.status.containerStatuses[0].restartCount'
)
```

Expected ending:

```text
deployment "memory-travel-agent" successfully rolled out
Travel Agent live-event workaround is active.
NAME                                   READY   RESTARTS
memory-travel-agent-xxxxxxxxxx-xxxxx   true    0
```

The patch is idempotent. Repeating it can print `patched (no change)`.

**If you rerun Helm at any point, repeat Step 3 and this Step 4 before returning to the exercises.** Helm owns the Deployment manifest and can replace this live probe patch.

If a Travel Agent port forward was already running, stop it with **Ctrl+C** in that terminal and restart it using **Exercise memory → Step 1** below. The patch rolls out a new pod. If no port forward is running yet, start the two forwards at the next step.

## Exercise memory

Apply the Travel Agent patch in the deployment section **before sending the first prompt**, even if no error has occurred. If you rerun Helm, verify the workloads and apply the patch again first.

You will teach Alice a preference, recall it in the same and a new session, verify that Bob cannot read it, inspect all three memory scopes, and prove that Qdrant retains the records after a pod restart.

For each prompt below, the response must report **`Memory status: available`**. A useful-looking answer alone does not prove that memory worked: the Travel Agent can still answer when recall or storage is unavailable.

### Step 1: Start the two port forwards

In **Terminal 1**, forward the chapter-owned Keycloak service:

```bash
kubectl port-forward svc/mem0-keycloak -n memory 18081:80
```

Keep this terminal running.

If port `18081` is already in use, check whether an existing forward still works:

```bash
curl -fsS \
  http://localhost:18081/realms/mem0/.well-known/openid-configuration \
  | jq -r .issuer
```

If it prints `http://localhost/realms/mem0` and you have not cleaned up and recreated the lab, keep that forward. If it fails, stop the old forward with **Ctrl+C** in its terminal and start it again. If you cannot find the terminal, use `sudo ss -ltnp | grep ':18081'` to identify the listener and ask a facilitator for help.

In **Terminal 2**, forward the Travel Agent:

```bash
kubectl port-forward svc/memory-travel-agent -n memory 3001:3000
```

Keep this terminal running. If you started this forward before applying the Travel Agent patch, stop it with **Ctrl+C** and run the command again: the patch rolls out a new pod.

Use **Terminal 3** as your command terminal for Steps 2–7. Restore the workshop environment there:

```bash
source ~/.bashrc.d/env.bash
```

After a lab cleanup and restart, stop and recreate all old port forwards at their documented steps. Local listeners can survive deletion of the pods they previously reached.

### Step 2: Teach Alice a preference

In your command terminal, mint Alice's access token and state her preferences:

```bash
source ~/.bashrc.d/env.bash
ALICE_TOKEN="$("$MEM0_LAB_DIR/scripts/mint-token.sh" alice)" &&

curl -sS http://localhost:3001/prompt \
  -H "Authorization: Bearer $ALICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "session_id": "alice-sf-trip",
    "text": "Remember that I prefer museums and vegetarian restaurants. I am planning a trip to San Francisco."
  }' | jq -r '
    if .detail then
      "Request failed: \(.detail)"
    else
      .text,
      "----------------------------------------",
      "Session:       \(.session_id)",
      "Memory used:   \(.memory_used)",
      "Memory status: \(.memory_status)"
    end
  '
```

The model's response varies. The ending should look like:

```text
----------------------------------------
Session:       alice-sf-trip
Memory used:   true
Memory status: available
```

The `&&` prevents the prompt from running if token minting fails. If Keycloak reports that the account is not fully set up, run the following once, then repeat the prompt command:

```bash
"$MEM0_LAB_DIR/scripts/configure-keycloak.sh"
```

The first request can already show `Memory used: true` because the Travel Agent's shared procedural memory was seeded at startup. After generating the answer, Mem0 stores this exchange as Alice's session memory and extracts durable preferences as her long-term memory.

### Step 3: Recall within the session

Mint a fresh token and ask a question in the same session without repeating the destination or preferences:

```bash
ALICE_TOKEN="$("$MEM0_LAB_DIR/scripts/mint-token.sh" alice)" &&

curl -sS http://localhost:3001/prompt \
  -H "Authorization: Bearer $ALICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "session_id": "alice-sf-trip",
    "text": "What should I do and pack this weekend?"
  }' | jq -r '
    if .detail then
      "Request failed: \(.detail)"
    else
      .text,
      "----------------------------------------",
      "Session:       \(.session_id)",
      "Memory used:   \(.memory_used)",
      "Memory status: \(.memory_status)"
    end
  '
```

Check that the response recalls Alice's San Francisco trip and museum or vegetarian dining preferences, and ends with:

```text
Session:       alice-sf-trip
Memory used:   true
Memory status: available
```

The agent may ask for exact travel dates before calling the Weather Agent. That is expected; check the recalled preferences and memory status. When it has the destination and dates needed for weather advice, it can call the Weather Agent over A2A.

### Step 4: Recall across a new session

Use a different session ID for Alice:

```bash
ALICE_TOKEN="$("$MEM0_LAB_DIR/scripts/mint-token.sh" alice)" &&

curl -sS http://localhost:3001/prompt \
  -H "Authorization: Bearer $ALICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "session_id": "alice-new-session",
    "text": "Plan a day in San Francisco based on what you know about my preferences."
  }' | jq -r '
    if .detail then
      "Request failed: \(.detail)"
    else
      .text,
      "----------------------------------------",
      "Session:       \(.session_id)",
      "Memory used:   \(.memory_used)",
      "Memory status: \(.memory_status)"
    end
  '
```

The answer should use Alice's museum and vegetarian dining preferences without being told them again. Its ending should show:

```text
Session:       alice-new-session
Memory used:   true
Memory status: available
```

The old transcript belongs to `alice-sf-trip`. The extracted long-term preferences belong to Alice and follow her into `alice-new-session`.

### Step 5: Prove Bob cannot read Alice's memory

Deliberately reuse Alice's session ID with Bob's access token:

```bash
BOB_TOKEN="$("$MEM0_LAB_DIR/scripts/mint-token.sh" bob)" &&

curl -sS http://localhost:3001/prompt \
  -H "Authorization: Bearer $BOB_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "session_id": "alice-sf-trip",
    "text": "What travel preferences do you remember about me?"
  }' | jq -r '
    if .detail then
      "Request failed: \(.detail)"
    else
      .text,
      "----------------------------------------",
      "Session:       \(.session_id)",
      "Memory used:   \(.memory_used)",
      "Memory status: \(.memory_status)"
    end
  '
```

The response should say that it has no personal travel preferences for Bob. **Alice's museum and vegetarian restaurant preferences must not appear as Bob's remembered preferences.** The ending can still show:

```text
Session:       alice-sf-trip
Memory used:   true
Memory status: available
```

The shared procedural memory is available to both travelers, so `Memory used: true` alone does not indicate a leak. The service combines the session ID with the trusted OIDC identity before querying personal memory; knowing another user's session ID is insufficient.

### Step 6: Inspect the memory scopes

Open **Terminal 4** and forward the private Memory service:

```bash
kubectl port-forward svc/mem0-memory -n memory 8082:8080
```

Keep it running and return to your command terminal. This port forward reaches the pod through the Kubernetes API server and kubelet.

List Alice's memories:

```bash
source ~/.bashrc.d/env.bash
ALICE_TOKEN="$("$MEM0_LAB_DIR/scripts/mint-token.sh" alice)" &&

curl -sS \
  "http://localhost:8082/v1/memories?session_id=alice-sf-trip" \
  -H "Authorization: Bearer $ALICE_TOKEN" | jq
```

Check for `principal: "mem0-alice"` and these three arrays under `memories`:

- **`session`**: exact messages scoped to Alice and `alice-sf-trip`.
- **`long_term`**: extracted facts scoped to Alice, including the trip and her preferences.
- **`procedures`**: operating instructions scoped to the Travel Agent and shared across travelers.

The extracted wording and record IDs vary. Keep this output visible so you can compare the memory IDs after Step 7.

Now query the same session with Bob's identity:

```bash
BOB_TOKEN="$("$MEM0_LAB_DIR/scripts/mint-token.sh" bob)" &&

curl -sS \
  "http://localhost:8082/v1/memories?session_id=alice-sf-trip" \
  -H "Authorization: Bearer $BOB_TOKEN" | jq
```

The principal must be `mem0-bob`, and Alice's personal preferences must be absent. Bob can have his own session records from Step 5, including his prompt and the answer, even though you deliberately used the string `alice-sf-trip`. Do not expect Bob's session array to be empty. His `procedures` array can contain the same shared operating instructions as Alice's.

### Step 7: Prove Qdrant persistence

Restart Qdrant and wait for it to become ready:

```bash
kubectl rollout restart statefulset/mem0-qdrant -n memory
kubectl rollout status statefulset/mem0-qdrant -n memory --timeout=600s
```

Expected output includes:

```text
statefulset.apps/mem0-qdrant restarted
partitioned roll out complete: 1 new pods have been updated...
```

Repeat Alice's memory request through the existing `8082` Memory service forward:

```bash
ALICE_TOKEN="$("$MEM0_LAB_DIR/scripts/mint-token.sh" alice)" &&

curl -sS \
  "http://localhost:8082/v1/memories?session_id=alice-sf-trip" \
  -H "Authorization: Bearer $ALICE_TOKEN" | jq
```

Alice's session and long-term memories, including their IDs, should remain. Qdrant's StatefulSet reattaches its EBS-backed persistent volume when its pod is replaced.

**Memory status troubleshooting:** `recall-unavailable` or `write-unavailable` means that a memory operation failed even if the agent returned text. Wait until the four workloads are ready, inspect the Memory service logs if needed, and repeat the affected exercise with a fresh token. Invalid or expired identity tokens receive HTTP 401; use the token-minting command in each step to obtain a fresh token.

<a name="clean-up-the-memory-lab"></a>

## Clean up the memory lab (optional)

**Cleanup is optional. You can complete the lab after Exercise memory without running this section.**

Run cleanup only when you have finished the memory exercises and no other chapter still needs a Weather Agent that this preparation created. This cleanup **deletes the lab's stored memories and chapter-owned Keycloak users and data**.

### Step 1: Stop the port forwards

Press **Ctrl+C** in each port-forward terminal:

- Keycloak: local port `18081`.
- Travel Agent: local port `3001`.
- Memory service: local port `8082`, if you started it.

The cleanup script removes Kubernetes resources but can leave local port-forward listeners running. Stop them first so another attempt cannot connect to a deleted pod or fail with an address-in-use error.

### Step 2: Run the cleanup script

In your command terminal:

```bash
source ~/.bashrc.d/env.bash
"$MEM0_LAB_DIR/scripts/cleanup.sh"
```

Run this while the `mem0-prerequisite-state` ConfigMap still exists; the script uses it to decide which prerequisite resources belong to this lab. Do not manually delete the `memory` namespace first.

The script removes the Mem0 Helm release, Qdrant data, the Memory-owned Keycloak deployment and data volume, the `memory` namespace, and the chapter ECR repository. Provisioned identities and base images remain in place.

If preparation created the Weather Agent, cleanup removes that Kubernetes workload. An existing Weather Agent that preparation reused is retained. A preparation-created StorageClass is removed only when no remaining PVC uses it. The script does not inspect or modify the MCP Gateway & Registry chapter.

Expected final line:

```text
Mem0 cleanup complete. Provisioned identities and base images retained.
```

You can rerun cleanup; resources that are already absent are skipped.

### Restarting the lab

After cleanup, start again at **Prepare lab dependencies** and follow every section in order. Rebuild and push the image, configure identity and IAM again, install and verify Helm, and apply the Travel Agent workaround again. Use the complete preparation block in Step 1; it includes the Keycloak startup fix from the start.

Restart the port forwards only at their documented exercise steps, and mint fresh Alice/Bob tokens with the commands provided there.

## Troubleshooting and completion checks

- **Keycloak preparation is slow or times out:** use the complete single-terminal block in **Prepare lab dependencies → Step 1** for each retry. It includes the startup settings before waiting for readiness. If it still fails after its rollout wait, inspect the pod logs and events and ask a facilitator.
- **ECR token expired:** repeat the ECR login command from **Validate and build**, then push the already-built image again.
- **Mem0 cannot connect to Qdrant on first install:** follow the recovery under **Deploy with Helm → Step 2**, rerun Helm, verify all workloads, and then reapply the Travel Agent patch.
- **A Travel Agent request or port forward was interrupted:** stop the request, repeat the Travel Agent patch, restart its port forward, mint a fresh token, and retry the affected exercise. A liveness-related restart can show an HTTP `/health` timeout followed by `Container travel-agent failed liveness probe, will be restarted`.
- **A prompt reports `recall-unavailable` or `write-unavailable`:** memory failed even if the answer looks useful. Check the Memory service logs and readiness before retrying. Each of the four prompt steps must report `Memory status: available`.
- **Bob has session records:** that is expected after Step 5. Confirm Alice's personal preferences are absent from Bob's memories.
- **The model asks for dates:** that is expected before weather-dependent advice. Check that it recalls Alice's preferences.

To inspect workload readiness, logs, and events:

```bash
kubectl get pods -n memory
kubectl logs deployment/mem0-keycloak -n memory --tail=100
kubectl logs deployment/mem0-memory -n memory --tail=100
kubectl logs deployment/memory-travel-agent -n memory --tail=100
kubectl describe pod -n memory \
  -l app.kubernetes.io/name=memory-travel-agent
```

If you use `kubectl get pods -n memory -w` to watch startup, stop the watch with **Ctrl+C** before continuing. If a workload remains unready after the recovery steps, ask a facilitator to inspect it.

You have completed the lab when Alice's preferences can be recalled within and across sessions, Bob cannot see them, the memory API shows the expected scopes, and Alice's memory records survive the Qdrant pod restart. Cleanup is not required to complete the lab.

### Validation context

On December 3, 2026, the combined single-terminal preparation block was also checked against the installed event package: clean and already-ready mocked starts applied the corrected Keycloak manifest before its readiness wait, repeated generation was identical, and the original script stayed unchanged. The same block then completed successfully on the already-prepared live test event in 59 seconds, including verification of the Keycloak settings. That was a preparation-only rerun, not a fresh-install timing measurement.

The existing package and live workarounds were exercised on a `us-west-2` test event on **December 2, 2026**. That run cleaned up and reran the lab in the published order: the existing package's **30 compatibility tests passed**, all four prompt steps reported available memory, Alice/Bob memory owners were distinct, and Alice's memory IDs were unchanged after replacing the Qdrant pod. An additional Weather Agent call completed over A2A with HTTP 200, and an unauthenticated prompt returned HTTP 401. The patched Travel Agent had zero restarts throughout those exercises; repeating its patch reported `patched (no change)`.

In a separate Keycloak startup check that day, the resource patch moved Keycloak from an overloaded two-vCPU node to another node. It became Ready in 66 seconds with zero restarts and retained its existing PVC and data. Actual startup time depends on available node and storage capacity.

This guide includes the Keycloak settings in the preparation block, retains the Travel Agent workaround, and incorporates the complete lab sequence. The December 2 full-lab results are separate from the December 3 preparation-only check.
