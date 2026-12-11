# Attention from Scratch

A byte-level BPE tokenizer and multi-head causal self-attention, built in NumPy and PyTorch, verified against `F.scaled_dot_product_attention`, and used inside a tiny next-token language model.

![attention heatmap](attention_heatmap.png)

## Contents
- `Week1ofAI.ipynb`: the full walkthrough (tokenizer → NumPy attention → PyTorch single/multi-head → tests → tiny LM → heatmaps)

## How text becomes next-token predictions
`text → BPE token ids → embeddings → attention → logits → softmax → next-token probabilities`

## Tensor shapes
Notation: B batch, T sequence length, V vocab size, C = d_model, H heads, d_k = C/H.

| Step | Tensor | Shape |
|---|---|---|
| Tokenizer output | `idx` | (B, T) int |
| Token + position embedding | `x` | (B, T, C) |
| Fused QKV projection | `qkv(x)` | (B, T, 3C) |
| Split into Q, K, V | `q, k, v` | each (B, T, C) |
| Split heads (`view` + `transpose`) | `q, k, v` | each (B, H, T, d_k) |
| Scores `q @ kᵀ / √d_k` | `scores` | (B, H, T, T) |
| Causal mask + softmax | `w` | (B, H, T, T), rows sum to 1 |
| Weighted values `w @ v` | `ctx` | (B, H, T, d_k) |
| Merge heads (`transpose` + `view`) | `ctx` | (B, T, C) |
| Output projection | `out` | (B, T, C) |
| LM head | `logits` | (B, T, V) |
| Loss | cross-entropy on `logits.view(-1, V)` vs `targets.view(-1)` | scalar |

## Why divide by √d_k?
<!-- Your own words. Hint: variance of q·k grows with d_k; softmax saturates; gradients vanish. -->
Each score is a dot product of a query and a key, so it adds up d_k products. If the entries have mean 0 and variance 1, the variance of that sum is d_k, so the scores have a standard deviation of √d_k. Large scores push the softmax into saturation, where one weight is almost 1 and the rest are almost 0. In that regime the gradients through the softmax are tiny and learning stalls. Dividing by √d_k brings the score variance back to about 1 at any head size. I confirmed this numerically in the notebook: the std of q·k was about 2, 8 and 22 for d_k = 4, 64 and 512, and exactly 1 after scaling.

## What are Q, K, V?
<!-- Your own words. -->
Q, K and V are three different learned linear projections of the same input x (Q = xW_Q, K = xW_K, V = xW_V). The query is what a token is looking for. The key is what a token advertises so others can match against it. The value is the content a token passes on when it gets attended to. The dot product of a query with every key gives the match scores, softmax turns them into weights, and those weights mix the values into the output for each token.

## Verification
- Output matches `F.scaled_dot_product_attention` (rtol/atol 1e-5)
- NumPy implementation matches the PyTorch reference
- Causality test: changing future tokens does not change earlier outputs
- Shape tests for single-head and multi-head

## What the heads learned
<!-- 2-3 sentences describing the patterns you see in your own heatmap. -->
The upper triangle is zero in all four heads because of the causal mask, so each token can only attend to itself and earlier tokens. The first row is always fully on itself, since it has nothing else to look at. The attention is sharp rather than diffuse: most rows put almost all their weight on one or two earlier tokens instead of averaging over the whole prefix. The heads also differ. Heads 0 and 3 keep a lot of weight near the diagonal (the current or previous few tokens), a local pattern. In head 3, several later tokens (`a`, `in`, `s`) all point at the same earlier token (`c`), which shows up as a vertical stripe, and heads 1 and 2 pick out scattered tokens farther back instead of the neighbours. This is a one-layer model trained for 500 steps on about 1 KB of text repeated three times, so the patterns are partly memorisation of that text and I wouldn't call them clean, interpretable circuits. The BPE tokens are also fragmented: `s·what·a·token·` is a single token, but `key` is still split into `k`, `e`, `y`.

## Run it
Open the notebook in Google Colab (File → Upload notebook) and Run all, or locally:
```bash
pip install torch numpy matplotlib jupyter
jupyter notebook Week1ofAI.ipynb
```
