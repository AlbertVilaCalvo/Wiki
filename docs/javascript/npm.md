---
title: npm
---

`package.json` docs: https://docs.npmjs.com/cli/v11/configuring-npm/package-json

https://npmtrends.com - Compare package download counts over time

:::tip
Use https://github.com/nodejs/corepack to use Yarn, npm, and pnpm without having to install them. It comes with Node.js.

For example, `corepack enable yarn`.
:::

## CLI

CLI docs: https://docs.npmjs.com/cli-documentation

Commands: https://docs.npmjs.com/cli/v11/commands

- List all commands: `npm`.
- List all commands with usage info: `npm -l`. Very long output, better use next option (`-h`):
- See options for a command: `npm <command> -h` or `npm <command> --help` (eg `npm install -h`).
- Get help for a command (a man page, very long): `npm help <command>` (eg `npm help install`).

npm ←→ yarn:

- https://classic.yarnpkg.com/en/docs/migrating-from-npm#toc-cli-commands-comparison
- https://devhints.io/yarn

Tip: `npm run` lists all the executable commands/scripts.

Upgrade npm itself: `npm install npm@latest -g`

(If this command fails and we then get `zsh: command not found: npm` we can fix it with `brew reinstall node`.)

List packages: `npm list` or `npm list --depth=0`

Find version of an installed package: `npm list <package> --depth=0` [source](https://stackoverflow.com/a/16704412/4034572)

List all outdated packages: `npm outdated`. Also see https://github.com/raineorshine/npm-check-updates - `npx npm-check-updates`

Uninstall a package: `npm uninstall <package>`

Show package info: `npm info <package>`

Open docs (eg README) in the browser: `npm docs <package>`

To pass arguments to a script you need to add `--` ([see `npm run` docs](https://docs.npmjs.com/cli/v11/commands/npm-run-script)). Eg if we have the script `"test": "jest"` and we want to run Jest in watch mode, we need to do `npm test -- --watch`. Note: in this case doing `npx jest --watch` also works.

Report vulnerabilities: `npm audit`. Fix them with `npm audit fix`. Use `--audit-level=<level>` to set the minimum vulnerability level that will cause the command to fail (eg `npm audit fix --audit-level=high` will only fix vulnerabilities with severity "high" or above).

### `npm init`

https://docs.npmjs.com/cli/v11/commands/npm-init

Creates `package.json`.

Init without questions: `npm init -y`

### `npm install`

Install only "dependencies" but not "devDependencies" packages: `npm install --omit=dev`. [See `omit` docs](https://docs.npmjs.com/cli/v11/using-npm/config#omit). Note that "If the resulting omit list includes 'dev', then the `NODE_ENV` environment variable will be set to 'production' for all lifecycle scripts"

#### `npm install --force` vs `npm install --legacy-peer-deps`

Important: use `--force`, not `--legacy-peer-deps`.

`--force` was introduced in npm 7, see https://github.blog/news-insights/product-news/npm-7-is-now-generally-available/#peer-dependencies

> Automatically installing peer dependencies is an exciting new feature introduced in npm 7. In previous versions of npm (4-6), peer dependencies conflicts presented a warning that versions were not compatible, but would still install dependencies without an error. npm 7 will block installations if an upstream dependency conflict is present that cannot be automatically resolved.
>
> You have the option to retry with `--force` to bypass the conflict or `--legacy-peer-deps` command to ignore peer dependencies entirely (this behavior is similar to versions 4-6).
>
> Since many packages in the ecosystem have come to rely on loose peer dependencies resolutions, npm 7 will print a warning and work around most peer conflicts that exist deep within the package tree, since you can’t fix those anyway. To enforce strictly correct peer dependency resolutions at all levels, use the `--strict-peer-deps` flag.

https://stackoverflow.com/questions/66020820/npm-when-to-use-force-and-legacy-peer-deps

> `--force` still pins many dependency versions which is stricter.

> `--legacy-peer-deps` ignores peer dependencies entirely, which can screw up your dependency resolution.
> `--force` on the other hand simply sets a different peer dependency version for conflicting dependencies.

There is also `--strict-peer-deps` which is the opposite of `--legacy-peer-deps` and will cause installation to fail if there are any peer dependency conflicts.

### `npm install` vs `npm ci` (clean install)

Better use `npm ci --no-audit --no-fund`. Also, consider adding `--omit=dev` if `NODE_ENV` is not 'production' to avoid installing dev dependencies.

- Docs: https://docs.npmjs.com/cli/v11/commands/npm-ci
- Use it when you want to make sure you're doing a clean install of your dependencies
- It's deterministic - it always creates the same `node_modules` or it throws an error
- Uses the exact package versions listed in `package-lock.json`. In contrast, `npm install` can install different versions of a package if you use version ranges (`^` or `~`) in `package.json`
- More info:
  - https://stackoverflow.com/questions/52499617/what-is-the-difference-between-npm-install-and-npm-ci
  - https://stackoverflow.com/questions/44297803/what-is-the-role-of-the-package-lock-json
  - https://medium.com/helpshift-engineering/package-lock-json-the-complete-guide-2ae40175ebdd
  - https://docs.npmjs.com/cli/v8/configuring-npm/package-lock-json
    - > Describe a single representation of a dependency tree such that teammates, deployments, and continuous integration are guaranteed to install exactly the same dependencies
  - https://stackoverflow.com/questions/45022048/why-does-npm-install-rewrite-package-lock-json/53594050#53594050

https://www.stefanjudis.com/today-i-learned/how-to-override-your-dependencys-dependencies/

### Install a package

Install to devDependencies: `npm i -D webpack` or `npm install --save-dev webpack`

Exact version: `npm i -E express` or `npm install --save-exact express`

Suppress output like '204 packages are looking for funding' and '8 high severity vulnerabilities': `npm i --no-audit --no-fund`

### Update a package

:::tip
Use `npx npm-check-updates -u && npm install` to update all packages to the latest version. See https://github.com/raineorshine/npm-check-updates for more.
:::

Just use `npm i [-D] [-E] somepackage@latest` (eg `npm i -D -E typescript@latest`) because using [`npm update`](https://docs.npmjs.com/cli/v8/commands/npm-update) doesn't update `package.json`:

> Note that by default `npm update` will not update the semver values of direct dependencies in your project `package.json`, if you want to also update values in `package.json` you can run: `npm update --save` (or add the `save=true` option to a [configuration file](https://docs.npmjs.com/cli/v8/configuring-npm/npmrc) to make that the default behavior).

### Global

List global packages: `npm list -g --depth=0`

List outdated global packages: `npm outdated -g`

Add global package: `npm install -g <package>`

Update 1 global package: `npm update -g <package>`

Update all global packages: `npm update -g`

Remove global package: `npm uninstall -g <package>`

## `dependencies` vs `devDependencies`

Putting packages in `dependencies` or `devDependencies` matters on Node.js and libraries, but not when creating a bundle (eg with Create React App).

How do I decide whether @types/\* goes into `dependencies` or `devDependencies`? - https://stackoverflow.com/questions/45176661/how-do-i-decide-whether-types-goes-into-dependencies-or-devdependencies

create-react-app install devDependencies in dependencies section - https://stackoverflow.com/questions/44868453/create-react-app-install-devdepencies-in-dependencies-section

Consider moving react-scripts to devDependencies in the generated package - https://github.com/facebook/create-react-app/issues/4342

> I don't think npm's advice is very relevant here. It is primarily concerning Node apps. CRA doesn't give you a Node app. From that perspective, all dependencies (including React) are "dev" dependencies because they're only necessary for the build: once you build the app, it has no deps at all.

Everything goes into dependencies? - https://github.com/facebook/create-react-app/issues/6180

> The distinction is meaningful for Node apps because they actually are deployed as runtime. So you might not want to deploy development dependencies.
>
> In case of CRA, the end result is a static bundle. So in a sense all dependencies are "development dependencies", even React or libraries you use. They're used only at the build time.

## Dependency version

https://docs.npmjs.com/cli/v11/configuring-npm/package-json#dependencies

semver calculator: https://semver.npmjs.com

MAJOR.MINOR.PATCH

```json
"dependencies": {
  "exact": "15.7.2",
  "same-major": "^15.7.2", // upgrade to 15.X.Y (eg 15.7.3 and 15.8.0, but not 16.0.0)
  "same-major-and-minor": "~15.7.2" // upgrade to 15.7.X
}
```

There are more operators you can use in addition to `^` and `~`, like `>=1.2.3`, `<1.2.3 || >=4.5.6`, `1.0.0 - 1.2.0`. See https://semver.npmjs.com and https://medium.com/helpshift-engineering/package-lock-json-the-complete-guide-2ae40175ebdd

To save exact do: `npm install --save-exact express` or `npm i -E express`

Consistent dependency versions in large JavaScript Monorepos - https://jamiemason.github.io/syncpack/ - https://github.com/JamieMason/syncpack

## Exact or range versions?

https://www.reddit.com/r/javascript/comments/ira5gz/askjs_do_you_use_exact_or_range_versions_for_your/

:::tip
Force exact package versions with a [`.npmrc`](https://docs.npmjs.com/cli/v11/configuring-npm/npmrc) file:

```shell title=".npmrc"
save-exact=true
```

:::

A recommended approach (best practice) is:

- For applications:
  - Production dependencies: Use exact versions
  - Dev dependencies: Use ranges (^)
  - Benefits:
    - Reproducible builds across all environments
    - No surprises in production deployments
    - Easier debugging (same versions everywhere)
    - Security control (you decide when to update)
- For libraries/packages:
  - Dependencies: Use ranges (^)
  - Peer dependencies: Use ranges (^)+
  - Benefits:
    - Automatic bug fixes and patches
    - Latest TypeScript improvements
    - Updated linting rules
    - Less maintenance overhead

## Find version of an installed package

```shell
npm list <package> [--depth=0]
```

[source](https://stackoverflow.com/a/16704412/4034572)

## Find parent of transitive dependency

`npm ls @typescript-eslint/typescript-estree`

This will print who is using `@typescript-eslint/typescript-estree`:

```
MyProject
└─┬ @react-native-community/eslint-config@3.0.1
  ├─┬ @typescript-eslint/eslint-plugin@4.28.1
  │ └─┬ @typescript-eslint/experimental-utils@4.28.1
  │   └── @typescript-eslint/typescript-estree@4.28.1 deduped
  └─┬ @typescript-eslint/parser@4.28.1
    └── @typescript-eslint/typescript-estree@4.28.1
```

Here the transitive dependency `@typescript-eslint/typescript-estree` is being imported by the direct dependency `@react-native-community/eslint-config` (which appears in package.json).

Yarn has [`yarn list`](https://classic.yarnpkg.com/en/docs/cli/list).

[source](https://stackoverflow.com/a/49523073/4034572)

## package-lock.json

Never delete it: https://tkdodo.eu/blog/solving-conflicts-in-package-lock-json _If you delete package-lock.json now from any one of your projects and run `npm install` again, it will most certainly look completely different._

## .npmrc

Set config settings. A ini-formatted list of `key = value` parameters.

https://docs.npmjs.com/cli/v11/configuring-npm/npmrc

Configuration options: https://docs.npmjs.com/cli/v11/using-npm/config

There are 4 levels of config files:

- Project: `/path/to/my/project/.npmrc`
- User: `$HOME/.npmrc`, `~/.npmrc`
- Global: `$PREFIX/etc/npmrc`
- Builtin: internal defaults

```shell
touch .npmrc && echo 'save-exact=true\nmin-release-age=7' > .npmrc
```

```ini title=".npmrc"
save-exact=true
min-release-age=7 # days
```

You can use [`npm config`](https://docs.npmjs.com/cli/v11/commands/npm-config) to set config values:

```shell
npm config set save-exact true # Modify user config file
npm config set save-exact true --location=global # Modify global config file
npm config set save-exact true --location=project # Modify project config file
```

## Find unused packages

https://github.com/dylang/npm-check

https://github.com/depcheck/depcheck - Usage: `npx depcheck`

https://github.com/webpro/knip

## Get rid of 'x packages are looking for funding' forever

```shell
npm config set fund false
# check the value, it should be false now
npm config get fund
```

https://docs.npmjs.com/cli/v11/commands/npm-install#fund

## npx

`npx` runs a binary or package. It can be a local package (eg a binary in `./node_modules/.bin/`) or fetched remotely. See https://docs.npmjs.com/cli/v11/commands/npx

## npm scripts

Running cross-platform tasks via npm package scripts: https://2ality.com/2022/08/npm-package-scripts.html → Outdated! New link is https://exploringjs.com/nodejs-shell-scripting/ch_package-scripts.html, so it's a chapter of the book [Shell scripting with Node.js](https://exploringjs.com/nodejs-shell-scripting/index.html)

You can run `npm test`, `npm start`, `npm stop` and `npm restart` without `run`. For other scripts you need to do `npm run <script>`.

### Pre and post scripts

You can have pre and post scripts:

```json
{
  "scripts": {
    "format": "prettier --write .",
    "preformat": "echo 'Running pre-format script...'",
    "postformat": "echo 'Running post-format script...'"
  }
  "devDependencies": {
    "prettier": "3.6.2"
  }
}
```

When you run `npm run format`, it will first run `preformat`, then `format`, and finally `postformat`.

### Disable lifecycle scripts

RFC Make install scripts opt-in - https://github.com/npm/rfcs/pull/868

https://pnpm.io/blog/2025/12/05/newsroom-npm-supply-chain-security

> The attack used preinstall scripts to steal credentials, install persistent backdoors, and in some cases wipe entire developer environments.

> These scripts can access your credentials (npm, GitHub, AWS, databases), your source code, your cloud infrastructure, and your entire filesystem.

https://securitylabs.datadoghq.com/articles/shai-hulud-2.0-npm-worm/

> it injects two malicious files, which it triggers by adding a new preinstall script.

Prevent all lifecycle scripts (preinstall, install, postinstall, prepare) from running during package installation.

```shell
npm ci --ignore-scripts
```

```ini title=".npmrc"
ignore-scripts=true
```

https://github.com/LavaMoat/LavaMoat/tree/main/packages/allow-scripts - https://www.npmjs.com/package/@lavamoat/allow-scripts

https://github.com/naugtur/can-i-ignore-scripts

### Do not use `npx` in npm scripts

Do not use `npx <package>` in npm scripts. Just use `<package>`.

```json
{
  "scripts": {
    "ok": "prettier --write .",
    "wrong": "npx prettier --write ."
  }
}
```

When you run a command via `npm run`, npm automatically adds `node_modules/.bin` to the `PATH` for that specific execution.
It temporarily updates your shell's environment variables so that the local project binaries are prioritized.
This means any package installed in your project can be called by its name directly, without needing `npx`.

It is unnecessary, but it can also cause problems:

- If `prettier` is not installed, `npx` will fall back to downloading it; without `npx`, the script will just fail.
- `npx` adds a bit of startup overhead (checking/installing).
- It also guarantees that you're using the version in your devDependencies (`npx` might download the latest version).
- In a monorepo, `npx` may resolve binaries from the root workspace, current package or even fetch remotely.

## Security

https://github.com/lirantal/npm-security-best-practices

How We're Protecting Our Newsroom from npm Supply Chain Attacks - https://pnpm.io/blog/2025/12/05/newsroom-npm-supply-chain-security

- Block lifecycle scripts
- minimumReleaseAge
- trustPolicy

https://securitylabs.datadoghq.com/articles/shai-hulud-2.0-npm-worm/

Configuring minimum release age across npm, pnpm, and yarn - Matteo Collina - https://gist.github.com/mcollina/b294a6c39ee700d24073c0e5a4e93104

Minimum Release Age is an Underrated Supply Chain Defense - https://daniakash.com/posts/simplest-supply-chain-defense/

> a 7-day release-age gate would likely have blocked installs in 11 short-lived malicious publish cases

> It’s not a substitute for:
>
> - Lockfiles and `npm ci` / `pnpm install --frozen-lockfile`
> - `--ignore-scripts` in CI/CD to block postinstall hooks
> - SHA-pinned GitHub Actions
> - Provenance verification and artifact attestations
> - Behavioral analysis tools like Socket.dev

https://socket.dev
