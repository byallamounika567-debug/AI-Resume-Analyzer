# AI-Resume-Analyzer
import streamlit as st
import PyPDF2
import re

st.set_page_config(
    page_title="AI Resume Analyzer",
    page_icon="📄"
)

st.title("🤖 AI Resume Analyzer")
st.write("Upload your resume and check your job skill match!")

# Skills database
skills_list = [
    "python", "java", "c", "c++", "html",
    "css", "javascript", "sql", "machine learning",
    "deep learning", "data science", "ai",
    "communication", "leadership", "excel",
    "react", "django", "flask", "cloud computing"
]

# Extract text from PDF
def extract_resume_text(pdf_file):
    reader = PyPDF2.PdfReader(pdf_file)
    text = ""

    for page in reader.pages:
        text += page.extract_text() or ""

    return text.lower()


# Find skills
def find_skills(text):
    found_skills = []

    for skill in skills_list:
        pattern = r'(?<!\w)' + re.escape(skill) + r'(?!\w)'

        if re.search(pattern, text):
            found_skills.append(skill)

    return found_skills


# Upload resume
uploaded_file = st.file_uploader(
    "Upload Your Resume (PDF)",
    type=["pdf"]
)

# Job description
job_description = st.text_area(
    "Enter Job Description"
)

if st.button("Analyze Resume"):

    if uploaded_file is not None and job_description:

        resume_text = extract_resume_text(uploaded_file)

        resume_skills = find_skills(resume_text)

        required_skills = find_skills(
            job_description.lower()
        )

        matched_skills = [
            skill for skill in required_skills
            if skill in resume_skills
        ]

        missing_skills = [
            skill for skill in required_skills
            if skill not in resume_skills
        ]

        if required_skills:
            percentage = (
                len(matched_skills) /
                len(required_skills)
            ) * 100
        else:
            percentage = 0

        st.subheader("📊 Resume Analysis Results")

        st.metric(
            "Resume Match Percentage",
            f"{percentage:.2f}%"
        )

        st.write("### ✅ Matched Skills")
        st.write(
            ", ".join(matched_skills)
            if matched_skills else "No matching skills found"
        )

        st.write("### ❌ Missing Skills")
        st.write(
            ", ".join(missing_skills)
            if missing_skills else "No missing skills"
        )

        st.write("### 💡 Resume Improvement Suggestions")

        if missing_skills:
            st.write(
                "Consider developing these skills: "
                + ", ".join(missing_skills)
            )
        else:
            st.success("Your resume contains all identified job skills!")

        st.info(
            "Note: This is a basic skill-matching tool. "
            "The percentage is not a prediction of hiring success."
        )

    else:
        st.warning(
            "Please upload a PDF resume and enter a job description."
        )
