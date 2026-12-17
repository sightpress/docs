# Supported versions and fixes

**For:** whoever runs the server, and anyone who reports a security problem. **You need:** nothing: nobody needs to
sign in.

SightPress hasn't reached version 1.0 yet. Security fixes go into the **latest release of each package** only. Please update to
it before you report a problem, and keep your installation on it.

## How the packages are versioned

- **`core`, `skeleton` and `docs` release together**, with the same version: 0.6, then 0.7, and so on. A patch release
  of one of them, such as docs 0.7.3, doesn't always come with one of the others.
- **`module-interface` and `theme-interface` are versioned on their own**, with strict semantic versioning (the
  version number says whether a change can break your code), so their numbers differ from core's.
- **`theme-default`, `module-template` and `theme-template` are versioned on their own** too.

## Supported versions

| Package | Versioned | Latest release | Gets security fixes |
| --- | --- | --- | --- |
| `core` | with `skeleton` and `docs` | 0.7.2 | 0.7.x |
| `skeleton` | with `core` and `docs` | 0.7.1 | 0.7.x |
| `docs` | with `core` and `skeleton` | 0.7.3 | 0.7.x |
| `module-interface` | on its own (strict semantic versioning) | 0.7.0 | 0.7.x |
| `theme-interface` | on its own (strict semantic versioning) | 0.4.1 | 0.4.x |
| `theme-default` | on its own | 0.5.0 | 0.5.x |
| `module-template` | on its own | 0.3.0 | 0.3.x |
| `theme-template` | on its own | 0.3.0 | 0.3.x |
| Any older version | | | No: update to the latest release |

Version 0.7 of `core`, `skeleton` and `docs` came out on 12 December 2026, so 0.6 gets no more fixes. Core 0.7.1
came out on 14 December 2026, with docs 0.7.2. Core 0.7.2 and skeleton 0.7.1 came out on 15 December 2026, with docs
0.7.3. This page is updated with every release. From 1.0 on, it will say for how long each version gets fixes.

## How a fix is released

1. **The problem is fixed in private**, with a test that fails before the fix and passes after it, so it can't come
   back.
2. **A patch release comes out on the supported line** of each package that needs it, for example core 0.7.2. It
   changes nothing else that you need to act on.
3. **A security advisory is published** on the package's repository once the fixed release is out: what the problem
   is, which versions it affects, which version fixes it, and what to do. It names the person who reported it, if they
   agree. Until the fix is out, the advisory stays private.
4. **The changelog and the release notes** of the fixed release list the fix as a security fix, with a link to the
   advisory. They describe the problem without the details someone would need to use it.
5. **If you need to do anything** besides updating, [Update SightPress](../how-to/update-sightpress.md) says what.

A problem found in code that was never released is fixed before the release that would have included it. It needs no
advisory.

A fix in `module-template` or `theme-template` doesn't reach the modules and themes already made from them, because
those are copies. Its advisory says what to change in your copy.

## How to hear about fixes

- **On GitHub**, choose **Watch** on each SightPress repository you use, then **Custom**, and tick **Releases** and
  **Security alerts**. Published advisories are listed on each repository's
  [Security tab](https://github.com/sightpress/core/security/advisories).
- **In your project**, `composer audit` lists the packages you use that have a published advisory, SightPress's
  included.
- [What operators must do](operators.md#keep-sightpress-up-to-date) explains how to keep an installation up to date.
