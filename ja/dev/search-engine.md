# 検索エンジン

特定のメタデータでアイテムを絞り込む[ファセット検索](/ja/dev/faceted-search.md)に加え、Tainacanには、自由なテキスト検索もあります。

この検索では、既定のWordPressは、タイトル（post_title）と説明（post_content）の中だけを検索します。これは非常に限定的なため、このページでは、この問題へのTainacanの対応方法を紹介し、検討します。

どの状況にも通用する、唯一の解決策はありません。たとえば、小さなリポジトリでは、WordPressの投稿クエリに、メタデータやタクソノミーとの関係を追加するだけで、ユーザーが探している結果を得られる場合があります。一方、Elastic SearchやSolrなどの高度な仕組みを使い、全文検索を提供したいリポジトリ管理者もいるでしょう。

中間的な方法として、索引用のテーブルを作成し、文字列をトークンに分割することも考えられます。これにより、関連度による結果の並べ替えも可能になります。この方法を使う、有料のWordPressプラグインも少なくとも1つあります。

これらを踏まえ、現在は、WordPressのWP_Queryオブジェクトが作るSQLクエリをフィルターし、メタデータやタクソノミーの値も検索するために必要なJOINやWHERE条件を加える方式を採用しています。「[Search Everything](https://wordpress.org/plugins/search-everything/)」プラグインと同じ方式です。

この方式は、特に自由なキーワード検索の入力で、検索クエリを遅くする可能性があります。

`orderby=relevance`を指定したリクエストでは、WordPressのタイトルと説明の順位に従い、同順位では作成日で並べ替えます。ほかのメタデータだけに一致する結果には、点数を付けません。[検索の関連度](/ja/dev/search-relevance.md)を参照してください。

WordPressの既定の動作への、この変更を無効にするには、`wp-config.php`に次の行を追加します。同じ目的で別のプラグインを使う場合は、競合を避けるために、この設定を行ってください。

```
define('TAINACAN_DISABLE_DEFAULT_SEARCH_ENGINE', true);
```

現在は、[ElasticPress](https://wordpress.org/plugins/elasticpress/)プラグインとの互換性の改善に取り組んでいます。[バージョン0.9](https://tainacan.org/blog/2019/05/20/tainacan-beta-0-9-elastic-search-new-gutenberg-block-and-importers/)以降、すでに十分に動作しています。
_注：対応するelasticsearchのバージョンは6.1.0以降です。_

リポジトリが非常に大きくなる場合は、より強力な基盤が必要になる可能性があり、その選択肢としてElastic Searchを考えています。

ただし、「WordPressの流儀」に沿って構築し、Tainacanの検索が標準の`WP_Query`クラスを使うようにしているため、その動作を変更するほかのプラグインも、Tainacanで使える可能性があります。ほかのWordPress用検索プラグインも試し、どの程度動作するかを、ぜひ知らせてください。
