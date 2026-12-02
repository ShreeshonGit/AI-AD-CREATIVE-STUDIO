<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6a1b9a,50:ab47bc,100:6a1b9a&height=220&section=header&text=AI%20Ad%20Creative%20Studio&fontSize=60&fontColor=FFFFFF&fontAlignY=38&desc=Generate%2C%20validate%20and%20refine%20ad%20campaigns&descAlignY=60&descColor=ffffff&descSize=20" width="100%"/>

*A generative AI tool that turns a campaign brief into ad copy, video scripts and audience targeting, then checks it against Meta's ad policies before you publish.*

<p>
  <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" alt="FastAPI" /></a>
  <a href="https://streamlit.io/"><img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" /></a>
  <a href="https://ai.google.dev/"><img src="https://img.shields.io/badge/Gemini%20API-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini" /></a>
  <a href="https://www.langchain.com/"><img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" /></a>
  <a href="https://supabase.com/"><img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" /></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" /></a>
</p>

</div>

---

### 💡 Why I Built This
Writing ad copy for different audiences means a lot of back and forth, and a rejected ad wastes time. I wanted one place to generate the content, choose the audience, and catch policy problems early. I first built this during my internship at Grimbell Business Solutions.

---

### 🚀 Key Features

*   **✍️ Ad Copy Generation**: Produces hooks, headlines, body copy and CTAs from a campaign brief.
*   **🎬 Video Scripts**: Creates short video scripts that match the campaign.
*   **🎯 Audience Targeting**: Builds demographic and interest-based targeting profiles automatically.
*   **🛡️ Meta Policy Check**: Flags risky wording in the copy and suggests safer rewrites.
*   **🐳 Containerised**: Runs the same everywhere with Docker.

---

### 🛠️ Architecture

1.  **Frontend (Streamlit)**: Takes the campaign brief and shows the results.
2.  **Backend (FastAPI)**: Handles requests and coordinates the workflow.
3.  **AI Layer (Gemini + LangChain)**: Generates the copy and runs the policy analysis.
4.  **Storage (Supabase)**: Saves campaigns and outputs.

---

### 📦 Getting Started

```bash
# Clone the repo
git clone https://github.com/ShreeshonGit/[AI-AD-CREATIVE-STUDIO].git
cd [AI-AD-CREATIVE-STUDIO]

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # venv\Scripts\activate on Windows

# Install dependencies
pip install -r requirements.txt

# Add your keys to a .env file
GOOGLE_API_KEY=your_gemini_api_key_here
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key

# Run the backend
uvicorn [main]:app --reload

# Run the UI (new terminal)
streamlit run [app.py]
```

**With Docker:**
```bash
docker build -t ad-creative-studio .
docker run -p 8501:8501 --env-file .env ad-creative-studio
```

---

### 📂 Project Structure

```text
├── [backend/]          # FastAPI app and AI workflows
├── [app.py]            # Streamlit interface
├── Dockerfile          # Container setup
├── requirements.txt    # Python dependencies
└── .env.example        # Environment variable template
```

---



---

### ⚠️ Note
AI-generated copy should be reviewed by a person before it goes live. The policy check is a helper and does not guarantee approval from Meta.

<div align="center">
  <p>Built during my internship at Grimbell Business Solutions.</p>
</div>
