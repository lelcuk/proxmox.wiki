### Install Kubernetes on the first node
We uploaded `/etc/kubeadm.yml` in vm creation

```yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
nodeRegistration:
  kubeletExtraArgs:
    volume-plugin-dir: "/opt/libexec/kubernetes/kubelet-plugins/volume/exec/"
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
controlPlaneEndpoint: 10.10.10.1:6443
networking:
  podSubnet: "10.46.0.0/16"
controllerManager:
  extraArgs:
    flex-volume-plugin-dir: "/opt/libexec/kubernetes/kubelet-plugins/volume/exec/"
```

### Start the first node

```bash
# /etc/kubeadm.yml that's already in the disk image set the control-plan load-balancer address and the pod CIDR
sudo kubeadm init --config /etc/kubeadm.yml --upload-certs
```

### Install k9s
```bash
mkdir .kube
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
sudo chown -R alon.alon .kube
rm .bash_profile
cp -f ../../usr/share/skel/.bash_profile .bash_profile
rm .bashrc
cp -f ../../usr/share/skel/.bashrc .bashrc
curl -sS https://webi.sh/k9s | sh
source ~/.config/envman/PATH.env
```


When we need to retrieve keys for installing an extra control plan
```
sudo kubeadm init phase upload-certs --upload-certs
sudo kubeadm token create --print-join-command
```
### install helm
```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | HELM_INSTALL_DIR=/opt/bin bash
```

### SELimux issues
Disabling SELinux completely if we install cilium or kubevirt

```bash
cp --remove-destination $(readlink -f /etc/selinux/config) /etc/selinux/config
sed -i "s/SELINUX=permissive/SELINUX=disabled/g" /etc/selinux/config
systemctl reboot
``` 

### Install CNI
**Cilium** - need disabling SELinux 
we need to get the cilium cli
```bash
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /opt/bin
rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}

cilium install --version 1.14.1
```


**OR Calico**

**Install calico from the manifest**, the Operator tries to install in wrong directory flex-volume-plugin-dir which is a read-only directory (???) so don't use it
```
curl https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml -O
kubectl apply -f calico.yaml
```


### Install metallb
If you’re using kube-proxy in IPVS mode, since Kubernetes v1.14.2 you have to enable strict ARP mode.
`kubectl edit configmap -n kube-system kube-proxy`
and set
```
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: "ipvs"
ipvs:
  strictARP: true
```

`kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.10/config/manifests/metallb-native.yaml`


kubectl taint nodes --all node-role.kubernetes.io/master-
kubectl taint nodes --all node-role.kubernetes.io/control-plane-