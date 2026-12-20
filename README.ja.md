[English](README.md) · 日本語

研究者向けウェブサイトを作るためのGitHub Pagesテンプレートです。[Stuart Geiger](https://github.com/staeiou) が [Minimal Mistakes Jekyll Theme](https://mmistakes.github.io/minimal-mistakes/) をフォークし、その後フォーク関係を解除しました。元のテーマは © 2016 Michael Rose で、MITライセンスで公開されています。[ライセンス](LICENSE.md)

上流のテンプレートでは主な不具合が修正されています。テンプレートやテーマを改善したい場合は、Issueやプルリクエストを利用できます。

### 依存関係に関する上流の注記

元のREADMEでは、依存関係に関するセキュリティ通知が届いた場合の手順として、`Gemfile.lock` の削除を案内しています。

# セットアップ

1. GitHubアカウントを作成し、メールアドレスを確認します。
2. [Academic Pagesのリポジトリ](https://github.com/academicpages/academicpages.github.io) を右上の「Fork」からフォークします。
3. リポジトリのSettingsで名前を `[GitHubユーザー名].github.io` に変更します。この名前がサイトのURLになります。
4. サイト共通の設定を編集し、本文とメタデータを作成します。[設定変更の例](http://archive.is/3TPas) · [サンプルサイト](https://getorg-testacct.github.io)
5. PDFやZIPなどを `files/` に置きます。たとえば `files/example.pdf` はサイトの `/files/example.pdf` で公開されます。
6. リポジトリ設定のGitHub Pages欄で状態を確認します。
7. 必要に応じて、`markdown_generator` のJupyter NotebookやPythonスクリプトを使い、TSVから論文や発表のMarkdownを生成できます。

詳しくは [Academic Pages](https://academicpages.github.io/) を参照してください。

## ローカルで動かす

1. リポジトリをクローンし、上記の設定を行います。
2. Rubyの開発用パッケージ、Bundler、Node.jsをインストールします。例は `sudo apt install ruby-dev ruby-bundler nodejs` です。
3. `bundle clean` で不要な依存パッケージを整理します。
4. `bundle install` でRubyの依存パッケージをインストールします。元の手順では、エラーが出る場合は `Gemfile.lock` を削除して再実行するよう案内しています。
5. `bundle exec jekyll liveserve` でHTMLを生成し、`localhost:4000` で表示します。ファイルを変更すると再ビルドされ、ページが更新されます。

## 更新履歴

カスタマイズしたテンプレートに上流の変更を取り込むと、マージ競合が起きることがあります。元のREADMEでは、YAML設定とMarkdownを手元に控えてフォークし直す方法と、必要な変更を手動で適用する方法を挙げています。

上流のコード変更は、[「code change」ラベル付きのクローズ済みIssue](https://github.com/academicpages/academicpages.github.io/issues?q=is%3Aclosed%20is%3Aissue%20label%3A%22code%20change%22%20) から確認できます。各Issueには関連コミットや差分へのリンクがあり、取り込む変更を確認できます。
