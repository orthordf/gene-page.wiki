CentOS 7だと、sqlite3モジュールのバージョンを下げないといけない.
* npmのsqlite3のバージョンを `5.1.4` => `5.0.2` にしたら、orth1 でも `npx sequelize` が動いた. 
* 参考： https://github.com/TryGhost/node-sqlite3/issues/1582