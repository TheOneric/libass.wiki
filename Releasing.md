1. [ ] Wait for OSS-Fuzz and Coverity Scan to check the latest `master`.
   * If the Coverity Scan daily quota is exceeded, wait until it resets and push to `coverity_scan`.
2. [ ] Run [ART for the not-automatically tested platforms](https://github.com/libass/libass-tests/actions/workflows/art-vm.yml) like illumos and NetBSD.
3. [ ] Make the release commit locally:
   * [ ] Update the public version number in `configure.ac`.
   * [ ] Update `LIBASS_VERSION` (which directly corresponds to the public version number) in `libass/ass.h`.
   * [ ] [Update the libtool version number](http://www.gnu.org/software/libtool/manual/html_node/Updating-version-info.html) in `libass/Makefile.am`.
     * If old program binaries don’t work with the new library, increment _current_ and reset _revision_ and _age_ to 0.
     * If old program binaries work with the new library but new program binaries may not work with the old library, increment _current_ and _age_ and reset _revision_ to 0.
     * Otherwise, just increment _revision_.
     * Another way to see this is to imagine an ABI-centric semantic version number computed as $(_current_&nbsp;−&nbsp;_age_)&nbsp;.&nbsp;_age_&nbsp;.&nbsp;_revision_.
   * [ ] Update the changelog in, well, `Changelog`.
   * [ ] Update the version number, release date and change summary in `README.md`.
4. [ ] Run `./autogen.sh && ./configure && make distcheck`. Make sure it reports no errors.
5. [ ] Compare the generated <code>libass-_version_.tar.gz</code> to the previous release tarball to ensure everything is included.
6. [ ] Do a compile test with the sources extracted from the tarball.
7. [ ] Run `make dist-xz` to create <code>libass-_version_.tar.xz</code>.
8. [ ] Tag the release commit with the new public version number.
9. [ ] Push the release commit and the tag to GitHub.
10. [ ] Make a [release on GitHub](https://github.com/libass/libass/releases) (a draft can be started ahead of time):
   * Use “Release _version_” as the title.
   * Use the text added to `Changelog` as the description.
   * Upload the two tarballs as “binaries”.