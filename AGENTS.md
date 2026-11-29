# Repository Guidelines

## Project Structure

- `SourceCode/ImageOptimizer.php` defines `DigitalZenWorks\ImageOptimizer`, an Imagick-based library for resizing and optimizing images. Composer maps the `DigitalZenWorks\` namespace to `SourceCode/` using PSR-4.
- `Tests/UnitTests.php` contains the PHPUnit suite. Test inputs live in `Tests/assets/`, and reference output images live in `Tests/expected/`.
- `DevelopmentTools/` contains build and test scripts. `Documentation/` contains generated API reference pages, and `README.md` contains usage examples.

## Build, Test, and Development

Run these commands from the repository root. Use PHP 8.3 or newer for PHPUnit 12. Install ImageMagick and enable the Imagick PHP extension. Enable GD for the GD-backed resize and WebP paths.

- `composer install --prefer-dist` installs runtime and development dependencies.
- `DevelopmentTools\build.cmd` on Windows or `bash DevelopmentTools/build.sh` runs Composer validation, PHP syntax linting, PHP_CodeSniffer, PHPStan, and PHPUnit. Run the scripts with no arguments for local checks.
- `vendor/bin/phpunit -c Tests/phpunit.xml` runs the test suite. On Windows, `DevelopmentTools\tests.cmd` also runs the suite and accepts options such as `--filter testSimpleSmartResize`.

## Coding Style

Follow `.editorconfig`. Indent PHP with tabs displayed at four columns and end files with a newline. Use PascalCase for class names and follow the prevailing lower camel case for methods and variables, such as `smartResizeFile` and `destinationWidth`. Run `vendor/bin/phpcs -sp --standard=ruleset.xml .` for style checks and `vendor/bin/phpstan analyse` for static analysis.

## Testing

Add regression cases as public `test...` methods in `Tests/UnitTests.php`. Reuse the image fixtures, check observable results such as output dimensions, and clean up files created by the tests. The PHPUnit configuration sets no coverage threshold.

## Commits and Pull Requests

Use short, imperative commit subjects in title case, following examples such as “Update Rule Sets.” Follow the README workflow by forking the repository, creating a branch such as `feature/ImproveWebpOutput`, pushing it, and opening a pull request. Describe the behavior change, report the checks you ran, and link any related issue. Include sample output images when a visual difference helps reviewers.
