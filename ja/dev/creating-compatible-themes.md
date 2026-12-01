# 対応テーマの作成

Tainacanプラグインは、デジタルリポジトリを管理するためのツールを提供しますが、最終的には、それをオンラインで公開することも、求められる特に重要な機能の1つです。_同じ仕組みを一から作り直す_ことを避けるため、ナビゲーションメニューやホームページなどの処理は、CMSの機能、プラグイン、そしてもちろん**テーマ**からなるWordPressのエコシステムに任せています。

> テーマは、Webサイトの外観を調整するためにWordPressが提供する、標準的な仕組みです。レイアウト、フォント、色を変更できるだけでなく、さまざまな種類のカスタマイズも提供できます。

この点を踏まえ、プラグインの開発は、ほとんどの利用場面に対応するよう計画された「公式テーマ」である[Tainacan Interface](https://wordpress.org/themes/tainacan-interface/)の制作と_歩調を合わせて_進められました。ただし、開発者が自分のテーマを調整し、Tainacanの機能の一部に対応させたい場合は、このセクションで説明する方法を使って、自由に実装できます。

![独自のテーマにおけるアイテム一覧の例](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/creating-compatible-themes.png ':class=alignwide')

どのようなことができるかを知るために、WordPressの有名な[TwentyNineteen](https://wordpress.org/themes/twentynineteen/ ":ignore")テーマの_子テーマ_に、わずか3行を追加した次のファイルを見てください。

```php
/** /tainacan/archive-items.php
 *  Custom implementation of Tainacan collection items list
 */
<?php get_header(); ?>
    <?php tainacan_the_faceted_search(); ?>
<?php get_footer(); ?>
```

この最小限の変更だけで、アイテム一覧は、一般的な_ブログ記事のような一覧_から、本格的な_ファセット検索付きアイテム一覧_に変わります。

![Tainacanのアイテム一覧に対応させたTwenty Nineteenの子テーマ](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/creating-compatible-themes-2.png ':class=alignwide')

この小さな調整を行う子テーマのサンプルを用意しています。こちらからダウンロードできます。

<div style="width: 100%; text-align: center;">
    <a style="margin: 4px; padding: 10px 16px; color: #298596; border: 2px solid #298596; border-radius: 4px;" href="https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/some-theme-child.zip">
        子テーマのサンプル
    </a>
</div>

使用するには、ファイル内の内容を、親テーマに合わせて書き換える必要があります。たとえば、前述のWordPressの_TwentyNineteen_の_子テーマ_を作る場合は、次のようにします。

1. 「Some Theme」をすべて「Twenty Nineteen」に変更します。
2. 「some_theme」をすべて「twenty_nineteen」に変更します。
3. 「some-theme」をすべて「twentynineteen」に変更します。

最後の変更が特に重要です。ここは、親テーマの_スラッグ_に対応している必要があります。

ただし、できることはほかにもたくさんあります。詳細を知りたい場合に備えて、テーマをTainacanに本格的に対応させる方法をまとめます。

- [Tainacanのページ](/ja/tainacan-pages.md)用に、[カスタムテンプレートを作成する](/ja/dev/custom-templates.md)。
- [Vueのアイテム一覧コンポーネントを調整する](/ja/dev/the-vue-items-list-component.md)。
- [独自の追加表示モードを登録する](/ja/dev/extra-view-modes.md)。
