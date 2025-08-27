# Laravel Lesson レビュー①

## Todo一覧機能

### Todoモデルのallメソッドで実行しているSQLは何か
* SELECT * FROM todos WHERE deleted_at IS NULL

### Todoモデルのallメソッドの返り値は何か
* Collectionクラスのインスタンス

### 配列の代わりにCollectionクラスを使用するメリットは
* Collectionクラスには多くのメソッドが用意されているため、配列に比べてできることが多い。

### view関数の第1・第2引数の指定と何をしているか
* 第１引数：画面に表示したいblade関数
* 第２引数：渡したいデータ（連想配列型）

### index.blade.phpの$todos・$todoに代入されているものは何か
* $todos：Controllerにて取得したCollectionインスタンス
* Collectionインスタンスに格納されているTodoインスタンスのうち一つ

## Todo作成機能

### Requestクラスのallメソッドは何をしているか
* 全ての入力データを連想配列として取得し、フォームから送信された値を一括で取得している

### fillメソッドは何をしているか
* 連想配列の形式で値を指定することで、複数のカラムに値をセットし、フォームの値（$request）を簡単に保存できる

### $fillableは何のために設定しているか
* 一括代入には悪意あるユーザから攻撃を受けるという脆弱性があるため、代入可能なプロパティを制限している

### saveメソッドで実行しているSQLは何か
* INSERT INTO todos (content) VALUES ("' . $content . '")

### redirect()->route()は何をしているか
* ルート定義で設定されているURLにリダイレクトしている。

## その他

### テーブル構成をマイグレーションファイルで管理するメリット
* SQLを知らなくても、PHPコードでテーブル操作ができるため学習コストが不要。
* マイグレーションファイルをGitで共有することで、開発者全員が同じテーブルを作成できる。

### マイグレーションファイルのup()、down()は何のコマンドを実行した時に呼び出されるのか
* up() php artisan migrateコマンド
* down() php artisan migrate:rollback

### Seederクラスの役割は何か
* テスト用の初期データを投入する役割。

### route関数の引数・返り値・使用するメリット
* 引数：ルート名
* 返り値：URL
* メリット：可読性の向上、URLに変更があっても、一点修正するだけで完了することによる保守性の向上。

### @extends・@section・@yieldの関係性とbladeを分割するメリット
* @extends：子Bladeが継承する親Bladeを指定
* @Section：子Bladeが@Sectionで囲った部分を親Bladeに渡す
* @yield：親Bladeが子Bladeから受け取った部分を挿入
* メリット：重複するコードを共通化して再利用できるようになるため、保守性が向上する。

### @csrfは何のための記述か
* CSRF対策のための記述。トークンが含まれたinputタグがhiddenタイプで生成される。

### {{ }}とは何の省略系か
* <?= htmlspecialchars(...) ?>の省略形。{!! $変数 !!}だとエスケープ処理がされない。