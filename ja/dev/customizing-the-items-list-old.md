# アイテム一覧のカスタマイズ（0.16より前）

> [!NOTE]
> 注意：このページは0.16のリリース前に作成されており、古い内容です。現在のアイテム一覧のカスタマイズ方法は、[こちらのページ](/ja/dev/customizing-the-items-list.md)を参照してください。

[カスタムテンプレート](/ja/dev/custom-templates.md)で説明した、テンプレート階層の仕組みを使うと、テーマをTainacanに対応させるために、多くのことができます。それだけで十分な場合もありますが、Tainacanの最も複雑なページである**アイテム一覧ページ**の外観を、さらに調整したいこともあるでしょう。基本的な`archive-items.php`を実装した、[TwentyTwenty](https://wordpress.org/themes/twentytwenty/ ":ignore")の子テーマの例を見てください。

![アイテム一覧ページに追加したテンプレート](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/the-vue-items-list-component-1.png)

強力なファセット検索のインターフェースに見えますが、親テーマにもっとなじむように、フォントを調整できそうです。このページは、ほかのページとは大きく異なる仕組みで動作しています。詳しくは、[Vueのアイテム一覧コンポーネント](/ja/dev/the-vue-items-list-component.md)で説明しています。

> まとめると、**_tainacan_the_faceted_search()_が返すアイテム一覧は、実際にはクライアント側で描画されるVue.jsコンポーネント**です。コードの大部分は、管理画面版のアイテム一覧と共有されています。

カスタマイズするには、一覧の各部分のソースコードの場所を確認してください。たとえば、CSSを変更する必要があるとき、クラス定義を探す場所が分かります。

## Vueコンポーネントのファイル構造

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

このように、`/src/view/theme-search`フォルダーと`/src/view/admin`フォルダーには似た構造がありますが、後者はかなり複雑です。両方で使うものは、プラグインの主要な「モジュール」である「admin」内に常に置かれています。そのため、CSSクラスを上書きしたい場合、その定義は、おそらく`/src/view/admin/scss/`内にあります。ただし、Vueコンポーネントは、コード内で`scoped css`を使えるため、探しているものが、いずれかの`.vue`ファイルにあることもあります。

特に関心を持つことが多い、主なクラスを挙げます。

- `.theme-items-list`：親コンテナーです。
  - `.filters-menu`：テキスト検索とフィルター一覧を配置する、サイドバーのコンテナーです。
  - `.items-list-area`：検索コントロール、アイテム一覧本体、ページネーションを含むコンテナーです。
    - `.search-control`：並べ替え、表示するメタデータ、表示モードのオプションを備えたバーです。
    - `.filter-tags-list`：フィルターのタグ一覧のコンテナーです。フィルターが適用されているときだけ存在します。
    - `.above-search-control`：検索コントロールの下にあるすべての要素のコンテナーです。
      - `.table-container>.table-wrapper`：各種の表示モードで、アイテム一覧の結果を描画する場所です。
      - `.pagination-area`：ページネーション関連の要素を含む、フッターのバーです。

## VueコンポーネントへのCSSカスタマイズ

コンポーネントをより詳しく理解したところで、カスタマイズの例をいくつか示します。

1. **要素を非表示にする、または順序を変更する**。_ページネーション_の部分を調整したいとします。「1ページあたりのアイテム数」の選択欄を非表示にし、「ページに移動」の選択欄を、ページネーションのリンクの後に置きたい場合です。ページネーションの[コンポーネント](https://github.com/tainacan/tainacan/blob/develop/src/views/admin/components/search/pagination.vue ":ignore")と[SCSS](https://github.com/tainacan/tainacan/blob/develop/src/views/admin/scss/_pagination.scss ":ignore")を見ると、手掛かりが得られます。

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

2. **要素のフォントサイズを大きくする**。_Tainacan Interface_のフォントサイズは、端正なスタイルに合わせて、やや小さくなっています。これも、要素の_font-size_定義を探して調整できます。並べ替えと表示モードの選択を行う、アイテム一覧の検索コントロールの調整例を示します。関連する定義は、原文の「ここ」「ここ」「ここ」で参照されています（3か所とも原文のリンク先未設定）。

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

   変更の大きさに応じて、マージンやパディングにも気を配る必要があります。

3. **サイトのマージンに合わせて一覧のコンテナーを調整する**。多くのテーマでは、ページの左右にマージンがあり、一定の`max-width`を持つコンテナー内にコンテンツを収めています。そのため、アイテム一覧が窮屈になる場合があります。適切な方法は、一覧の領域に必要なコンテナーのクラスを用意した、[カスタムテンプレート](/ja/dev/custom-templates.md)を作成することです。それができない場合でも、負のマージンなどを使って対処できます。

   ```css
   /* Replace $max-width by your container max-width. Remember that it may change according to the screen size, which can be adapted with media queries. /*
   /* The items list container */
   .theme-items-list {
     width: 100%;
     margin-left: calc(- (100vw - $max-width) / 2);
     margin-right: calc(- (100vw - $max-width) / 2);
   }
   ```

4. **フィルター一覧の幅を変更する**。スクロールの処理の都合で、`#filters-desktop-aside`要素は絶対配置されています（原文の「ここ」はリンク先未設定です）。その幅を変更するには、すぐ隣の`#items-list-area`も調整する必要があります。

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

これらの調整の一部を適用すると、TwentyTwentyの子テーマのアイテム一覧が、見やすくなります。

![CSSを調整したTwentyTwentyのアイテム一覧ページ](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/the-vue-items-list-component-3.png)

よくなりましたね。 :wink:
