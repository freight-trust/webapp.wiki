
### Requirements:
Nodejs 12 LTS
Yarn
Gatsby


- Install Nodejs
` curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash - `

### Creating Releases
<br>
`rm -rf .cache && rm -rf public/` <br>
`rm yar.lock && rm package-lock.json` <br>
`rm -rf node_modules`  <br>
`yarn`  <br>
`npm i --package-lock-only`  <br>


### Adding Packages 

#### Linting 

All Linting packages **must** be enforced to a specific version, as different versioning may introduce issues e.g.  <br>
`"prettier": "2.1.0" ` <br>
*not*  <br>
`"prettier": "^2.1.0"`  <br>

#### CI/CD
Must pass **ALL** tests on both CircleCI and Travis , along with Netlify deployment



