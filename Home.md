* Security alert
* HomoloGene 折りたためる?
* app.js を修正すれば、gene/ でアクセスするようにもできる.
* いらないデータファイルを削除する
* .gitignoreへの追加、修正
* public/の下は、js/ と css/ に
* hit数の上のスペースはいらない?
* 71ページ目の9142

データのセットアップ
```
$ cd gene_data/
$ ln -s path/to/blast.scores blast.scores
$ ln -s path/to/gene_info gene_info
```

CentOS 7だと、sqlite3モジュールのバージョンを下げないといけなかった.
* npmのsqlite3のバージョンを `5.1.4` => `5.0.2` にしたら、orth1 でも `npx sequelize` が動いた. 
* 参考： https://github.com/TryGhost/node-sqlite3/issues/1582