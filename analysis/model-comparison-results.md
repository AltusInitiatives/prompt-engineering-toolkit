# Model Comparison Testing - done using prompt examples from the prompts folder

**For Content Generation cold email outreach prompt:**
Sonnet 4.6: Generated a cold outreach email along with concise explanation of specific choices of words and phrases.
Haiku 4.5: Generated a cold outreach email only. No explanation of word and phrase choices.

**For Content Generation LinkedIn post creation prompt:**
Sonnet 4.6: Generated a professional LinkedIn Post announcing a new client win, with explanation of specific choices of words and phrases.
Haiku 4.5: Generated a professional LinkedIn Post only. No explanation.

**For Content Generation follow-up email prompt:**
Sonnet 4.6: Generated a follow-up email along with concise explanation of specific choices of words and phrases.
Haiku 4.5: Generated a follow-up email only. No explanation of word and phrase choices.

**For Classification incoming support ticket triage prompt:**
Sonnet 4.6: Categorized the support ticket into the correct urgency group and department and provided concise explanation of the decision-making process.
Haiku 4.5: Categorized the support ticket into the correct urgency group and department only. No further explanation.

**For Classification product review prompt:**
Sonnet 4.6: Assigned the correct sentiment (the example I gave was negative) to the product review and categorized into the correct segment (the example I gave was a shipping complaint) and provided a concise explanation of what the review was complaning about and possible action steps to fix the issue.
Haiku 4.5: Assigned the correct sentiment to the product review and categorized into the correct segment only. No further explanation, just did the task it was told to.

**Overall ratings**
Sonnet 4.6: 5 on accuracy, format adherence, and usefulness.
Haiku 4.5: 5 on accuracy and format adherence, and a 4 on usefulness.

**One Sentence Difference**
Sonnet 4.6 not only completed the tasks with accuracy, but also provided insight to its decision-making. Haiku 4.5 completed the tasks properly as well, but provides little to no insight.

**Final Thoughts**
Sonnet is more proactive and verbose, Haiku is more literal and compliant. For automation pipelines where output feeds directly into another system, Haiku's behavior is actually more reliable. For client-facing outputs where quality of prose matters, Sonnet's behavior is better.