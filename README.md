# Resume Creator by Antigravity SKILL 🚀

This project demonstrates how to use **Antigravity Skills** to automate the creation of professional, ATS-friendly resumes. It leverages a custom-built skill to transform raw career data into polished, role-specific resumes (like QA Engineer or SDET).

## 📊 Simple Workflow

```mermaid
graph LR
    User[Raw Details] --- Skill[Resume Skill] --- Agent[Antigravity] --- File[MD Resume]
```

## 💡 How It Works (Simple Steps)

1.  **Skill Definition**: We first define a "Skill" (a set of rules and best practices) for resume creation.
2.  **Input Data**: Provide raw details like name, experience, and education.
3.  **Transformation**: The Antigravity agent uses the defined skill to format and optimize the content.
4.  **Output**: You get a high-impact, Markdown-formatted resume ready for use.

## 🏗️ Project Architecture

The following diagram illustrates the workflow from raw data to a finished SDET resume:

```mermaid
graph TD
    A[User Raw Data] -->|Provide Input| B(Antigravity Agent)
    C[.agent/skills/resume-creator] -->|Guidelines & Rules| B
    B -->|Processing & Optimization| D{Resume Variants}
    D --> E[QA Engineer Resume]
    D --> F[SDET Resume]
    F -->|Added Projects| G[Final SDET Portfolio]
```

## 📂 Project Structure

*   **[.agent/skills/creating-professional-resumes/](.agent/skills/creating-professional-resumes/)**: Contains the `SKILL.md` file which defines the "DNA" of a good resume.
*   **[Antigravity_SKILL_Creater.md](Antigravity_SKILL_Creater.md)**: The original instruction template used to build the resume skill.
*   **[John_Doe_QA_Engineer_Resume.md](John_Doe_QA_Engineer_Resume.md)**: A standard QA Engineer profile.
*   **[John_Doe_SDET_Resume.md](John_Doe_SDET_Resume.md)**: An advanced SDET profile featuring framework architecture and technical projects.

## 🚀 Key Features

*   **ATS Optimization**: Uses industry-standard keywords like *Selenium*, *REST Assured*, and *CI/CD*.
*   **Scaleable Framework**: The skill can be reused for any job profile by simply changing the transformation prompt.
*   **Modern Stack**: Includes projects with *Playwright*, *Cypress*, and *GitHub Actions*.

---
*Created with ❤️ by Antigravity*
