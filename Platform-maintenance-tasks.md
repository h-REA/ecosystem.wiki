
<!-- MarkdownTOC -->

- [Task automation](#task-automation)
- [Creating new DNAs](#creating-new-dnas)
- [Creating new zomes](#creating-new-zomes)
- [Updating the Holochain platform](#updating-the-holochain-platform)

<!-- /MarkdownTOC -->


## Task automation

We use [Hygen](https://www.hygen.io/) to manage repetitive tasks within the codebase. The `_templates` folder in the root of the repository contains [ejs templates](https://github.com/mde/ejs) that deploy sets of parameterised files into the correct directory structures.

Whenever you find yourself doing something repetitive, consider adding a Hygen template for it. This will speed up your work, make it easier for others to contribute and also creates a set of self-documenting code patterns used in the project.



## Creating new DNAs

1. `cd happs/`
2. `hc init <NEW_DNA_NAME>` scaffolds a new DNA folder named `NEW_DNA_NAME`.
3. Edit `app.json` in the newly created folder as appropriate.
4. Remove these generated files from the newly created directory:
	- `test/` (integration tests are all contained in the top-level `test` directory)
	- `.gitignore` (already taken care of via project-global ignore file)
5. Wire up a new `build` sub-command in the toplevel `package.json`; eg. `"build:dna_obs": "cd happs/observation && hc package"`. Do not forget to add the new build step to the base NPM `build` script.
6. Edit `conductor-config.toml` as appropriate to include instance configuration & bridging for any new DHTs to be loaded from this DNA in the local test environment.


## Creating new zomes

1. From the root directory, run `npx hygen init-zome with-prompt`. Answering the questions will yield a generated directory structure that neatly separates the zome code, optimally organised for zome integration, re-use and recomposition.
2. Add the new zome path to the `members` section of `Cargo.toml` workspace in *this* directory.
3. Edit `code/Cargo.toml` in the new zome folder:
	- Give the package a nice name; and **ensure the same name is present in `.hcbuild`**.
	- Add the comment `# :DUPE: hdk-rust-revid` above the Holochain dependencies so that these version tags can be easily located later.
	- Add any dependencies to shared library code using path references, eg. `vf_core = { path = "../../../../../lib/vf_core" }`
4. Set the description in `zome.json`


## Updating the Holochain platform

The instructions apply to the officially supported Nix release of Holochain. An upgrade for natively installed Rust packages is much the same, except for use of `cargo install` commands instead of the Nix-specific steps.

1. Upgrade Holonix according to the "how to upgrade holonix" section on https://docs.holochain.love/docs/configure/
	- Change `ref` in `config.nix` to the latest Holonix release tag on Github and alter `sha256` to invalidate its cache
	- Attempt to drop into the nix shell, it will error with “hash mismatch”
	- Copy the “got:” hash for the new ref to `holonix.github.sha256`
2. Run `nix-shell` to boot into the Nix environment
3. `npm run clean:build` from the root directory to wipe Rust build files and refresh the cargo cache to match the new HC version.
4. Change `HDK_RUST_REVID` in `scripts/postinstall.sh` to match the version you have updated to so that new contributors have their tooling configured properly. The appropriate HDK revision ID can be found in `dist/config.nix` in the Holonix repository.
5. Locate all other references to the old Holochain dependency versions in `Cargo.toml` files and update to the new `HDK_RUST_REVID` version. All instances should be locateable by searching the codebase for the string `:DUPE: hdk-rust-revid`.
6. Ensure the latest available version of [Try-o-rama](https://www.npmjs.com/package/@holochain/try-o-rama) is also configured in `test/package.json`.
