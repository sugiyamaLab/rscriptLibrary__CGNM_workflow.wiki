# RxODE package installation tips (Macでmodelが認識されないエラーが表示されるケース)
0. RxODE インストール方法; Consoleに以下を入力
install.packages("https://cran.r-project.org/src/contrib/Archive/RxODE/RxODE_1.1.5.tar.gz",repos=NULL, type="source")
1. GUI で自動生成された "rscript_CGNM_with_RxODEmodel" を開いて、１行ごと"Run" をクリック（全て指定してRunをすることも可能ですが、エラーが出た場合どこの段階でエラーになったのかが分かりづらいので、最初は１行ごとrunしていってください）。error が出ないかチェックする。(errors はConsole画面に表示される)
2. "object 'model' not found" と表示されたら RxODE() が動いていない可能性あり。→１行目~model=RxODE(model_text)を選択してRunし error再確認 (errorをネットで検索して解決を試みても良い)

`エラーパターン①`
gfortran が PC に入っていない (Rstudio の console に "gfortran:No such file or directory"と表示される)
→Rstudio の Terminal を使って gfortran, gcc をインストールする
http://www.compe.media.kyoto-u.ac.jp/syoseki/mac/mac-gfortran.html

`エラーパターン②`
PreciseSums のバージョン違い
→require(devtools)
→remove.packages("PreciseSums")
→install_version("PreciseSums", version = "0.4", repos = "http://cran.us.r-project.org")
こちらのリンク（https://cran.r-project.org/src/contrib/Archive/PreciseSums/）からversion0.4をPCにダウンロードして手動でRStudioにpackageをインストールしても良い。

`エラーパターン③`
コンパイラが gcc-11 ではなく clang になっている (以下 mac における対処)
1. terminalを開く→Run: which gcc→clang が出てきたら gcc の代わりにclangで動かそうとしている (https://www.nistara.net/post/compile-issues-r/)
2. terminal で brew を使えるようにする Run: /bin/bash (https://raw.githubusercontent.com/Homebrew/install/master/install.sh)
シェルをbashに変更できない場合はターミナルの設定あるいはmacの環境設定から変更できる(google検索すれば出てくる)
'chsh -s /bin/bash'を走らせればbashがインストールされるはず。終わったらcontrol + d でlogoutしてあげて、command + w でターミナルを終了。

3. brew install gcc@11 で gcc-11 をダウンロード
4. brew info gcc→version 確認→which gcc-11 (ver 11 の場合) で gcc-11 の場所を確認
→これが gcc-13 だと rxode　は動かないはず。
5. Run : which gcc-{1..100} 
gcc-11 の場所が表示されるはず。gcc-11 not found と書かれていれば gcc-11 はインストールされていない。
6. vi ~/.bashrc
alias gcc='/opt/homebrew/bin/gcc-11'
の２行をRunする。画面が切り替わってしまったら"Shift+Z"を2回押して元の画面に戻る。Run: ~/.bashrc
7.gcc --version を読み込んで gcc-11 が出てくることを確認できればOK



**ChatGPTによる回答 (コンパイラをgccにする方法)
find /opt/homebrew/ -name "libemutls_w*"
brew reinstall gcc
export LDFLAGS="-L/opt/homebrew/opt/gcc/lib/gcc/$(brew list --versions gcc | awk '{print $2}' | cut -d. -f1)/"
export CPPFLAGS="-I/opt/homebrew/opt/gcc/include"
export PATH="/opt/homebrew/bin:$PATH"
echo $LDFLAGS
echo $CPPFLAGS
export CC=/opt/homebrew/bin/gcc-14
export CXX=/opt/homebrew/bin/g++-14
export FC=/opt/homebrew/bin/gfortran
export F77=/opt/homebrew/bin/gfortran
export MAKE="make -j$(sysctl -n hw.logicalcpu)"
echo $CC
echo $CXX
mkdir -p ~/.R
nano ~/.R/Makevars
CC=/opt/homebrew/bin/gcc-14
CXX=/opt/homebrew/bin/g++-14
FC=/opt/homebrew/bin/gfortran
F77=/opt/homebrew/bin/gfortran
CXXFLAGS=-O2 -Wall -mtune=native
LDFLAGS=-L/opt/homebrew/Cellar/gcc/14.2.0_1/lib/gcc/current/gcc/aarch64-apple-darwin24/14/
cat ~/.R/Makevars


**以下参考リンク（特に上位２つ）

**http://www.compe.media.kyoto-u.ac.jp/syoseki/mac/mac-gfortran.html**

**https://psipsina.jp/note/mac/use_gcc.html**

https://stackoverflow.com/questions/58794036/what-where-is-the-r-makevars-file

https://heavywatal.github.io/rstats/config.html

https://www.meganii.com/blog/2019/12/03/how-to-install-an-older-version-of-a-homebrew-package/

これもよくまとまってます
**https://nishikiout.net/entry/2022/11/29/235406**
**https://qiita.com/DaikiSuyama/items/09f5aa399aad37783146**
**https://serip39.hatenablog.com/entry/2021/12/06/060000#%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89**

# 雑記
## やりがちなミス：Working directory の設置を忘れて、CGNM_logなどを紛失する。
Rにはworking directory　という観念があり、そこで指定したフォルダー内でsaveやloadを行う、なので、そのworking directory を間違えたところでスクリプトを走らせると、間違った計算結果のデータを読み込んでしまったり、また計算結果を意図せず上書きしてしまうことがある。ですのでworking directoryを確認してから作業を開始する必要があります。

## CGNMを走らせるとよく見かけるlsodaのエラーメッセージ
CGNMを走らせると以下のようなエラーメッセージが大量に出てくることがあります

`unhandled error message: EE:lsoda -- at t = 10.0704 and step size _rxC(h) = 4.28305e-09, the error test failed repeatedly or with fabs(_rxC(h)) = hmin @(lsoda.c:886`

実はこれは想定内のエラーで計算は正常に進んでいてもこのエラーメッセージが出ます。それはなぜかというと、CGNMは通常広範囲の初期範囲から計算を始めます。その影響で、あり得ないようなパラメータコンビネーションでモデル評価（ODEを解く）ことを行うことがあり、そのせいでlsodaによるODE評価の数値計算がうまくいかずこのようなエラーメッセージが出ることがあります。ある一定数のモデル評価が破綻する前提でアルゴリズムをデザインし、実装していますのでこのエラーメッセージは出ても大丈夫だと思っていただいて大丈夫です。

https://note.com/ash_coding/n/n88bb4f8584d5
<img width="795" alt="image" src="https://github.com/user-attachments/assets/fa49b1b6-d330-469a-962f-70d0da924466" />


