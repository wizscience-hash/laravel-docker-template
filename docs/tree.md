# プロジェクト構成

この文書は、リポジトリ内のディレクトリ構成と主要ファイルの役割を示します。

## 記載・除外方針

- `.git/` は Git の内部管理データ、`vendor/` と `node_modules/` は復元可能な依存パッケージのため、ツリーから除外します。
- `src/storage/` はディレクトリ構成のみ記載し、ログ・キャッシュ・セッションなど実行時に生成されるファイルは記載しません。
- `src/.env` は環境固有の設定を含むローカルファイル、`src/database/database.sqlite` はローカルのデータベースファイルのため、共有用のツリーから除外します。
- 上記以外のプロジェクトファイルは一覧に含めます。依存パッケージは Composer と npm の各コマンドで復元します。

## ツリー

```text
laravel-template/                                      # Docker ベースの Laravel 開発テンプレート
|-- docker/                                            # コンテナ用のサーバー設定
|   |-- nginx/                                         # Nginx 設定
|   |   `-- default.conf                               # Web サーバーのルーティング設定
|   `-- php/                                           # PHP 実行環境の設定
|       |-- Dockerfile                                 # PHP・Composer・Node.js 環境の構築
|       `-- php.ini                                    # PHP の実行設定
|-- docs/                                              # プロジェクト文書
|   |-- ProjectManagement/                             # タスク・作業記録・AI プロンプト
|   |   |-- AI_PROMPTS.md                              # 開発作業用プロンプト集
|   |   |-- TODO.md                                    # プロジェクトのタスク一覧
|   |   `-- WORK_LOG.md                                # 日々の作業記録と引き継ぎ
|   `-- tree.md                                        # ディレクトリ構成とファイル一覧
|-- src/                                               # Laravel アプリケーション
|   |-- app/                                           # アプリケーションの主要な PHP コード
|   |   |-- Http/                                      # HTTP リクエスト処理
|   |   |   |-- Controllers/                           # リクエストに応じた処理
|   |   |   |   |-- Auth/                              # 認証関連のコントローラー
|   |   |   |   |   |-- AuthenticatedSessionController.php # ログイン・ログアウト
|   |   |   |   |   |-- ConfirmablePasswordController.php # パスワード確認
|   |   |   |   |   |-- EmailVerificationNotificationController.php # 確認メール再送
|   |   |   |   |   |-- EmailVerificationPromptController.php # メール確認案内
|   |   |   |   |   |-- NewPasswordController.php     # 新しいパスワードの設定
|   |   |   |   |   |-- PasswordController.php        # パスワードの更新
|   |   |   |   |   |-- PasswordResetLinkController.php # リセットメールの送信
|   |   |   |   |   |-- RegisteredUserController.php  # ユーザー登録
|   |   |   |   |   `-- VerifyEmailController.php     # メールアドレスの確認
|   |   |   |   |-- Controller.php                    # コントローラー共通基底クラス
|   |   |   |   `-- ProfileController.php             # プロフィール処理
|   |   |   `-- Requests/                             # 入力検証クラス
|   |   |       |-- Auth/                              # 認証入力の検証
|   |   |       |   `-- LoginRequest.php              # ログイン入力の検証
|   |   |       `-- ProfileUpdateRequest.php           # プロフィール更新入力の検証
|   |   |-- Models/                                    # データモデル
|   |   |   `-- User.php                               # ユーザーモデル
|   |   |-- Providers/                                 # サービス登録・初期化
|   |   |   `-- AppServiceProvider.php                 # アプリケーションサービス設定
|   |   `-- View/                                      # ビュー関連クラス
|   |       `-- Components/                            # Blade コンポーネントのクラス
|   |           |-- AppLayout.php                      # 認証済み画面のレイアウト
|   |           `-- GuestLayout.php                    # ゲスト画面のレイアウト
|   |-- bootstrap/                                     # Laravel の起動処理
|   |   |-- cache/                                     # 起動時に利用する生成キャッシュ
|   |   |   |-- .gitignore                             # キャッシュファイルの管理設定
|   |   |   |-- packages.php                           # 検出済みパッケージ情報
|   |   |   `-- services.php                           # サービスプロバイダー情報
|   |   |-- app.php                                    # アプリケーションの起動設定
|   |   `-- providers.php                              # サービスプロバイダー登録
|   |-- config/                                        # Laravel の各種設定
|   |   |-- app.php                                    # アプリケーション全般
|   |   |-- auth.php                                   # 認証
|   |   |-- cache.php                                  # キャッシュ
|   |   |-- database.php                               # データベース
|   |   |-- filesystems.php                            # ファイル保存先
|   |   |-- logging.php                                # ログ出力
|   |   |-- mail.php                                   # メール送信
|   |   |-- queue.php                                  # キュー処理
|   |   |-- services.php                               # 外部サービス
|   |   `-- session.php                                # セッション
|   |-- database/                                      # DB マイグレーション・初期データ
|   |   |-- factories/                                 # テスト用データ生成
|   |   |   `-- UserFactory.php                        # ユーザーのテストデータ
|   |   |-- migrations/                                # データベース構造の変更履歴
|   |   |   |-- 0001_01_01_000000_create_users_table.php # users テーブル
|   |   |   |-- 0001_01_01_000001_create_cache_table.php # cache テーブル
|   |   |   `-- 0001_01_01_000002_create_jobs_table.php # jobs テーブル
|   |   |-- seeders/                                   # 初期データ投入
|   |   |   `-- DatabaseSeeder.php                     # シーダーの起点
|   |   `-- .gitignore                                 # ローカル DB ファイルの除外設定
|   |-- lang/                                          # 翻訳・表示文言
|   |   |-- ja/                                        # 日本語の翻訳ファイル
|   |   |   |-- actions.php                            # 操作名
|   |   |   |-- auth.php                               # 認証メッセージ
|   |   |   |-- http-statuses.php                      # HTTP ステータス
|   |   |   |-- pagination.php                         # ページネーション
|   |   |   |-- passwords.php                          # パスワード関連
|   |   |   `-- validation.php                         # 入力検証メッセージ
|   |   `-- ja.json                                    # 日本語の翻訳辞書
|   |-- public/                                        # Web 公開ディレクトリ
|   |   |-- build/                                     # Vite のビルド成果物
|   |   |   |-- assets/                                # ビルド済み CSS・JavaScript
|   |   |   |   |-- app-DciKFhTV.css                   # ビルド済みスタイル
|   |   |   |   `-- app-DlcUhtFJ.js                    # ビルド済みスクリプト
|   |   |   `-- manifest.json                          # ビルド成果物の対応表
|   |   |-- .htaccess                                  # Apache 用アクセス設定
|   |   |-- favicon.ico                                # サイトアイコン
|   |   |-- index.php                                  # Laravel への入口
|   |   `-- robots.txt                                 # 検索エンジン向け設定
|   |-- resources/                                     # フロントエンドのソース
|   |   |-- css/                                       # CSS ソース
|   |   |   `-- app.css                                # アプリケーションのスタイル
|   |   |-- js/                                        # JavaScript ソース
|   |   |   `-- app.js                                 # アプリケーションのスクリプト
|   |   `-- views/                                     # Blade テンプレート
|   |       |-- auth/                                  # 認証画面
|   |       |   |-- confirm-password.blade.php         # パスワード確認画面
|   |       |   |-- forgot-password.blade.php          # パスワード再設定依頼画面
|   |       |   |-- login.blade.php                    # ログイン画面
|   |       |   |-- register.blade.php                 # 登録画面
|   |       |   |-- reset-password.blade.php           # パスワード再設定画面
|   |       |   `-- verify-email.blade.php             # メール確認画面
|   |       |-- components/                            # 再利用可能な Blade 部品
|   |       |   |-- application-logo.blade.php          # アプリケーションロゴ
|   |       |   |-- auth-session-status.blade.php      # 認証状態メッセージ
|   |       |   |-- danger-button.blade.php            # 危険操作ボタン
|   |       |   |-- dropdown-link.blade.php            # ドロップダウン内リンク
|   |       |   |-- dropdown.blade.php                 # ドロップダウン
|   |       |   |-- input-error.blade.php              # 入力エラー表示
|   |       |   |-- input-label.blade.php              # 入力ラベル
|   |       |   |-- modal.blade.php                   # モーダル
|   |       |   |-- nav-link.blade.php                 # ナビゲーションリンク
|   |       |   |-- primary-button.blade.php           # 主要ボタン
|   |       |   |-- responsive-nav-link.blade.php      # レスポンシブ用リンク
|   |       |   |-- secondary-button.blade.php         # 補助ボタン
|   |       |   `-- text-input.blade.php               # テキスト入力欄
|   |       |-- layouts/                               # 画面共通レイアウト
|   |       |   |-- app.blade.php                      # ログイン後のレイアウト
|   |       |   |-- guest.blade.php                    # ゲスト用レイアウト
|   |       |   `-- navigation.blade.php               # ナビゲーション
|   |       |-- profile/                               # プロフィール画面
|   |       |   |-- partials/                          # プロフィール画面の部品
|   |       |   |   |-- delete-user-form.blade.php     # アカウント削除フォーム
|   |       |   |   |-- update-password-form.blade.php # パスワード更新フォーム
|   |       |   |   `-- update-profile-information-form.blade.php # プロフィール更新フォーム
|   |       |   `-- edit.blade.php                     # プロフィール編集画面
|   |       |-- dashboard.blade.php                    # ダッシュボード
|   |       `-- welcome.blade.php                      # 初期表示画面
|   |-- routes/                                        # URL・コンソールのルート定義
|   |   |-- auth.php                                   # 認証ルート
|   |   |-- console.php                                # コンソールコマンドのルート
|   |   `-- web.php                                    # Web ルート
|   |-- storage/                                       # アプリの保存領域（フォルダ枠のみ）
|   |   |-- app/                                       # アプリが保存するファイル
|   |   |   |-- private/                               # 非公開ファイル
|   |   |   `-- public/                                # 公開ファイル
|   |   |-- framework/                                 # Laravel の実行時データ領域
|   |   |   |-- cache/                                 # キャッシュ領域
|   |   |   |   |-- data/                              # キャッシュデータ
|   |   |   |   `-- locks/                             # キャッシュロック
|   |   |   |-- sessions/                              # セッション領域
|   |   |   |-- testing/                               # テスト実行時の領域
|   |   |   `-- views/                                 # コンパイル済みビュー領域
|   |   `-- logs/                                      # ログ領域
|   |-- tests/                                         # 自動テスト
|   |   |-- Feature/                                   # 機能テスト
|   |   |   |-- Auth/                                  # 認証機能テスト
|   |   |   |   |-- AuthenticationTest.php             # 認証テスト
|   |   |   |   |-- EmailVerificationTest.php          # メール確認テスト
|   |   |   |   |-- PasswordConfirmationTest.php       # パスワード確認テスト
|   |   |   |   |-- PasswordResetTest.php              # パスワード再設定テスト
|   |   |   |   |-- PasswordUpdateTest.php             # パスワード更新テスト
|   |   |   |   `-- RegistrationTest.php               # ユーザー登録テスト
|   |   |   |-- ExampleTest.php                        # 機能テストの例
|   |   |   `-- ProfileTest.php                        # プロフィールテスト
|   |   |-- Unit/                                     # 単体テスト
|   |   |   `-- ExampleTest.php                        # 単体テストの例
|   |   `-- TestCase.php                               # テスト共通基底クラス
|   |-- .editorconfig                                  # エディター共通設定
|   |-- .env.example                                   # 環境設定のサンプル
|   |-- .gitattributes                                 # Git の属性設定
|   |-- .gitignore                                     # Laravel 側の除外設定
|   |-- .npmrc                                         # npm の設定
|   |-- AGENTS.md                                      # Laravel アプリ向け開発ガイド
|   |-- artisan                                        # Laravel の CLI
|   |-- CLAUDE.md                                      # AI 開発支援向けの案内
|   |-- composer.json                                  # PHP 依存関係・コマンド定義
|   |-- composer.lock                                  # PHP 依存関係の固定情報
|   |-- package-lock.json                              # npm 依存関係の固定情報
|   |-- package.json                                   # フロントエンド依存関係・コマンド定義
|   |-- phpunit.xml                                    # PHPUnit の設定
|   |-- postcss.config.js                              # PostCSS の設定
|   |-- README.md                                      # Laravel アプリの概要
|   |-- tailwind.config.js                             # Tailwind CSS の設定
|   `-- vite.config.js                                 # Vite の設定
|-- .gitignore                                         # リポジトリ共通の除外設定
|-- AGENTS.md                                          # AI エージェント共通ルール
|-- docker-compose.yml                                 # 開発コンテナの構成
|-- PROJECT_START_GUIDE.md                             # テンプレート複製後の開始手順
|-- README.md                                          # リポジトリ概要と起動方法
`-- SETUP_GUIDE.md                                     # Docker・Laravel の構築運用手順
```
