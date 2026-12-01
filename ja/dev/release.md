# 新しいバージョンのリリース

新しいバージョンのリリース方法を説明する、執筆途中のドキュメントです。

次を前提とします。

- `$CURRENT_VERSION`は、現在の「旧」バージョンです。例：0.10。
- `$NEW_VERSION`は、今回リリースするバージョンです。例：0.11。
- `$GIT_PATH`は、リポジトリのクローン先です。
- `$BUILD_PATH`は、WordPressのpluginsフォルダー内にある、プラグインのビルド先です。
- `$SVN_PATH`は、WordPress.orgのSVNリポジトリの場所です。

## リリース前

新しいバージョンを公開する前に、必ず1つ以上のリリース候補を公開します。これにより、コミュニティが、新しいTainacanを公開できる状態かどうか、[テストして確認する](/ja/release-testing.md)時間を確保します。

### Gitリポジトリから始める

```
cd $GIT_PATH
git checkout develop
git pull
```

### 新しいリリースブランチの作成

新しい`release/$NEW_VERSION`ブランチを作成します。git flowを使う場合は、次のようにします。

```
git flow release start $NEW_VERSION
```

### バージョン番号の編集

`src/tainacan.php`のバージョン番号を、`$NEW_VERSION`に変更します。コメント欄の後の`TAINACAN_VERSION`定数も変更します。

RCをリリースする場合は、バージョンの後にRCと番号を付けます。

必要に応じて、`Tested Up`のバージョンも上げます。

### 本番モードでのビルド

リリース版は、必ず_本番_モードでビルドすることが重要です。最終的なバンドルのサイズを比較し、_開発_モードより十分に小さくなっているかを確認してください。

```
./build.sh --prod
cd $BUILD_PATH
```

### コミットとpush

このリリースブランチをコミットし、pushします。

```
git commit -am"version $NEW_VERSION"
git push
```

### SVNのtrunkの更新

RCの公開時は、SVNのtrunkを更新するよいタイミングです。最終リリースまでに、コミュニティが翻訳に取り組めます。

`readme.txt`の`Stable tag`は変更せず、$CURRENT_VERSIONを指したままにしてください。

1. SVNのフォルダーに移動します。

```
cd $SVN_PATH
```

2. ローカルのSVNを最新にします。

```
svn cleanup
svn update
```

1. trunkを空にします。

```
rm -rf trunk/*
```

2. 新しいファイルをコピーします。

```
cp -R $BUILD_PATH/* trunk/
```

4. 削除されたすべてのファイルを、`svn rm`で削除します。

```
svn st | grep '^!' | awk '{print $2}' | xargs svn rm
```

> [!NOTE] ここに示す`svn rm`や`svn add`では、「insufficient input parameters」という警告が出る場合があります。ファイルの追加・削除がなく、変更だけの場合に起きるものであれば、問題ありません。

5. 新しいすべてのファイルを、`svn add`で追加します。

```
svn st | grep '^?' | awk '{print $2}' | xargs svn add
```

6. コミットします。

```
svn ci
```

### RCの公開

ビルド済みのプラグインをZIPにまとめ、テストを呼び掛けるブログ記事を公開します。

過去のブログ記事をひな型にし、RCとは何か、どう協力するかという説明をすべて残します。

### テスト

テストガイドを参考に、インポーターやエクスポーターを含む、プラグインのすべての機能をテストします。将来的には、より詳しいテスト手順を作成し、コミュニティの人々でテストを分担できます。

### 修正して新しいRCを公開する、または完了する

不具合が見つかったら修正し、リリースブランチにコミットします。公開できると確信できる安定したバージョンになるまで、上の手順で新しいRCを公開します。

## リリース

プラグインの準備が整い、1つ以上のRCを公開して、コミュニティのテストも済んだら、正式に公開します。

### バージョン番号の確定

Gitリポジトリに戻り、すべてが最新か確認します。

```
cd $GIT_PATH
git checkout release/$NEW_VERSION
git pull
```

`src/readme.txt`と`src/tainacan.php`のバージョン番号を、`$NEW_VERSION`に変更します。

`src/readme.txt`では、次を変更します。

- `Stable tag`を$NEW_VERSIONに変更します。
- 必要に応じて、`Tested up to`を変更します。

`src/tainacan.php`では、次を変更します。

- `Version`
- `TAINACAN_VERSION`定数

コミットし、pushします。

### 完全にビルドし直すためのフォルダーの整理

```
rm last-*
```

### 本番モードでのビルド

リリース版は、必ず_本番_モードでビルドすることが重要です。最終的なバンドルのサイズを比較し、_開発_モードより十分に小さくなっているかを確認してください。

```
./build.sh --prod
```

### SVNリポジトリの準備

trunkを空にします。

```
rm -rf $SVN_PATH/trunk/*
```

### 新しいファイルのコピー

```
cp -R $BUILD_PATH/* $SVN_PATH/trunk/
```

アセットを更新します。

```
cp $GIT_PATH/wp-repo-assets/* $SVN_PATH/assets/
```

### コミット

コミット前に、`svn st`の出力を確認し、不要なファイルやフォルダーがないかを調べます。trunkフォルダーの総サイズも確認し、妥当か判断してください。

1. SVNのフォルダーに移動します。

```
cd $SVN_PATH
```

2. 削除されたすべてのファイルを、`svn rm`で削除します。

```
svn st | grep '^!' | awk '{print $2}' | xargs svn rm
```

> [!NOTE] ここに示す`svn rm`や`svn add`では、「insufficient input parameters」という警告が出る場合があります。ファイルの追加・削除がなく、変更だけの場合に起きるものであれば、問題ありません。

3. 新しいすべてのファイルを、`svn add`で追加します。

```
svn st | grep '^?' | awk '{print $2}' | xargs svn add
```

4. コミットします。

```
svn ci
```

### タグ用フォルダーの作成

```
svn cp https://plugins.svn.wordpress.org/tainacan/trunk https://plugins.svn.wordpress.org/tainacan/tags/$NEW_VERSION
```

### 確認

数分後には、WordPressのディレクトリで、新しいリリースが利用可能になります。

すべてが正常か確認してください。

### Gitでのコミットとタグの作成

リリースのテストと確認が終わったら、Gitでコミットし、タグを作成します。

リリースブランチをmasterとdevelopにマージし、タグを作成します。

git flowを使う場合は、次のようにします。

```
cd $GIT_PATH

git flow release finish $NEW_VERSION
git push
git push --tags
```

## このWikiの更新

このWikiの`/_coverpage.md`と`/pt-br/_coverpage.md`には、[ホームページ](/ja/README.md)に表示するバージョン番号が記載されています。[貢献ガイドライン](/ja/CONTRIBUTING.md)に従い、必ず更新してください。
