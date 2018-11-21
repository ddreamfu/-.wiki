# 预训模型 run_pretraining.py

# bert模型 modeling.py 

## 输入处理函数：
函数 embedding_lookup
函数 embedding_postprocessor

## 模型定义函数：
函数 transformer_model：该函数对transformer的encoder进行了实现，主要分为三步：
1）函数 attention_layer：该函数主要实现对input sequence的self-attention计算
2）对self-attention的output进行residual + additive计算

3）


