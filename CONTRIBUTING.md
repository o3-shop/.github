# Contributing to O3-Shop

Thanks for helping! The full guide is [How to contribute](https://docs.o3-shop.com/en/latest/Developer/HowToContribute.html). The short version:

1. **Issues live in one place:** [o3-shop/o3-shop](https://github.com/o3-shop/o3-shop/issues), for every repository. Search first, then open one there.
2. **Branch** off the repository's release branch (`b-1.7` for the core) and name it after the issue: `123-short-description`.
3. **Link the issue** in your pull request with its full form, `o3-shop/o3-shop#123` (a bare `#123` points to the wrong repository).
4. **Tests and code style** must pass: in `shop-ce`, `./docker.sh test-all` runs php-cs-fixer and the test suite.

New here? Look for issues labelled [`good first issue`](https://github.com/o3-shop/o3-shop/issues?q=is%3Aopen+label%3A%22good+first+issue%22).
