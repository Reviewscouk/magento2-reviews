# Releasing

Owner: Ryan Haddon (@rahaddon). Backup: Adam Lammie (@adam-lammie).

Customers install this module from Packagist ([`reviewscouk/reviews`](https://packagist.org/packages/reviewscouk/reviews)), which reads the tags in this repository. `composer.json` has no `version` field, so the git tag alone sets the version customers get.

## Steps

1. Merge the change to `master` through a pull request.
2. In the same PR, or a follow-up PR, update every `reviewscouk/reviews:<version>` reference in `README.md` (the compatibility table and the `composer require` line) to the new version.
3. Tag the merge commit on `master`. Tags have no `v` prefix:

   ```sh
   git checkout master && git pull
   git tag 0.1.2
   git push origin 0.1.2
   ```

4. Check that Packagist lists the new version. If it doesn't show up within a few minutes, use **Update** on the Packagist package page.
5. Optional: create a GitHub Release from the tag with the release notes.

## Rules

- Only tag commits that are on `master`.
- Never move or delete a tag once it is pushed. Customers may already have installed that version. Fix the problem in a new version instead.
- Use semantic versioning: bump the patch number for fixes and the minor number for new features.
