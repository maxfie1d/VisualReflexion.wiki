# 使い方

Ubuntu 18.04 で確認しました。

# 使用ツール

- srcML https://github.com/MaxfieldWalker/srcml-fork
- srcSlice https://github.com/MaxfieldWalker/srcslice-fork
- Visual Reflexion https://github.com/MaxfieldWalker/VisualReflexion

## srcML

### 依存ライブラリのインストール

1. Boost のインストール

```bash
$ mkdir -p ~/downloads
$ cd ~/downloads
$ wget https://dl.bintray.com/boostorg/release/1.65.1/source/boost_1_65_1.tar.gz
$ tar xzf boost_1_65_1.tar.gz
$ cd boost_1_65_1
$ ./bootstrap.sh
$ ./b2 link=static cxxflags="-fPIC -std=c++11 -static -Wl,--whole-archive" --prefix=$HOME/oss/boost_1_65_1 threading=multi install
```

ビルド完了後、以下の環境変数を設定してください。`source ~/.bashrc`などして反映させるのを忘れずに。

```
export BOOST_ROOT=$HOME/oss/boost_1_65_1
export CPLUS_INCLUDE_PATH=$CPLUS_INCLUDE_PATH:$HOME/oss/boost_1_65_1/include
export LD_LIBRARY_PATH=$HOME/oss/boost_1_65_1/lib
```

2. その他のライブラリのインストール

```bash
$ sudo apt install \
  gcc \
  g++ \
  libxml2-dev \
  libxslt1-dev \
  libarchive-dev \
  antlr \
  libantlr-dev \
  libcurl4-openssl-dev \
  libssl-dev
```

(Ubuntu 18.04 の場合、Python 2 もインストールします。)

```bash
$ sudo apt install python-minimal
```

### ビルド方法

```bash
$ mkdir -p ~/github && cd ~/github
$ git clone https://github.com/MaxfieldWalker/srcml-fork
$ cd srcml-fork
$ mkdir build
$ cd build
$ cmake ..
$ make clean
$ make
```

`build/bin/srcml`が生成されていたら成功。パスを通しておく。

```bash
$ srcml --version
libsrcml Version Number 0.9.5
srcml Version Number 9005
libarchive Version 3002002
```

## srcSlice-fork

### 依存ライブラリのインストール

1. google test のインストール

```bash
$ mkdir -p ~/oss && cd ~/oss
$ git clone https://github.com/google/googletest.git
$ cd googletest/googletest
$ mkdir build && cd build
$ cmake .. && make
```

2. その他のライブラリのインストール

```bash
$ sudo apt install \
  libspdlog-dev \
  libxml2-dev
```

### ビルド方法

```bash
$ mkdir -p ~/github && cd ~/github
$ git clone --recursive https://github.com/MaxfieldWalker/srcslice-fork.git
$ cd srcslice-fork
$ sh build-release.sh
```

`build-release/bin/srcSlice`が生成されていたら成功。パスを通しておく。

```bash
$ srcslice
Useage: srcSlice input_file.xml
```

## Visual Reflexion

### Gradle(ビルドツール)のインストール

```bash
$ sudo add-apt-repository ppa:cwchien/gradle
$ sudo apt update
$ sudo apt upgrade gradle
```

## Oracle JDK のインストール

```bash
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt update
$ sudo apt install oracle-java8-installer
$ sudo apt install oracle-java8-set-default
```

ターミナルを再起動して完了。

### ビルド方法

```bash
$ mkdir -p ~/github && cd ~/github
$ git clone https://github.com/MaxfieldWalker/VisualReflexion.git
$ cd VisualReflexion
$ gradle fatJar
```

`build/libs/visual-reflexion~.jar`が生成されていたら成功。必要な場所にコピーしておく。

# 解析手順

## ソースコードをパックする

\$ tar czvf source.tar.gz <source code dir>

> 出力: source.tar.gz

## srcML で処理する

\$ srcml --position --src-encoding utf8 source.tar.gz -o source.tar.gz.xml

> 出力: source.tar.gz.xml

## srcSlice で srcML の出力を処理する

\$ srcslice source.tar.gz.xml > source.tar.gz.xml.json

> 出力: source.tar.gz.xml.json

## VisualReflexion で srcSlice の出力を処理する

\$ java -jar visual-reflexion.jar <source.tar.gz.xml.json> <settings.json>

> 出力: モジュール間データフロー図 (DOT 形式)

http://viz-js.com/ で簡単に確認できます。
