### Step 1 - Create a new `Personal access tokens` at https://github.com/settings/tokens

   * check scope `repo`, `write:packages`, `read:packages` 

### Step 2 - login to npm

	$ npm login --registry=https://npm.pkg.github.com
	> Username: USERNAME
	> Password: <Use the `Personal access tokens` you just created>
	> Email: PUBLIC-EMAIL-ADDRESS

### Step 3 - Change the `name` property of `package.json` to "@&lt;owner>/&lt;package name>"

 + And set the `publishConfig` property as follows

   ```json
   "publishConfig": {
     "registry": "https://npm.pkg.github.com/"
   }
   ```

### Step 4 - Create `.npmrc` in the same directory as `package.json` with the following contents

   ```sh
   registry=https://npm.pkg.github.com/<owner>
   ```

### Step 5 - Run `npm publish` at package repo