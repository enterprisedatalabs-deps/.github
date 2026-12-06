<p align="center">
  <a href="https://enterprisedatalabs.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
      <img src="assets/banner-light.png" alt="Enterprise Data Labs Dependencies" width="705">
    </picture>
  </a>
</p>

<h3 align="center">Every library Enterprise Data Labs projects need, rebuilt from source, checked, signed and kept patched.</h3>

<p align="center">
  <img alt="Built from source" src="https://img.shields.io/badge/built-from%20source-D8572A?style=flat-square&labelColor=3A3D42">
  <img alt="Two builds, compared byte for byte" src="https://img.shields.io/badge/builds-compared%20byte%20for%20byte-D8572A?style=flat-square&labelColor=3A3D42">
  <img alt="Signed with OpenPGP and Sigstore" src="https://img.shields.io/badge/signed-OpenPGP%20%2B%20Sigstore-D8572A?style=flat-square&labelColor=3A3D42">
  <img alt="SBOM in CycloneDX and SPDX" src="https://img.shields.io/badge/SBOM-CycloneDX%20%2B%20SPDX-D8572A?style=flat-square&labelColor=3A3D42">
  <img alt="SLSA build provenance" src="https://img.shields.io/badge/provenance-SLSA-D8572A?style=flat-square&labelColor=3A3D42">
  <img alt="Status: early days" src="https://img.shields.io/badge/status-early%20days-6E7681?style=flat-square&labelColor=3A3D42">
</p>

<p align="center">
  <a href="https://enterprisedatalabs.org">Website</a> ·
  <a href="https://github.com/Enterprisedatalab">Enterprise Data Labs on GitHub</a> ·
  <a href="https://github.com/Enterprisedatalab/ci-workflows">Build workflows</a> ·
  <a href="https://enterprisedatalabs.org/security">Security</a>
</p>

---

## What this is

This is where Enterprise Data Labs builds its dependencies. Each repository here mirrors one open
source library that our projects use, starting with Apache Cassandra®, and in time every library
*those* libraries use, down to the build tools. That way each one can be built from source, checked
and patched by us.

Mirrors arrive here as each library is built. Everything else lives in the main
[Enterprise Data Labs](https://github.com/Enterprisedatalab) organisation.

## Why rebuild what is already on Maven Central?

Most Java software is put together from binaries that someone else built. You trust the person and
the machine that made them, and you wait for them when a fix is needed. We rebuild instead, so that:

- **Every file can be traced** to a public source commit, a public build log and a signed record of
  how it was made.
- **Fixes don't have to wait.** When a vulnerability lands in a library, we can patch, build and
  release it ourselves, and offer the fix upstream.
- **Older versions stay supported.** A database release that pins an older library version keeps
  getting security fixes for as long as that release is supported.

## How a mirror works

| Step | What happens |
|---|---|
| **Upstream source** | The project's exact release tag, kept under `upstream/` and never changed. |
| **Our layer** | A `release/<version>` branch adds the build description, any patches ([DEP-3](https://dep-team.pages.debian.net/deps/dep3/) format, each with its reason) and the CI. Nothing else may change. |
| **Two builds** | Shared [build workflows](https://github.com/Enterprisedatalab/ci-workflows) build it twice on fresh runners, run the upstream test suite, check the signature of every dependency (any exception is listed in the open) and compare the two builds byte for byte. |
| **Checks** | Vulnerability scans (Grype, OSV-Scanner, OWASP Dependency-Check), an SBOM in CycloneDX and SPDX, and VEX statements (OpenVEX, CSAF, CycloneDX) that explain each finding. |
| **Release** | Once a person approves it: OpenPGP and Sigstore signatures on every file (logged in the public Rekor transparency log), SLSA build provenance, checksums and an immutable GitHub release. |

Releases are numbered `<upstream version>-0.edl.<N>`, for example `3.1.0-0.edl.1`, and tagged
`edl/3.1.0-0.edl.1`.

## Status

Early days. The whole chain (build, compare, scan, sign, publish, verify) runs end to end on our
development setup. Nothing here is for production use yet: releases are signed with development
keys until launch, and our Maven repository is not open yet.

## Security

Found a vulnerability in one of these builds or in our patches? Please report it privately through
the **Security** tab of that repository (private vulnerability reporting). Problems in upstream code
are reported upstream too, and we coordinate disclosure with the project. See
[enterprisedatalabs.org/security](https://enterprisedatalabs.org/security).

## Licences

The code in each mirror belongs to its upstream project and keeps that project's licence. Our build
files and patches are under the Apache License 2.0. We are not affiliated with the upstream projects.

---

<sub>Enterprise Data Labs is a project of AxonOps Limited. Enterprise Data Labs™ is a trademark of
AxonOps Limited. Apache®, Apache Cassandra® and Cassandra® are either registered trademarks or
trademarks of The Apache Software Foundation in the United States and/or other countries.
Enterprise Data Labs and its projects are not affiliated with or endorsed by The Apache Software
Foundation.</sub>
