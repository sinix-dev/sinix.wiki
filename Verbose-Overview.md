There are a few components which add up to make Sinix as a final product.
A list of all the active projects on the [orgs profile](https://github.com/sinix-dev).

### Introduction

This project includes the source of [Sinix Desktop](https://github.com/sinix-dev/sinix) application. It comes with a store
to browse through the available games and install it in a click. It also works as a
webview wrapper for HTML5 games. [Sinix Desktop](https://github.com/sinix-dev/sinix) is powered
by [Tauri](https://github.com/tauri-apps/tauri) and hence cross-platform by design.

### Source Tree
The source code is mainly divided into two parts.
- Frontend ([Nuxt.js](https://github.com/nuxt/nuxt.js))
- Backend ([Tauri](https://github.com/tauri-apps/tauri/)/[Rust](https://github.com/rust-lang/rust))

`src-tauri/` is the root directory for the backend. It just contains the minimal code to
get started using [Tauri]. Mostly, there won't be anything to mess around with.

For frontend, [Tauri](https://tauri.studio/en/docs/api/js)
exposes some API functions which can be used to do things that normally aren't in the league of Frontend.
This API also includes `emit` and `listen` function which can be used as a communication medium between
Frontend and Backend.


```js
browse(){
  open().then((file) => { // Opens file browser
    emit("sinix-install", file)
    console.log(file)
  }).catch((err) => {
    console.log(err)
  })
}
```
[Source](https://github.com/sinix-dev/sinix/blob/90423894a9e776e9ea2fdb7f13967920a80403c5/components/Sidebar.vue#L28)

In here, Frontends signals to Backend every time user selects a file from his/her local computer
to install. It sends `file` - the path to that file - to the backend to install it successfully.