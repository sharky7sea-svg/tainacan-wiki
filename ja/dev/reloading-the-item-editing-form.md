# アイテム編集フォームの再読み込み

プラグインが、[REST API（英語）](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/tainacan/tainacan/refs/heads/develop/docs/openapi.json ":ignore")や[内部PHP API](/ja/dev/internal-api.md)などを使い、Tainacanの管理画面のVueアプリケーションの外からアイテムやそのメタデータを動的に更新しても、アイテム編集フォームは自動ではその変更を検知しません。`window`で`TainacanReloadItemMetadataForm`イベントを送出すると、フォームがデータを再取得して再描画します。

フォームのDOMを操作する代わりに、この方法を使用してください。リスナーは、アイテム編集画面が開いている間だけ有効です。

## 1つのメタデータの再読み込み

`event.detail`に両方のIDを渡します。フォームは、そのメタデータを取得し、そのフィールドだけを再描画します。

`itemId`は省略できます。その場合は、現在編集中のアイテムが使われます。部分的な再読み込みには`metadatumId`が必須です。空でない`detail`に`metadatumId`が含まれていない場合、そのイベントは無視されます。

```js
window.dispatchEvent(
    new CustomEvent('TainacanReloadItemMetadataForm', {
        detail: {
            itemId: itemId,
            metadatumId: metadatumId
        }
    })
);
```

## フォーム全体の再読み込み

`detail`を付けずにイベントを送出します。フォームは読み込み中の状態を表示し、すべてのメタデータフィールドを再読み込みします。

```js
window.dispatchEvent(
    new CustomEvent('TainacanReloadItemMetadataForm')
);
```

イベントの送出前に、値はすでに永続化されている必要があります。このイベントは、サーバーのデータを使ってUIを更新するだけで、データの保存は行いません。

## 関連項目

- [プラグイン開発ガイドライン](/ja/dev/plugin-development-guidelines.md) — ほかの拡張APIではなく、この方法を使う場面
- [管理画面のフォームフックの使用](/ja/dev/admin-form-hooks.md) — アイテムのフォーム自体にフィールドを追加する方法
