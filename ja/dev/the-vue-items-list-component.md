# Vueのアイテム一覧コンポーネント

特定のページに、フィルター、高度な検索、表示モードを含む_すべての機能を備えた_アイテム一覧を表示したいテーマ開発者は、[ヘルパー関数](/ja/dev/custom-templates.md#テーマのヘルパー関数)`tainacan_the_faceted_search()`を使えます。たとえば、[TwentyTwenty](https://wordpress.org/themes/twentytwenty/ ':ignore')の子テーマで使い、アイテム一覧がどのように描画されるかを見てみましょう。

```php
/**
 * /tainacan/archive-items.php
 *
 * Custom implementation of Tainacan collection items list
 */
<?php get_header(); ?>
    // ... Load custom header, if desired, probably displaying a collection banner
    <?php tainacan_the_faceted_search(); ?>
    // .. Load custom footer, if desired
<?php get_footer(); ?>
```

これだけで、コレクションのアイテムページを開くと、次のように表示されます。

![アイテム一覧ページに追加したテンプレート](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/the-vue-items-list-component-1.png)

[テンプレートタグのソースコードの関数の末尾](https://github.com/tainacan/tainacan/blob/develop/src/classes/theme-helper/template-tags.php#L280 ':ignore')が返す、単純な`<main id='tainacan-items-page' $props ></main>`より、はるかに多くのことをしているように見えますね。

> これは、**アイテム一覧が、[Vue.js](https://vuejs.org/ ':ignore')とJavaScriptのコードで生成される、クライアント側のインターフェース**だからです。プラグインが_管理画面_で同じ一覧を描画するために使うコードの大部分を活用し、充実したファセット検索のインターフェースを提供します。コンポーネントの更新が必要になるたびにAPIへのREST呼び出しを行うため、[Tainacan JSON API](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/tainacan/tainacan/refs/heads/develop/docs/openapi.json ':ignore')を利用して実現できることを示す、よい例でもあります。

ただし、お気付きのように、_すべてが完璧というわけではありません_。親テーマのフォントの扱い方によっては、CSSの調整が必要になることがあります。その対処は、[別のページ](/ja/dev/customizing-the-items-list.md)で説明しています。ここでは、このコンポーネントの動作を詳しく見ていきます。

### Vueコンポーネントの処理

テーマ開発者は、このインターフェースを使うためにVueを学ぶ必要はありません。ただし、特にCSSなどをカスタマイズしたい場合は、動作の仕組みを理解することが重要です。次の図が、その助けになるでしょう。

![ファセット検索のVueコンポーネントの構成](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/the-vue-items-list-component-2.png)

ThemeSearch（原文のリンク先未設定）というVueコンポーネントは、図にあるすべてのコンポーネントを含むコンテナーです。「props」として、`tainacan_the_faceted_search()`が生成する`main`タグに渡された情報を受け取ります。これらのpropsは、ほかの部分を描画するために欠かせません。

* コレクションのアイテム一覧では、`collection-id`を使います。
* タームのアイテム一覧では、`term-id`と`taxonomy`を使います。
* `default-view-mode`と`enabled-view-modes`配列は、コレクションの設定に従って、利用可能な表示モードをアイテム一覧に伝えます。

これらの変数が分かると、コンポーネントが構築されます。そして、URLのルートとクエリを管理するEventBusが、多数のパラメーターを生成し、ページのURLに渡します。この最初の段階では、さまざまなソースから多くの情報を読み込む必要があります。図では、それらを「Store Modules」として示しています。例を挙げます。

* コレクションの**フィルター**をAPIにリクエストし、結果をFilters Moduleに保存します。FiltersItemsList（原文のリンク先未設定）コンポーネントが、これを参照します。
* コレクションの**メタデータ**をAPIにリクエストし、結果をMetadata Moduleに保存します。親のThemeSearchコンポーネントが、これを参照します。この情報をpropsと併せて使い、「表示するメタデータのドロップダウン」や「表示モード」などの要素を構築します。また、取得すべきアイテムのメタデータをEventBusに伝えます。
* **アイテム**自体をAPIから取得し、**ItemsList**コンポーネントにpropsとして渡します。これは、プラグインのVueコンポーネント、または[追加表示モード](/ja/dev/extra-view-modes.md)として登録したHTMLテンプレートの、いずれかです。
* プラグインで使えるグローバル変数`tainacan_plugin`を通じて、ほかの情報をコンポーネントに渡すこともできます。主に、ログインしているユーザーの設定に関する情報を保存しています。たとえば、「1ページあたりのアイテム数」を12ではなく96に設定している場合などです。

EventBusは、これらすべてをURLと同期させます。これにより、ユーザーがリンクをコピーして別のブラウザーに貼り付けた場合でも、正しく読み込めるようにします。アイテム一覧が再読み込みされたときや、フィルターが適用されたときのファセットの更新などには、コンポーネント間の通信が必要です。
