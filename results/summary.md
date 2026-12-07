# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.20 | 0.13 | 1.00 | 948 | 8899 | live |
| base-tool-few | tool | few | 0.38 | 0.33 | 1.00 | 1920 | 10716 | live |
| base-sql-few | sql | few | 0.21 | 0.10 | 0.69 | 471 | 2393 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.93 | 1.00 | 1029 | 2981 | live |
| adapted-sql-few | sql | few | 0.19 | 0.10 | 0.91 | 471 | 2716 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.3333,
  "adapted": 0.9333
 },
 "tokens_per_solved": {
  "base_best": 10716,
  "adapted": 2981
 },
 "regression": {
  "contract": "sql",
  "base": 0.1,
  "adapted": 0.1,
  "delta": 0.0
 }
}
```
