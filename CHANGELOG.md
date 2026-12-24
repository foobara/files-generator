## [0.2.6] - 2026-12-24

- Remove Ruby 4.1 upper-bound

## [0.2.5] - 2026-10-21

- Come up with a tighter generated json files format
- Pretty generate the generated files json so that it isn't one long line

## [0.2.4] - 2026-10-06

- Rotate generated files json with a deprecated name
  to non-deprecated name if it has a deprecated name
- If file contents are empty after deleting interpolated content
  then delete the file instead of writing it
- Add an InterpolatingGenerator mixin

## [0.2.3] - 2026-10-05

- Make sure version.rb is loaded where it might be used

## [0.2.2] - 2026-10-05

- Include version.rb in gem

## [0.2.1] - 2026-10-03

- Support an array of generator keys
- Deprecate requiring "foobara/files_generator/bundler_actions"

## [0.2.0] - 2026-10-02

- Introduce a new foobara-generated.json format
- Support start_marker/end_marker for adding/removing sections from an existing file

## [0.1.5] - 2026-09-20

- Don't fail if symlink already exists

## [0.1.4] - 2026-09-19

- Support creating symlinks

## [0.1.3] - 2026-09-15

- Fix deprecation warnings

## [0.1.2] - 2026-02-02

- Fix bug where fileutils might not have been required yet

## [0.1.1] - 2025-10-17

- Do not fail if a previously-generated file has been deleted

## [0.0.6] - 2025-05-03

- Return consistent errors when unable to shell out commands

## [0.0.5] - 2025-05-03

- Honor raise_if_fails even when the command to shell out to doesn't exist

## [0.0.4] - 2025-01-06

- Bump Ruby to 3.4.1
- Fix dependencies bug when dependencies is a set

## [0.0.3] - 2024-07-22

- Add a bundle_install helper

## [0.0.1] - 2024-06-15

- Add Apache-2.0 license

## [0.0.0] - 2024-02-19

- Project birth
