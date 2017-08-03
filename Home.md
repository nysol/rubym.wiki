# rubymパッケージ: 大規模なCSVファイルを高速に扱うためのrubyパッケージ

## 概要
本ライブラリは、Ruby上でCSVデータを効率的に扱うための関数、容易に並列処理を実現する関数、及びそれらに関連するユーティリティ関数を提供する。 
CSVデータの処理における主な関数として、CSVデータのシーケンシャルな読み込み関数(Mcsvin)、 および書き込み関数(Mcsvout)、 セル単位でのランダムアクセス(読み込みのみ)を可能とする 関数(Mtable)がある。 
いずれの関数もCSVの標準仕様である[RFC4180](http://www.ietf.org/rfc/rfc4180.txt)に概ね準拠しており カンマや改行を含む文字列も扱うことができる。 
並列処理としては、単一のマシン上での利用を前提としたmeach関数がある。配列クラスへのメソッドとして実装されており、each関数に準じた利用が可能である。さらにMPIが利用できるコンピュータクラスタでの利用を前提としたmeachiがあるが、これは[別パッケージ](https://github.com/nysol/meachi)として提供されている。

## インストール
### 要件
1) Ruby2.0以上
2) MCMD 3.0 ([ここから](https://github.com/nysol/mcmd)インストールする。)
3) ソースをダウンロードしてインストールする場合には、以下のruby開発関連パッケージ必要となる。gem installの場合は必要ない。


　

    $ sudo gem install ruby-dev # centosはruby-devel
    $ sudo gem install rake-compiler
    $ sudo gem install bundler

### gemによるインストール
    $ sudo gem install nysol

### ソースをダウンロードしてインストール

    $ git clone https://github.com/nysol/rubym.git
    $ cd rubym
    $ rake build
    $ sudo rake install

## チュートリアル

CSVデータの読み書きについての簡単な例を以下に示す。
まず、CSV書き込みクラスMcsvoutを使ってサンプルデータを作成する。
以下に示すスクリプトをを**scp1.rb**として保存する。
    require "nysol/mcmd"
    dat=[]
    dat << ["a",1,true]
    dat << ["a",2,false]
    dat << ["b",3,true]
    dat << ["b",4,false]
    MCMD::Mcsvout.new("f=a,b,c o=data.csv"){|oCSV|
    	dat.each{|record|
            oCSV.write(record)
        }
    }

実行すると、data.csvができているはずなので確認する。

    $ ruby scp1.rb
    $ cat data.csv
    