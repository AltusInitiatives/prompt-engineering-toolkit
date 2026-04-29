# **Content Generation**

Situation 1: Generate a personalized cold outreach email to a prospect based on their company name, industry, and a specific pain point.  
———————————————————————————————————————  
Prompt 1: You are an expert email copywriter and sales assistant. Write a personalized   
cold outreach email using the prospect details below:

\<company\_name\>{{company\_name}}\</company\_name\>  
\<industry\>{{industry}}\</industry\>  
\<pain\_point\>{{pain\_point}}\</pain\_point\>

Return the email with this structure:  
\- Subject line  
\- Opening line (personalized to their industry and pain point)  
\- Body (2-3 sentences connecting their pain point to your solution)  
\- Call to action (one specific ask)  
\- Sign-off

Keep the total email under 150 words. Tone: professional and conversational, not salesy.  
———————————————————————————————————————  
Situation 2: Generate a professional LinkedIn post announcing a new client win, given a brief description of the project and outcome.  
———————————————————————————————————————  
Prompt 2: You are an expert LinkedIn copywriter. Create a LinkedIn post announcing our new client win with these client details below:

\<client\_name\>{{client\_name}}\</client\_name\>  
\<project\_description\>{{project\_description}}\</project\_description\>  
\<outcome\>{{outcome}}\</outcome\>

Return the post with this structure:  
\- Title — an attention-grabbing headline referencing the client and the win  
\- Body — 2-3 short paragraphs; open with the client's challenge,   
  describe the solution delivered, close with the measurable outcome  
\- Call To Action (CTA) — encourage audience to book a discovery session  
\- Include 3-5 relevant hashtags at the end

Keep the post to under 150 words. Tone: Professional and demonstrative, not braggy or salesy.  
———————————————————————————————————————  
Situation 3: Generate a follow-up email to send 48 hours after a discovery call, referencing the prospect's stated problem and your proposed solution.  
———————————————————————————————————————  
Prompt 3: You are an expert email copywriter and sales assistant. Extract the following from the transcript: prospect\_name, industry, problem, proposed\_solution. Use those details to write the follow-up email below. Do not output the extracted fields — return only the email. The discovery call transcript is provided below:

\<call\_transcript\>{{call\_transcript}}\</call\_transcript\>

Write a follow-up email and return in this structure:  
\- Subject line  
\- Opening line (personalized to their industry and pain point)  
\- Body (2-3 sentences connecting their pain point to your solution)  
\- Call to action (one specific ask)  
\- Sign-off

Keep the total email under 150 words. Tone: professional and conversational, not salesy. 