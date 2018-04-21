[Showing](https://stackoverflow.com/a/48691158/1024794) `kubeadm join` command later:

```
kubeadm token create $(kubeadm token generate) --print-join-command --ttl=0
```

