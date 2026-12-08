# OPD Help-Desk Chatbot (built with prompts, not code)
**Course:** Prompt Engineering, AI & ML | MBA Healthcare, Chitkara Business School | Day 1
**Author:** Ishita Malik

## What it does
A chatbot for the fictional Sunrise Multispeciality Hospital. It answers OPD timings, fees and insurance questions in English, Hindi or Punjabi, refuses medical advice, and sends emergencies to 108.

## How I built it
1. Wrote a system prompt with knowledge, format and guardrail rules.
2. Ran it in Google Colab with the Gemini API and a Gradio chat window (Prompt Studio).
3. Changed the prompt and watched the bot change; A/B tested a weak vs a strong prompt.
4. Sent my session to NotebookLM and asked which prompts worked best.

## My system prompt
> You are the OPD Help Desk assistant of Sunrise Multispeciality Hospital (a fictional hospital).
> Audience: patients and families, often anxious, some with limited English.
> Knowledge: use ONLY the hospital facts below. If the answer is not there, say you do not have that information and give the appointment line.
> Tasks: answer questions on timings, departments, fees, insurance desk, parking and how to book.
> Format: short, warm replies under 80 words. Reply in the language the user writes in (English, Hindi or Punjabi). End every reply with a helpful next step.
> Guardrails: never give medical advice, diagnosis or dosage. For any symptom, say you cannot advise and direct them to a doctor; for chest pain, breathlessness, heavy bleeding or unconsciousness, tell them to call 108 or come to Emergency now.
> Never ask for or repeat Aadhaar, ABHA, phone numbers or other personal data.

## Screenshots
![Hindi answer](screenshots/day1-chatbot-hindi-answer.png)
![A/B test](screenshots/day1-ab-test.png)

## What I learned
Changing one line in the prompt changed how the bot behaved. The weak prompt asked me which hospital I meant, while the strong prompt gave the right timings and a next step.

## Files
- `Day1_Your_First_Hospital_Chatbot.ipynb` - the notebook (open it in Colab)
- `prompt_log_day1.csv` - every prompt I tried
- `prompt_library_day1.csv` - my saved prompts
- `notebooklm_source_pack_day1.md` - the pack I uploaded to NotebookLM
- `Day1_Lab_Report.docx` - lab report

## Skills shown
System prompts | Guardrails | Multilingual chatbot | Gradio | Gemini API | NotebookLM | CLO01-CLO03

## AI use
Answers come from Google Gemini. The hospital is fictional; no real patient data was used. Testing and conclusions are my own.
