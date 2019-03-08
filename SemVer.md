# Hello Semantic Versioning

## Checkout

```
# CI/CD checkout, e.g. Jenkins Pipeline
```

## Prepare

```
git semver init
git semver tag # failure when tag exists
```

## Build

```
make build
```

## Test

```
make test # vet, cover, etc
```

## Publish

```
# git push origin --tags
# publish artifact, e.g. docker push
```

## Bump (part of bump suite)

```
git semver bump ${BUMP} --pre ${PRE} --push
```
