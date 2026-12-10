# Zero-shot Prompts for Hospital Operations 
**Course:** Prompt Engineering, AI & ML | MBA Healthcare, Chitkara Business School 
| Day 1 
**Author:** [Rizul Rathore] 
 
## The idea 
A zero-shot prompt gives the AI no examples, so the instructions must be very 
clear. I used the R-T-C-F-C pattern: Role, Task, Context, Format, Constraints. 
 
## The five tasks 
| Task | Weak score | Strong score | 
|---|---|---| 
| Explain bed occupancy rate to front-desk staff | [2 ]/5 | [ 5]/5 | 
| Summarise a NABH news paragraph | [ 3]/5 | [4 ]/5 | 
| Classify a patient complaint | [ 1]/5 | [ 4]/5 | 
| Translate a fasting instruction to Hindi or Punjabi | [2 ]/5 | [ 5]/5 | 
| Email a TPA about a delayed claim | [1 ]/5 | [4 ]/5 | 
 
## Best prompt (example) 
> [Role: Act as an experienced hospital operations trainer.
Task: Explain the meaning of bed occupancy rate (BOR) to a newly appointed hospital front-desk staff member.
Context: The staff member is new to hospital administration and needs to understand why BOR matters for patient admission, bed availability and daily operations.
Format: Use simple language, give one short definition, the standard formula, a worked example using 80 occupied beds out of 100 available beds, and three practical points to remember. Keep it under 180 words.
Constraints: Avoid unexplained jargon. Do not confuse BOR with bed turnover rate or average length of stay. State that the hospital's approved policy determines the exact reporting method and bed count.] 
 
## What I learned 
[Adds role, beginner audience, operational context, a worked calculation, word limit and safeguards against confusing related indicators.] 
 
## Files - `prompts.md` - all five strong prompts, ready to reuse - `Zero_Shot_Prompt_Log.xlsx` - weak vs strong prompt log 
 
## Skills shown 
Zero-shot prompting | R-T-C-F-C prompt design | Prompt logging | CLO02 
 
## AI use 
Outputs were generated with [ChatGPT or Claude]. Prompts and scores are my own. 
