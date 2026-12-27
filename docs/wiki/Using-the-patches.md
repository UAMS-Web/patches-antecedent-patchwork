This page takes a consumer repository from nothing to a Composer install that applies the patches in this package. At the end, `vendor/antecedent/patchwork` carries every patch listed on [Patches](Patches.md).

The package is on [Packagist](https://packagist.org/packages/uams-web/patches-antecedent-patchwork), so a consumer needs no `repositories` entry for it, and the install commands are in the [README](https://github.com/UAMS-Web/patches-antecedent-patchwork#install) rather than copied here. The steps below say where each one goes.

1. **Require the package.** An application requires it in `require`, because the patch plugin applies a dependency's patches only from `packages` in `composer.lock`. A package that another repository installs requires it with `--dev` and lists the patch files in its own root `patches.json`.
2. **Install.** The package pins `antecedent/patchwork` to exactly `2.2.6`, so the install resolves to that release. The package carries no patches at that pin (see [Patches](Patches.md)), so nothing is applied.
3. **Check that the patches applied.** Each patch is a file under `vendor/uams-web/patches-antecedent-patchwork/patches/`, and [Patches](Patches.md) names the lines each one changes. With none listed there, check instead that `vendor/antecedent/patchwork` is at the pinned release.

**Note:** patch paths start `vendor/uams-web/patches-antecedent-patchwork/patches/`, so a consumer with a non-default `vendor-dir` is not covered.

The full procedure for moving an existing consumer onto the package, including `composer patches-relock` and `composer patches-repatch`, is the `upstream-patch-lifecycle` skill's *Moving a consumer to the package*, delivered to each consumer repository.

Reference: [Patches](Patches.md), [Versioning](Versioning.md). If an install fails, see [Troubleshooting](Troubleshooting.md).
