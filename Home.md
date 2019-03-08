# Semantic Versioning

## Automation-Ready Recipe

```
# git clone ...
git semver init
make test # vet, cover, etc
make VERSION=$(git semver)
# publish artifact
git semver bump ${bump} --pre[=prefix]
git semver commit
git semver push

