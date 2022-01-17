[config](https://github.com/mkihr-ojisan/better-waseda-moodle/blob/main/app/src/common/config/config.ts)はBetter Waseda Moodleの設定をキーと値の組み合わせで管理するモジュールです。設定の他にもブラウザ間で同期したいデータはこれで管理します。同期したくないデータ(キャッシュとか)はこれじゃなくてIndexedDBとかを使うといいと思います。

### 値の型の定義
[app/src/common/config/config.ts](https://github.com/mkihr-ojisan/better-waseda-moodle/blob/main/app/src/common/config/config.ts)
```typescript
export type Config = ObjectValuesDeepReadonly<{
    'config.sync.enabled': boolean;
    'autoLogin.enabled': boolean;
    'autoLogin.loginId': string;
    ...
}>;
```

### 初期値の定義
[app/src/common/config/config.ts](https://github.com/mkihr-ojisan/better-waseda-moodle/blob/main/app/src/common/config/config.ts)
```typescript
export const defaultValue: Config = {
    'config.sync.enabled': false,
    'autoLogin.enabled': false,
    'autoLogin.loginId': '',
    ...
};
```

### 値を取得・設定する
```typescript
// 最初に初期化する必要がある
await initConfigCache();

const autoLoginEnabled = getConfig("autoLogin.enabled");
setConfig("autoLogin.enabled", !autoLoginEnabled);
```

### 設定値に応じてコンテンツスクリプトの有効・無効を切り替える
```typescript
registerContentScript('courseOverview.enabled', {
    matches: ['https://wsdmoodle.waseda.jp/my/*'],
    js: [{ file: 'src/course-overview/content-script.js' }],
    runAt: 'document_end',
});
```