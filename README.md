# ansible

## Overview

Ansible is an IT automation tool used to configure systems, deploy software, and orchestrate repeated operational tasks from a control node. In a Linux distribution, this package provides the upstream Ansible automation engine in a form that can be packaged, updated, and integrated with the distribution lifecycle. (<a href="https://docs.ansible.com/" target="_blank" rel="noopener noreferrer">docs.ansible.com</a>)

## Purpose and typical use cases

Typical uses include:

- configuration management for servers and other managed systems;
- application deployment and routine operational changes;
- orchestration of multi-step administrative tasks across multiple hosts;
- ad hoc execution of commands and modules from a control node;
- automation that is easier to review because playbooks are written in a human-readable format. (<a href="https://docs.ansible.com/projects/ansible/2.10/index.html" target="_blank" rel="noopener noreferrer">docs.ansible.com</a>)

Typical users include:

- system and infrastructure administrators;
- developers who need repeatable environment setup or deployment tasks;
- release and CI/CD maintainers;
- operations teams that manage multiple hosts;
- users who need a scripted way to apply the same change across many machines. (<a href="https://docs.ansible.com/" target="_blank" rel="noopener noreferrer">docs.ansible.com</a>)

## Upstream project

The upstream project is the Ansible community project maintained in the `ansible/ansible` repository and documented at the official Ansible documentation site. The project describes itself as an IT automation platform and documents the core command-line tools, playbooks, inventories, and related user workflows. (<a href="https://github.com/ansible/ansible" target="_blank" rel="noopener noreferrer">github.com</a>)

If you need a specific upstream behavior, file layout, or release-branch detail for a package update, NiceOS maintainers should verify it against the current upstream documentation before relying on it. (<a href="https://docs.ansible.com/" target="_blank" rel="noopener noreferrer">docs.ansible.com</a>)

## Dist-git repository contents

This dist-git repository is organized as follows:

- `SPECS/` — RPM spec files and packaging metadata;
- `SOURCES/` — source metadata and manifests used by the build system;
- `METADATA/` — repository metadata used by package tooling;
- `SBOM/` — software bill of materials material, when maintained for the package. (<a href="https://github.com/ansible/ansible" target="_blank" rel="noopener noreferrer">github.com</a>)

The repository is intended to hold packaging inputs and metadata, not the full upstream source tree.

## Source storage and integrity policy

Large upstream source archives are intentionally not stored in this Git repository. Instead, source integrity is tracked through manifest files in `SOURCES/`. This keeps the repository small and focused on packaging while still allowing maintainers to verify that the expected upstream sources are being used. The exact manifest format should be checked in the repository contents before changing packaging logic. (<a href="https://github.com/ansible/ansible" target="_blank" rel="noopener noreferrer">github.com</a>)

## NiceOS maintenance notes

Before updating this package, NiceOS maintainers should check:

- whether the upstream release changes the package layout, build steps, or documentation expectations;
- whether the spec file needs adjustments for new or removed files;
- whether files in `SOURCES/` need to be regenerated or replaced to match the new upstream source set;
- whether any packaging patches still apply cleanly, or need refreshes;
- whether the build still produces the expected Python modules, command-line tools, and documentation artifacts;
- whether downstream packaging assumptions remain valid after the upstream change. (<a href="https://github.com/ansible/ansible" target="_blank" rel="noopener noreferrer">github.com</a>)

Risks to consider during an update:

- upstream may change the structure of its Python package or supporting files;
- tests or runtime checks may fail if packaging metadata becomes stale;
- any source manifest mismatch in `SOURCES/` can break reproducibility or cause the wrong source to be used;
- changes to documentation or release artifacts may require spec updates.

If any of these points are uncertain, NiceOS maintainers should verify them against the exact upstream release being packaged.

## Build and verification checklist

For a routine RPM update, verify at least the following:

- the spec file still references the correct upstream source set;
- the `SOURCES/` manifest files match the intended source material;
- packaging patches, if any, still apply cleanly;
- the build completes in a clean mock or equivalent build environment;
- the resulting RPM installs and removes cleanly;
- the main command-line entry points work as expected;
- basic smoke tests or a minimal playbook run succeed in the target build environment, if available;
- no packaging files were unintentionally added to or removed from the repository;
- any regenerated metadata is committed together with the packaging change. (<a href="https://github.com/ansible/ansible" target="_blank" rel="noopener noreferrer">github.com</a>)

## References

- <a href="https://docs.ansible.com/" target="_blank" rel="noopener noreferrer">Ansible documentation</a>
- <a href="https://github.com/ansible/ansible" target="_blank" rel="noopener noreferrer">Ansible GitHub repository</a>
- <a href="https://docs.ansible.com/projects/ansible/2.10/index.html" target="_blank" rel="noopener noreferrer">Ansible documentation: About Ansible</a>
- <a href="https://docs.ansible.com/projects/ansible-core/" target="_blank" rel="noopener noreferrer">Ansible core documentation</a> (<a href="https://docs.ansible.com/" target="_blank" rel="noopener noreferrer">docs.ansible.com</a>)

## Russian documentation

See [README_RU.md](README_RU.md) for the Russian version of this document.

## Dist-git repository notes

- Package repository: `rpms/ansible`
- NiceOS branch: `niceos-5.2`
- This README is intentionally stable and does not include EVR, source archive checksums or lock hashes.
