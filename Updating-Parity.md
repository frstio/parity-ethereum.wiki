# Configuration
## Add remote upstream paritytech
```bash
git remote add paritytech https://github.com/paritytech/parity-ethereum.git
```

## Fetch upstream tags from paritytech
```bash
git fetch --tags paritytech
```

# Updating Parity
## Checkout `by-block-hash` branch
```bash
git checkout by-block-hash
```

## List remote upstream tags
```bash
git ls-remote --tags paritytech
git tag -l v\*
```

## Merge latest tagged version into `by-block-hash` branch
```bash
git merge <tag_name>
```

# Building Parity

## Build parity via Docker
```bash
docker build -t parity .
```

## Extract parity from image
```bash
docker run -v $PWD:/mnt --rm --entrypoint cp parity target/release/parity /mnt/parity
```