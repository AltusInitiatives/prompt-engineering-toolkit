# Token Cost Comparison
## Example - Processing 100 Customer Support Email Per Day

### Assumptions
200 Token Input (Email)
500 Token System Prompt
150 Token Output

**Per Email**
Input Tokens: 700 / email
Output Tokens: 150 / email

**100 Emails Per Day**
Input Tokens: 700 * 100 = 70000 / day
Output Tokens: 150 * 100 = 15000 / day

**Monthly Estimate**
Input Tokens: 70000 / day * 30 = 210000 / month
Output Tokens: 15000 / day * 30 = 45000 / month

**By Model**
*GPT-5.5*
Input: $5.00 / 1 MTok * 210000 Tokens = $1.05 / month
Output: $30.00 / 1MTok * 45000 Tokens = $1.35 / month

*GPT-5.4 mini*
Input: $0.75 / 1 MTok * 210000 Tokens = $0.1575 / month
Output: $4.50 / 1MTok * 45000 Tokens = $0.2025 / month

*Sonnet 4.6*
Input: $3 / 1 MTok * 210000 Tokens = $0.63 / month
Output: $15 / 1MTok * 45000 Tokens = $0.675 / month

*Haiku 4.5*
Input: $1 / 1 MTok * 210000 Tokens = $0.21 / month
Output: $5 / 1MTok * 45000 Tokens = $0.225 / month

*Summary Table*
Model   |   Input / Month   |   Output / Month  |   Total / Month
5.5     |   $1.05           |   $1.35           |   $2.40        
5.4-mini|   $0.158          |   $0.203          |   $0.36        
S-4.6   |   $0.63           |   $0.675          |   $1.305        
H-4.5   |   $0.21           |   $0.225          |   $0.435        

**Final Recommendation**
At 100 emails/day, all four models cost under $3/month, so choose based purely on output quality. At 10,000+ emails/day, the cost gap becomes significant and a tiered approach (cheap model for triage, expensive model for complex cases) becomes worth considering.