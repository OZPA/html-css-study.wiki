## SSH Keyを作成してgithubに登録
```
（ターミナルを起動）
$ cd ~/.ssh     // .sshに移動
$ ssh-keygen -t rsa     // 鍵を生成。何か聞かれたら3回エンターを押せば、id_rsaとid_rsa.pubの2つの鍵が生成される。
$ pbcopy < ~/.ssh/id_rsa.pub     // 鍵をコピー
```
その後、 https://github.com/settings/keys にて  
Add SSH key をクリックし、タイトルを適当につけて、Key の部分にコピーした鍵をペーストして Add Keyボタンをクリックすれば完了。

参考：https://qiita.com/shizuma/items/2b2f873a0034839e47ce