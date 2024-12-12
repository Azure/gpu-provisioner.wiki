### AutoScaler vs Karpenter
1. Both of them are used for providing nodes dynamically.
2. AutoScaler scales nodes based on a fixed specification which is configured for a node group(like nodepool).
3. Karpenter is more flexible, provide nodes tailored to the pod's requirements. and supports custom's configuations like instance types and zones. moreover, Karpenter supported some more sophisticated features like [consolidation](https://karpenter.sh/v0.32/concepts/disruption/#consolidation). this feature can use more cheaper node to replace the current one.

### Karpenter Modification In gpu-provisioner

gpu-provisioner component is used for provisioning VM by using Azure AgentPool resource in terms of NodeClaim resource. so only features related NodeClaim of Karpenter are enabled. and other features such as related to NodeClass and NodePool are disabled.

The following features are used in gpu-provisoner:
1. [nodeclaim lifecycle controller](https://github.com/Azure/gpu-provisioner/blob/main/vendor/sigs.k8s.io/karpenter/pkg/controllers/nodeclaim/lifecycle/controller.go): create/register/init node.
2. resource termination
    - [node termination controller](https://github.com/Azure/gpu-provisioner/blob/main/vendor/sigs.k8s.io/karpenter/pkg/controllers/node/termination/controller.go): terminate cloudprovider resource by deleting node.
    - [nodeclaim termination controller](https://github.com/Azure/gpu-provisioner/blob/main/vendor/sigs.k8s.io/karpenter/pkg/controllers/nodeclaim/termination/controller.go): terminate cloudprovider resource by deleting nodeclaim
3. garbage collection
    - [nodeclaim garbage collection controller](https://github.com/Azure/gpu-provisioner/blob/main/vendor/sigs.k8s.io/karpenter/pkg/controllers/nodeclaim/garbagecollection/controller.go): garbage collect NodeClaim resource when cloudprovider instance has been removed.
4. [nodeclaim conversion webhook](https://github.com/Azure/gpu-provisioner/blob/main/vendor/sigs.k8s.io/karpenter/pkg/webhooks/webhooks.go): support conversion betwwen v1beta1.NodeClaim and v1.NodeClaim

you can run the command `go mod vendor` to check all modifications of Karpenter in gpu-provisioner.

### The future of gpu-provisioner
1. Adopt with some AgentpPool New APIs
2. Support drift resource
