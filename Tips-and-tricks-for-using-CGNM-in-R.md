# RxODE package installation tips (Beginners may want to start here!)
1. GUI で自動生成された "rscript_CGNM_with_RxODEmodel" を開いて、１行ごと"Run" をクリック（全て指定してRunをすることも可能ですが、エラーが出た場合どこの段階でエラーになったのかが分かりづらいので、最初は１行ごとrunしていってください）。error が出ないかチェックする。(errors はConsole画面に表示される)
2. "object 'model' not found" と表示されたら RxODE() が動いていない可能性あり。→１行目~model=RxODE(model_text)を選択してRunし error再確認 (errorをネットで検索して解決を試みても良い)

`エラーパターン①`
PreciseSums のバージョン違い
→remove.packages("PreciseSums")
→install_version("PreciseSums", version = "0.4", repos = "http://cran.us.r-project.org")

`エラーパターン②`
コンパイラが gcc ではなく clang になっている

# 雑記
## やりがちなミス：Working directory の設置を忘れて、CGNM_logなどを紛失する。
Rにはworking directory　という観念があり、そこで指定したフォルダー内でsaveやloadを行う、なので、そのworking directory を間違えたところでスクリプトを走らせると、間違った計算結果のデータを読み込んでしまったり、また計算結果を意図せず上書きしてしまうことがある。ですのでworking directoryを確認してから作業を開始する必要があります。

## エラーをググると意外と解決策が載っている
プロのプログラマーも見たことがないエラーなどはエラーメッセージ（かその一部）をグーグルにコピペして調べるそうです。ユーザー数の多いRやRのパッケージ（例えばggplotやRxODE)は特にググると参考になる解決策が簡単に見つかります。あとggplotとかで例えばy-axisをログにしたいとかそういうのもグーグルに聞くと教えてくれます。（実はあおきもほとんどRやggplotのコマンド等を記憶しておらず、必要に応じてググっています。）

## CGNMを走らせるとよく見かけるlsodaのエラーメッセージ
CGNMを走らせると以下のようなエラーメッセージが大量に出てくることがあります

`unhandled error message: EE:lsoda -- at t = 10.0704 and step size _rxC(h) = 4.28305e-09, the error test failed repeatedly or with fabs(_rxC(h)) = hmin @(lsoda.c:886`

実はこれは想定内のエラーで計算は正常に進んでいてもこのエラーメッセージが出ます。それはなぜかというと、CGNMは通常広範囲の初期範囲から計算を始めます。その影響で、あり得ないようなパラメータコンビネーションでモデル評価（ODEを解く）ことを行うことがあり、そのせいでlsodaによるODE評価の数値計算がうまくいかずこのようなエラーメッセージが出ることがあります。ある一定数のモデル評価が破綻する前提でアルゴリズムをデザインし、実装していますのでこのエラーメッセージは出ても大丈夫だと思っていただいて大丈夫です。


