The MCP server for Apache OFBiz is mainly intended as a platform to run custom tools that invoke remote services exposed through API endpoints. In this guide we will describe how to implement tools in TypeScript. The only requirement is to have Node.js installed in your system.  

## Setup of the tools project folder 

Create an empty folder for the project 
```sh
mkdir my_tools
```
Move into the newly created folder 
```sh
cd my_tools
```
and create the folder that will contain the source files
```sh
mkdir src
```
Using a text editor, create the `tsconfig.json` file to configure the TypeScript compilation. The following template is provided as a ready to use sample that you can customize to fit your needs
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "outDir": "./build",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "verbatimModuleSyntax": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```
Moreover, create the `package.json` file for the Typescript project. The following template is provided as a ready to use sample that you can customize to fit your needs.
```json
{
  "name": "my_tools",
  "version": "1.0.0",
  "description": "Custom tools for the MCP server for Apache OFBiz",
  "license": "",
  "type": "module",
  "files": [
    "build"
  ],
  "dependencies": {
    "zod": "^4.3.5"
  },
  "devDependencies": {
    "mcp-server-for-apache-ofbiz": "github:jacopoc/mcp-server-for-apache-ofbiz#main",
    "@types/express": "^5.0.6",
    "typescript": "^5.9.3"
  },
  "scripts": {
    "clean": "rm -r ./build",
    "build": "tsc"
  }
}
```

Note that, according to the sample files above, the TypeScript files in the ```./src``` folder will be transpiled (compiled) into Javascript files and placed in the ```./build``` folder. 

There are no mandatory runtime dependencies. However, we have included ```zod``` because it is commonly used for the definition of tools metadata.

Among the dev dependencies, that are required only because we are implementing the tools in TypeScript and not directly in JavaScript, there is the MCP server package ```mcp-server-for-apache-ofbiz```. You can edit the associated url in order to implement your tools using a specific release of the MCP server, e.g., ```github:jacopoc/mcp-server-for-apache-ofbiz#v1.6.0```.

As usual, dependencies can be installed by running the command
```sh
npm install
```

The sample ```package.json``` file defines two utility scripts, i.e., ```clean``` and ```build```, that, respectively, delete the ```./build```folder and compile the TypeScript files, by running
```sh
npm run clean
npm run build
```


## Implementation of the tools

##  Testing of the tools