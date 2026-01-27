## Steps

Here are all the steps to follow when releasing a new version of accessibility-statement-lib iOS.

- [Make earlier release](#make-earlier-release-alpha-beta-release-candidate)
- [Prepare release](#prepare-release)
- [Release](#release)
  * [Update Git master branch](#update-git-master-branch)
  * [Publish release to GitHub](#publish-release-to-github)
- [Prepare Next Release](#prepare-next-release)

## Make earlier release (alpha, beta, release candidate)

You must comply with [semantic versioning rules](https://semver.org/).
Choose the type of early release you want:
- If you think the current *develop* code base will be almost equal to the next release make a *release candidate* (preferred)
- If your users need a beta version and ask for it, make a *beta release*
- If your users need an alpha version and ask for it, make a *alpha release*

These tags must be done on *develop* branch.

> [!TIP]
> For example, given a future x.y.z. version 1.2.3, 
> a release candidate n°1 will be tagged 1.2.3-rc.1,
> a beta n°1 will be tagged 1.2.3-beta.1,
> an alpha n°1 will be tagged 1.2.3-alpha.1

The *snapshot* tag (x.y.z-SNAPSHOT) is not used in this project, only *SNAPSHOT*.

## Prepare release

> [!TIP]
> We use here CLI for Git operations, but of course you are free to use GUI tools.
> Below are explained the steps and main things to do.

- Create a branch named `prepare-release` to prepare the new release for accessibility-statement-lib iOS version X.Y.Z.

    ```shell
    git checkout -b prepare-release develop
    ```

- Switch to this branch and apply following changes:
    
    - Update the changelog.

    ```
    \## [Unreleased]\(https://github.com/Orange-OpenSource/accessibility-statement-lib-ios/compare/P.Q.R...develop)
    ```
     to

    ```
     \## [X.Y.Z]\(https://github.com/Orange-OpenSource/accessibility-statement-lib-ios/compare/P.Q.R...X.Y.Z) - YYYY-MM-dd
    ```
    where P.Q.R is the previous version tag, X.Y.Z the version we are releasing, and YYYY-MM-dd the date.

    - Update the SBOM

    ```shell
    cd scripts ; ./update-sbom.sh
    ```

> [!IMPORTANT]
> Keeping up-to-date the SBOM and check for vulnerabilities is important for both software quality, users trust and legal obligations like the Cyber Resilience Act or NIS2.

- Verify the changes mentioned above, then commit and push.

- Create a new pull request named `Prepare release X.Y.Z` on GitHub to merge your branch into `develop`.

- Review and merge this pull request on GitHub using **squash and merge commits strategy**. Delete your old temporary branch.<br /><br />

## Release

### Update Git master branch

- Create a new pull request named `Release X.Y.Z` on GitHub to merge `develop` into `master`. Add in the description the CHANGELOG for this new version. Thus GitHub will automatically make the links and display the PR in the mentioned issues.

- Review and merge this pull request on GitHub. The merge strategy must be a **simple merge without squash of commits**, i.e. "create a merge commit". 

> [!NOTE]
> In fact rebase should be used to align feature branches with default one, and squash should be used when needed for work branches. 

In the _merge commit_ message add the changelog, the authors and the details. Thus GitHub makes links automatically between commits, PR and GitHub issues. To do that, copy/paste the content of the changelog (after the version line) and uncomment (i.e. remove # symbols) lines. Thus if in the commit message body any issue is referenced, it will appear in the associated issue. Do not forget also to add people as co-authors if needed. **Remember, do not squash nor rebase but only merge commit**.

```text
Version 2.0.0 (#666) // [DO NOT ADD THIS COMMENT] <--- Commit title, #113 is PR nummber, GitHub suggests it

// [DO NOT ADD THIS LINE] Below is commit body, keep an empty line
Release of version 2.0.0
See below the full CHANGELOG details.

// [DO NOT ADD THIS LINE] Keep also an empty line above
// [DO NOT ADD THIS LINE] And copy/paste changelog without #
Added:
- Awesome feature

Changed:
- Some feature

Removed:
- Bad feature

Fixed:
- Buggy feature

// [DO NOT ADD THIS LINE] Add in co authors anyone working on the commits being merged, add the ones who contributed (copy-paste if too lazy, use the ones you need)
Co-authored-by: Pierre-Yves Lapersonne <pierreyves.lapersonne@orange.com>
Co-authored-by: Tayeb Sedraia <tayeb.sedraia@orange.com>
```

### Publish release to GitHub

> [!CAUTION]
> Prefer creating a tag locally to cryptographically sign it (if you used for example GPG).
> Keep in mind the project uses GitHub immutable release: when the release is done the tag will be blocked
> and the associated release won't be editable. The tag won't be usable then.

- Define the ZIP archive of the documentation by compressing all doccarchives files into one ZIP, and add it in artifact. The doccarchives to compress must be exported from the Xcode pane after documentation build. Name the archive *DeclarationAccessibility.doccarchive.zip*.

- (optional but recommended) Sign the archive with GPG to get the DeclarationAccessibility.doccarchive.zip.asc file

```shell
gpg --armor --detach-sign DeclarationAccessibility.doccarchive.zip
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign DeclarationAccessibility.doccarchive.zip
```

- Clone the [wiki](https://github.com/Orange-OpenSource/accessibility-statement-lib-ios/wiki) (available at https://github.com/Orange-OpenSource/accessibility-statement-lib-ios.wiki.git), compress its content as ZIP, rename to *wiki.zip*

- (optional but recommended) Sign the archive with GPG to get the accessibility-statement-lib-ios.wiki.zip.asc file

```shell
gpg --armor --detach-sign accessibility-statement-lib-ios.wiki.zip
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign accessibility-statement-lib-ios.wiki.zip
```

- (optional but recommended) Download the content of gh-branch as ZIP, sign the archive with GPG to get the accessibility-statement-lib-ios-gh-pages.zip.asc file

```shell
gpg --armor --detach-sign accessibility-statement-lib-ios-gh-pages.zip
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign accessibility-statement-lib-ios-gh-pages.zip
```

- Go to [GitHub Releases](https://github.com/Orange-OpenSource/accessibility-statement-lib-ios/releases).

- Click on `Draft a new release`.

- Chose a previously cryptographically signed Git tag (X.Y.Z), or if not create new one (following semantic versioning principles)

- Add release notes and verify using the preview tab. Use *git-cliff* to build the release note to copy/paste in the release description

    ```shell
    # Where X is the previous tag and Y the new freshly created tag or HEAD
    # Run in main branch of course.
    git-cliff --config .github/cliff.toml --output RELEASE_NOTE.md X..Y
    ```

> [!TIP]
> X can be a commit hash or the last tag for example.
> Y should be HEAD or the new tag if it exists
> Run this command on main branch.    

- Upload all artifacts (zips and .asc files)

- Publish the release