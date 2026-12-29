# Helm Deployment Chart Request Template

Copy this prompt, fill in the placeholders, and send it back to me.

---

## Prompt

You are an expert Kubernetes + Helm engineer. Create a **production-ready Helm chart** for the deployment described below.

**Requirements**
- Use best practices for Helm chart structure.
- Provide `Chart.yaml`, `values.yaml`, example `values.yaml`, `README.md` documentation, and templates for all required resources.
- Include sensible defaults and fully parameterized values.
- Use liveness/readiness probes when appropriate.
- Use resource requests/limits when provided.
- Support common deployment options (replicas, image, env, ports, service, ingress).
- Output clear instructions for installation and customization.
- If App source is public, use public documentation to fill in missing sections or correct likely mistakes.
- If App source is internal, use internal defaults to fill in missing sections or correct likely mistakes.
- If Chart audience is internal, apply internal defaults where applicable.
- If user settings conflict with public docs or best practices, explain the conflict and ask whether to keep user settings or use your suggestion.
- Ask user for clairfication if there is unclear, critical missing, or conflicting information. 

---

## Key Information (fill in)

### 1) App Overview
- **App name:** <app-name>
- **Short description:** <what the app does>
- **Environment:** <dev/staging/prod>
- **App source:** public || internal
- **Chart audience:** public || internal
- **Internal defaults source:** <link, repo path, or document>
- **Defaults owner/contact:** <team or person>
- **Defaults version/date:** <version or last-updated>
- **Defaults scope:** <which sections are covered>

### 2) Container Image
- **Repository:** <image-repo>
- **Tag:** <image-tag>
- **Pull policy:** <Always/IfNotPresent/Never>
- **Image pull secrets (if any):** <secret-name or none>

### 3) Deployment Settings
- **Replicas:** <number>
- **Command/args override:** <command/args or none>
- **Working directory:** <path or none>
- **Security context:** <runAsUser, fsGroup, etc. or none>

### 4) Ports & Probes
- **Container ports:** <name:port/protocol>
- **Service ports:** <name:port/targetPort>
- **Liveness probe:** <http/tcp/exec + path/port/command>
- **Readiness probe:** <http/tcp/exec + path/port/command>
- **Startup probe (if needed):** <details or none>

### 5) Env & Config
- **Environment variables:** <key=value list>
- **ConfigMaps:** <names/keys or none>
- **Secrets:** <names/keys or none>
- **Files/volumes to mount:** <paths and sources>

### 6) Resources & Scaling
- **Requests:** <cpu/memory>
- **Limits:** <cpu/memory>
- **HPA:** <min/max/target or none>

### 7) Service & Networking
- **Service type:** <ClusterIP/NodePort/LoadBalancer>
- **Ingress:** <enabled? host/path/tls details>
- **Service account:** <name or create?>
- **Network policies:** <details or none>

### 8) Persistence (if needed)
- **PVC name:** <name>
- **Storage class:** <class>
- **Size:** <size>
- **Access modes:** <ReadWriteOnce/ReadWriteMany>
- **Mount path:** <path>

### 9) Scheduling
- **Node selectors:** <key=value>
- **Tolerations:** <list>
- **Affinity/anti-affinity:** <details>

### 10) Observability
- **Metrics endpoint:** <path/port or none>
- **Logging requirements:** <stdout/sidecar/format>
- **Tracing:** <details or none>

### 11) Extra Notes
- **Compliance/constraints:** <e.g., restricted PSP, no root>
- **Dependencies:** <external services>
- **Special templating needs:** <conditionals, multiple components>

---

## Internal Defaults (optional)

### Ingress Annotations
- cert-manager.io/cluster-issuer: "letsencrypt-prod"
- traefik.ingress.kubernetes.io/router.entrypoints: "websecure"
- traefik.ingress.kubernetes.io/router.tls: "true"

---

## Output Preferences (optional)
- **Chart name:** <desired chart name>
- **Namespace:** <namespace>
- **Helm version:** <v3 or other>
- **Kubernetes version:** <minimum version>

---

## Acceptance Checklist (optional)
- [ ] Includes Deployment/StatefulSet as appropriate
- [ ] Includes Service
- [ ] Includes Ingress if requested
- [ ] Includes ConfigMap/Secret templates if requested
- [ ] Fully parameterized `values.yaml`
- [ ] README with install/upgrade instructions
