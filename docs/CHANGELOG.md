# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2026-12-14

### Breaking

- The extension methods (`AddPersistence()`) moved from the `Microsoft.AspNetCore.Hosting` namespace to
  `Cirreum.Runtime`. The package does not use ASP.NET Core, and `Cirreum.Runtime` is the namespace an
  application already imports for `DomainApplication`. See `MIGRATION-v2.md`.

### Updated

- Updated NuGet packages (.NET 10.0.16 security servicing wave).

## [1.0.39] - 2026-11-29

### Updated

- Updated NuGet packages (.NET 10.0.15 servicing wave).

## [1.0.38] - 2026-10-26

### Updated

- Re-pinned against the host-invocation wave: **`Cirreum.Persistence.*`**, **`Cirreum.RemoteConnections.*`**, **`Cirreum.Graph.Provider`**, **`Cirreum.Runtime.Wasm`** 4.0.3 — where referenced (all carry `Cirreum.Domain` 5.1.1 / `Cirreum.Contracts` 6.2.0).

## [1.0.37] - 2026-10-25

### Updated

- Updated NuGet packages.

## [1.0.36] - 2026-08-29

### Updated

- Updated NuGet packages.

## [1.0.35] - 2026-08-26

### Updated

- Updated NuGet packages.

## [1.0.34] - 2026-08-25

### Updated

- Updated NuGet packages.

## [1.0.33] - 2026-08-20

### Updated

- Updated NuGet packages.

## [1.0.32] - 2026-08-04

### Updated

- Updated NuGet packages (Cirreum spine 4.2.0 wave repins).

## [1.0.31] - 2026-07-31

### Updated

- Updated NuGet packages (Cirreum spine 4.0.1 wave: records-only grant semantics via `Cirreum.Domain` 4.0.1 / `Cirreum.Contracts` 4.0.1; Infrastructure and Runtime repins).

## [1.0.30] - 2026-07-30

### Updated

- Updated NuGet packages — picks up the `Cirreum.Domain` 3.0.0 authorization-enforcement wave
  (fail-open operation-authorization fix + `IPolicyAuthorizer` rename) through the re-pinned
  lower-layer packages; see Cirreum.Domain `MIGRATION-v3.md`.

## [1.0.29] - 2026-07-29

### Updated

- Updated NuGet packages.

## [1.0.28] - 2026-07-27

### Updated

- Updated NuGet packages.

## [1.0.27] - 2026-07-24

### Updated

- Updated NuGet packages.

## [1.0.26] - 2026-07-20

### Updated

- Updated NuGet packages.

## [1.0.25] - 2026-07-19

### Updated

- Updated NuGet packages.

## [1.0.24] - 2026-07-09

### Updated

- Updated NuGet packages.

## [1.0.23] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.22] - 2026-05-10

### Updated

- Updated NuGet packages.

## [1.0.21] - 2026-05-10

### Updated

- Updated NuGet packages.

## [1.0.20] - 2026-05-01

### Updated
- Updated NuGet packages.

