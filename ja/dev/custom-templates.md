# カスタムテンプレート

独自のテーマを有効にしてTainacanプラグインを使うと、WordPressがほかのカスタム**post_type**を表示するのと同じように、アイテム、コレクション、タクソノミーのタームに属するアイテムなど、すべての[Tainacanのページ](/ja/tainacan-pages.md)にアクセスできます。たとえば、アイテム一覧では、ブログ記事と同じ外観で_サムネイル_、_タイトル_、_説明_が表示されますが、[Tainacan Interface](https://wordpress.org/themes/tainacan-interface)などのテーマが提供する_コレクションのバナー_、_フィルター一覧_、_高度な検索_は備わっていません。

[TwentyTwenty](https://wordpress.org/themes/twentytwenty/)の、まだ調整していない[子テーマ](https://developer.wordpress.org/themes/advanced-topics/child-themes/)での、アイテム一覧の例です。

![TwentyTwentyテーマにおけるアイテム一覧、個別アイテム、タームに属するアイテム一覧のページ](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/custom-templates-1.gif)

ブログのように見えますね。個別アイテムのページも確認できます。一般的な投稿とよく似ており、_サムネイル_、_ドキュメント_、_メタデータ_の順に表示されます。

## テンプレート用ファイルの作成

これを変更する_WordPressの標準的な方法_は、**カスタムテンプレート**を作成することです。簡単に言うと、Tainacanプラグインが既定で登録する次のファイルに相当する、`.php`ファイルを用意します。

- `/tainacan/archive-items.php` - コレクションのアイテム一覧を表示します。
- `/tainacan/archive-repository.php` - リポジトリのアイテム一覧、つまりすべてのコレクションの全アイテムを表示します。
- `/tainacan/archive-taxonomy.php` - タクソノミーのタームに属するアイテム一覧を表示します。
- `/tainacan/single-items.php` - 個別アイテムのページです。
- `/tainacan/archive-tainacan-collection.php` - すべてのコレクションを一覧表示します。WordPressがすでに使っている別のテンプレートである`archive-collections.php`と混同しないでください。

あとは、これらのファイルを作成し、好みの内容を記述すればよいのですが、Tainacanに関連するコンテンツを取得して描画するには、どうすればよいでしょうか。

### テーマのヘルパー関数

テンプレートの作成を支援する専用の関数が、プラグインを有効にするとテーマ内で使えるようになります。すべての定義は、[Tainacanのテンプレートタグ](/ja/dev/template-tags.md)のページで確認できます。以下に概要を示します。

独自の`single-items.php`を作成する場合は、次の関数が役立ちます。

- `tainacan_get_item()` - 指定したIDに対応するItemオブジェクトを返します。
- `tainacan_get_the_document()`または`tainacan_the_document()` - 「アイテムのドキュメント」のHTML版を取得します。画像、埋め込まれたPDF、動画へのリンク、ツイートなどを扱えます。
- `tainacan_has_document()` - ループ内の現在のアイテムに、ドキュメントが設定されているかを確認します。
- `tainacan_get_the_metadata_sections`または`tainacan_the_metadata_sections` - メタデータセクションと、その中のメタデータのHTML一覧を取得します。外観の調整には、複数のパラメーターを渡せます。
- `tainacan_get_the_metadata()`または`tainacan_the_metadata()` - アイテムのメタデータのHTML一覧を取得します。一覧の作り方を調整する引数を渡せます。パラメーターは、一覧を描画するWordPressの一部の関数と似ています。
- `tainacan_get_the_attachments()` - 現在のアイテムの添付ファイルのHTML一覧を返します。
- `tainacan_get_attachment_html_url()` - 指定したIDの添付ファイルを、HTMLで描画したものを返します。
- `tainacan_the_item_edit_link()` - ユーザーに権限がある場合、アイテムを編集するためのHTMLリンクを描画します。
- `tainacan_the_item_gallery()` - 「アイテムのメディアギャラリー」を描画します。これは、ドキュメントと添付ファイルの表示に使える、カルーセルとズームを備えたコンポーネントです。
- `tainacan_the_related_items()` - 関係型のメタデータを通じて、現在のアイテムと何らかの関係を持つアイテムの一覧を描画します。

アイテムのアーカイブ一覧を作成する場合は、次の関数が特に重要です。

- `tainacan_the_faceted_search()` - フィルターメニュー、検索コントロール、表示モードを備えたアイテム一覧を担当する、クライアント側のVue.jsインスタンスに必要なIDとパラメーターを持つHTMLのdivを描画します。コレクション、ターム、リポジトリのアイテム一覧に使えます。詳しくは、[Vueのアイテム一覧コンポーネント](/ja/dev/the-vue-items-list-component.md)を参照してください。
- `tainacan_register_view_mode()` - 表示モードを登録します。[独自の追加表示モード](/ja/dev/extra-view-modes.md)を実装するテーマやプラグインで使います。
- `tainacan_current_view_displays()` - 特定のメタデータやプロパティを、この表示モードで表示するかどうかを確認します。

独自のアイテムやコレクションのアーカイブを作成する場合は、次の関数が役立ちます。

- `tainacan_get_collection_id()` - アイテムのアーカイブや個別アイテムのページ内で、現在のコレクションのIDを返します。
- `tainacan_get_collection()` - アイテムのアーカイブや個別アイテムのページ内で、現在のコレクションのオブジェクトを返します。
- `tainacan_get_the_collection_name()`または`tainacan_the_collection_name()` - アイテムのアーカイブや個別アイテムのページ内で、現在のコレクションの名前を返します。
- `tainacan_get_the_collection_description()`または`tainacan_the_collection_description()` - アイテムのアーカイブや個別アイテムのページ内で、現在のコレクションの説明を返します。
- `tainacan_the_items_carousel` - [アイテムカルーセルブロック](/ja/blocks-items.md#アイテムカルーセル)を描画するテンプレートタグです。

独自のタームに属するアイテムのアーカイブを作成する場合は、次の関数が役立ちます。

- `tainacan_get_term()` - タームに属するアイテムのアーカイブ内で、現在のタームのオブジェクトを返します。
- `tainacan_get_the_term_name()`または`tainacan_the_term_name()` - タームに属するアイテムのアーカイブ内で、現在のタームの名前を返します。
- `tainacan_get_the_term_description()`または`tainacan_the_term_description()` - タームに属するアイテムのアーカイブ内で、現在のタームの説明を返します。

ほかにも、次のような関数があります。

- `tainacan_get_the_mime_type_icon()` - ファイルの種類に応じたMIMEタイプのアイコンを取得します。これにより、添付ファイルやブロックのカルーセルで使われるサムネイルが生成されます。
- `tainacan_get_initials()` - 一部のテーマのサムネイルで使われる、表示用の関数です。名前を頭文字の文字列に変換して出力します。たとえば、「Classic Paintings」は「CP」として返されます。

もちろん、これらは_ヘルパー関数_です。これらによる描画方法では十分でない場合は、独自の関数を作成できます。Tainacanのコンテンツの取得方法をより詳しく知るには、[ソースコード](https://github.com/tainacan/tainacan/blob/develop/src/classes/)を確認してください。[アクションとフィルター](/ja/dev/filters.md)を使って、これらの関数のいくつかにフックすることもできます。次のセクションには、`archive-items.php`の実装の[例](/ja/dev/the-vue-items-list-component.md)もあります。

## より具体的なテンプレート

[上で](#テンプレート用ファイルの作成)、プラグインが生成する基本的な4種類の[Tainacanのページ](/ja/tainacan-pages.md)用のテンプレートを紹介しました。ただし、標準の[WordPressのテンプレートファイル階層](https://developer.wordpress.org/themes/basics/template-hierarchy/)を使って、さらに具体的なテンプレートを作成することもできます。

例：

- IDが4のコレクションに属する個別アイテムのページ用テンプレート：`single-tnc_col_4_item.php`
- 特定の1つのアイテム用テンプレート：`single-tnc_col_4_item-item-name.php`
- IDが4のコレクションに属するアイテム一覧用テンプレート：`archive-tnc_col_4_item.php`
- 特定のタクソノミー用テンプレート：`taxonomy-tnc_tax_123.php`
- 特定のタクソノミーの、特定のターム用テンプレート：`taxonomy-tnc_tax_123-term-name.php`
