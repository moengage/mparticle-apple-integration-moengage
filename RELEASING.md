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
gh api repos/moengage/PodSpecs/contents/mParticle-MoEngage/<VERSION> --silent && echo published || echo 'not published'
```

Confirm the tag and GitHub release (with `mParticle_MoEngage.xcframework.zip`) exist and the pod is in the
MoEngage spec repo (`moengage/PodSpecs`; pods are no longer published to CocoaPods trunk), then verify
resolution from the sample app (both the SPM and CocoaPods integration modes).

### If a run fails halfway

Tags here cannot be deleted (`SDK-Tag-RuleSet` tag ruleset), and a release cannot be re-triggered once its tag
exists (the release script re-creates the tag and fails). Check what exists with the commands above, then:

- **No tag:** nothing was published; trigger the release again.
- **Tag, pod not published:** publish it from a checkout of the tag (needs write access to `moengage/PodSpecs`):
  `pod repo add moengage-specs https://github.com/moengage/PodSpecs.git` (once), then
  `pod repo push moengage-specs mParticle-MoEngage.podspec --verbose --allow-warnings --skip-import-validation --use-json`.
- **Tag and pod, no GitHub release:** build the signed XCFramework from a checkout of the tag with `rake xcframework`
  (needs the signing identity), then
  `gh release create <VERSION> --repo moengage/mparticle-apple-integration-moengage --title "v<VERSION>" --notes "<RELEASE_NOTE_URL>" ./XCFramework/*.xcframework.zip`.

## Reference

Follow the canonical steps for the latest process:
[iOS SDK release steps — Partner release](https://moengagetrial.atlassian.net/wiki/spaces/MS/pages/3581215076/iOS+SDK+release+steps#Partner-release-steps-(applicable-to-PluginBase%2C-Segment-and-mParticle-SDK)).