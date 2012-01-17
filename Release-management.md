Simple steps for source code release (a draft)

1. Few days/weeks before the release announce the "Feature Freeze" and then "String Freeze" (lock the tr() strings for translators) in the mailing list
1. change VERSION in the root CMakeLists.txt
1. check all builds (fresh build)
1. create new git tag for new version
1. run 'make dist' in the build directory. The tar.bz2 (tarball) is created.
1. upload the tarball into public web (sf.net? github?)
