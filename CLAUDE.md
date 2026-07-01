# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## このプロジェクトについて

Clock_Flashcards（とけい学習フラッシュカード）は、子供向けにアナログ時計の読み方を学習させる日本語の単一ページ Web アプリです。HTML・CSS・JavaScript のすべてが `index.html` 1ファイルにまとまっており、ビルドツールやフレームワークは使用していません。ブラウザで直接開くか、静的ファイルとして配信するだけで動作します。

## コマンド

`package.json` の scripts は空なので、ビルド／起動コマンドはありません。動作確認は `index.html` をブラウザで直接開くだけです。

テストは Playwright を使用しています。
```
npx playwright test              # 全テストを実行
npx playwright test --ui         # インタラクティブUIモードで実行
npx playwright show-report       # 実行後にHTMLレポートを表示
```
`tests/example.spec.js` は Playwright のテンプレートがそのまま残っている状態で（playwright.dev をテストしており、このアプリ自体はテストしていない）、実質的なテストはまだ無いものとして扱ってください。また `playwright.config.js` には `webServer` の設定が無いため、このアプリをテストする場合はテスト側で `file:///.../index.html` を開くなど、自前でページを用意する必要があります。

`.github/workflows/playwright.yml` により、`main`/`master` への push・PR 時に CI で Playwright テストが実行されます。

## アーキテクチャ（すべて `index.html` 内）

**状態管理**: `currentLevel`、`currentHour`、`currentMinute`、`isShowingAnswer` や、表示切り替え用の `useKanji`／`showZeroMinutes`／`show24hAns`／`show24hVisual`／`showOuterMin` など、少数のグローバル変数（`let`）だけで状態を管理しています。フレームワークやストアは無く、`document.getElementById` による直接的な DOM 操作で画面を更新しています。

**時計の描画**: 時計盤・針は SVG で手動生成しています（`setupClockVisuals()`）。目盛り・数字・任意表示の24時間内側数字・任意表示の外側5分刻み数字・時針/分針のグループを、440×440 の viewBox（中心 (220,220)）上に生成します。`renderClockHands()` は針の `<g>` グループに `transform="rotate(...)"` を設定して回転させるだけです。針はマウス・タッチでドラッグ操作も可能で（`startDrag`/`dragMove`/`endDrag`）、ポインタ位置から角度を計算して `currentHour`/`currentMinute` をリアルタイム更新します。

**クイズの流れ**: `nextQuestion()` が `currentLevel`（1=正時のみ、2=30分のみ、3=5分刻み、4=1分刻み）に応じてランダムに時刻を出題します（時は毎回1〜12からランダム）。答えボタン（PC は `btnAns`、モバイルは `btnAnsMobile` の1つのボタン）を押すたびに `handleAnswerClick()` が「答えを表示する（`showAnswer()`）」と「次の問題に進む（`nextQuestion()`）」を交互に切り替え、`setAnswerButtonState()` によりボタンの色・ラベルも連動して変化します（緑「こたえ」⇔グレー「つぎへ」）。時計の円の**外側の背景をクリックしても同じ `handleAnswerClick()` が呼ばれる**ようになっており（スクリプト末尾の `document.addEventListener('click', ...)`）、時計の内側かどうかは円の中心・半径からの距離判定で除外しています。また針をドラッグ開始すると `isShowingAnswer` が強制的にリセットされ、答え表示前の状態（緑ボタン）に戻ります。`show24hAns`（24時間表記の併記）がONのときは `showAnswer()` が答え文字列を「12じ 45ふん (24じ 45ふん)」のように**1行**で組み立てます。`showAnswer()` は文字列を書き換えた直後に必ず自分で `positionQuestionText()` を呼んでいる点が重要です（呼び忘れると、直前の問題文用に決まっていた文字サイズのまま新しい文字列が描画され、枠からはみ出します）。

**レイアウト計算**: `adjustLayout()` と `positionQuestionText()` が、ヘッダー下から使える縦方向のスペースを6等分し（上5/6=時計エリア、下1/6=問題文エリア）、CSS のグリッド／フレックスだけに頼らずピクセル単位で時計SVGと問題文表示エリアのサイズを計算します。文字がはみ出す場合はフォントサイズを縮める処理をループで行います。この2つの関数は読み込み時・リサイズ時・表示更新のたびに実行されるため、レイアウトを変更する際は両方をセットで確認してください。

問題文エリアのフォントサイズ自動縮小（`positionQuestionText()` 内の `while` ループ）にも注意点があります（過去に発生した不具合の再発防止のため）:
- `#questionText` は `border: 3px solid ...` を持つため、収まっているかどうかの判定は必ず `q.clientHeight` / `q.clientWidth`（実際に見える内側のサイズ）と比較すること。外枠のサイズ（`areaHeight` や `q.style.width` の値）とそのまま比較すると、境界線の太さ分だけ判定がずれ、文字が数px はみ出したまま「収まった」と誤判定します。
- `showAnswer()` のように `questionText.innerHTML` を書き換える処理は、書き換えた後に必ず `positionQuestionText()` を呼び直すこと。呼び忘れると、直前に表示していた文字列用のフォントサイズ・折り返し設定がそのまま残り、新しい文字列（特に長さが変わる場合）がはみ出します。

時計サイズの計算には以下の注意点があります（過去に発生した不具合の再発防止のため）:
- 時計の SVG は正方形の viewBox（440×440）を `preserveAspectRatio="xMidYMid meet"` で表示しているため、**高さだけでなく横幅の制約も明示的に考慮する必要があります**。`adjustLayout()` は PC/スマホの状態から実際に使える横幅（`reservedRight` を差し引いた値）を直接計算し、時計の高さがそれを超えないようクランプします。DOM の `getBoundingClientRect()` 幅を実測すると、`mainContainer` の `padding-right` 更新タイミングとズレて古い値を読んでしまうことがあるため、実測ではなく計算値を使っています。
- 時計の中心は「上5/6エリアのちょうど中央（`clockCenterY = clockAreaHeight / 2`）」に来るよう、最終的な時計サイズ（横幅クランプ後）が確定してから `clockTop` を逆算しています。上端基準で位置を決めると、クランプの有無で中心がずれるため、必ず中心基準で計算してください。
- `.clock-box` に CSS 側で `max-height` 等の固定値を追加しないこと。PC・スマホ共通で `adjustLayout()` の計算結果がそのまま高さになる設計です（過去にスマホ用メディアクエリに `max-height: 48vh` が残っており、時計が画面いっぱいに表示されない不具合の原因になりました）。

なお `updateDebugOverlay()` はクリック可能領域を可視化する開発用のデバッグオーバーレイ関数ですが、対象の `#debugSvg` 要素自体は HTML 上に存在しないため、現状は実質的に何も描画しない死んだコードです（6分割の目安線を描画していた `#sixGrid` は、ユーザーに見えてしまう不具合だったため削除済みです）。

**レスポンシブ対応**: PC 表示では画面右側に開閉式の `.sidebar`（レベルボタン・答えボタン・表示オプションのスイッチ）があり、`setSidebarState()` で開閉します。768px 未満ではサイドバーが非表示になり、代わりに固定の `.bottom-nav` バーが表示され、表示オプションのスイッチは `#settingModal`（モーダル）に移動します。新しい表示オプションを追加する場合は、PC側のスイッチとモーダル側のスイッチの両方を同じ同期関数（例: `syncLanguageDisplay()`）に紐付ける必要があります。

**キーボードショートカット**: Space／Enter／→キーで `handleAnswerClick()` を実行し、数字キー `1`〜`4` で `changeLevel()` を呼び出します。`header` や `.sidebar` にフォーカスがある場合やフォーム要素にフォーカスがある場合はこれらのショートカットが無効化されます（スクリプト末尾付近の `keydown` リスナー参照）。これはヘッダー・サイドバー自体のフォーカス処理と競合しないようにするためです。

**ヘルプ画面**: `#helpModal` には2つのタブがあります。子供向けの平易な説明（`paneChild`）と、先生・保護者向けの説明（`paneTeacher`、レベル別出題ルールの表を含む）です。出題ルールやボタンの挙動を変更した場合は、`paneTeacher` 内の該当する説明（`.level-table` など）も合わせて更新してください。

## 参考資料

`GuideLines/` フォルダには、文部科学省の教育ガイドラインと Web アクセシビリティ入門の、日本語PDF2点が含まれています。これはアプリの教育設計・アクセシビリティ設計の背景資料であり、実行されるコードではありません。
