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
```
$ sudo gem install ruby-dev # centosはruby-devel
$ sudo gem install rake-compiler
$ sudo gem install bundler
```

### gemによるインストール
```
$ sudo gem install nysol
```

### ソースをダウンロードしてインストール
```
$ git clone https://github.com/nysol/rubym.git
$ cd rubym
$ rake build
$ sudo rake install
```
## チュートリアル

CSVデータの読み書きについての簡単な例を以下に示す。

### CSVデータの書き込み: Mcsvout
まず、CSV書き込みクラスMcsvoutを使ってサンプルデータを作成する。
以下に示すスクリプトをを**scp1.rb**として保存する。
```
require "nysol/mcmd"
# 配列にデータを準備する。
dat=[]
dat << ["a",1,true]
dat << ["a",2,false]
dat << ["b",3,true]
dat << ["b",4,false]
# 保存するCSVデータの項目名をf=で指定し、o=でファイル名を指定する。
MCMD::Mcsvout.new("f=a,b,c o=data.csv"){|oCSV|
  # 行毎にwriteメソッドで書き出していく
  dat.each{|record|
    oCSV.write(record)
  }
}
```

実行すると、data.csvができているはずなので確認する。
#END#から始まる終了メッセージを表示したくなければ、環境変数KG_VerboseLevelに1をセットすることで、エラーメッセージ以外は表示されなくなる(次節参照)。

```
$ ruby scp1.rb 
#END# mcsvout f=a,b,c o=data.csv;  OUT=4; 2017/08/03 12:34:55
$ cat data.csv
a,b,c
a,1,1
a,2,0
b,3,1
b,4,0
```
### CSVデータの読み込み: Mcsvin
Mcsvinは、指定されたCSVファイルについて、eachメソッドにより一行ずつ読み込み、値をhash型として格納する。
値は全て文字列として読み込まれる。
以下に示すスクリプトをを**scp2.rb**として保存し実行する。
```
require "nysol/mcmd"
ENV['KG_VerboseLevel']="1" # 終了メッセージを表示させない
# 前節で作成したdata.csvを読み込み、項目bの合計を計算する。
MCMD::Mcsvin.new("i=data.csv"){|iCSV|
  p iCSV.names  # namesメンバーに項目名が配列で格納されている。
  sum=0
  iCSV.each{|flds|
    p flds # 各行がHashデータに格納されている。
    sum+=flds["b"].to_i
  }
  puts "sum=#{sum}"
}
```
実行結果は以下の通り。
```
$ ruby scp2.rb 
["a", "b", "c"]
{"a"=>"a", "b"=>"1", "c"=>"1"}
{"a"=>"a", "b"=>"2", "c"=>"0"}
{"a"=>"b", "b"=>"3", "c"=>"1"}
{"a"=>"b", "b"=>"4", "c"=>"0"}
sum=10
```
### キー指定を伴うCSVデータの読み込み: Mcsvin + k=
k=パラメータでキー項目を指定することで、キーブレイクの状態を得ることができる。
入力データはキー項目で自動的に並べ替えられた後に読み込まれる。
以下のスクリプトをscp3.rbとして保存し実行する。

```
require "nysol/mcmd"
MCMD::Mcsvin.new("k=a i=data.csv"){|iCSV|
  iCSV.each{|flds,top,bot|
		puts "flds=#{flds} top=#{top} bot=#{bot}"
  }
}
```
実行結果は以下の通り。
```
$ ruby scp3.rb 
flds={"a"=>"a", "b"=>"1", "c"=>"1"} top=true bot=false
flds={"a"=>"a", "b"=>"2", "c"=>"0"} top=false bot=true
flds={"a"=>"b", "b"=>"3", "c"=>"1"} top=true bot=false
flds={"a"=>"b", "b"=>"4", "c"=>"0"} top=false bot=true
#END# mcsvin i=data.csv k=a; IN=4; 2017/08/03 13:25:43
```

### キー指定を伴うCSVデータの読み込み: Mcsvin + k=
-arrayオプションを指定することで、データ行をHashではなく配列に読み込むことも可能であり、Hashに読み込むより2倍高速である。
以下のスクリプトをscp4.rbとして保存し実行する。

```
require "nysol/mcmd"
MCMD::Mcsvin.new("i=data.csv -array"){|iCSV|
  p iCSV.names
  iCSV.each{|flds|
    p flds
  }
}
```
実行結果は以下の通り。
```
$ ruby scp4.rb 
["a", "b", "c"]
["a", "1", "1"]
["a", "2", "0"]
["b", "3", "1"]
["b", "4", "0"]
#END# mcsvin -array i=data.csv; IN=4; 2017/08/03 13:34:02
```
