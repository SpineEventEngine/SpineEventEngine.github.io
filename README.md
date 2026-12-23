spine.io site
======

This repository contains the code of the [spine.io](https://spine.io) site. 
It is based on [Hugo](https://gohugo.io/) and is hosted on
[GitHub Pages](https://pages.github.com/).

This project is two-headed:
  * It is a Hugo project.
  * It is a Gradle project that exposes convenience tasks for building, serving,
    and link-checking the site.

Code snippets shown on the rendered site are embedded inside the
[`documentation`][documentation-repo] repository (via the
[`embed-code`][embed-code] Go tool) before its content is pulled into this site
as a Hugo Module. This repository does not invoke `embed-code` itself.

## Prerequisites

1. JDK 17+.
2. [Go][go] `1.27.3` or newer (matches `site/go.mod`).
3. [Node.js][nodejs] `22.22.3+`, `24.15.0+`, or `26` and newer.
4. [Hugo Extended][hugo-quick-start] in version `v0.169.0` or higher.
5. [Dart Sass][dart-sass] in version `1.99.0` or higher. On macOS, install it with Homebrew:

   ```shell
   brew install sass/sass/sass
   ```

   Hugo looks for the `sass` executable on `PATH`. When Hugo finds it,
   `hugo env` lists `github.com/sass/dart-sass/...` entries.

## Configuration

1. Install project dependencies from the `site` directory by running `npm install`.

## Running the site locally

To build and launch the site on the local server:
```
./gradlew :runSite
```

To build the site without running the server:
```
./gradlew :buildSite
```

Another way to run the site locally is to follow these steps:

1. Navigate to the `site` folder.
2. Start the local server with this command:

   ```shell
   hugo server
   ```

If you receive an error, try clearing the cache:

```shell
hugo mod clean --all
```

Then run the `hugo serve` again.

### Testing locally

#### Payments
The `getting-help` page contains products for sale.

It is possible to test the product checkout flow. 
The development environment provides a connection to the staging Paygate server, 
which allows testing of the full checkout process, including payment.

To pay for a product, it is necessary to use 
[LHV sandbox cards](https://merchant.lhv.ee/help/en/articles/12807566-test-cards).

## Documentation

The documentation is located in a [separate repository][documentation-repo].
It is added to this site as a Hugo Module.

Any changes to the documentation must be made in its own [repository][documentation-repo] 
or documentation modules.

The `documentation` repository is made to be self-sustainable in terms of editing. A fully-fledged 
Hugo site has been set up for it. All the contents and links in it are working as intended. 
It allows making changes to it more convenient for authors.

In terms of building the “main” site, the [Hugo Modules][hugo-modules]
are used to embed the content.

### Steps to get documentation updates

1. Navigate to the `site` directory.
2. Get the documentation Hugo Module:

   ```shell
   hugo mod get -u github.com/SpineEventEngine/documentation/docs
   ```

   or update all the modules recursively (including the site-commons):

   ```shell
   hugo mod get -u ./...
   ```

   If this updates `site-commons`, also get its npm packages as described
   in [Common theme](#common-theme).

3. Commit and push changes from `go.mod` and `go.sum` files.
   In the `go.sum` file, keep only the two required entries for each theme to avoid file clutter.

   If there is an error while getting new updates, clear the cache and repeat step 2:

   ```shell
   hugo mod clean
   ```

## Common theme

This project uses the [`site-commons`][site-commons] Hugo theme for general components such 
as anchor icons, snackbars, etc.

1. Navigate to the `site` directory.
2. To get theme updates, run:

   ```shell
   hugo mod get -u github.com/SpineEventEngine/site-commons
   ```

3. Get the npm packages that the theme declares:

   ```shell
   hugo mod npm pack
   npm install
   ```

   They are written to `packages/hugoautogen`. Do not list them in `package.json`:
   its own entries take precedence over the versions from the theme.

4. Commit and push changes from `go.mod`, `go.sum`, `package.json`, `package-lock.json`,
   and `packages/hugoautogen`.
   In the `go.sum` file, keep only the two required entries for each theme to avoid file clutter.

# Authoring

For instructions on adding the content to the site, please see
the [`AUTHORING.md`](AUTHORING.md) file.

[go]: https://go.dev/doc/install
[nodejs]: https://nodejs.org/en/download/current
[hugo-quick-start]: https://gohugo.io/getting-started/quick-start/#step-1-install-hugo
[dart-sass]: https://gohugo.io/functions/css/sass/#dart-sass
[site-commons]: https://github.com/SpineEventEngine/site-commons
[hugo-modules]: https://gohugo.io/hugo-modules/introduction
[embed-code]: https://github.com/SpineEventEngine/embed-code/tree/embed-code-go
[documentation-repo]: https://github.com/SpineEventEngine/documentation
