# Releasing

Use GitHub's built-in releasing feature to trigger releases.

Feel free to do this on branches that arn't `main` for now while we get spun up.

Create a new tag as part of the release, choosing the next appropriate Semver. Mark the release
with the "Pre-release" release label. Make the release title the same as the tag.

Publishing the release triggers the GitHub action that builds the extension and publishes it to the
Azure DevOps Marketplace.
