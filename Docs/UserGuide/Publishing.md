# Publishing Vessel Storage

[Validate Vessel](../../.github/workflows/validate.yml) runs on branch pushes and pull requests. [Publish Vessel](../../.github/workflows/publish.yml) runs when you push a `v*` tag. It validates the tagged commit, creates the GitHub Release with the tested packages, and runs each configured registry job independently. For portals that ask for the publishing workflow filename, enter `publish.yml`.

## GitHub setup

1. Merge both workflow files into `dev` and wait for **Validate Vessel** to pass.
2. In `noyzone99/Vessel`, go to **Settings → Environments**. Create or update `pypi`, `nuget`, `maven-central` and `npm` as you configure their registries. Under **Deployment branches and tags**, use **Selected branches and tags** and add a rule of type **Tag** with the pattern `v*`. [GitHub environment settings](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
3. Configure the registries before pushing the tag. Set the Maven and npm enable switches under **Settings → Secrets and variables → Actions → Variables** when the respective registry is ready.

## PyPI

1. Sign in to PyPI. For a new `vessel-storage` project, open **Your account → Publishing** and add a pending **GitHub Actions** publisher. If you already own the project, open **Manage → Publishing** for the project and add a publisher there.
2. Enter `vessel-storage` as the PyPI project name when prompted, `noyzone99` as the owner, `Vessel` as the repository, `publish.yml` as the workflow and `pypi` as the environment. Save the publisher. Update any existing publisher configured with `validate.yml` to use the new filename.
3. After the tag run, check the project on PyPI for the eight wheels. For the first alpha, PyPI displays version `0.0.1a1`. [Pending publishers](https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/) · [Existing projects](https://docs.pypi.org/trusted-publishers/adding-a-publisher/)

## NuGet.org

1. Sign in to NuGet.org and open **Trusted Publishing** from the account menu. Add a GitHub Actions policy under the user or organization that will own `VesselStorage`.
2. Enter repository owner `noyzone99`, repository `Vessel`, workflow file `publish.yml` and environment `nuget`. Set the package glob to `VesselStorage` and allow publishing new packages and new versions. The first upload creates the package ID if it is available.
3. In the GitHub environment `nuget`, add `NUGET_USER` as an environment secret with your NuGet.org profile username. The job exchanges its GitHub identity for a temporary API key.
4. After the tag run, check the `VesselStorage` package page for version `0.0.1-alpha.1`, including the prerelease versions. [NuGet Trusted Publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing)

## Maven Central

1. Sign in to the Central Portal with GitHub and confirm `io.github.noyzone99` is verified under **View Namespaces**. If it is unverified, complete the Portal verification. [Namespace setup](https://central.sonatype.org/register/namespace/)
2. Open **User Tokens → Generate User Token**. Store the generated username and password as environment secrets `CENTRAL_USERNAME` and `CENTRAL_PASSWORD` in `maven-central`. [Portal tokens](https://central.sonatype.org/publish/generate-portal-token/)
3. Use a passphrase-protected GPG signing key. If you need one, run `gpg --full-generate-key`. Find its fingerprint with `gpg --list-secret-keys --keyid-format long`, then publish the public key with `gpg --keyserver keyserver.ubuntu.com --send-keys FINGERPRINT`. From a directory outside the checkout, run `gpg --armor --output vessel-release.asc --export-secret-keys FINGERPRINT`. In `maven-central`, store the contents of that file as `CENTRAL_GPG_PRIVATE_KEY` and the passphrase as `CENTRAL_GPG_PASSPHRASE`. [Central signing requirements](https://central.sonatype.org/publish/requirements/gpg/)
4. Set the repository variable `MAVEN_CENTRAL_ENABLED` to `true`. After the tag run, check **Deployments** in the Central Portal. The job signs the artifacts, uploads in `AUTOMATIC` mode and waits for `PUBLISHED`. Java and Kotlin/JVM use the same `io.github.noyzone99:vessel-storage` coordinates. [Central Portal API](https://central.sonatype.org/publish/publish-portal-api/)

## npm

1. Enable 2FA on your npm account and create or verify access to the npm organization `vessel-storage`, which owns the `@vessel-storage` scope. The eight scoped package names are listed under `optionalDependencies` in the npm manifest. [Create an npm organization](https://docs.npmjs.com/creating-an-organization/) · [npm manifest](../../Bindings/node/package.json)
2. If the packages are new, leave `NPM_ENABLED` unset for the first tag. Download the nine `.tgz` assets from the GitHub Release. Sign in locally with `npm login`. For the first alpha, run the following PowerShell commands in the directory containing the tarballs. Publish all eight platform packages before the main package. If a partial attempt succeeds, rerun `npm publish` for the remaining tarballs. [Publishing a public package](https://docs.npmjs.com/creating-and-publishing-unscoped-public-packages/)

   ```powershell
   Get-ChildItem 'vessel-storage-*-0.0.1-alpha.1.tgz' | ForEach-Object {
       npm publish $_.FullName --access public --tag next
       if ($LASTEXITCODE -ne 0) { throw "Publish failed for $($_.Name)" }
   }
   npm publish ./vessel-storage-0.0.1-alpha.1.tgz --access public --tag next
   ```

3. When the packages exist, open **Settings → Trusted publishing** for each of the nine packages on npmjs.com. Select **GitHub Actions**, enter `noyzone99`, `Vessel`, `publish.yml` and `npm`, and enable **Allow npm publish**. Set up the publisher when the next unpublished version is ready to tag. npm requires its first successful trusted publish within two days. [npm Trusted Publishing](https://docs.npmjs.com/trusted-publishers/)
4. Set the GitHub repository variable `NPM_ENABLED` to `true`. From the next tag, Actions publishes the platform packages first and the main package last. Prereleases use the npm dist-tag `next` and stable versions use `latest`. Check the first alpha with `npm view vessel-storage@next version`.

## Push the first tag

Verify that all configured versions match and the validation run passed on `dev`. For a first release at `0.0.1-alpha.1`, run the following commands after merging the workflow changes.

```sh
git switch dev
git pull --ff-only
git tag -a v0.0.1-alpha.1 -m "Vessel Storage 0.0.1-alpha.1"
git push origin refs/tags/v0.0.1-alpha.1
```

Open **Actions → Publish Vessel** and check the run for the tag. The GitHub Release includes native archives for C, the NuGet package, Python wheels, the Java JAR with its POM, sources and Javadoc, and the npm tarballs. C++ and Rust bindings are distributed as source in the tagged tree. The Go binding is a source module under `Bindings/go`.

If a registry job fails, fix the configuration and select **Re-run failed jobs** on the same Actions run. For Maven Central, first check the deployment ID in the job log and wait if Central is still publishing it. To change the contents of a published package, release a new version with a new tag.
