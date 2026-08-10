The server's configurations use a macro to build the server configurations. See [config_schema.rs](https://github.com/Jamster3000/Quorum/edit/main/server/quorum-core/src/utility/config_schema.rs) for the actual configuration defaults.

These defaults are only used for the creation of `secrets.enc`, which are then copied into that encrypted file. After which, the admin/owner of the running instance of the Quorum server will be able to change those in server configs through the server commands.

> Note: For development, changing these config files only takes affect when a new `secrets.enc` file is being created on server start. 

## Adding a new config
Inside of [config_schema.rs](https://github.com/Jamster3000/Quorum/edit/main/server/quorum-core/src/utility/config_schema.rs), ther eis 