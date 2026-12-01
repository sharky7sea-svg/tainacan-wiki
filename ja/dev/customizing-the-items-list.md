# アイテム一覧のカスタマイズ

[カスタムテンプレート](/ja/dev/custom-templates.md)のセクションで説明した、テンプレート階層の仕組みを使うと、テーマをTainacanに対応させるために、さまざまなことができます。それだけで十分な場合もありますが、Tainacanが提供する最も複雑なページである**アイテム一覧ページ**の外観を、さらに調整したいこともあるでしょう。基本的な`archive-items.php`を実装した[TwentyTwenty](https://wordpress.org/themes/twentytwenty/ ':ignore')の子テーマの例を見てください。

![アイテム一覧ページに追加したテンプレート](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/the-vue-items-list-component-1-new.png)

強力なファセット検索のインターフェースに見えますが、親テーマにもっとなじむように調整できそうです。実は、このページはほかのページとは大きく異なる仕組みで動作しています。詳しくは、[Vueのアイテム一覧コンポーネント](/ja/dev/the-vue-items-list-component.md)で説明しています。

> まとめると、**_tainacan_the_faceted_search()_が返すアイテム一覧は、実際にはクライアント側で描画されるVue.jsコンポーネント**です。コードの大部分は、管理画面版のアイテム一覧と共有されています。

## カスタマイズ用の変数を試す

テーマの開発者にとって幸いなことに、Tainacan 0.16以降では、多くのカスタマイズ用オプションが提供されています。簡単に適用できるカスタマイズには、2つの種類があります。

* [テンプレート関数の呼び出しに`php`変数を渡す](#テンプレート関数へのphp変数の指定)。
* [アイテム一覧のクラスに`css`変数を渡す](#アイテム一覧クラスへのcss変数の指定)。

これらの変数を調整した、テンプレートの表示結果の例を3つ示します。

<div style="display: flex; align-items: center; justify-contents: space-evenly;">
<div style="margin: 0 12px">

![設定した一覧の例1](/_assets/images/blocks-faceted-search-2.jpg)

</div>
<div style="margin: 0 12px">

![設定した一覧の例2](/_assets/images/blocks-faceted-search-3.jpg)

</div>
<div>

![設定した一覧の例3](/_assets/images/blocks-faceted-search-4.jpg)

</div>
</div>

どのように実現できるか、見ていきましょう。

### テンプレート関数への`php`変数の指定

[対応テーマの作成の入門](/ja/dev/creating-compatible-themes.md)で見たように、充実したファセット検索付きアイテム一覧は、3行のファイルを作成するだけで実現できます。これを可能にするのが、Vue.jsコンポーネントを描画するヘルパー関数`tainacan_the_faceted_search()`です。この関数には、次のような多数のカスタマイズ用変数が用意されています。

| 変数名 | 型 | 既定値 | 説明 |
|--------|----|--------|------|
| `$hide_filters` | `bool` | `false` | フィルターのサイドバーまたはモーダルを完全に非表示にします。 |
| `$hide_hide_filters_button` | `bool` | `false` | デスクトップで、フィルターのサイドバーを折りたたむためのボタンを非表示にします。 |
| `$hide_search` | `bool` | `false` | 高度な検索へのリンクを含め、検索バー全体を非表示にします。 |
| `$hide_advanced_search` | `bool` | `false` | 高度な検索へのリンクだけを非表示にします。 |
| `$hide_displayed_metadata_button` | `bool` | `false` | 現在の表示モードが対応していても、「表示するメタデータ」のドロップダウンを非表示にします。 |
| `$hide_sorting_area` | `bool` | `false` | 並べ替えの操作部分をすべて非表示にします。 |
| `$hide_sort_by_button` | `bool` | `false` | 並べ替えに使うメタデータの選択ボタンを非表示にします。並べ替え方向の操作は残します。 |
| `$hide_exposers_button` | `bool` | `false` | 「表示形式…」ボタン、つまりエクスポーザーのモーダルを開くボタンを非表示にします。 |
| `$hide_items_per_page_button` | `bool` | `false` | 1ページに読み込むアイテム数の選択ボタンを非表示にします。 |
| `$hide_go_to_page_button` | `bool` | `false` | 特定のページに移動するためのボタンを非表示にします。 |
| `$hide_pagination_area` | `bool` | `false` | ページネーションの操作部分をすべて非表示にします。 |
| `$default_items_per_page` | `int` | `12` | 1ページに読み込むアイテム数の既定値です。 |
| `$show_filters_button_inside_search_control` | `bool` | `false` | 「フィルターを非表示」ボタンを、浮動表示ではなく、検索コントロール内に表示します。 |
| `$start_with_filters_hidden` | `bool` | `false` | 最初からフィルター一覧を非表示にして読み込みます。 |
| `$filters_as_modal` | `bool` | `false` | デスクトップで、フィルターを折りたたみ領域ではなくモーダルとして表示します。 |
| `$show_inline_view_mode_options` | `bool` | `false` | 表示モードを、ドロップダウンではなく、横に並ぶアイコンボタンとして表示します。 |
| `$show_fullscreen_with_view_modes` | `bool` | `false` | 全画面の表示モードを、別に分けず、ほかの表示モードと一緒に並べます。 |
| `$default_view_mode` | `string` | `masonry` | 既定の表示モードです。 |
| `$is_forced_view_mode` | `bool` | `false` | ユーザーの設定を無視し、選択した既定の表示モードで常に描画します。 |
| `$enabled_view_modes` | `string[]` | _リポジトリとタームのページでは、登録されているすべての表示モード。コレクションのアイテム一覧では、コレクション設定で有効にした表示モード。_ | 表示する、有効な表示モードの一覧です。 |

アイテム一覧がコレクションのアイテムアーカイブである場合、`$enabled_view_modes`はコレクションの設定で上書きされます。

### アイテム一覧クラスへの`css`変数の指定

また、CSS変数を使って、Tainacan自身のCSS変数を上書きできます。既存の変数はすべて、[このファイル](https://github.com/tainacan/tainacan/blob/develop/src/views/admin/scss/_custom_variables.scss)で確認できます。ただし、`:root`セレクターで直接上書きすると、Tainacanの管理画面のスタイル全体にも影響するため、好ましくありません。テーマでは、`.theme-items-list`クラスで直接上書きする方法が適しています。以下は、描画されるVue.jsのコンテンツのうち、この部分で特に重要だと考えられる変数です。

```css

.theme-items-list {
    /* Form and Text styling */
    --tainacan-input-color: #1d1d1d; /* Not quite black */
    --tainacan-input-background-color: #fff;
    --tainacan-input-border-color: #dbdbdb; /* Some input borders disabled state colors */
    --tainacan-label-color: #454647;
    --tainacan-info-color: #555758;
    --tainacan-heading-color: #000;

    /* Skeleton loading color */
    --tainacan-skeleton-color: #eee;

    /* Items */
    --tainacan-item-background-color: #fff;
    --tainacan-item-hover-background-color: #f2f2f2;
    --tainacan-item-heading-hover-background-color: #dbdbdb;

    /* Derived colors */
    --tainacan-primary: #d9eced; /* Tooltips and selected dropwdown items background (not really a good name, as secondary is the most important color overall) */
    --tainacan-secondary: #298596; /* Link, active state, accent color! */
    --tainacan-success: #25a189;
    --tainacan-danger: #a23939; 
    --tainacan-warning: #e69810;

    /* Background */
    --tainacan-background-color: #fff;

    /* Font family and size */
    --tainacan-font-family: Roboto, Source Sans, Helvetica, sans-serif;
    --tainacan-base-font-size: 1em; /* 16px on most browsers, but not necessarly in your theme. The items list will get the next parent that has font-size value defined. */

    /* Filter Menu Width when not a modal */
    --tainacan-filter-menu-width-theme: 20%;

    /* One column is 1/24 and it is used a lot in the horizontal space distribution */
    --tainacan-one-column: 4.16667%;

    /* Not really used in EVERY container, but a rather frequent value */
    --tainacan-container-padding: 25px;
}

```

> [!NOTE]
> これらの変数の効果を、より視覚的に確認したい場合は、[ファセット検索ブロック](/ja/blocks-items.md#ファセット検索)を見てください。ブロックの設定画面で、その多くを調整できます。

## さらに詳しいカスタマイズ

より高度なカスタマイズを行う場合は、一覧の各部分のソースコードの場所を確認してください。たとえばCSSを変更する必要があるとき、クラス定義を探す場所が分かります。

### Vueコンポーネントのファイル構造

次のファイルツリーには、ThemeSearchバンドルに何らかの形でインポートされる要素だけを含めています。分かりやすくするため、管理画面に関係するほかのファイルは省略しています。

```
/src/views
    ├── admin
    │   ├── components
    │   │   ├── filter-types
    │   │   │   ├── autocomplete
    │   │   │   │   ├── Autocomplete.vue
    │   │   │   │   └── class-tainacan-autocomplete.php
    │   │   │   ├── checkbox
    │   │   │   │   ├── Checkbox.vue
    │   │   │   │   └── class-tainacan-checkbox.php
    │   │   │   ├── date
    │   │   │   │   ├── class-tainacan-date.php
    │   │   │   │   └── Date.vue
    │   │   │   ├── date-interval
    │   │   │   │   ├── class-tainacan-date-interval.php
    │   │   │   │   └── DateInterval.vue
    │   │   │   ├── filter-type
    │   │   │   │   └── class-tainacan-filter-type.php
    │   │   │   ├── numeric
    │   │   │   │   ├── class-tainacan-numeric.php
    │   │   │   │   └── Numeric.vue
    │   │   │   ├── numeric-interval
    │   │   │   │   ├── class-tainacan-numeric-interval.php
    │   │   │   │   └── NumericInterval.vue
    │   │   │   ├── numeric-list-interval
    │   │   │   │   ├── class-tainacan-numeric-list-interval.php
    │   │   │   │   └── NumericListInterval.vue
    │   │   │   ├── selectbox
    │   │   │   │   ├── class-tainacan-selectbox.php
    │   │   │   │   └── Selectbox.vue
    │   │   │   ├── taginput
    │   │   │   │   ├── class-tainacan-taginput.php
    │   │   │   │   └── Taginput.vue
    │   │   │   ├── tainacan-filter-item.vue
    │   │   │   └── taxonomy
    │   │   │       ├── Checkbox.vue
    │   │   │       ├── class-tainacan-taxonomycheckbox.php
    │   │   │       ├── class-tainacan-taxonomytaginput.php
    │   │   │       └── Taginput.vue
    │   │   ├── modals
    │   │   │   ├── checkbox-radio-modal.vue
    │   │   │   └── exposers-modal.vue
    │   │   ├── other
    │   │   │   └── collection-filter.vue
    │   │   └── search
    │   │       ├── advanced-search.vue
    │   │       ├── filters-items-list.vue
    │   │       ├── filters-tags-list.vue
    │   │       └── pagination.vue
    │   ├── js
    │   │   ├── axios.js
    │   │   ├── event-bus-search.js
    │   │   ├── filter-types-mixin.js
    │   │   ├── mixins.js
    │   │   ├── store
    │   │   │   ├── modules
    │   │   │   │   ├── collection
    │   │   │   │   │   ├── actions.js
    │   │   │   │   │   ├── getters.js
    │   │   │   │   │   ├── index.js
    │   │   │   │   │   └── mutations.js
    │   │   │   │   ├── exposer
    │   │   │   │   │   ├── actions.js
    │   │   │   │   │   ├── getters.js
    │   │   │   │   │   ├── index.js
    │   │   │   │   │   └── mutations.js
    │   │   │   │   ├── filter
    │   │   │   │   │   ├── actions.js
    │   │   │   │   │   ├── getters.js
    │   │   │   │   │   ├── index.js
    │   │   │   │   │   └── mutations.js
    │   │   │   │   ├── item
    │   │   │   │   │   ├── actions.js
    │   │   │   │   │   ├── getters.js
    │   │   │   │   │   ├── index.js
    │   │   │   │   │   └── mutations.js
    │   │   │   │   ├── metadata
    │   │   │   │   │   ├── actions.js
    │   │   │   │   │   ├── getters.js
    │   │   │   │   │   ├── index.js
    │   │   │   │   │   └── mutations.js
    │   │   │   │   ├── search
    │   │   │   │   │   ├── actions.js
    │   │   │   │   │   ├── getters.js
    │   │   │   │   │   ├── index.js
    │   │   │   │   │   └── mutations.js
    │   │   │   │   └── taxonomy
    │   │   │   │       ├── actions.js
    │   │   │   │       ├── getters.js
    │   │   │   │       ├── index.js
    │   │   │   │       └── mutations.js
    │   │   │   └── store.js
    │   │   ├── utilities.js
    │   └── scss
    │       ├── _buttons.scss
    │       ├── _checkboxes.scss
    │       ├── _dropdown-and-autocomplete.scss
    │       ├── _filters-menu-modal.scss
    │       ├── _inputs.scss
    │       ├── _modals.scss
    │       ├── _notices.scss
    │       ├── _pagination.scss
    │       ├── _radios.scss
    │       ├── _repository-level-overrides.scss
    │       ├── _selects.scss
    │       ├── _switches.scss
    │       ├── _tables.scss
    │       ├── _tabs.scss
    │       ├── _tags.scss
    │       ├── _tainacan-form.scss
    │       ├── _tooltips.scss
    │       ├── _variables.scss
    │       ├── _view-mode-cards.scss
    │       ├── _view-mode-grid.scss
    │       ├── _view-mode-masonry.scss
    │       └── _view-mode-records.scss
    └── theme-search
        ├── components
        │   ├── circular-counter.vue
        │   ├── view-mode-cards.vue
        │   ├── view-mode-masonry.vue
        │   ├── view-mode-records.vue
        │   ├── view-mode-slideshow.vue
        │   └── view-mode-table.vue
        ├── js
        │   ├── theme-main.js
        │   └── theme-router.js
        ├── pages
        │   └── theme-items-page.vue
        ├── scss
        │   ├── theme-basics.sass
        │   └── _view-mode-slideshow.scss
        └── theme-search.vue
```

このように、`/src/view/theme-search`フォルダーと`/src/view/admin`フォルダーには、似た構造がありますが、後者はかなり複雑です。両方で使うものは、プラグインの主要な「モジュール」である「admin」内に常に置かれています。そのため、たとえばCSSクラスを上書きしたい場合、その定義は、おそらく`/src/view/admin/scss/`内にあります。ただし、Vueコンポーネントには、コード内で`scoped css`を使えるという特徴があります。そのため、探しているものが、コード内のいずれかの`.vue`ファイルにあることもあります。

特に関心を持つことが多い、主なクラスをいくつか挙げます。

* `.theme-items-list`：親コンテナーです。
  * `.filters-menu`：テキスト検索とフィルター一覧を配置する、サイドバーのコンテナーです。
  * `.items-list-area`：検索コントロール、アイテム一覧本体、ページネーションを含むコンテナーです。
    * `.search-control`：並べ替え、表示するメタデータ、表示モードのオプションを備えたバーです。
    * `.filter-tags-list`：フィルターのタグ一覧のコンテナーです。フィルターが適用されているときだけ存在します。
    * `.above-search-control`：検索コントロールの下にあるすべての要素のコンテナーです。
      * `.table-container>.table-wrapper`：各種の表示モードで、アイテム一覧の結果を描画する場所です。
      * `.pagination-area`：ページネーション関連の要素を含む、フッターのバーです。

### Vueコンポーネントへの高度なCSSカスタマイズ

アイテム一覧コンポーネントをより詳しく理解したところで、実施できるカスタマイズの例をいくつか示します。

1. __要素を非表示にする、または順序を変更する__。_ページネーション_の部分を少し調整したいとします。「1ページあたりのアイテム数」の選択欄は表示せず、「ページに移動」の選択欄は、ページネーションのリンクの後に置きたいとします。ページネーションの[コンポーネント](https://github.com/tainacan/tainacan/blob/develop/src/views/admin/components/search/pagination.vue ':ignore')と[SCSS](https://github.com/tainacan/tainacan/blob/develop/src/views/admin/scss/_pagination.scss ':ignore')を見ると、実装の手掛かりが得られます。

    ```css
    /* Hide this one, please */
    .pagination-area .items-per-page:not(.go-to-page) {
        display: none;
        visibility: hidden;
    }
    /* Move this to end of .pagination-area */
    .pagination-area .go-to-page {
        order: 2;
    }
    ```

2. __要素のフォントサイズを大きくする__。_Tainacan Interface_のフォントサイズは、端正なスタイルに合わせて、やや小さくなっています。これも、対象の要素の_font-size_定義を探して調整できます。アイテム一覧の検索コントロール、つまり並べ替えと表示モードの選択を行う領域について、いくつか調整を示します。これに影響する定義は、原文の「ここ」「ここ」「ここ」で参照されています（3か所とも原文のリンク先未設定）。

    ```css
    /* This shall increase labels */
    .search-control-item .label {
        font-size: 1.5rem;
    }
    /* This will make dropdown buttons and other buttons bigger*/
    .button:not(.is-small):not(.is-medium):not(.is-large) {
        font-size: 1.5rem !important;
    }
    /* This one is for dropdown list items */
    .dropdown .dropdown-menu .dropdown-content .dropdown-item {
        font-size: 1.25rem;
    }
    /* Finally, for the icon font */
    .theme-items-list .search-control .gray-icon i::before, 
    .theme-items-list .search-control .gray-icon .icon i::before {
        font-size: 1.5rem;
    }
    ```

    もちろん、値をどの程度変更するかに応じて、マージンやパディングにも気を配る必要があります。

3. __サイトのマージンに合わせて一覧のコンテナーを調整する__。多くのテーマでは、ページの左右にマージンがあり、一定の`max-width`を持つコンテナー内にコンテンツを収めています。このため、アイテム一覧が少し窮屈になることがあります。最も適切な対処は、一覧の領域に適切なコンテナーのクラスを用意した、アイテム一覧用の[カスタムテンプレート](/ja/dev/custom-templates.md)を作成することです。それができない場合でも、負のマージンなどを使って対処できます。

    ```css
    /* Replace $max-width by your container max-width. Remember that it may change according to the screen size, which can be adapted with media queries. /*
    /* The items list container */
    .theme-items-list {
        width: 100%;
        margin-left: calc( - (100vw - $max-width) / 2);
        margin-right: calc( - (100vw - $max-width) / 2);
    }
    ```

4. __フィルター一覧の幅を変更する__。これは、少し注意が必要です。スクロールの処理の都合で、`#filters-desktop-aside`要素は絶対配置されています（原文の「ここ」はリンク先未設定です）。つまり、幅を変更するには、すぐ隣にある`#items-list-area`も調整する必要があります。

    ```css
    #filters-desktop-aside {
        min-width: 15%;
        width: 15%;
    }
    #items-list-area {
        margin-left: 15%;
    }
    ```

    _class_の`.filters-menu`ではなく、_id_の`#filters-desktop-aside`を使うのは、前者ではモバイル版に表示されるフィルターのモーダルにも影響するためです。
