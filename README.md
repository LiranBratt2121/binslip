# Binslip

**Find which library versions are inside a finished Android app, and which have known vulnerabilities. No source code needed.**

[**Open Binslip**](https://liranbratt2121.github.io/binslip/) · [See an example report](https://liranbratt2121.github.io/binslip/example-report.html) · [How accurate is it?](https://liranbratt2121.github.io/binslip/#accuracy)

![Binslip gave an answer that includes the right version for 224 of 252 libraries it knows, in 93 random apps. A tool that reads version labels did for 22.](social.png)

Many libraries in an APK carry no version number, so tools that read labels miss them. Binslip compares the text left in the code with 10,914 published releases of 161 Android libraries. It also reads React Native and Flutter apps.

- **Private:** the app stays in your browser. Only names and versions of public libraries go to [OSV.dev](https://osv.dev).
- **Tested blind:** 66 of 68 confirmed answers were right on 154 random open source apps it had never seen. Some answers are a range of versions.
- **Exports a CycloneDX SBOM** and an HTML report.

## Check every release

With GitHub Actions:

```yaml
- uses: LiranBratt2121/binslip@v1
  with:
    app: app/build/outputs/apk/release/app-release.apk
    sbom: this-release.cdx.json
```

Anywhere else, with Node.js 22 or later:

```sh
curl -fO https://liranbratt2121.github.io/binslip/binslip-check.mjs
node binslip-check.mjs app-release.apk --sbom this-release.cdx.json
```

The build stops when a confirmed library version has a known vulnerability that nobody has decided on. [How to record decisions](https://liranbratt2121.github.io/binslip/#build)

## Limits

Library versions are often inferred, so treat results as leads to check, not proof. A scan that finds nothing does not mean an app is safe. If you can build the app from source, an SBOM from your build tool is more complete.

Found a wrong answer? [Open an issue](https://github.com/LiranBratt2121/binslip/issues/new/choose) with the library and the version you expected. Issues are public, so leave out anything confidential.

This repository holds the built site and the release check, not their source.
