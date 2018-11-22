Welcome to the python3 wiki!

[Jupyter Note Tips](https://github.com/snufkin92/python3/wiki/Jupyter-Note-Tips)  
[Pandas](https://github.com/snufkin92/python3/wiki/Pandas)

# pipで一括アップデート
`pip list --outdated | tail -n +3 | awk '{print $1}' | xargs sudo pip install -U pip`