## co nam bedzie potrzebne do samego worker node

* 2x deploy
* secret / configmap
* 2x service
* persistentvolume
* persistentvolumeclaim
* ingres

## Co dalej?

* ingres polaczenie spoza klaster
* wjebac to do charta
* tesaty robic

## Polecenie do generowania secret

```
kubectl create secret generic wuda-secret.yml --from-env-file=.env --dry-run=client -o=yaml > kube/wuda-secrets.yml
```
