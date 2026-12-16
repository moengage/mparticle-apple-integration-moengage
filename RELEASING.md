# Release Process

The **mParticle-MoEngage** integration is released through the **mParticle Apple Release** workflow
([`mparticle-apple-release.yml`](https://github.com/moengage/sdk-automation-scripts/blob/master/.github/workflows/mparticle-apple-release.yml))
in the private `moengage/sdk-automation-scripts` repository, which checks this repository out and
runs the shared MoEngage release pipeline. Trigger it with the `gh` CLI; if `gh` is not
authenticated, run `gh auth login` first. If the workflow fails with a permission error, share the
exact command with **@msoumya-engg-sdk** or **@umangmoe** to run it manually.

> **You do not need to edit the release date or version manually** in [CHANGELOG.md](CHANGELOG.md) or
> [package.json](package.json). The pipeline replaces the unreleased placeholder header with the
> actual date and version, tags the release, and publishes the pod / SPM release.

> **Distribution:** this integration is distributed via **Swift Package Manager** and **CocoaPods**
> (pod `mParticle-MoEngage`, [mParticle-MoEngage.podspec](mParticle-MoEngage.podspec)), and builds for
> both iOS and tvOS.

## Pre-flight

Do these before triggering the release:

1. Ensure [CHANGELOG.md](CHANGELOG.md) is up to date under the unreleased header (see
   [CONTRIBUTING.md](CONTRIBUTING.md#changelog)).
2. Create the developer-docs release-notes entry for the new version and keep its URL for the `note`
   input.
3. Decide whether the MoEngage native SDK dependency needs bumping. The compatible range lives in
   [package.json](package.json) (`sdkVerMin` / `sdkVerMax`); pass `sdk-version` only when raising the
   minimum.
4. Ensure `ci.yml` is green on `development`.

## Trigger the release

```bash
gh workflow run mparticle-apple-release.yml \
  --repo moengage/sdk-automation-scripts \
  --ref master \
  -f ticket="MOEN-XXXXX" \
  -f note="<RELEASE_NOTE_URL>" \
  -f sdk-version="<MIN_NATIVE_SDK_VERSION_OR_OMIT>"
```

- `ticket` — the release ticket id (required).
- `note` — the release-notes URL from pre-flight step 2 (required).
- `sdk-version` — the new minimum native SDK version; **omit** unless bumping the dependency.

## Monitor

```bash
gh run list  --repo moengage/sdk-automation-scripts --workflow mparticle-apple-release.yml --limit 1
gh run watch <RUN_ID> --repo moengage/sdk-automation-scripts
```

## Verify

```bash
gh release list --repo moengage/mparticle-apple-integration-moengage --limit 3
gh release view <VERSION> --repo moengage/mparticle-apple-integration-moengage
pod trunk info mParticle-MoEngage
```

Confirm the GitHub release/tag exists and the new version appears on CocoaPods trunk, then verify
resolution from the sample app (both the SPM and CocoaPods integration modes).

> **CocoaPods publish is irreversible.** If the run fails *after* the pod was pushed to trunk, do not
> delete the tag — create any missing GitHub release manually instead.

## Reference

Follow the canonical steps for the latest process:
[iOS SDK release steps — Partner release](https://moengagetrial.atlassian.net/wiki/spaces/MS/pages/3581215076/iOS+SDK+release+steps#Partner-release-steps-(applicable-to-PluginBase%2C-Segment-and-mParticle-SDK)).