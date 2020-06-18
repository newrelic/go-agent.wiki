# Release Checklist

## Checklist Steps

0. Merge any pending public PRs in our public Github repo
    * For PRs submitted by customers that have been reviewed and approved and are just waiting to be released - merge the PRs and close them
    * Rebase our GHE master on the public Github master, pulling in the changes
    * Fetch then push the public branch to source.datanerd.us
    ```
    $ git remote add contributor git://etcetcetc  # add the remote for the user's public fork
    $ git fetch contributor
    $ git checkout contributor/branch  # where branch is the name of their banch
    $ git push origin branch  # where origin is the source.datanerd.us remote
    ```
    * Now open a pull request into master from this new branch and merge it
1. Is the agent ready for release?
    * agent and new functionality has been tested against production, staging, and the EU
      * https://rpm.newrelic.com/accounts/33 (prod) and https://staging.newrelic.com/accounts/10080233/applications (staging) and https://rpm.newrelic.com/accounts/2280439 or https://rpm.eu.newrelic.com/accounts/1948205 (eu) are recommended
      * be sure to save notes somewhere of the results of this testing, this way we can go back and review it later if there is an issue with the release
    * unit tests passing
    * example program runs
      * checking that data appears in the UI wouldn't hurt!
    * `go vet` clean
    * `golint ./...` clean
    * `go test -bench=. ./...` - benchmarks do not show regressions
    * Make sure to update the Guide.md, README.md, and docs.newrelic.com for the work you've done.
      * New integrations should be added to [Go agent compatibility and requirements](https://docs.newrelic.com/docs/agents/go-agent/get-started/go-agent-compatibility-requirements) and the [README.md](https://github.com/newrelic/go-agent/blob/master/README.md#integrations)
    * Ensure that any releases of integration packages are noted in the [CHANGELOG.md](https://github.com/newrelic/go-agent/blob/master/CHANGELOG.md) (to avoid running into issues like [this one](https://github.com/newrelic/go-agent/issues/140)

2. Create, review, and merge a branch with these version changes:
    * Change the version in [version.go](https://github.com/newrelic/go-agent/blob/master/v3/newrelic/version.go)
    * Add a new section header to the top of [CHANGELOG.md](https://github.com/newrelic/go-agent/blob/master/CHANGELOG.md)
    * Go over the release notes with the PM

3. Once the version change has been merged, tag the commit with the prefix "v"
    * Example:  `git tag v1.0.0 9191db2`
    * If a new integration package was release or if one was updated, tag it as well: `git tag v3/integrations/nrelasticsearch-v7/v1.0.0`
      * You can check which integrations need to be released with a git command like this: `git diff --name-only v3.1.0... | grep -v test`

4. Push the code to github.com
    * Example of pushing master: 
    ```
    $ git remote -v
    github  https://github.com/newrelic/go-agent.git (push)
    $ git push github master
    ```
    * Example of pushing release branch:
    ```
    $ git remote -v
    github  https://github.com/newrelic/go-agent.git (push)
    $ git push github 1.10.0:master
    ```

5. Push the release tag to github
    * Example: `git push github v1.0.0`
    * Also push all integrations tags: `git push github v3/integrations/nrelasticsearch-v7/v1.0.0`

6. Check all of the links in the changelog and godocs.  While they should all have been tested if possible before, some links can't be tested until you have published to GitHub.  
  * If you find broken links, **DO NOT** just update the links & change commit that the release tag points to - this will break the checksum for the release. Instead, you will need to do a new release with the fixes.

7. Add the release notes to the GitHub release. Go to [Releases > Draft a new release](https://github.com/newrelic/go-agent/releases/new), put in the release notes, and mark it with the tag for the release.

8. Add the release notes to the New Relic documentation site:
    * copy the notes from [CHANGELOG.md](https://github.com/newrelic/go-agent/blob/master/CHANGELOG.md)
    into a new entry in [go-release-notes](https://docs.newrelic.com/docs/release-notes/agent-release-notes/go-release-notes).  This is most easily done by cloning one of the existing releases pages.
    * **NOTE!** Github relative links won't work on the docs site, so check the links!

9. Send an email to `agent-releases@newrelic.com` with the release notes and the release number.
    * **NOTE!** Github relative links won't work on in the email!

10. Close all public PRs that have just been released!

11. Are there new docs staged? (use [the content search for look *Hold for Release* documents](https://docs.newrelic.com/admin/content))  If so tell the `#documentation` `@hero` to release the docs!

12. Update [Angler](https://source.datanerd.us/agents/angler) to include the new supportability metric for the newly released version of the agent.

13. Update RPM agent versions:
    * [prod](https://rpm-admin.newrelic.com/admin/system_configurations/327/edit)
    * [staging](https://staging-rpm-admin.newrelic.com/admin/system_configurations/415/edit)
    * [eu](https://rpm-admin.eu.newrelic.com/admin/system_configurations/327/edit)

14. Announce the release in #go-agent slack room to accrue all the emojis.