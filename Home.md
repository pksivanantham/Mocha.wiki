Welcome to the Mocha wiki!


1.Install the node

2.Install the npm packages
* mocha
* Chai(for assert,expect,should based assertations)
* Typescript(If typescript needed)
    * ts-node (typescript support for node)
    * @types/mocha(Typescript definitions for mocha)
    * @types/chai(Typescript definitions for mocha)

3.Add package.json 
  `{
  "name": "mochademo",
  "version": "0.0.1",
  "private": true,
  "dependencies": {
    "chai": "^4.1.2",
    "mocha": "^3.5.3" ,
    "typescript":"^2.5.2",
    "ts-node":"^3.3.0",
    "@types/mocha" :"^2.2.43",
    "@types/chai":"^4.0.4"
  },
  "scripts": {
    "test": "mocha -r ts-node/register testsForTS.ts"   

  }
}`



