import gradio as gr
from google import genai
from google.genai import errors

def generate_study_help(api_key, task_mode, user_input):
    # 1. Input Validation
    if not api_key or not api_key.strip():
        return "⚠️ Please enter your Gemini API Key first."
    if not user_input or not user_input.strip():
        return "⚠️ Input cannot be empty. Please paste your notes, topic, or draft answer."
    if len(user_input.strip()) < 10:
        return "⚠️ Please enter at least 10 characters so the AI has enough context."

    # 2. Prompt Engineering based on selected utility
    if "Note Summarizer" in task_mode:
        prompt = (
            "You are an expert academic tutor. Summarize the following student notes into:\n"
            "1. A 2-sentence TL;DR overview\n"
            "2. Key bullet points with bolded terms\n"
            "3. 3 likely exam takeaways\n\n"
            f"Notes:\n{user_input.strip()}"
        )
    elif "Quiz Generator" in task_mode:
        prompt = (
            "You are a university professor. Based on the following study material, create 5 multiple-choice questions "
            "(4 options each: A, B, C, D) to test a student's understanding. "
            "Put a separated 'Answer Key & Explanations' section at the very bottom.\n\n"
            f"Material:\n{user_input.strip()}"
        )
    elif "Concept Explainer" in task_mode:
        prompt = (
            "Explain the following concept to a beginner student clearly and concisely. "
            "Include: (1) A simple definition, (2) A real-world analogy, and (3) A concrete example.\n\n"
            f"Concept/Text:\n{user_input.strip()}"
        )
    else:
        prompt = (
            "Review and rewrite the following student exam answer to make it clearer, well-structured, and academically strong. "
            "First show the 'Improved Answer', then list 2-3 brief tips on what was improved.\n\n"
            f"Draft Answer:\n{user_input.strip()}"
        )

    # 3. API Call with Error Handling
    try:
        client = genai.Client(api_key=api_key.strip())
        response = client.models.generate_content(
            model="gemini-2.5-flash",
            contents=prompt,
        )
        if response.text:
            return response.text
        return "❌ The model returned an empty response. Please try again."
    except errors.APIError as api_err:
        return f"❌ API Error ({api_err.code}): Check if your API key is valid or if quota limits were reached."
    except Exception as e:
        return f"❌ Something went wrong: {str(e)}"

# 4. Clean Gradio Interface
with gr.Blocks(theme=gr.themes.Soft()) as demo:
    gr.Markdown("# 📚 AI-Powered Student Study Assistant")
    gr.Markdown("Summarize notes, generate practice quizzes, simplify concepts, or improve exam answers.")

    api_key_input = gr.Textbox(
        label="Gemini API Key",
        placeholder="Paste your AIzaSy... key here",
        type="password"
    )
    mode_dropdown = gr.Dropdown(
        label="Choose a Study Utility",
        choices=[
            "📝 Note Summarizer (Bullet Points & Key Takeaways)",
            "❓ Quiz Generator (5 MCQs with Answer Key)",
            "💡 Concept Explainer (Simple Analogy + Breakdown)",
            "✍️ Exam Answer Improver (Structure & Clarity)"
        ],
        value="📝 Note Summarizer (Bullet Points & Key Takeaways)"
    )
    content_input = gr.Textbox(
        label="Your Lecture Notes, Topic, or Draft Answer",
        placeholder="Paste your text here...",
        lines=7
    )
    submit_btn = gr.Button("✨ Generate Study Output", variant="primary")
    output_box = gr.Markdown(label="Generated Output")

    submit_btn.click(
        fn=generate_study_help,
        inputs=[api_key_input, mode_dropdown, content_input],
        outputs=output_box
    )

demo.launch(share=True)
