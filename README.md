# Online Letter Trimmer

オンラインレターのスクリーンショットから、金色の枠を自動検出して必要部分だけを切り出すシンプルなツールです。  
`input_folder` の画像をまとめて処理し、`output_folder` に保存します。

This is a simple tool that automatically detects the golden frame in online-letter screenshots and crops the target area.  
Images in `input_folder` are processed in batch and saved to `output_folder`.

## Features

- 金色の枠を色域で検出して自動トリミング
- `jpg` / `jpeg` / `png` に対応
- 複数画像の一括処理

- Automatically detects the golden border by color range
- Supports `jpg` / `jpeg` / `png`
- Batch processes multiple images

## Directory

```text
trimming_letter/
├── triming.py
├── input_folder/   # 元画像を配置
└── output_folder/  # トリミング結果を出力
```

## Requirements / 要件

- Python 3.9+
- numpy
- Pillow

## Setup

```bash
pip install numpy pillow
```

## Usage

1. オンラインレターを作成してスクリーンショットを撮る  
2. **PNG画像** を `input_folder/` に入れる（PDFは不可）  
3. 以下を実行する

```bash
python triming.py
```

4. `output_folder/` にトリミング済み画像が出力される

## Usage (English)

1. Create your online letter and take a screenshot  
2. Put **PNG images** into `input_folder/` (PDF is not supported)  
3. Run:

```bash
python triming.py
```

4. Cropped images will be exported to `output_folder/`

## Notes

- PDFファイルはこのスクリプトでは処理できません。必ずPNGに変換してから配置してください
- 金色の枠が画像内で十分に見えていない場合、検出に失敗することがあります
- 検出できない画像では `Golden border not found in the image.` が表示されます

## Notes (English)

- PDF files are not supported by this script. Convert them to PNG before processing
- Detection may fail if the golden border is not clearly visible in the image
- If not detected, the script raises: `Golden border not found in the image.`

## License

For personal use.
