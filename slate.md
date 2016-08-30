### Github Pagesへのデプロイの仕方

 1. Slate本家からforkしてくる。
 1. なにかを変更してコミットする。 `git commit -a -m "Update index.md"`
 2. `git push`する。
 3. Run `./deploy.sh`

以上でhttp://yourusername.github.io/slateにアクセスできるようになっているはず。
ドキュメントに変更を加えるときはmasterブランチ上で作業すること。
そして、コミットしてプッシュからの./deploy.shすればドキュメントの編集完了。

