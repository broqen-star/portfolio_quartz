---
id: 20261216T10264130
aliases:
  - Mixture of Experts
tags: []
created: ""
updated: ""
---
ﾓｴｰ

[[大規模言語モデル|LLM]] の性能を上げるには、パラメータ数を増やすしかない、結果的に計算コストと時間が上がる。このジレンマを解決する鍵として、普及しているアーキテクチャが Mixture of Experts (MoE) である。

推論速度は早い。
[[VRAM]]消費は大きい。利用しないExpertもロードしているため。

[LLM アーキテクチャにおける Mixture of Experts の適用 - NVIDIA 技術ブログ](https://developer.nvidia.com/ja-jp/blog/applying-mixture-of-experts-in-llm-architectures/)
[LLM の「Mixture of Experts (MoE)」を完全に理解する：なぜ高速で高性能なのか？ #LLM - Qiita](https://qiita.com/fe2030/items/1e75a9fd173f6cde6a4f)

