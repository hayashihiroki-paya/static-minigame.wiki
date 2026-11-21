```mermaid
flowchart TD
    A["CI 起動"] --> B{"イベント"}
    B -->|"main への push"| C
    B -->|"main 宛て pull_request"| C
    C["quality ジョブ開始<br/>ubuntu-latest"] --> D["リポジトリを checkout<br/>actions/checkout@v4"]
    D --> E["Node.js をセットアップ<br/>actions/setup-node@v4<br/>バージョン: .nvmrc<br/>npm キャッシュを使用"]
    E --> F["npm ci<br/>依存関係をインストール"]
    F -->|"成功"| G["npm run check"]
    F -->|"失敗"| X["ジョブ失敗<br/>後続処理を停止"]

    G --> H["構文チェック<br/>src・tests・scripts 内の .js を<br/>node --check で検査"]
    H -->|"成功"| I["型チェック<br/>tsc --project tsconfig.json"]
    H -->|"失敗"| X
    I -->|"成功"| J["テスト実行<br/>npm test（node --test）"]
    I -->|"失敗"| X
    J -->|"成功"| K["ライツアウトをビルド<br/>npm run build<br/>出力: dist/games/lights-out/"]
    J -->|"失敗"| X

    K -->|"成功"| L["スネークをビルド<br/>npm run build:snake<br/>出力: dist/games/snake/"]
    K -->|"失敗"| X
    L -->|"成功"| M["CI 成功"]
    L -->|"失敗"| X

    %% 参照: https://github.com/hayashihiroki-paya/static-minigame/blob/main/.github/workflows/ci.yml
    %% コマンド定義: https://github.com/hayashihiroki-paya/static-minigame/blob/main/package.json
    %% 構文チェック内容: https://github.com/hayashihiroki-paya/static-minigame/blob/main/scripts/check-syntax.js
    %% ビルド出力先: https://github.com/hayashihiroki-paya/static-minigame/blob/main/vite.config.js と vite.snake.config.js
```