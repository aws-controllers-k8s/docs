---
title: Feature Gates
---

# Feature Gates

ACK controllers support feature gates that enable or disable specific functionality. Feature gates allow you to try experimental features or opt into beta features.

## Available Feature Gates

| Feature Gate | Stage | Default | Description |
|-------------|-------|---------|-------------|
| **ResourceAdoption** | Beta | Enabled | Import existing AWS resources into ACK management using adoption annotations. [Learn more](/guides/adoption) |
| **ReadOnlyResources** | Beta | Enabled | Observe AWS resources without ACK managing them using read-only annotation. [Learn more](/guides/readonly) |
| **IAMRoleSelector** | Alpha | Disabled | Use IAMRoleSelector CRD for dynamic IAM role mapping to namespaces and resources. [Learn more](/guides/cross-account) |
| **IgnoreFieldDrift** | Alpha | Disabled | Stop reconciling drift on specific fields using the ignore-field-drift annotation. [Learn more](/guides/ignore-field-drift) |
| **ServiceLevelCARM** | Alpha | Disabled | Enable CARM (Cross-Account Resource Management) for service-level resources |
| **TeamLevelCARM** | Alpha | Disabled | Enable CARM (Cross-Account Resource Management) for team-level resources |

:::info Helm Chart Defaults
Some controller Helm charts may override the runtime defaults in their `values.yaml`. Check the specific controller's Helm chart values for the actual defaults. You can always explicitly enable features using `--set featureGates.<feature>=true`.
:::

## Feature Stages

- **Alpha**: Early testing phase. May be unstable or change without notice. Disabled by default.
- **Beta**: Advanced testing phase. More stable than alpha. Enabled by default.
- **GA**: Generally available and stable. Always enabled.

## Enabling Feature Gates

Feature gates are configured when installing ACK controllers via Helm:

```bash
helm install --create-namespace -n ack-system ack-s3-controller \
  oci://public.ecr.aws/aws-controllers-k8s/s3-chart \
  --set aws.region=us-west-2 \
  --set enableCARM=false \
  --set featureGates.IAMRoleSelector=true
```

Multiple feature gates can be enabled:

```bash
helm install --create-namespace -n ack-system ack-s3-controller \
  oci://public.ecr.aws/aws-controllers-k8s/s3-chart \
  --set aws.region=us-west-2 \
  --set enableCARM=false \
  --set featureGates.IAMRoleSelector=true \
  --set featureGates.IgnoreFieldDrift=true
```

:::warning CARM and IAMRoleSelector
IAMRoleSelector and CARM cannot be used together, and enabling IAMRoleSelector does not turn CARM off. The charts enable CARM by default, so set `enableCARM=false` too: with both enabled, the controller exits at startup. See the [IAMRoleSelector prerequisites](/guides/cross-account#prerequisites) before you enable it.
:::

## Next Steps

- [Resource adoption](/guides/adoption) - Import existing AWS resources
- [ReadOnly resources](/guides/readonly) - Observe resources without managing them
- [Ignore field drift](/guides/ignore-field-drift) - Stop reconciling drift on specific fields
- [Advanced IAM roles](/guides/cross-account) - Configure IAMRoleSelector for multi-account management
