雑なメモ

# Preface
現実的な処理を行うのが、少し難しそうなので、設計に当たりをつける。  
GPT-4-32Kを使うのが適切だが、ひとまず価格を考慮し保留。

# Example

## 入力
「時価総額の高い企業のビジネスモデルをまとめる」

## 処理の分解
* リストアップ
* 情報収集
* 分析
* 共有点・相違点
* まとめ
* レビュー

### リストアップ
[Google Custom Search JSON API](https://developers.google.com/custom-search/json-api/v1/overview?hl=ja)  
https://developers.google.com/custom-search/v1/reference/rest/v1/cse/list?hl=ja

### WEBスクレイパー
ここから処理分岐  
自作？

### 分析
ChatGPT  
不要文言削除・要約

### 共通点、相違点
ここで処理が収束  
ChatGPT  
ここで32kに投入したいところたが。

### まとめ
ChatGPT
表示調節

### レビュー更新
処理のフィードバック  
処理の関係性を保存（どう使うかは不明）

# Tools
state: genserver  
command: genstage

# Reference
langchain/agents/conversational/prompt.py