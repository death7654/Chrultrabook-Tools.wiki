## To contribute...
### You will need
* a computer
* a chromebook (optional but suggested)
* Knowledge about angular and front-end development, or tauri and rust development
* Basic Computer Knowledge about Windows, Linux, and macOS

### Your computer will need
* NPM
* [Tauri Prerequesites](https://v2.tauri.app/start/prerequisites/)
* Rust

### To start the dev environment
```
git clone https://github.com/death7654/Chrultrabook-Tools.git
cd Chrultrabook-Tools
npm install
npm run tauri dev
```
* Note: there are some setup commands present in github actions espically for linux releases. It is not included in the main repo so a developer does not need to update two files

## Guidelines
* Make sure **ALL** changes are needed or helpful
* If a feature is not avaliable in Windows, Linux, or macOS make sure the user can understand it is not avaliable
* If they do not work in a particular OS, disable it but do not hide it (eg options requiring cbmem in the diagnostics Window for macOS users)
* Please follow the Version Numbering scheme below before you create a pull request

## Version Numbering
Referance: A.B.C

* If you change the backend or if the backend has a major change (eg Tauri 1.0 to Tauri 2.0 or Electron to Tauri) increase the number in the A spot
* If you add a feature, or remove a faulty/buggy feature increase the number in the B spot
* If you add a minor visual or feature fix increase the number in the C spot
