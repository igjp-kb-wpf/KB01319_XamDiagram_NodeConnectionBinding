# XamDiagram – ノードおよび接続線へのバインディング方法

XamDiagram で、ノードと接続線をデータにバインドするサンプルです。
`ItemsSource` にノードのコレクション、`ConnectionsSource` に接続線のコレクションをバインドし、`NodeDefinition` と `ConnectionSourceDefinition` で、それぞれの型と、表示するプロパティや始点、終点のプロパティを指定します。

詳しい解説は、KB 記事「[XamDiagram – ノードおよび接続線へのバインディング方法](https://kb.jp.infragistics.com/?p=1319)」を参照してください。

## ポイント

- [MainWindow.xaml](XamDiagram101/MainWindow.xaml): `ItemsSource` と `ConnectionsSource` のバインドと、`NodeDefinitions`、`ConnectionDefinitions`、`Layout` の設定です。
- [NodeLineViewModel.cs](XamDiagram101/ViewModels/NodeLineViewModel.cs): 3 つのノードと、それらをつなぐ 2 本の接続線を作る ViewModel です。
- [Node.cs](XamDiagram101/Models/Node.cs)、[Line.cs](XamDiagram101/Models/Line.cs): ノードと接続線のモデルです。

## 実行方法

Visual Studio でソリューション `XamDiagram101.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.2 で、Infragistics WPF 18.2 のアセンブリ (`InfragisticsWPF4.Controls.Charts.XamDiagram.v18.2`, `InfragisticsWPF4.Controls.Editors.XamColorPicker.v18.2`, `InfragisticsWPF4.Controls.Editors.XamMaskedInput.v18.2`, `InfragisticsWPF4.DataVisualization.v18.2`, `InfragisticsWPF4.DragDrop.v18.2`, `InfragisticsWPF4.Undo.v18.2`, `InfragisticsWPF4.v18.2`) を参照しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
