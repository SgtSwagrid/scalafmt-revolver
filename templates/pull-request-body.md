## Fixed code style violations with Scalafmt.

The commit [$GITHUB_SHA](https://github.com/$GITHUB_REPOSITORY/commit/$GITHUB_SHA) to the default branch is in violation of the [Scalafmt](https://scalameta.org/scalafmt/) configuration in [.scalafmt.conf](../blob/main/.scalafmt.conf).

It was fixed by Scalafmt, as it would be locally by:
```
sbt scalafmtRepo
```
