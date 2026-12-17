# @raurus/server

## 0.1.0

### Minor Changes

- [#8](https://github.com/RayhanHamada/raurus/pull/8) [`9700aaa`](https://github.com/RayhanHamada/raurus/commit/9700aaa1490dda1533de3e60d55665831d36df27) Thanks [@RayhanHamada](https://github.com/RayhanHamada)! - Add the `@raurus/server` fetch-first backend package built on oRPC beta with OpenAPI/Scalar docs and ArkType schema validation: `createRaurusServer` with a configurable path, placeholder CRUD and presigned asset upload routes, `ObjectStorage` seam with `s3mini`/R2/S3 presets, and `ContentRepository` adapters for memory, SQL (D1, Turso, Postgres, generic SQL), and Mongo. Includes Scalar/OpenAPI endpoints (`{path}/docs`, `{path}/spec.json`) and structured error responses with validation issues. Local development ships Node-only `@raurus/server/storage/local` (`createLocalStorage` filesystem `UploadHandlingStorage` with signed upload PUTs handled by `server.fetch`) and `@raurus/server/database/local` (`createLocalRepository` over `node:sqlite`) subpath adapters.
