## Checkout the main branch

```bash
git checkout master
git pull
git submodule update --init
```

## Version

Bump the `package.json` version number as appropriate using:

```
npm version <major|minor|patch>
```

## Build

Build the package locally and audit any dependencies to produce an up-to-date `yarn.lock`

```bash
yarn clean
yarn build:all
```

## Changelog

Update the [CHANGELOG file](https://github.com/thegecko/webbluetooth/blob/master/CHANGELOG.md) to reflect all changes in this release.

Amend the commit and add the updates.

## Push

If you didn't use `npm version`, tag the source using the version with a `v` prefix as above for the tagname and then:

```bash
git push
git push --tags
```

## Prebuilds

When a tag is pushed, the [GH actions](https://github.com/thegecko/webbluetooth/actions) system will automatically create prebuildify binaries for the [release](https://github.com/thegecko/webbluetooth/releases).

## Test

Have a compatible physical test device set up and connected to the local machine. ([Details](https://github.com/thegecko/webbluetooth#testing))

```bash
rm -rf build
yarn install
yarn test
```

## Publish

To undertake a normal (latest) npm publish run:

```bash
npm publish
```

To specify a tag (e.g, testing, alpha) use:

```bash
npm publish --tag alpha
```
