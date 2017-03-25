# Code structure
## Creating components
To create new component, go to **components folder** and type:
`ng g component <component name>`
This is to ensure that:
* component is correctly added to app module
* all required component files are created (ts, spec.ts, html, css) with basic/initial structure
* all above files are under folder named after the name of the component
## Creating services
To create new service, go to **service folder** and type:
`ng g service <service name>`
This is to ensure that:
* all required files are created (ts, spec.ts) with basic/initial structure

**When creating a service, it is necessary to manually import it inside app.module.ts file and also add it to the list of providers.** 
## Creating guards
To create new guard, go to **guards folder** and type:
`ng g guard <guard name>`
This is to ensure that:
* all required files are created (ts, spec.ts) with basic/initial structure

**When creating a guard, it is necessary to manually import it inside app.module.ts file and also add it to the list of providers.** 

## Adding new dependencies
Dependencies shall be entirely handled inside package.json files. There are 2 files that handle dependencies currently:
* <root folder>/package.json (used by the server side)
* <root folder>/angular-src/package.json (used be the client side)

**Don't ever install node packages individually for the project, edit one of the package.json files and run `npm install` from the same folder instead**

**When adding dependencies for the angular-src, remember to manually import it inside app.module.ts file and also add it to the list of providers.**