# Dependency Resolution with PNP Linker and External Files

This document explains the behavior of dependency resolution when using Yarn's Plug'n'Play (PnP) linker in a scenario where an external file imports a module from a Yarn workspace.

## Scenario

Consider the following setup:
1. A Yarn workspace located at `/code/my-yarn-project` containing a `package.json`.
2. A file located inside the workspace, e.g., `/code/my-yarn-project/index.js`.
3. An external file located outside the workspace, e.g., `/some/file.js`.
4. The workspace file `/code/my-yarn-project/index.js` imports the external file `/some/file.js` via an absolute path.
5. The external file `/some/file.js` attempts to import a module (e.g., `lodash`) that is installed and declared as a dependency in `/code/my-yarn-project/package.json`.

## Is this allowed?

**No**, this is intentionally not allowed by the PnP resolution algorithm.

When the external file `/some/file.js` tries to `require` or `import` a dependency, PnP will fail to resolve it using the workspace dependencies and will fallback to the native Node.js resolution algorithm. If the native resolution doesn't find the dependency in a traditional `node_modules` directory relative to `/some/file.js`, an error will be thrown.

## How the Code Works

The logic for this behavior is implemented in the `makeApi.ts` file within the `@yarnpkg/pnp` package.

Specifically, the `resolveToUnqualified` function handles the core of translating a request into an unqualified path.

1. **Identifying the Issuer:** When a `require` call is intercepted by PnP, it first identifies the `issuer`, which is the path of the file making the `require` call. In our scenario, the issuer is `/some/file.js`.
2. **Finding the Package Locator:** PnP uses the `findPackageLocator` function to determine which package in the workspace (if any) owns the issuer file.
   - See [findPackageLocator](packages/yarnpkg-pnp/sources/loader/makeApi.ts#L454).
3. **External Issuers:** Because `/some/file.js` is located outside the workspace tree (`/code/my-yarn-project`), `findPackageLocator` will return `null` since there is no matching package location in the PnP internal registry for that file.
4. **Fallback to Native Resolution:** The `resolveToUnqualified` function explicitly checks if an `issuerLocator` was found. If it wasn't, it concludes that the file doesn't belong to the Yarn-managed dependency tree and immediately delegates the resolution to the native Node.js algorithm using `callNativeResolution`.
   - See [resolveToUnqualified (Issuer check)](packages/yarnpkg-pnp/sources/loader/makeApi.ts#L636).

```typescript
      const issuerLocator = findPackageLocator(issuer);

      // If the issuer file doesn't seem to be owned by a package managed through pnp, then we resort to using the next
      // resolution algorithm in the chain, usually the native Node resolution one.
      // This means that if a file outside of the Yarn workspace (e.g. /some/file.js) requires a module installed
      // in the workspace, it won't be resolved through PnP. Native node resolution will attempt to find it and
      // will fail if it's not installed in a traditional node_modules directory relative to the external file.
      // PnP intentionally isolates the workspace dependencies.
      if (!issuerLocator) {
        const result = callNativeResolution(request, issuer);
        // ...
      }
```

If `callNativeResolution` cannot find the module (e.g., because there's no `node_modules` in `/some/`), it throws an `ErrorCode.BUILTIN_NODE_RESOLUTION_FAILED` error.

## Why is it designed this way?

PnP is designed to be strict about dependency resolution to guarantee reproducibility and prevent "phantom dependencies" (dependencies that work by accident because they happen to be installed higher up in the file tree or in another package).

Allowing an external file to resolve dependencies from a random workspace that happened to import it would violate these guarantees and create unpredictable behavior. A file should only be able to resolve dependencies that are explicitly declared for the package that owns that file.

## Test Case Demonstration

We have added a specific test case to verify this behavior in [packages/yarnpkg-pnp/tests/testExpectations.json](packages/yarnpkg-pnp/tests/testExpectations.json):

```json
  {
    "it": "shouldn't go through PnP when an external file imports a dependency in a workspace",
    "imported": "test",
    "importer": "/some/external/file.js",
    "expected": "error!"
  }
```

This test simulates the scenario described above. The `importer` is a path outside the mocked project root (`/path/to/project/`). When it tries to import `test`, PnP correctly rejects the resolution and returns an error.
