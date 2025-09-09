# 障害

```
2025-01-21 16:12:25 mysql-db   | 2025-01-21T07:12:25.973471Z 0 [ERROR] [MY-012639] [InnoDB] Write to file ./#innodb_redo/#ib_redo11_tmp failed at offset 0, 1048576 bytes should have been written, only 0 were written. Operating system error number 28. Check that your OS and file system support files of this size. Check also that the disk is not full or a disk quota exceeded.
2025-01-21 16:12:25 mysql-db   | 2025-01-21T07:12:25.973478Z 0 [ERROR] [MY-012640] [InnoDB] Error number 28 means 'No space left on device'
2025-01-21 16:12:25 mysql-db   | 2025-01-21T07:12:25.973484Z 0 [ERROR] [MY-012888] [InnoDB] Cannot resize redo log file ./#innodb_redo/#ib_redo11_tmp to 3 MB (Failed to set size)
```

上記のように、`No space left on device`が出て、サーバーが起動しない

# 対応手順

## 1. ディスクの状態を確認

```
% docker system df
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          88        20        37.77GB   30.95GB (81%)
Containers      26        0         2.712MB   2.712MB (100%)
Local Volumes   4         3         1.01GB    196.9MB (19%)
Build Cache     518       0         14.08GB   14.08GB
```

### イメージ (Images)

合計: 88個
使用中: 20個
合計サイズ: 37.77GB
再利用可能: 30.95GB (81%)
→  **不要なイメージが多くのディスク容量を占めています。** 

### コンテナ (Containers)

合計: 26個
使用中: 0個
合計サイズ: 2.712MB
再利用可能: 100%
→ 使用されていないコンテナが存在していますが、サイズは非常に小さいため優先度は低いです。

### ローカルボリューム (Local Volumes)

合計: 4個
使用中: 3個
合計サイズ: 1.01GB
再利用可能: 196.9MB
→ **ボリュームの占有は小さいですが、問題解決には役立つ可能性があります。**

### ビルドキャッシュ (Build Cache)

合計: 518個
合計サイズ: 14.08GB
再利用可能: 14.08GB (100%)
→  **ビルドキャッシュが大きな容量を占めています。** 

## 2. 使用されていないイメージを削除

使用されていないイメージとは、現在どのコンテナにも関連付けられていないDockerイメージのことです。
これらはコンテナを起動するために一度はダウンロードまたはビルドされたものの、現在は使われていない状態です。

```
docker image ls -f dangling=true    # 使用されていないイメージのみをリストアップ
docker image prune -a    # すべての「使用されていないイメージ」を削除
```

## 3. 未使用のボリュームを削除

使用中でないボリュームとは、現在どのDockerコンテナにも関連付けられておらず、アクティブなコンテナで使用されていないボリュームのことです。
これらのボリュームは一度作成され、データが保存されている場合もありますが、現在はどのコンテナからも参照されていない状態です。

```
docker volume ls -f dangling=true    # 使用中でないボリュームを確認(`dangling=true` を指定すると、現在どのコンテナにも関連付けられていないボリュームが表示されます。)
docker volume rm <volume_name>    # 単一のボリュームを削除 ボリューム名を指定して削除します。
```

### 注意事項

* 削除対象の確認
    * ボリュームに重要なデータが保存されている場合、削除するとそのデータも失われます。削除前にデータが不要であることを確認してください。
* ボリュームが削除されない場合
    * ボリュームが使用中のコンテナに関連付けられていると、削除できません。その場合は、関連付けられたコンテナを停止または削除してください。

## 4. ビルドキャッシュを削除

```
docker builder prune 
```

## 5. 使用していないコンテナの削除

使用していないコンテナとは、現在実行中でなく、停止状態にあるDockerコンテナのことです。
このようなコンテナはすでに役割を終えて停止しているため、リソースを消費しませんが、ディスクスペースを占有しています。

```
docker ps -a    # すべてのコンテナ（停止中を含む）を確認
docker rm <container_id_or_name>    # コンテナIDまたは名前を指定して削除します。
```

# 備考

コンテナ削除は、 **本当に使わなくなったもののみ削除する** 
※ほぼ使わない