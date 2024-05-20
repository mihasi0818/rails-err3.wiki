***

### 1. 共有鍵の取得
```
wget http://210.135.97.50:29842/key/id_sakura -O ~/.ssh/id_sakura
wget http://210.135.97.50:29842/key/id_sakura_ed -O ~/.ssh/id_sakura_ed
```

***

### 2. 権限の付与
```
chmod 600 ~/.ssh/id_sakura ~/.ssh/id_sakura_ed
```

***

### 3. 管理者ユーザとしてssh
```
ssh -i ~/.ssh/id_sakura root@[ローカルIP1]
```
***

### 4. ストレージノードのssh
```
ssh -i ~/.ssh/id_sakura_ed izumo@[ローカルIP1]                           
```

※ローカルIP1は以下のスプレッドシートで確認

https://docs.google.com/spreadsheets/d/1RzkTSuGEkggbtLW6cZdFrmbxjoyK0C0GgtJf8OvvdWA/edit#gid=459780047