# Reactの選択コンポーネント

Tainacanのフロントエンドの大部分は[Vue](https://vuejs.org/)で記述されていますが、Gutenbergブロック用に[React](https://react.dev/)で開発されたコンポーネントもあります。その一部は、インポートして再利用できるReactモジュールとして、拡張機能の開発者に公開されています。特に、さまざまな場面でユーザーが1つまたは複数のアイテムを選ぶ機能を提供したい場合に役立ちます。

利用可能なモジュールは、次のとおりです。

- `tainacan_multiple_item_selection_modal`：手動選択または検索クエリに基づいて、複数のアイテムを選択するモーダルです。利用可能なフィルターと高度な検索を操作し、目的の結果を設定できます。
- `tainacan_single_item_selection_modal`：1つのアイテムを選択するモーダルです。利用可能なフィルターと高度な検索を操作し、目的のアイテムを探せます。
- `tainacan_single_item_metadatum_selection_modal`：1つのメタデータ値を選択するモーダルです。
- `tainacan_single_item_metadata_section_selection_modal`：1つのメタデータセクションの値を選択するモーダルです。

独自のiframeに管理画面のアイテム一覧をすでに埋め込んでいる場合、これらのReactモジュールは必要ありません。iframeのURLを読み取るのではなく、選択用の[BroadcastChannel](#独自のiframeの使用)を購読してください。

## 使用する理由

[REST API](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/tainacan/tainacan/refs/heads/develop/docs/openapi.json)に慣れていれば、選択の流れを構築すること自体は比較的簡単です。ただし、絞り込みの対象になるメタデータやアイテムの種類が多い場合、ユーザーがアイテムやメタデータを選ぶための強力なUIを提供するのは難しくなります。これらのモーダルは、管理画面のファセット検索UIを再利用します。そのため、フィルター、ファセット、ページネーション、並べ替えをすぐに使えます。ページネーションや、その他のパフォーマンス上の課題を自分で扱う負担が減るのは、大きな利点です。

> [!WARNING]
> コレクションには、何千ものメタデータを持つ何千ものアイテムが含まれる可能性があります。そのすべてを巨大な選択コンポーネントに表示する方法は、適切ではありません。

## 動作の仕組み

最も複雑な`tainacan_multiple_item_selection_modal`を例に、使い方を説明します。Gutenbergの[アイテム一覧](/ja/blocks-items.md#コレクションのアイテム一覧)や[アイテムカルーセル](/ja/blocks-items.md#アイテムカルーセル)を使ったことがあるユーザーには、なじみのあるコンポーネントです。

## 準備

### 1. モジュールのスクリプトを読み込む

最初に、プラグインでReactの選択モジュールのスクリプトを読み込む必要があります。

```php
function your_plugin_admin_enqueue_scripts() {
    // Enqueue the React selection module, already registered by Tainacan
    wp_enqueue_script('tainacan-multiple-item-selection-modal');
    
    // Your other scripts...
    wp_enqueue_script(
        'your-plugin-script',
        plugins_url('build/index.js', __DIR__),
        array('tainacan-multiple-item-selection-modal'), // Include as dependency
        '1.0.0',
        true
    );
}
add_action( 'admin_enqueue_scripts', 'your_plugin_admin_enqueue_scripts');
```

### 2. Webpackの外部依存関係を設定する

`webpack.config.js`で、webpackがモジュールを扱う方法を認識できるよう、外部依存関係を設定します。

```javascript
const defaultConfig = require('@wordpress/scripts/config/webpack.config');

module.exports = {
    ...defaultConfig,
    externals: {
        ...defaultConfig.externals,
        'tainacan-multiple-item-selection-modal': 'TainacanModules.tainacan_multiple_item_selection_modal'
    }
};
```

## 使用例

`tainacan_multiple_item_selection_modal`には、2つの読み込み方式があります。

1. **手動選択**：コレクションから、特定のアイテムを手動で選びます。
2. **検索クエリ**：アイテムを動的に読み込む検索クエリを設定します。

例として、アイテムの「グループ」を作成するReactコンポーネントを作ります。WordPressのコンポーネントを使っている点に注目してください。慣れていない場合は、[こちらの記事](https://developer.wordpress.org/news/2024/03/how-to-use-wordpress-react-components-for-plugin-pages/)を確認してください。

実装の完全な例を示します。

```jsx
import { __ } from '@wordpress/i18n';
import { useState } from '@wordpress/element';
import { Button, Flex, FlexItem } from '@wordpress/components';

import TainacanMultipleItemSelectionModal from 'tainacan-multiple-item-selection-modal';

const ItemSelectionToolbar = ({ onCreateGroup, isLoading }) => {
    const [isModalOpen, setIsModalOpen] = useState(false);
    const [collectionId, setCollectionId] = useState('');
    const [loadStrategy, setLoadStrategy] = useState('');
    const [searchURL, setSearchURL] = useState('');
    const [selectedItems, setSelectedItems] = useState([]);

    const openModal = (strategy) => {
        setLoadStrategy(strategy);
        setIsModalOpen(true);
    };

    return (
        <Flex justify="center">
            <FlexItem>
                <Button 
                    isPrimary 
                    onClick={() => openModal('selection')} 
                    disabled={isLoading}
                >
                    {__('Manual selection group', 'tainacan')}
                </Button>
            </FlexItem>
            <FlexItem>
                <Button 
                    isPrimary 
                    onClick={() => openModal('search')} 
                    disabled={isLoading}
                >
                    {__('Search query group', 'tainacan')}
                </Button>
            </FlexItem>
            
            {isModalOpen && (
                <TainacanMultipleItemSelectionModal
                    loadStrategy={loadStrategy}
                    existingCollectionId={collectionId}
                    existingSearchURL={loadStrategy === 'search' ? searchURL : false}
                    existingSelectedItems={selectedItems}
                    onSelectCollection={(selectedCollectionId) => {
                        if (collectionId !== selectedCollectionId) {
                            setSelectedItems([]);
                        }
                        setCollectionId(selectedCollectionId);
                    }}
                    onApplySearchURL={(aSearchURL) => {
                        setSearchURL(aSearchURL);
                        setLoadStrategy('search');
                        setIsModalOpen(false);
                        onCreateGroup({ 
                            name: 'New group', 
                            use_query: aSearchURL 
                        });
                    }}
                    onApplySelectedItems={(aSelectionOfItems) => {
                        setSelectedItems(aSelectionOfItems);
                        setLoadStrategy('selection');
                        setIsModalOpen(false);
                        onCreateGroup({ 
                            name: 'New group', 
                            items_ids: aSelectionOfItems 
                        });
                    }}
                    onCancelSelection={() => setIsModalOpen(false)}
                />
            )}
        </Flex>
    );
};

export default ItemSelectionToolbar;
```

## TainacanMultipleItemSelectionModalの理解

### コンポーネントのprops

| Prop | 型 | 説明 |
|------|----|------|
| `loadStrategy` | `string` | モーダルの動作を決める、`'selection'`または`'search'`です。 |
| `existingCollectionId` | `string\|number` | アイテムを読み込むコレクションのIDです。 |
| `existingSearchURL` | `string\|false` | 検索方式で使う、既存の検索URLです。 |
| `existingSelectedItems` | `array` | `'selection'`方式でモーダルを再度開く際に、選択済みにするアイテムIDです。`location.search`の`initiallySelectedItems`としてiframeに渡されます。 |
| `onSelectCollection` | `function` | コレクションが選択されたときのコールバックです。 |
| `onApplySearchURL` | `function` | 検索クエリが適用されたときのコールバックです。 |
| `onApplySelectedItems` | `function` | アイテムが手動で選択されたときのコールバックです。 |
| `onCancelSelection` | `function` | 選択がキャンセルされたときのコールバックです。 |

### モーダルの動作

#### コレクションの選択段階

1. **初期状態**：利用可能なコレクションの一覧を表示します。
2. **検索**：コレクション名で検索できます。
3. **並べ替え**：日付や名前でコレクションを並べ替えられます。
4. **ページネーション**：必要に応じて、さらにコレクションを読み込みます。
5. **選択**：ユーザーがコレクションを選ぶと、次に進みます。

#### アイテムの段階

アイテムの段階では、[特別なURLパラメーター](#利用可能な選択モードのパラメーター)を設定し、Tainacanの管理画面UIをiframeに埋め込みます。これにより、管理画面UI全体を非表示にし、目的のアイテムを絞り込むために必要なコンテンツだけを読み込んで、表示を簡潔にします。この仕組みにより、ユーザーには、アクセス権のあるアイテム、メタデータ、フィルターだけが表示されます。

プラグインから、iframeの`Location`や`contentWindow`を読み取らないでください。WordPress 7.1はChromiumでブロックエディターを分離するため、同じオリジンでも、このアクセスで`SecurityError`が発生する場合があります。モーダルはすでにiframeから選択状態と検索状態を受け取り、以下のコールバックを通じて公開しています。これらのモジュールを使わず、独自のiframeに管理画面のアイテムUIを埋め込む場合は、[独自のiframeの使用](#独自のiframeの使用)を参照してください。

##### 手動選択方式

- コレクションのアイテムを、選択モードの`<iframe>`に表示します。
- ページをまたいでも、アイテムを手動で選択・解除できます。
- iframe内で、フィルターと検索を使えます。
- iframeの読み込み時に、`existingSelectedItems`で指定した、以前の選択済みIDを選択します。
- 選択したアイテムは、`onApplySelectedItems`を通じて返されます。この一覧は、iframeの現在の選択内容です。以前の一覧に連結せず、置き換えてください。

##### 検索クエリ方式

- コレクションのアイテムを、検索モードの`<iframe>`に表示します。
- フィルター、検索語、並べ替えを設定できます。
- ハッシュ内のクエリを含む、現在の管理画面のURLが、`onApplySearchURL`を通じて返されます。
- このURLを使って、後からアイテムを動的に読み込めます。

> [!NOTE]
> 検索選択モードで読み込むアイテム数は、管理画面の既定値で、通常は12です。増やすには、アイテム一覧の下部にある「1ページあたりのアイテム数」を変更しますが、用意された選択肢に制限されます。このモードは動的な結果を提供するためのものなので、Gutenbergブロックと同様に、選択の流れとは別の場所に、`perpage`パラメーターを上書きする独自のオプションを実装できます。

### 高度な使い方

#### コレクションの条件付き読み込み

コレクションを事前に選択し、コレクションの選択段階を省略できます。

```jsx
<TainacanMultipleItemSelectionModal
    loadStrategy="selection"
    existingCollectionId="123" // Pre-selected collection
    existingSelectedItems={selectedItems} // IDs already chosen; checked again in the iframe
    onApplySelectedItems={handleItems}
    onCancelSelection={handleCancel}
/>
```

#### 検索URLの扱い

検索方式では、`onApplySearchURL`は、iframeの管理画面の完全なURLを受け取ります。検索フィルターは、`location.search`ではなく、**ハッシュ**内にあります。

```
https://example.org/wp-admin/admin.php?itemsSearchSelectionMode=true&page=tainacan_admin#/collections/123/items/?search=keyword&orderby=title&order=asc
```

同じ検索を再度開くだけなら、この文字列をそのまま保存してください。RESTの一覧リクエストに変換するには、Gutenbergのアイテムブロックと同じように、`#/collections`の後のパスを取り出します。

```jsx
const handleSearchURL = (searchURL) => {
    setStoredSearchURL(searchURL);

    const hashPath = searchURL.split('#')[1] || '';
    const endpoint = '/collection' + hashPath.split('/collections')[1];
    // Example: /collection/123/items/?search=keyword&orderby=title&order=asc
};
```

`new URL(searchURL).searchParams`で取得できるのは、`itemsSearchSelectionMode`と`page`だけです。`search`、`orderby`、選択したアイテムIDは含まれません。

### スタイルとカスタマイズ

モーダルは、既定ではWordPressの管理画面のスタイルを使いますが、モーダル本体とiframe内のコンテンツの両方をカスタマイズできます。

#### モーダルのスタイル

```css
/* Target the modal container */
.tainacan-multiple-item-selection-modal {
    /* Your custom styles */
}

/* Target the iframe content */
.tainacan-multiple-item-selection-modal iframe {
    border: 1px solid #ddd;
    border-radius: 4px;
}

/* Customize modal footer buttons */
.tainacan-multiple-item-selection-modal .modal-footer-area {
    background: #f9f9f9;
    padding: 15px;
}
```

#### iframe内のコンテンツのカスタマイズ

選択モーダルが有効な場合、Tainacanは、選択モードを識別する専用のURLパラメーターを追加します。これを使って、iframe内のコンテンツに影響するスタイルを、条件付きで読み込めます。

プラグインのメインクラスに、スタイルを条件付きで読み込むメソッドを追加します。

```php
function admin_enqueue_css() {
    // Check if we're in items multiple selection mode
    if (
        isset($_GET['itemsMultipleSelectionMode']) && $_GET['itemsMultipleSelectionMode'] ||
        isset($_GET['itemsSearchSelectionMode']) && $_GET['itemsSearchSelectionMode']
    ) {
        wp_enqueue_style(
            'your-plugin-selection-mode-styles',
            plugins_url('assets/css/selection-mode.css', __DIR__),
            array(),
            '1.0.0'
        );
    }
    
    // Your other styles...
    wp_enqueue_style(
        'your-plugin-main-styles',
        plugins_url('assets/css/main.css', __DIR__),
        array(),
        '1.0.0'
    );
}
```

次に、選択モード専用のスタイルシートを作成します。

```css
/* assets/css/selection-mode.css */

/* Customize the items list admin targeting only items selection scenario */
.tainacan-pages-container--iframe-mode #items-list-area {
    --tainacan-item-background-color: var(--tainacan-background-color);
    --tainacan-item-hover-background-color: var(--tainacan-gray1);
    --tainacan-item-heading-hover-background-color: var(--tainacan-gray2);
    --tainacan-item-border-radius: 4px;
}
```

#### 利用可能な選択モードのパラメーター

異なる選択モードをカスタマイズする際に確認できる、URLパラメーターです。

- `itemsSingleSelectionMode`
- `itemsMultipleSelectionMode`
- `itemsSearchSelectionMode`

iframe内で以前の手動選択を復元するには、同じクエリ文字列に、カンマ区切りのIDとして`initiallySelectedItems`を追加します。ハッシュには入れないでください。[独自のiframeの使用](#独自のiframeの使用)を参照してください。

## 独自のiframeの使用

Reactの選択モーダルを使わず、Tainacanの管理画面のアイテム一覧を再利用できます。[選択モードのパラメーター](#利用可能な選択モードのパラメーター)のいずれかを設定し、独自の`<iframe>`に読み込んでください。管理画面は、ユーザーがアイテムの選択や検索を変更するたびに、選択状態のスナップショットを公開します。

iframeのURL変更を監視したり、`iframe.contentWindow.location`を読み取ったりしないでください。Gutenbergのモーダルと同じ[BroadcastChannel](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel)を購読します。このチャネルはオリジン単位なので、スクリプトとiframeは、同じオリジンである必要があります。通常は、両方が`wp-admin`内で動作する場合が該当します。

iframeの`src`には、次のいずれかを含める必要があります。

- `itemsSingleSelectionMode=true`：1つのアイテム。
- `itemsMultipleSelectionMode=true`：アイテムIDの一覧。
- `itemsSearchSelectionMode=true`：検索URL。フィルターはハッシュ内にあります。

```
https://example.org/wp-admin/admin.php?itemsMultipleSelectionMode=true&page=tainacan_admin&initiallySelectedItems=12,34#/collections/123/items/?status=publish
```

`initiallySelectedItems`は、ハッシュではなく、選択モードのフラグと同じ`location.search`に置きます。管理画面は、起動時に一度だけこれを読み取り、対象のアイテムを選択します。ハッシュに入れると、Vue Routerが検索クエリとして扱うため、入れないでください。単一アイテムのiframeでも、同じパラメーターに1つのIDを指定します。検索モードのiframeは、`existingSearchURL`／`href`を通じてハッシュからフィルターを復元し、このパラメーターは使いません。

各メッセージは、次の形式です。

```js
{
    source: 'tainacan-selection',
    selectedItems: ['12', '34'], // item IDs, for manual selection
    query: {},                   // current search query object
    href: 'https://example.org/wp-admin/admin.php?itemsMultipleSelectionMode=true&page=tainacan_admin#/collections/123/items/?status=publish&orderby=date',
    collectionId: '123'
}
```

最後のスナップショットを保持し、ユーザーが確定したときに読み取ります。手動選択したIDの一覧には、`selectedItems`を使います。iframeが検索モードの場合は、`href`を使います。これは、フィルターを含むハッシュを含めた、管理画面の完全なURLです。RESTの一覧リクエストに変換するには、[検索URLの扱い](#検索urlの扱い)と同じように、ハッシュを解析します。

```js
const TAINACAN_SELECTION_CHANNEL = 'tainacan-selection';
const TAINACAN_SELECTION_SOURCE = 'tainacan-selection';

let lastSelection = null;
const channel = new BroadcastChannel(TAINACAN_SELECTION_CHANNEL);

channel.onmessage = (event) => {
    const data = event.data;
    if (!data || data.source !== TAINACAN_SELECTION_SOURCE)
        return;

    lastSelection = {
        selectedItems: Array.isArray(data.selectedItems) ? data.selectedItems.map(String) : [],
        query: data.query && typeof data.query === 'object' ? data.query : {},
        href: data.href ? String(data.href) : '',
        collectionId: data.collectionId != null ? String(data.collectionId) : ''
    };
};

function applySelection() {
    if (!lastSelection)
        return;

    // Manual selection: lastSelection.selectedItems
    // Search selection: lastSelection.href (parse the hash as in "Handling Search URLs")
}

function teardown() {
    channel.close();
}
```

UIを破棄するときは、チャネルを閉じてください。残ったリスナーが、閉じたiframeからスナップショットを受信し続けることを防ぎます。

> [!WARNING]
> `BroadcastChannel`は、そのオリジンのすべてのスナップショットを配信します。複数の選択用iframeが開かれる可能性がある場合は、`collectionId`または`href`が、表示中のiframeと一致しないメッセージを無視してください。

## まとめ

TainacanのReact選択モジュールを使うと、プラグインにアイテムの選択機能を組み込めます。このドキュメントの方法に従うことで、ユーザーがアイテムを選び、検索を設定し、動的なコンテンツを管理するための、分かりやすいインターフェースを作成できます。

さらに高度な使い方や例については、[Tainacan本体のコード](https://github.com/tainacan/tainacan)を確認し、組み込みのGutenbergブロックで、これらのモジュールがどのように使われているかを調べてください。
