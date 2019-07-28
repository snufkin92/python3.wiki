Welcome to the python3 wiki!

[Jupyter Note Tips](https://github.com/snufkin92/python3/wiki/Jupyter-Note-Tips)  
[Pandas](https://github.com/snufkin92/python3/wiki/Pandas)

# pipで一括アップデート
`pip list --outdated | tail -n +3 | awk '{print $1}' | xargs sudo pip install -U pip`

# Anacondaのアンインストール
参考：https://weblabo.oscasierra.net/python-anaconda-uninstall-macos/
## Anacondaのインストールディレクトリ（CONDA_PREFIX）の確認  
`env | grep CONDA`  
> CONDA_SHLVL=0  
> CONDA_BACKUP_HOST=x86_64-apple-darwin13.4.0  
> CONDA_BUILD_SYSROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX**.**.sdk  
> CONDA_PREFIX=/Users/***/.pyenv/versions/anaconda3-5.1.0  
> _CONDA_PYTHON_SYSCONFIGDATA_NAME=_sysconfigdata_x86_64_apple_darwin13_4_0  
> CONDA_DEFAULT_ENV=root  

## Anaconda への Path を追加している記述の確認
`cat ~/.bash_profile`  
> added by Anaconda3 5.3.1 installer  
> conda init  

のような記述がなければOK

## anaconda-cleanのインストールと実行
`conda install anaconda-clean`  

自分の環境ではrootユーザで作成されているディレクトリがありの権限不足で失敗する場合があるので、下記コマンドで一括権限付与（削除するから構わない）  
`sudo chmod -R 777 /Users/***/.pyenv/versions/anaconda3-5.1.0/lib/python3.6/site-packages`

`anaconda-clean: command not found`  
が出た場合は、シェルを再起動  
`exec $SHELL -l`  

> Delete .anaconda? (y/n): y  
> Backup directory: /Users/***/.anaconda_backup/20YY-MM-DDThhmmss    
> Delete .astropy? (y/n): y  
> Delete .conda? (y/n): y  
> Delete .condarc? (y/n): y  
> Delete .ipynb_checkpoints? (y/n): y  
> Delete .ipython? (y/n): y  
> Delete .jupyter? (y/n): y  
> Delete .matplotlib? (y/n): y  

とyを連打。Backup directoryにバックアップが作成されているので、これも削除  

`rm -rf /Users/***/.anaconda_backup/20YY-MM-DDThhmmss`  

## Anaconda3 ディレクトリの削除
CONDA_PREFIXで確認したディレクトリを削除する。  
`rm -rf /Users/***/.pyenv/versions/anaconda3-5.1.0`

## pyenvの再インストール
参考：https://qiita.com/yasudadesu/items/1177aa93229e7c4b7a45  
`python -V`  
を実行すると
> pyenv: version `anaconda3-5.1.0' is not installed  
と表示されるのでpyenvをanacondaに依存しない形で再インストール

### pythonのインストール先を確認
`which python`  
> /Users/***/.pyenv/shims/python  
で確認し、pyenv以下を削除  
`rm -rf /Users/***/.pyenv`  

### pyenv-virtualenvのアンインストール
`brew uninstall pyenv-virtualenv`
`brew uninstall pyenv`  

### pyenvの再インストール
`brew install pyenv`  

pyenv-virtualenv使わねーよ！と思うも  
> pyenv: no such command `sh-activate'  
とpyenv-virtualenv由来のエラーが出るので
`brew install pyenv-virtualenv`

### pythonのインストール
`pyenv install 3.7.4`  

> checking whether the C compiler works... no

なんか分からんが、
`xcode-select --install`

実行後に再インストールすると、無事、pythonがインストールされた。

## 仮想環境作成

### pthonのバージョンを切り替え
`pyenv versions`  

>* system (set by /Users/***/.pyenv/version)  
>  3.7.4  

macは2系(system)を使いたがるので、3.7.4に切り替え。  
`pyenv global 3.7.4`  

`python -V`  
> Python 3.7.4  

切り変わってくれた。

### 仮想環境作成
pycharm使うし、dockerあれば、いらないかなっと・・・
# macへのcaretインストール
macの標準コンパイラがclangであり、clangは並列コンピュティングapiであるOpenMPに対応していない事が原因っぽい。

R studioにはコンパイラーに関する設定ファイルがあるので、そこでclangからOpenMPを扱えるコンパイラー（最新のgcc等）に切り替えればインストール出来た。

具体的にはRのインストール先にある　Makeconf というファイルを下記のように修正すればインストール出来ました。

`修正前　CXX = clang++`  
`修正後　CXX = gccへのパス（例：/usr/local/bin/g++-8）`

参考）https://cran.r-project.org/bin/macosx/RMacOSX-FAQ.html