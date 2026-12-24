# Font Subsetter

[sfntly](https://github.com/googlefonts/sfntly) と [IKVM](https://github.com/ikvmnet/ikvm) を用いてフォントをサブセット化する C# ライブラリー。

IKVM プロジェクトでは、IKVM でコンパイルされた FOSS Java ライブラリーを[再配布しないことを推奨している](https://github.com/ikvmnet/ikvm?tab=readme-ov-file#notice-to-project-owners)が、パッケージには含めている。

## 使い方

```cs
// Create subset font (font family name: "BIZ UDPGothic+subset")
byte[] fontBytes = await File.ReadAllBytesAsync("Fonts/BIZUDPGothic-Regular.ttf");
List<byte[]> subsetFonts = FontSubsetter.SubsetFonts(fontBytes, "こんにちは", suffix:"subset");
```

## 制限

* TTF 形式のみ（バリアブルフォント未対応）

## 仕様

* サブセット化したフォントのファミリー名を「{元のファミリー名}+{suffix}」に変更する。[Name ID](https://learn.microsoft.com/en-us/typography/opentype/spec/name#name-ids) = 1, 16 の値を変更する。
* サブセット化したフォントの PostScript 名を「{タグ}+{元の PostScript 名}」に変更する。[Name ID](https://learn.microsoft.com/en-us/typography/opentype/spec/name#name-ids) = 6 の値を変更する。
  * タグは suffix とサブセットに含める文字のハッシュから生成する大文字6文字（PDF 仕様のフォントサブセット接頭辞）。SkiaSharp は PostScript 名を PDF の `/BaseFont` にそのまま使うため、複数の PDF を結合しても別々のサブセットが同名になりにくくなる。
  * タグは 26^6 通りのため衝突はあり得る（例: 62 個のサブセットで衝突する確率は約 0.0006%）。同じ PDF 内での一意性を保証する必要がある場合は、PDF を組み立てる側で衝突を検出して回避すること。

## ICU4J を同梱していない理由

sfntly は、name テーブルの文字コード変換（`NameTable` の `name()` と、文字列を渡す `setName()`）に [ICU4J](https://github.com/unicode-org/icu) を使う。このライブラリーは ICU4J を同梱していない。

* 名前の読み書きは、`nameAsBytes()` とバイト列を渡す `setName()` に .NET の `Encoding` を組み合わせて行っている。ICU4J を使うメソッドは呼ばない（呼ぶと実行時にエラーになる）。
* ICU4J を入れると、変換後のアセンブリが約 10 MB 増える（sfntly は約 0.7 MB）。
* ICU4J が無いため、ビルド時に IKVM が次の警告を出す。意図したものなので、csproj の `MSBuildWarningsAsMessages` で抑止している。

  ```
  warning IKVM0100: Class "com.ibm.icu.charset.CharsetICU" not found
  ```

  IKVM0100 は「クラスが見つからない」ことの警告で、ICU4J 以外のクラスでも同じ番号になる。sfntly の jar を更新したときは、抑止を外してビルドし、ほかのクラスが出ていないことを確かめる。

### ICU4J を入れる場合

`icu4j` と `icu4j-charset` の jar を別々の `IkvmReference` にすると、ビルドは通るが、実行時に `MissingResourceException: could not locate data` になる。IKVM はアセンブリごとにクラスローダーが分かれ、ICU4J の本体が、`icu4j-charset` 側のアセンブリにある変換データを探せないため。

2 つの jar を `Compile` で 1 つのアセンブリにまとめると動く（IKVM 8.11.2・net10.0 で `name()` による読み取りを確認。書き込みと net8.0 は未確認）。

```xml
<IkvmReference Include="Icu4jAll">
    <AssemblyName>Icu4jAll</AssemblyName>
    <AssemblyVersion>4.8.1.1</AssemblyVersion>
    <Compile>.\lib\icu\icu4j-4_8_1_1.jar;.\lib\icu\icu4j-charset-4_8_1_1.jar</Compile>
</IkvmReference>
<IkvmReference Include=".\lib\sfntly\sfntly.jar">
    <AssemblyName>Sfntly</AssemblyName>
    <References>Icu4jAll</References>
</IkvmReference>
```

jar は [diva-osaka/sfntly](https://github.com/diva-osaka/sfntly) の `java/lib` にある。

## sfntly の jar の更新

`Diva.FontSubsetting/lib/sfntly` の jar は、[diva-osaka/sfntly](https://github.com/diva-osaka/sfntly)（アーカイブ済みの [googlefonts/sfntly](https://github.com/googlefonts/sfntly) のフォーク）をソースからビルドしたもの。

Actions の「Build sfntly jars」ワークフローを手動実行すると、指定したコミットを JDK 8（Temurin）と Ant でビルドし、jar と `lib/sfntly/README.txt` を更新する PR を作成する。

* IKVM 8.x は Java 8 のクラスファイルまでしか変換できないため、JDK 8 でビルドする。
* jar はタイムスタンプを含むため、展開したクラスファイルに差分がある場合のみ差し替える。`force` を指定すると差分がなくても差し替える（ローカルでビルドした jar を CI でビルドしたものに置き換える場合など）。
* ワークフローが作成した PR では CI が自動実行されないため、PR の「Approve workflows to run」ボタンで実行する。
