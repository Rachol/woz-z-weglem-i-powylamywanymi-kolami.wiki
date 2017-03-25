# Code structure
## Creating components
To create new component, go to components folder and type:
`ng g component <component name>`
This is to ensure that:
* component is correctly added to app module
* all required component files are created (ts, spec.ts, html, css) with basic/initial structure
* all above files are under folder named after the name of the component
## Creating services
To create new service, go to service folder and type:
`ng g service <service name>`
This is to ensure that:
* all required files are created (ts, spec.ts) with basic/initial structure

**When creating a service, it is necessary to manually import it inside app.module.ts file and also add it to the list of providers.** 