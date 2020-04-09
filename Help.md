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

---

## 現在のブランチから新しいブランチを切る
Lesson4ではhtmlを書いた後スタイルを作成しますが、その際にブランチを新たに切って作業しましょう。
この際、今までのように

```
$ git checkout -b "lesson4_ozpa_style" origin/master
```
としてしまうと、 **masterブランチからのブランチ作成となってしまう** ため、下記のようにするのが正しいです。


```
// git statusでlesson4のhtmlを書いたブランチ（例： lesson4_ozpa ）にいることを確認後
$ git checkout -b "lesson4_ozpa_style"
```
↑これでok。

あとは適宜スタイルを書いたりコミットしたりして、PRを新たに作成します。

### PR作成時の注意
PR作成時は、このブランチは `lesson4_ozpa` に向けたいので、下記画像のような手順で **ブランチの向き先を変更してください**

1. https://github.com/OZPA/html-css-study にて、 `Compare & pull request` をクリック（いつもと一緒）
2. 下記画像のように、baseを `lesson4_ozpa` に変更
![baseを変更](https://github.com/OZPA/html-css-study/blob/master/assets/image/help_base_change.png?raw=true)
3. `Create pull request` ボタンを押してください。