# Don't let install-time lifecycle scripts run untrusted code

### One Paragraph Explainer

npm runs [lifecycle scripts](https://docs.npmjs.com/cli/using-npm/scripts#life-cycle-scripts) of installed packages automatically: `preinstall`, `install` and `postinstall` for every dependency, and `prepare` for dependencies installed from git, which also triggers installing that package's devDependencies. These scripts run as your OS user, with access to environment variables, `~/.npmrc` tokens, SSH keys and the network, and they run during `npm install`, before your tests, linters or code review ever see the package. This makes install scripts the most common execution vector in npm supply-chain attacks, which is why OWASP's NPM Security Cheat Sheet recommends minimizing them. Most packages don't need them at all: the exceptions are usually native addons (`node-gyp`) and a few binary downloaders, which can be rebuilt explicitly.

Git dependencies deserve extra care: they are not immutable registry tarballs, bypass registry-side malware scanning, and their `prepare` script runs on install. Verify how your package manager version treats script-blocking settings for git dependencies rather than assuming they are covered.

### Code example – disable scripts by default

```ini
# .npmrc (project or CI)
ignore-scripts=true
```

```bash
# CI: reproducible install without running any dependency scripts
npm ci --ignore-scripts

# then run the build step only for packages you trust and need
npm rebuild bcrypt sharp
```

### Code example – find which dependencies declare install scripts

```bash
# list installed packages that declare preinstall/install/postinstall
npm query ":attr(scripts, [preinstall]), :attr(scripts, [install]), :attr(scripts, [postinstall])" \
  | node -e "for (const p of JSON.parse(require('fs').readFileSync(0))) console.log(p.name + '@' + p.version)"
```

### Code example – avoid git dependencies

```json
{
  "dependencies": {
    "good-lib": "^2.3.1",
    "risky-lib": "github:someone/risky-lib#main"
  }
}
```

Prefer the published registry version (`good-lib`). If a git dependency is unavoidable, pin it to a full commit SHA, not a branch, and review its `prepare` script.

### What other bloggers say

From the [OWASP NPM Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/NPM_Security_Cheat_Sheet.html):
> Disabling lifecycle scripts by default by adding `ignore-scripts=true` to your `.npmrc` file is the safest option. If you use packages that rely on lifecycle scripts for legitimate reasons, you can use a plugin like `@lavamoat/allow-scripts` to create an allowlist of packages authorized to run lifecycle scripts.

From the [npm docs on scripts](https://docs.npmjs.com/cli/using-npm/scripts):
> If a package being installed through git contains a `prepare` script, its `dependencies` and `devDependencies` will be installed, and the prepare script will be run, before the package is packaged and installed.

From the blog by [Liran Tal & Juan Picado at Snyk](https://snyk.io/blog/ten-npm-security-best-practices/):
> When installing packages make sure to add the `--ignore-scripts` suffix to disable the execution of any scripts by third-party packages.
