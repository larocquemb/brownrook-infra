# Pinned Ansible collections

`requirements.yml` installs the official `ansible.posix` **2.2.2** source at
commit `e98d9a0756458be1ac710988498000973889075c` from
https://github.com/ansible-collections/ansible.posix.

The Galaxy API returned HTTP 503 during platform validation on 2026-12-30.
Using Ansible's supported `type: git` source removes that API dependency while
keeping the same collection version. The release's `galaxy.yml` declares
`dependencies: {}`, so this collection introduces no Galaxy-resolved dependencies.
Git and HTTPS access to GitHub are required. No checks or signature options are
disabled, and no floating branch or tag is used for installation.

Install and validate from the repository root:

```sh
make storage-deps
make storage-check
```

The monitoring workflow consumes the same requirements file. Ansible still calls
the installer `ansible-galaxy`; that command can install Git sources without
contacting the Galaxy service.

For an update, review the official release, resolve its tag to a commit with
`git ls-remote`, verify the collection namespace/name/version and dependencies in
`galaxy.yml`, then update the full commit pin. Run collection installation and the
storage/monitoring CI checks before merging.
