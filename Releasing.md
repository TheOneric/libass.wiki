1. [ ] Wait for OSS-Fuzz and Coverity Scan to check the latest `master`.
   * If the Coverity Scan daily quota is exceeded, wait until it resets and push to `coverity_scan`.
2. [ ] Run [ART for the not-automatically tested platforms](https://github.com/libass/libass-tests/actions/workflows/art-vm.yml) like illumos and NetBSD.
3. [ ] Make sure the final releaser’s OpenPGP key is well-known:
   * [ ] It must be in the `MAINTAINERS` file. If not, have a previous release manager add it and sign the commit with their own key.
   * [ ] It must be on their GitHub account. This will ensure that GitHub shows the tag object as “verified”.
   * [ ] It should be on other well-known key servers.
4. [ ] Make the release commit locally, using “Release _version_” as the commit subject:
   * [ ] Update the public version number in `configure.ac`.
   * [ ] Update `LIBASS_VERSION` (which directly corresponds to the public version number) in `libass/ass.h`.
   * [ ] [Update the libtool version number](http://www.gnu.org/software/libtool/manual/html_node/Updating-version-info.html) in `libass/Makefile.am`.
     * If old program binaries don’t work with the new library, increment _current_ and reset _revision_ and _age_ to 0.
     * If old program binaries work with the new library but new program binaries may not work with the old library, increment _current_ and _age_ and reset _revision_ to 0.
     * Otherwise, just increment _revision_.
     * Another way to see this is to imagine an ABI-centric semantic version number computed as $(_current_&nbsp;−&nbsp;_age_)&nbsp;.&nbsp;_age_&nbsp;.&nbsp;_revision_.
     * Ideally, all significant ABI changes (which affect _current_ and _age_) should update the libtool version number in the same commit that enacts the ABI change itself, and releases should only ever increment _revision_. However, this is sometimes forgotten, so do verify this when preparing a release.
   * [ ] Update the changelog in, well, `Changelog`.
   * [ ] Update the version number, release date and change summary in `README.md`.
   * [ ] Put any extra release notes in the commit message.
5. [ ] Run `./autogen.sh && ./configure && make distcheck`. Make sure it reports no errors.
6. [ ] Compare the generated <code>libass-_version_.tar.gz</code> to the previous release tarball to ensure everything is included.
7. [ ] Do a compile test with the sources extracted from the tarball.
8. [ ] Run `make dist-xz` (or manually recompress the `tar.gz`) to create <code>libass-_version_.tar.xz</code>.
9. [ ] Tag the release commit with the new public version number using a signed tag object (`git tag -s`):
   * Use “libass _version_” as the tag object’s subject line.
   * Use the release notes from the commit message body and the text added to `Changelog` as the description.
10. [ ] Sign the tarballs using the same key to create `.asc` signature files: <code>gpg -ab libass-_version_.tar.gz && gpg -ab libass-_version_.tar.xz</code>
11. [ ] Push the release commit and the tag to GitHub.
12. [ ] Make a [release on GitHub](https://github.com/libass/libass/releases) (a draft can be started ahead of time):
    * Use “Release _version_” as the title.
    * Reuse the tag object’s description, tweaked for better Markdown if necessary.
    * Upload the two tarballs and the two tarball signatures as “binaries”.