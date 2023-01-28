When deploying bcrypt along with other libraries to an Azure Function the following error occurs **__ invalid ELF header__**

Its possible that the binaries for the library on the dev machine might be deployed as part of the zip when using vscode. This may not match up to the one required for the Linux/Windows OS of choice for the Azure function. 

You can try one of the following option to fix this issue

1. ##### Deploy the code via the git repository to the Azure Function 
  Setup your .gitignore properly to exclude node_modules & use the deployment center in the Azure Function to hook up to your code repo.

2. ##### Install bcrypt directly
   Remove the bcrypt dependency from your package.json & add commands to install bcrypt directly `npm i bcrypt` after `npm install`

3. ##### Use the [bcryptjs](https://www.npmjs.com/package/bcryptjs) library instead.


The above information has been gathered from https://github.com/kelektiv/node.bcrypt.js/issues/755
