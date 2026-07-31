# Examples

## Example 1 — Fresh Breakout Signal

### Input

```json
{
  "asset": "BTC",
  "signal_time": "2026-08-03T10:00:00Z",
  "current_price": 118450,
  "entry_price": 118300,
  "volume": "High",
  "volatility": "Medium",
  "trend_strength": "Strong"
}
```

### Output

```json
{
  "freshness_score": 96,
  "edge_remaining": 93,
  "late_entry_risk": "Very Low",
  "trap_probability": 8,
  "execution_quality": "Excellent",
  "still_tradeable": true,
  "confidence": 97
}
```

---

# Example 2 — Late Entry

### Input

```json
{
  "asset": "ETH",
  "signal_time": "2026-08-03T08:00:00Z",
  "current_price": 4450,
  "entry_price": 4315,
  "volume": "Declining",
  "volatility": "High",
  "trend_strength": "Weakening"
}
```

### Output

```json
{
  "freshness_score": 38,
  "edge_remaining": 27,
  "late_entry_risk": "High",
  "trap_probability": 74,
  "execution_quality": "Poor",
  "still_tradeable": false,
  "confidence": 94
}
```

---

# Example 3 — Sideways Market

### Input

```json
{
  "asset": "SOL",
  "signal_time": "2026-08-03T12:00:00Z",
  "current_price": 215,
  "entry_price": 214,
  "volume": "Average",
  "volatility": "Low",
  "trend_strength": "Neutral"
}
```

### Output

```json
{
  "freshness_score": 61,
  "edge_remaining": 55,
  "late_entry_risk": "Medium",
  "trap_probability": 31,
  "execution_quality": "Average",
  "still_tradeable": true,
  "confidence": 89
}
```

---

# Example 4 — Momentum Still Active

### Input

```json
{
  "asset": "SUI",
  "signal_time": "2026-08-03T15:20:00Z",
  "current_price": 1.84,
  "entry_price": 1.81,
  "volume": "Very High",
  "volatility": "Medium",
  "trend_strength": "Very Strong"
}
```

### Output

```json
{
  "freshness_score": 92,
  "edge_remaining": 89,
  "late_entry_risk": "Low",
  "trap_probability": 11,
  "execution_quality": "Excellent",
  "still_tradeable": true,
  "confidence": 95
}
```

---

# Example 5 — Expired Trading Signal

### Input

```json
{
  "asset": "ARB",
  "signal_time": "2026-08-01T09:00:00Z",
  "current_price": 0.92,
  "entry_price": 0.78,
  "volume": "Low",
  "volatility": "Low",
  "trend_strength": "Weak"
}
```

### Output

```json
{
  "freshness_score": 19,
  "edge_remaining": 12,
  "late_entry_risk": "Very High",
  "trap_probability": 86,
  "execution_quality": "Very Poor",
  "still_tradeable": false,
  "confidence": 96
}
```
