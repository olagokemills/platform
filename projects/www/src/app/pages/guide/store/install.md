# Installation

## Installing with `ng add`

You can install the Store to your project with the following `ng add` command <a href="https://angular.dev/cli/add" target="_blank">(details here)</a>:

```sh
ng add @ngrx/store@latest
```

### Optional `ng add` flags

| flag               | description                                                                                                                                                                                                | value type | default value |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------- |
| `--path`           | Path to the application config or module that you wish to add the store setup to.                                                                                                                          | `string`   |
| `--project`        | Name of the project defined in your `angular.json` to help locate the application config or module to update.                                                                                              | `string`   |
| `--module`         | Name of file containing the module that you wish to add the `StoreModule` import to for module-based applications. Can also include the relative path to the file. For example, `src/app/app.module.ts`.   | `string`   | `app`         |
| `--minimal`        | Flag to only provide minimal setup for the root state management. Only registers `provideStore()` in standalone applications or `StoreModule.forRoot()` in module-based applications with an empty object. | `boolean`  | `true`        |
| `--statePath`      | The file path to create the state in.                                                                                                                                                                      | `string`   | `reducers`    |
| `--stateInterface` | The type literal of the defined interface for the state.                                                                                                                                                   | `string`   | `State`       |

This command will automate the following steps:

1. Update `package.json` > `dependencies` with `@ngrx/store`.
2. Run `npm install` to install those dependencies.
3. Add `provideStore()` into the application config for standalone applications.
4. For module-based applications, update your `src/app/app.module.ts` > `imports` array with `StoreModule.forRoot({})`.

```sh
ng add @ngrx/store@latest --no-minimal
```

This command will automate the following steps:

1. Update `package.json` > `dependencies` with `@ngrx/store`.
2. Run `npm install` to install those dependencies.
3. Create a `src/app/reducers` folder, unless the `statePath` flag is provided, in which case this would be created based on the flag.
4. Create a `src/app/reducers/index.ts` file with an empty `State` interface, an empty `reducers` map, and an empty `metaReducers` array. This may be created under a different directory if the `statePath` flag is provided.
5. Add `provideStore(reducers, { metaReducers })` into the application config for standalone applications.
6. For module-based applications, update your `src/app/app.module.ts` > `imports` array with `StoreModule.forRoot(reducers, { metaReducers })`. If you provided flags then the command will attempt to locate and update the module found by the flags.

<ngrx-docs-alert type="help">

An example of installing `@ngrx/store` in module-based applications is available at the [following link](https://v17.ngrx.io/guide/store/install#installing-with-ng-add).

</ngrx-docs-alert>

## Manual Installation

You can also install `@ngrx/store` manually using one of the following commands:

<ngrx-docs-install package-name="@ngrx/store"></ngrx-docs-install>
