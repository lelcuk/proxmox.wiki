```
sudo kubeadm init --config /etc/kubeadm.yml --upload-certs
```

When we need to retrieve keys for installing an extra control plan
```
sudo kubeadm init phase upload-certs --upload-certs
sudo kubeadm token create --print-join-command
```


install calico from manifest, the Operator tries to install in read-only directory (???)
```
curl https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml -O
kubectl apply -f calico.yaml
```