### 1. install mongodb in Mac
1. brew tap mongodb/brew
2. brew install mongodb-community
3. brew services start mongodb-community
Check [mongodb](https://github.com/mongodb/homebrew-brew) for more info.
4. mongo --version 
`MongoDB shell version v4.2.6`
`git version: 20364840b8f1af16917e4c23c1b5f5efd8b352f8`
`allocator: system`
`modules: none`
`build environment:`
    `distarch: x86_64`
    `target_arch: x86_64`

5. mongo
6. show dbs
7.use signatures // create a new collection/DB
8. db.createCollection("guest_signatures") // create a collection DB table

### 2. Create nodejs app

1. run "npm init"

