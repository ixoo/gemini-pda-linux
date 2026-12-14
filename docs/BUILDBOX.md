# Buildbox kernel builds

"Buildbox" is an x86-64 Linux server reached over SSH. It fetches committed inputs from this
repository, keeps its own pinned Linux source archive and prepared tree, cross-compiles for arm64,
and publishes immutable validated packages that are fetched explicitly. Nothing is copied to it: no
checkout, source tree, build directory, credential or device evidence.

To build on the Linux machine you are on instead, see
[the kernel workflow](KERNEL_WORKFLOW.md#one-command-build).

## Starting a build

```sh
BUILDBOX_HOST=my-server ./scripts/build-kernel
```

It checks the server's SSH endpoint, tools, writable `/workspace` and access to this repository. If
one is missing, it stops and says so; `./scripts/buildbox doctor` shows more.

Uncommitted or unpushed inputs fail before submission. A Buildbox build failure
also remains a failure.

## Commit-based build contract

The buildbox backend requires:

1. a clean local worktree, including no untracked non-ignored files;
2. a checked-out branch with an upstream at the exact project `origin` URL;
3. local `HEAD` pushed to that upstream branch; and
4. a valid manifest profile and build controls.

The backend records the immutable commit before submission. Buildbox fetches
that branch into a persistent bare mirror, proves the fetched branch resolves to
the requested commit, and builds a detached clean checkout of that commit. The
branch name is transport information; the commit is the artifact identity.

Typical use is:

```sh
git commit
git push origin HEAD
KERNEL_PROFILE=PROFILE_NAME ./scripts/build-kernel --backend buildbox
KERNEL_PROFILE=PROFILE_NAME ./scripts/buildbox fetch-package
```

Pass the same `BUILD_MODULES=1` to the fetch when the build used it; without it
the fetch reports no completed job. Sessions normally build from the main checkout
on `main`. A clean checkout means no other session's uncommitted files either.

The fetched package is written below the ignored path:

```text
artifacts/buildbox/COMMIT/PACKAGE/
```

Fetching refuses to overwrite an existing package and verifies the exact
regular-file inventory and every checksum after transfer. New job records also
pin the SHA-256 of `SHA256SUMS`, which must match before and after transfer.
Historical job records remain fetchable without that additional field. Every
transferred package must also match the requested commit, profile, module mode,
and clean-worktree provenance locally before it is retained.
Only the validated package is transferred;
remote sources, builds, caches, and checkouts remain remote and regenerable.

## Source selection and cache

The selected manifest profile may pin a complete source override as described in
[the kernel workflow](KERNEL_WORKFLOW.md#pinned-inputs). The existing global
release keeps its cache and prepared-source paths. Other archives use the full
source SHA-256 and declared compression in their cache name; changing the source
tuple invalidates reuse of a prepared tree. Builds sharing a patch selection
reuse a matching managed tree and retain separate configuration build directories.

Downloads use a bounded HTTPS request and a managed partial file, verified before
publication. Preparation validates the declared compression and root and inspects
the complete archive before installing a source tree. Unexpected roots, traversal,
links through other links, unsupported file types and exceeded size/member bounds
refuse. Archive or patch validation failure leaves the previous source tree in
place and cleans its temporary state. Existing Buildbox locking serializes these
mutations.

If the exact archive is already retained under a previous cache location, review
its identity and adopt it into the required location with a recorded receipt.
Avoid downloading or retaining a duplicate merely because the cache name changed.
This is source-cache maintenance on Buildbox; Linux source trees are never copied
between hosts. Source-profile admission, a successful build and candidate
selection remain separate steps.

## Immutable kernel packages

Kernel packaging uses a locked, managed staging directory and runs the complete
package validator before making a package visible below the artifact root.
Published directory names have this bounded form, regardless of profile length:

```text
linux-VERSION-gemini-SHA256_OF_SHA256SUMS/
```

That full inventory identity covers every packaged output and provenance file,
including the repository commit, full profile, module mode, configuration and
recorded compiler/linker identities. An exact repeated package reuses its
validated original directory. A differing package receives a different path;
publication never deletes or replaces an existing package. A corrupted or
unsafe occupied destination causes publication to fail for review.

Timestamp-bearing provenance stays exact because ABI-7 embeds its digest in the
DTB. Rebuilds with different recorded timestamps therefore retain distinct
packages even when their kernel images match. Reproducibility comparisons must
use the experiment's declared normalization contract. Keep only the packages
needed by open experiments after recording the comparison; package publication
does not perform retention cleanup. Existing package paths remain untouched.

Staging is removed on success, failure, or interruption. The next invocation
removes only stale package staging under its dedicated root while holding the
staging lock. Kernel sources, published packages, and private evidence are not
staging cleanup targets.

## Remote storage and concurrency

Buildbox uses its persistent home volume for the Git mirror, verified kernel
archive, and a bounded compressed 5 GiB ccache. It uses `/workspace` for
detached project checkouts, prepared Linux sources, out-of-tree builds, job
records, logs, and packages. Loss of `/workspace` therefore loses only
regenerable state.

A remote lock serializes kernel builds that share the managed source and build
roots. The default is 64 jobs; set `KERNEL_JOBS` explicitly for a recorded
benchmark or a deliberately different resource policy.

Inspect readiness without changing project or device state:

```sh
./scripts/buildbox doctor
```

## Toolchain and provenance

The shared kernel driver supports native arm64 builds and x86_64 builds using
an arm64 cross-toolchain. Every `make` stage receives the same resolved target
compiler and linker. The build-state identity includes builder architecture,
native-versus-cross mode, compiler target and version, and compiler/linker
binary hashes, so a toolchain change invalidates the out-of-tree build.

Packaged provenance additionally records the repository commit, clean-worktree
state, target and build architectures, ccache state, and exact compiler/linker
identities. A buildbox package still requires the ordinary package validator;
neither compilation nor validation is hardware evidence.

For a decision-critical candidate, retain the experiment's required independent
build or reproducibility oracle. Reuse Buildbox's verified prepared source with
an independent build directory for that test.

## Safety boundary

Buildbox has no device credentials and performs no candidate installation or
hardware writes. Candidate construction, pre-boot hypotheses, runtime evidence,
and guarded `boot2` deployment remain separate experiment-owned steps governed
by the existing safety policy.
