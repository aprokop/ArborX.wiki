# Steps for a new ArborX release

1. Make sure `master` passes all tests.
2. Make sure all files have correct copyright headers (including correct years).
3. Update CHANGES file.
4. Create release branch `arborx-a.b`.
5. Update `ARBORX_VERSION_STRING` in the `master` branch.
6. Update `ARBORX_VERSION_STRING` in the release branch.
7. Test release branch with Spack.
8. Create GitHub release from the release branch.
9. Create Spack PR to include new release.
10. After merging Spack PR, notify xSDK to update ArborX version.
11. Celebrate!
