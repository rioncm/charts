# Helm Deployment Chart Request 

## Prompt

You are an expert Kubernetes + Helm engineer. Create a **production-ready Helm chart** in the ./phpmyadmin directory for the deployment described below. 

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
- **App name:** phpmyadmin
- **Short description:** access and manage mariadb and mysql databases
- **Environment:** production
- **App source:** public 
- **Chart audience:** internal


### 2) Container Image
- **Repository:** phpmyadmin
- **Tag:** Please choose a current tag to pin to with apache
- **Pull policy:** IfNotPresent


### 3) Deployment Settings
- **Replicas:** 2
- **Command/args override:** Include a section for additional args
- **Working directory:** <path or none>
- **Security context:** non-privlidged

### 4) Ports & Probes
- **Container ports:** as appliciable
- **Service ports:** as appliciable
- **Liveness probe:** as appliciable
- **Readiness probe:** as appliciable
- **Startup probe (if needed):** as appliciable

### 5) Env & Config
- **Default Environment variables:** TZ=America/Los_Angeles Inclued env: section in values for additional
- **ConfigMaps:** as needed or recommended
- **Secrets:** as needed or recommended
- **Files/volumes to mount:** none app is stateless

### 6) Resources & Scaling
This is a low user / volume application apply sensible defaults

### 7) Service & Networking
- **Service type:** ClusterIP
- **Ingress:** enabled use internal defaults for annotations
- **Service account:** create
- **Network policies:** none

### 8) Persistence (if needed)
not applicable 

### 9) Scheduling
- **Node selectors:** <key=value>
- **Tolerations:** <list>
- **Affinity/anti-affinity:** Do not schedule on control planes

### 10) Observability
- **Metrics endpoint:** as appliciable
- **Logging requirements:** as appliciable
- **Tracing:** as appliciable

### 11) Extra Notes
- **Compliance/constraints:** none
- **Dependencies:** none
- **Special templating needs:** none

---

## Internal Defaults (optional)

### Ingress Annotations
- cert-manager.io/cluster-issuer: "letsencrypt-prod"
- traefik.ingress.kubernetes.io/router.entrypoints: "websecure"
- traefik.ingress.kubernetes.io/router.tls: "true"

---

## Output Preferences (optional)
- **Chart name:** phpmyadmin
- **Namespace:** phpmyadmin
- **Helm version:** current
- **Kubernetes version:** ?? Not sure. be sensible

---

## Acceptance Checklist (optional)
- [ ] Includes Deployment/StatefulSet as appropriate
- [ ] Includes Service
- [ ] Includes Ingress if requested
- [ ] Includes ConfigMap/Secret templates if requested
- [ ] Fully parameterized `values.yaml`
- [ ] README with install/upgrade instructions
