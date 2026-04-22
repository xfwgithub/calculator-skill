---
name: calculator-skill
description: |
  Zero-dependency scientific calculator for AI agents. Uses bc (Unix calculator) 
  for instant math execution without wasting LLM tokens. Perfect for batch calculations,
  financial modeling, data analysis, and precise arithmetic.
triggers:
  - "calc"
  - "calculate"
  - "math"
  - "compute"
version: 1.0.0
author: xinfuwei
---

# Calculator Skill for Agents

## Why This Exists

| Problem | LLM Solution | Calculator Skill |
|---------|--------------|------------------|
| 2+2=4 | 50 tokens | 0 tokens |
| sqrt(144) | 100 tokens | 0 tokens |
| 100次批量计算 | 10K tokens | 0 tokens |
| 精确财务计算 | 可能幻觉 | 100%准确 |

**Rule of Thumb**: If the answer is a number, use calc. If the answer requires reasoning, use LLM.

## Quick Start

```bash
# Basic arithmetic
calc "2 + 3 * 4"              # 14
calc "10 / 3"                 # 3.3333333333
calc "2^10"                   # 1024

# Scientific functions
calc "sqrt(144)"              # 12
calc "s(3.14159/2)"           # 1 (sin)
calc "c(0)"                   # 1 (cos)
calc "l(100)"                 # 4.60517 (ln)
calc "e(1)"                   # 2.71828 (exp)

# Variables & precision
calc "scale=4; 10/3"          # 3.3333
calc "pi=3.14159; 2*pi*5"     # 31.4159

# Financial (compound interest)
calc "scale=2; 100000 * (1.05)^10"   # 162889.46

# Statistics via script
calc-stat "1,2,3,4,5"         # mean=3, median=3, std=1.41
```

## Command Reference

### calc - General Calculator

```bash
calc "<expression>"
```

**Operators:**
- `+ - * /` - Basic arithmetic
- `^` - Power
- `%` - Modulo

**Functions (bc math library):**
- `s(x)` - sine (radians)
- `c(x)` - cosine
- `a(x)` - arctangent
- `l(x)` - natural log
- `e(x)` - exponential
- `j(n,x)` - Bessel function
- `sqrt(x)` - square root

**Variables:**
- `scale=n` - decimal places (default: 10)
- `ibase=n` - input base
- `obase=n` - output base

### calc-stat - Statistics

```bash
calc-stat "1,2,3,4,5,6,7,8,9,10"
# Output: n=10, sum=55, mean=5.5, median=5.5, min=1, max=10, std=2.87
```

### calc-convert - Unit Conversion

```bash
calc-convert "100 USD CNY"    # Uses exchange rate API
calc-convert "1 mile km"      # 1.60934
calc-convert "25 C F"         # 77.0
```

## Agent Usage Patterns

### Pattern 1: Data Analysis
```
User: Q1-Q4 sales: 150万, 180万, 220万, 190万

Agent Actions:
1. calc-stat "150,180,220,190" → stats
2. calc "(220-150)/150*100" → growth rate 46.67%
3. calc "(190-220)/220*100" → decline -13.64%
4. calc "150+180+220+190" → total 740万
```

### Pattern 2: Financial Modeling
```
User: 贷款100万，年利率4.5%，30年等额本息，月供多少？

Agent Actions:
1. calc "scale=4; r=0.045/12; n=360; p=1000000"
2. calc "p*r/(1-(1+r)^-n)" → 5066.85元/月
```

### Pattern 3: Geometry
```
User: 半径5米的圆，面积和周长？

Agent Actions:
1. calc "pi=3.14159; pi*5^2" → 78.54 m²
2. calc "2*pi*5" → 31.42 m
```

### Pattern 4: Batch Processing
```
User: 把这100个数字求和、平均、最大最小值

Agent Action:
1. echo "1,2,3,...,100" | calc-stat --stdin
#
每100个数字节省约5000 tokens
```

## Implementation

**Backend:** GNU bc (pre-installed on macOS/Linux)
**Zero dependencies** - No Python, no Node.js, no external libraries
**Startup time:** < 10ms
**Memory:** < 1MB

### Fallback Strategy
If bc unavailable:
1. Try `awk`
2. Try `expr`
3. Fall back to `/bin/echo $((expression))` (bash arithmetic)

## Installation

```bash
# macOS (bc pre-installed)
which bc  # /usr/bin/bc

# Ubuntu/Debian
sudo apt-get install bc

# ClawHub
claw install calculator-skill
```

## Error Handling

| Input | Output |
|-------|--------|
| `calc "2/0"` | Runtime error (division by zero) |
| `calc "abc""` | Parse error |
| `calc ""` | Usage help |

## Limitations

- No symbolic math (use Wolfram skill)
- No complex numbers
- No matrix operations
- Trigonometry in radians only
- No arbitrary precision beyond bc limits

## See Also

- `bc` man page
- Wolfram Alpha skill - symbolic math
- Python skill - complex calculations
