# 管理画面UIのオプション

Tainacanは、バージョン`0.19`から、管理画面のカスタマイズに役立つ一連の変数を提供しています。Tainacan `1.0.0`以降では、その大部分を[ユーザーロールの編集フォームで、*ユーザーロールごとに*調整できます](/ja/admin-appearance.md)。主に、要素の非表示、WordPress管理メニューの表示などの既定の動作、ダッシュボードのカードを制御します。

開発者は、これらをクエリパラメーターとして管理画面のURLに直接渡すこともできますが、フィルターを使うのが望ましい方法です。例を示します。

```php
/*
 * Sends params to the Tainacan Admin Options
 */
function my_plugin_tainacan_admin_options($options) {

	$my_admin_options = [
        'forceFullscreenAdminMode' => true,
        'itemEditionPublicationSectionInsideTabs' => true,
        'showOnlyCollectionCardsThatUserCanEdit' => true
    ];
	$options = array_merge($options, $my_admin_options);

	return $options;
};
add_filter('tainacan-admin-ui-options', 'my_plugin_tainacan_admin_options');
```

試作の際には、管理画面のURLに次のようにアクセスして、同じ結果を得ることもできます。
`https://<your-site.com>/wp-admin/?forceFullscreenAdminMode=true&itemEditionPublicationSectionInsideTabs=true&showOnlyCollectionCardsThatUserCanEdit=true&page=tainacan_admin#/collections/`

オプションを追加し、[ユーザーロールの編集フォーム](/ja/admin-appearance.md)で設定できるようにUIに表示するには、`tainacan-available-admin-ui-options`フィルターを使います。

```php
/*
 * Insert and extra myAdminUIOption option inside the User Role Editing form.
 */ 
function my_plugin_tainacan_available_admin_options($tainacan_available_admin_ui_options) {
    $tainacan_available_admin_ui_options['navigation']['items']['myAdminUIOption'] = __('My Admin UI Option', 'my-plugin-slug');
    return $tainacan_available_admin_ui_options;
}
add_filter('tainacan-available-admin-ui-options', 'my_plugin_tainacan_available_admin_options');
```

`key => value`で指定するオプションは、そのオプションの`slug => label`になることに注意してください。すべてのオプションの初期値は`false`なので、ここでは値を定義しません。また、この例ではnavigationセクションにオプションを挿入しています。新しいセクションを定義するには、スラッグ（配列のキー）と、`label`、`description`、そして`items`の配列を持つオブジェクトを指定します。

後からこのオプションを使用する場合は、`\Tainacan\Pages`を継承するページの内部から、次のように呼び出せます。

```php
$this->has_admin_ui_option('myAdminUIOption')
```

利用可能なオプションの説明は、[管理画面の外観のページ](/ja/admin-appearance.md)で確認できます。IDの完全な一覧は、[Admin_UI_Optionsクラスのコードリファレンス（英語）](/dev/phpdoc/classes/Tainacan/Traits/Admin_UI_Options.md)を参照してください。
