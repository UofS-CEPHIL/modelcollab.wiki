## Build

### Database
* No build required, however must ensure that `npm run prepack` has been called in projects that use database (i.e. webui and server).

### Web UI
* Edit the files in `webui/src/main/ts/config/`
  * `firebaseConfig.ts` 
    * Paste the config from your Firebase dashboard
    * Decide whether to use local emulator or cloud database
  * `applicationConfig.ts` 
    * Enter the server address, either localhost or the Google Compute Engine instance.
* Change directory to `webui/`
* `npm install` to install all required npm packages
* `num run prepack` to configure your typescript environment to recognise other projects in the monorepo
* `npm start` to serve the UI on localhost:8000
* `npm run build` to compile an optimized version of the UI for deployment
* `npm test` to run the Jest unit tests

### Server
* Edit the files in `webui/src/main/ts/config/`
  * `firebaseConfig.ts` 
    * Paste the config from your Firebase dashboard 
    * Decide whether to use local emulator or cloud database
  * `applicationConfig.ts`
    * Decide whether to serve over http or https
* Change directory to `server/`
* `npm install` to install all required npm packages
* `num run prepack` to configure your typescript environment to recognise other projects in the monorepo
* `npm run build` to compile the server
* `npm run start` to start the server
* `npm test` to run the Jest unit tests

## Deploy

### Web UI
* Ensure that the application is configured not to use emulators
* Ensure that the Firebase project is configured correctly on your local machine
* Compile a production version of the UI 
* Run `firebase deploy`

### Server
* `ssh` to the production server
* `git pull` the latest version of the server
* Ensure that the TLS certificates are up-to-date
* Ensure that the application is configured to serve HTTPS only and not to use emulators
* Build the server code
* In a tmux window, from the `server/` directory, run `sudo node build/Main.js`

### Database
* Create the Firebase project and find its config information to paste into files
* If using cloud database, no more steps required.
* If using local emulator
  * Follow the instructions [here](https://firebase.google.com/docs/emulator-suite/install_and_configure) to configure the emulators
  * `cd database/ && firebase emulators:start`
