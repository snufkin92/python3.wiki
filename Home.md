Welcome to the python3 wiki!

[Jupyter Note Tips](https://github.com/snufkin92/python3/wiki/Jupyter-Note-Tips)  
[Pandas](https://github.com/snufkin92/python3/wiki/Pandas)

# pipで一括アップデート
`pip list --outdated | tail -n +3 | awk '{print $1}' | xargs sudo pip install -U pip`

# macへのcaretインストール
macの標準コンパイラがclangであり、clangは並列コンピュティングapiであるOpenMPに対応していない事が原因っぽい。

R studioにはコンパイラーに関する設定ファイルがあるので、そこでclangからOpenMPを扱えるコンパイラー（最新のgcc等）に切り替えればインストール出来た。

具体的にはRのインストール先にある　Makeconf というファイルを下記のように修正すればインストール出来ました。

`修正前　CXX = clang++`  
`修正後　CXX = gccへのパス（例：/usr/local/bin/g++-8）`

参考）https://cran.r-project.org/bin/macosx/RMacOSX-FAQ.html