# MODENOTE 開発メモ

最終更新：2026年12月11日

## 全体のしくみ

MODENOTEは1つのプログラム（index.html）で、開いた場所を見分けて、同期・文字起こし・ファイル保存のつなぎ先を自動で切り替えます。機能を1つ足せば、Claude版とウェブ版の両方に入ります。

![MODENOTEのしくみ：1つのプログラムが、開いた場所でつなぎ先を切り替える](architecture.png)

Claude版とウェブ版のデータは別々で、互いには同期しません。普段使うのはウェブ版です。

## 置き場所とアドレス

MODENOTEのプログラムは index.html の1ファイルで、同じものをClaude版とGitHubに置いています。

| 何 | アドレス | 使いみち |
| --- | --- | --- |
| ウェブ版（本番） | https://takashi999-creator.github.io/MODENOTE/ | 普段使う。人に教えるのはこのアドレス |
| GitHubのリポジトリ | https://github.com/takashi999-creator/MODENOTE | プログラムの置き場所（mainブランチ） |
| GitHub Pagesの設定 | https://github.com/takashi999-creator/MODENOTE/settings/pages | 公開のオン・オフ |
| Firebaseのプロジェクト | https://console.firebase.google.com/project/modenote-3e48f | ログインとデータ保存の設定 |
| Google Cloud（Calendar API） | https://console.cloud.google.com/apis/library/calendar-json.googleapis.com?project=modenote-3e48f | Googleカレンダーを読む許可 |
| Claude版（試作） | https://claude.ai/artifact/8CL1k3GJoSLh7vyp8VLoMg | 新機能を試す作業台 |

**リポジトリの中身**

- index.html：アプリ本体（画面・機能・つなぎ先のすべて）
- manifest.webmanifest：ホーム画面に追加したときの名前・色・アイコン
- sw.js：電波がなくても開けるようにする仕組み。更新のたびに中の番号（modenote-v9 など）を上げる
- icon-192.png、icon-512.png、icon-maskable-512.png、apple-touch-icon.png、favicon.png：アイコン
- firestore.rules：Firestoreのルールの控え
- README.md：リポジトリの説明

## Firebaseの設定記録

Firebaseプロジェクト「modenote」（ID：modenote-3e48f、Sparkプラン）を、2026年12月11日に次のように設定しました。やり直すときや、別のアプリで同じことをするときの手順書です。

1. **プロジェクト作成**：console.firebase.google.com で作成。Geminiとアナリティクスはオフ
2. **Googleログイン**：セキュリティ → Authentication → ログイン方法 → Google を有効
3. **承認済みドメイン**：Authentication → 設定 → 承認済みドメインに takashi999-creator.github.io を追加（これがないとウェブ版でログインできない）
4. **Firestore**：Database と Storage → Firestore → データベースを作成。Standard、場所は asia-northeast1（東京）、本番環境モード。バックアップは設定しない（有料プランが必要なため）
5. **ルール**：Firestore → ルールを下のものにして公開
6. **ウェブアプリ登録**：プロジェクトの概要 → ＋ アプリを追加 → \</>。出てきた firebaseConfig を index.html の FIREBASE\_CONFIG に入れた
7. **Calendar API**：Google Cloudで Google Calendar API を有効にした（最初に利用規約への同意が出る）

**Firestoreのルール**（ログインした本人だけが自分のデータを読み書きできる）

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/docs/{doc} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

**データの形**：各人のデータは users/（ユーザーID）/docs の下に入る。予定・TODO・趣味の記録は1件ずつ「i（ID）」という文書、モード設定・推しリスト・ケンカ記録などはまとめて「meta」という文書。消した予定は「消した印」だけ残して、ほかの端末にも消えるようにしている。

firebaseConfigのapiKeyは、公開してもよい種類のものです。データを守っているのは上のルールです。

## 無料のままでいるための注意

Sparkプランのままで、カードを登録していなければ請求は来ません。無料の量を超えても、その日の同期が止まるだけです。

- FirebaseやGoogle Cloudの「Blazeにアップグレード」「無料トライアルを開始」「お支払い情報を追加」は押さない
- Google Cloudの300ドル分の無料クレジットの案内も、カード登録が前提なので使わない
- Firebaseの「Storage」は使わない。写真を置く場所で、今はBlazeプランでないと使えない
- Firestoreの自動バックアップも使わない（同じくBlazeが必要）。控えはMODENOTEの「バックアップ」のコピーで取る

将来、写真も同期したくなったらBlazeプランへの切り替えが必要です。そのときは、Google Cloudで予算アラート（例：月100円）を先に設定しておくと安心です。

## 更新のしかたと残っている課題

**更新のしかた**

1. Claudeに直したいことを頼む。Claude版で動きを確かめる
2. 同じ index.html をGitHubに入れてもらう（sw.js の番号も上げる）
3. 1〜2分でウェブ版に反映。古い画面なら再読み込み

自分で直すときは、GitHubのリポジトリで index.html を開き、鉛筆マークで編集して「Commit changes」を押します。

**残っている課題**

| 課題 | 状態・やり方 |
| --- | --- |
| 写真・ファイルの同期 | 今回はやらない。やるならBlazeプラン（カード登録）とCloud Storageが必要 |
| 推しの情報を自動で集める | 自前のサーバーが必要。今は検索リンクとワンタップ追加で対応 |
| Googleカレンダーのつながり | 1時間ごとに切れる。自動でつなぎ直すには自前のサーバーが必要 |
| Googleの「確認されていません」表示 | 自分だけならそのままでよい。大勢に公開するときはGoogleの審査が必要 |
| ホーム画面のアイコンからのログイン | iPhoneではうまくいかないことがある。最初のログインはブラウザで |
| Claude版とウェブ版のデータ | 同期していない。移すときはバックアップのコピーと復元で |
| App Store・Google Playへの公開 | 未着手。反応を見てから検討 |
