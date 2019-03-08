# Hello Semantic Versioning

## Checkout

```
# CI/CD checkout, e.g. Jenkins Pipeline
```

## Prepare

```
git semver init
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
git semver tag --push
# publish artifact, e.g. docker push
```

## Bump

```
git semver bump ${BUMP} --pre ${PRE} --push
```
