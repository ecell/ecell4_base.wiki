# Python3 について

- python.orgのpython3.5はbuild環境が古いので避ける

# whl作成に必要な編集
- whlを作らない場合はこの処理は必要ない
- py3のcythonのc++ compilerのcallの仕方だとSTLのunordered_mapを見つけることができない
- 手でecell4/core/config.hに下記の変更を行う

```
/* #define HAVE_UNORDERED_MAP 1 */
/* #define HAVE_STD_HASH 1 */
```







