* Modelcollab is stored as a monorepo. The structure is based on a typical Java application structure. 
* Each module is stored as its own typescript project in its own directory under the top `modelcollab` directory, with its own package.json if necessary. 
* Compiled files are placed in the `module/build/` directory under each project
* Main source files are in `module/src/main`
* Test files are in `module/src/ts`

## tsconfig

Typescript requires some figuring to work in a monorepo configuration. This is all already done in the existing tsconfig files. There is one in the top-level directory that describes the common TS options for all modules. Each module must also create its own tsconfig.json for project-specific settings.

The tsconfig files were based heavily on the ones found in this project: https://github.com/rhyek/typescript-monorepo-example

### Adding a new module

1. Create a new directory for the module under the top-level `modelcollab` directory.
2. Create directories src/main/ts and src/test/ts for main and test source code.
3. Create a tsconfig file matching the one from `server`. 
4. Add any modules from which you will be importing code to the "modules" and "paths" fields.
5. If you added any modules in 4, ensure to copy the `prepack` task from another package.json to be run before using the imported code.
