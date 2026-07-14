# pe-ke-azuma data 試行レポート

## 調査対象

現在 `pe-ke-azuma/data/` にあるのは次のファイルです。

- `label_palette.json`: IFC クラス名と RGB ラベルの対応。14 クラス、255 色を定義。
- `mesh_representation.json`: メッシュ化方法の既定値（voxel、`voxel_size=0.1`）と `IfcBuildingElementProxy` の例外設定（Marching Cubes）を定義。
- `Data_README.md`: 建物別のセグメンテーション PLY と `ref_objs/` の配置・実行方法を説明。

建物データは追加されたが、README の想定より一段深い `data/ニホンバシビル/ニホンバシビル/` に配置されている。また、ファイル名には Unicode の濁点表現の差があるため、パスはコピーせず実体から確認する必要がある。`ref_objs/` はラベル付き点群として扱う建物要素データであり、今回の受け渡し形式は OBJ/MTL と `cutting_primitives.obj` である。

## 試行結果

- 2 つの JSON は Python 標準ライブラリで読み込み可能だった。
- `mesh_to_component.py` は成功し、14 クラスの `raw/*.ply` を生成した（合計 1,322,223 点）。
- 入力のラベル付き `ref_objs/` は workspace にコピーされた。
- `build_ifc.py` は隔離環境 `pe-ke-azuma/.venv` で成功した。
- `demo.py` も依存環境が整ったため実行可能な状態になった（今回の主試行では本番パイプラインを優先）。

## data から確認できる機能

入力データが揃えば、次の 2 段階を実行できる設計になっている。

1. RGB 付き PLY を IFC クラス別の `raw/*.ply` に分割する。
2. クラス別点群とラベル付き `ref_objs/` から、床・壁・窓・その他の IFC 要素を生成する。

生成 IFC は `workspace/ニホンバシビル_trial/ifc_output/generated.ifc` に出力され、IfcOpenShell で再読込できた。ファイルサイズは約 14 MB、総エンティティ数は 1,283 だった。

生成された主な要素は `IfcSlab` 1、`IfcWall` 8、`IfcWindow` 36（開口 36）、`IfcDoor` 1、`IfcBeam` 1、`IfcColumn` 1、`IfcMember` 1、`IfcBuildingElementProxy` 1 である。壁面の平坦性に関する警告が 2 件出ているため、形状品質の目視確認は残課題である。

## 次に必要なもの

1. 生成 IFC を対応ビューアで開き、壁の接合、窓の開口、メッシュ要素の形状を目視確認する。
2. 座標系、単位、要素配置を検査する。
3. 警告が出た壁面の形状を確認し、移行時に維持する仕様と改善対象を分ける。
