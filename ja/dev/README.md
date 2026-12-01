# 開発者向けTainacan

ご存じのとおり、**Tainacanは[WordPress](https://wordpress.org)のプラグイン**であり、この広く知られたプラットフォームを基盤として構築されています。_WordPress_に慣れていれば、Tainacanの構成、データベースとのやり取り、独自の機能を構築する方法も理解しやすいでしょう。

> ## 開発リソース
>
> <div class="two-columns-list">
>
> - [ローカル環境の構築](/ja/dev/setup-local.md) - Tainacan本体に貢献する場合は、ここから始めてください。このガイドでは[Dockerリポジトリ](https://github.com/tainacan/tainacan-docker ":ignore")を使用します。**テーマやプラグインを開発する場合は必要ありません**。
> - [基本概念](/ja/dev/key-concepts.md) - Tainacanの各概念がどのように保存され、どのリポジトリが扱うかを説明します。
> - [Tainacanの内部API](/ja/dev/internal-api.md) - Tainacanの主要なクラスとその使い方のリファレンスです。詳しくは、ソースコードから抽出した[コードリファレンス（英語）](/dev/phpdoc/Home.md)を参照してください。
> - [Tainacanのフック](/ja/dev/hooks.md) - バックエンドとフロントエンドの両方で、アクションとフィルターを使い、プラグイン本体を変更せずにコードのさまざまな部分を拡張・変更します。
> - [Tainacan API（英語）](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/tainacan/tainacan/refs/heads/develop/docs/openapi.json ":ignore") - Tainacanのデータベースからコンテンツを取得できるREST JSON APIです。
> - [ロールと権限](/ja/dev/roles-capabilities.md) - Tainacanにおけるデータのプライバシーとアクセスレベルの基本情報です。
>
> </div>
>
> ### プラグイン開発の詳細
>
> <div class="three-columns-list">
>
> - [エクスポートと公開](/ja/dev/exporting-and-exposing.md)
> - [CSVインポーター](/ja/dev/csv-importer.md)
> - [語彙インポーター](/ja/dev/vocabulary-importer.md)
> - [マッピング規格](/ja/dev/mapping-standards.md)
> - [エンティティ](/ja/dev/internal-api.md#エンティティ)
> - [Vueのアイテム一覧コンポーネント](/ja/dev/the-vue-items-list-component.md)
>
> </div>

> [!NOTE]
> ## プラグインによる拡張
>
> Tainacanと連携するプラグインを作る場合は、[プラグイン開発ガイドライン](/ja/dev/plugin-development-guidelines.md)から始めてください。プラグインとして実装する場合と本体に貢献する場合の選び方や、設定・エンティティ・UIに使用するTainacanのAPIを説明しています。
>
> <div class="two-columns-list">
>
> - [管理画面のフォームフックの使用](/ja/dev/admin-form-hooks.md) - コレクションやアイテムなど、エンティティのフォームに追加のオプションを挿入します。
> - [設定ページへのオプションの追加](/ja/dev/creating-options-in-the-settings-page.md) - Tainacanの設定ページ内でオプションを登録・表示するためのガイドです。
> - [Tainacanの管理ページの作成](/ja/dev/creating-tainacan-admin-pages.md) - Tainacanの管理画面内に独自のページを作成するためのガイドです。
> - [新しいメタデータタイプの作成](/ja/dev/creating-metadata-type.md) - 独自のメタデータタイプを作成するためのガイドです。
> - [新しいフィルタータイプの作成（原文未執筆）](/ja/dev/creating-filters-type.md) - 独自のフィルタータイプを作成するためのガイドです。
> - [エクスポーター](/ja/dev/exporter-flow.md)、[インポーター](/ja/dev/importer-flow.md)、[エクスポーザー](/ja/dev/exposers.md)の作成方法
> - [新しいVueコンポーネントの登録](/ja/dev/registering-custom-vue-components.md) - メタデータタイプ、フィルタータイプ、追加の表示モードなど、プラグインで使用できる新しいVueコンポーネントを登録します。
> - [Tainacanの管理画面UIの調整](/ja/dev/admin-ui-options.md) - フィルターを使って変数を設定し、Tainacanの管理画面をカスタマイズします。
> - [Reactの選択コンポーネントの使用](/ja/dev/react-selection-modules.md) - Reactの選択コンポーネントをプラグインで使い、高度なアイテム選択の流れを提供します。
> - [アイテム編集フォームの再読み込み](/ja/dev/reloading-the-item-editing-form.md) - プラグインがAPI経由で更新したアイテムのメタデータフィールドを、画面上で再読み込みします。
>
> </div>

> [!IMPORTANT]
> ### テーマの開発・拡張
>
> <div class="two-columns-list">
>
> - [対応テーマの作成](/ja/dev/creating-compatible-themes.md) - Tainacanの機能に完全対応したテーマを作成するための入門です。
> - [Tainacanのカスタムテンプレート](/ja/dev/custom-templates.md) - TainacanがWordPressのテンプレート階層に追加するテンプレートをカスタマイズします。
> - [アイテム一覧のカスタマイズ](/ja/dev/customizing-the-items-list.md) - アイテム一覧の外観を調整します。
> - [追加の表示モードの作成](/ja/dev/extra-view-modes.md) - アイテム一覧の表示に使用できる、追加の表示モードを作成する方法です。
>
> </div>

> [!TIP]
> ## その他の技術的なトピック
>
> ### 設定とパフォーマンス
>
> <div class="three-columns-list">
>
> - [書式付きテキスト](/ja/dev/rich-text-editor.md)
> - [ファセット検索](/ja/dev/faceted-search.md)
> - [検索エンジン](/ja/dev/search-engine.md)
> - [検索の関連度](/ja/dev/search-relevance.md)
> - [ガベージコレクター](/ja/dev/garbage-collector.md)
>
> </div>
>
> ### 貢献
>
> <div class="three-columns-list">
>
> - [貢献ガイドライン](/ja/dev/CONTRIBUTING.md)
> - [Tainacanのリリース手順](/ja/dev/release.md)
>
> </div>

> [!WARNING]
>
> ## WordPressを初めて使う場合
>
> WordPressの経験がなく、Tainacan用のプラグインを開発したり、プラグイン本体に貢献したりしたい場合は、いくつかの基礎を学んでおくとよいでしょう。これらは、Tainacanで作業する際に扱うさまざまな内容の理解に役立ちます。
>
> 以下は、確認しておくべき特に重要なトピックの一覧です。すべてを網羅したものではありません。
>
> <div class="two-columns-list">
>
> - [WP_Query](https://developer.wordpress.org/reference/classes/wp_query/ ":ignore")クラス - WordPressの中核であり、データベース内の投稿をクエリするインターフェースを提供するクラスです。Tainacanのデータベースとのやり取りは、すべてこのクラスを使用します。
> - [カスタム投稿タイプ](https://wordpress.org/support/article/post-types/ ":ignore")と[タクソノミー](https://codex.wordpress.org/Taxonomies ":ignore") - コレクション、メタデータ、アイテムなどのTainacanのエンティティは、いずれもWordPressのカスタム投稿タイプなので、その扱い方を理解しておくと役立ちます。
> - [ループ](https://developer.wordpress.org/themes/basics/the-loop/ ":ignore") - 投稿を順に処理するために使う、WordPressの主要な要素の1つです。特にテーマを調整する場合に役立ちます。
> - [テンプレートタグ](https://developer.wordpress.org/themes/basics/template-tags/ ":ignore") - テーマ開発者が動的なコンテンツを表示するために使う、シンプルな関数です。通常、これらの関数は「ループ」の中で使われます。Tainacanも[独自のテンプレートタグ](/ja/dev/template-tags.md)を実装しています。
> - [テンプレート階層](https://developer.wordpress.org/themes/basics/template-hierarchy/ ":ignore") - テーマを扱う場合に不可欠です。
>
> </div>
>
> これらの基礎を学んだら、Tainacanと連携するプラグインを作るために[プラグイン開発ガイドライン](/ja/dev/plugin-development-guidelines.md)へ進んでください。
