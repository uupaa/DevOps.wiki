このエントリでは git と git の使い方について説明します。 

# `.gitignore`

git にはリポジトリに含めないファイルパスやディレクトリパスを指定する機能 `.gitignore` があります。 

以下は簡単な `.gitignore` ファイルの例です。 このファイルをリポジトリのルートディレクトリに設置すると、 `dist` ディレクトリと `.DS_Store` ファイルが git の管理対象外となります。

```.gitignore
# ディレクトリを指定する
./dist       

# ファイルを指定する
.DS_Store
```

- `.gitignore` にはIDEが作成するテンポラリファイルやディレクトリ、リポジトリに含めないほうがよいファイル、秘匿すべきファイルのパスを記述します
- グローバルな無視設定を有効にするには `git config --global core.excludesfile ~/.gitignore_global` を実行し、 `~/.gitignore_global` を編集します。 `.gitignore_global` には `.gitignore` と同様の記述が可能です
    - https://github.com/github/gitignore/tree/master/Global を参考に `.gitignore_global` に必要な設定を追加します
    - 開発者はそれぞれ別のIDEを使って開発しているため、IDE用のテンポラリファイル等の開発者に固有の情報は `.gitignore_global` に記述してください

以下は Mac os における `.gitignore_global` の例です。

```.gitignore
# General
.DS_Store
Thumbs.db

# for Xcode
.*.swp
.clang_complete
*.xcodeproj/project.xcworkspace/
*.xcodeproj/xcuserdata/

# for IDEA
*/build/*
.idea/*
*.iml
/out/*
```

