# AIM – AI Mentor for Experienced Professionals
AIM (AI Mentor) is an AI-powered Mentor, Learning Buddy and Adoption Coach that is designed to help experienced professionals to build a strong foundation in Artificial Intelligence and confidently apply AI in their daily work. The application provides personalized explanations, workplace examples, quizzes, and feedback through an interactive Streamlit interface powered by Google's Gemini model. 

### Demo Links
- AIM is available for a demo at: https://freeload-confirm-gristle.ngrok-free.dev/
  
  <img width="959" height="410" alt="AIM_Streamlit" src="https://github.com/user-attachments/assets/a00702bd-250c-4ee8-9d77-8a4fbb6a7c3e" />

- Custom ChatGPT created using same prompt architecture available at: https://chatgpt.com/g/g-6a46b0838150819191f97379c015f088-aim
  
  <img width="364" height="455" alt="AIM_CustomGPT" src="https://github.com/user-attachments/assets/681bd387-44ce-4107-ad49-ecc8f3d0103a" />

  



### Target Audience
Experienced professionals from any industry who want to use AI effectively in their daily work. This includes users who want to:
- Learn AI Fundamentals
- Improve workplace productivity using AI
- Begin their AI learning journey
- Explore practical AI applications in their profession
No prior AI knowledge is required.

### Objectives
- Personalize AI learning based on the learner's professional profile.
- Simplify AI Fundamentals using clear explanations and workplace analogies.
- Demonstrate practical workplace applications of AI.
- Reinforce learning through quizzes and personalized feedback.
- Encourage continuous AI upskilling through structured recommendations.

### Technologies Used
- Python
- Streamlit
- Google Gemini 2.5 Flash API
- Prompt Engineering
- Generative AI

### How to Use the AIM (AI Mentor)
1. Complete the Learner Profile.
2. Select an AI Fundamentals topic.
3. Choose one of the available activities:
   - Explain Topic
   - Real-World Example
   - Generate Quiz
   - Ask AIM
4. Click **Send**.
5. If a quiz is generated, submit your answers.
6. Review personalized feedback and recommendations.

### Code Configuration (for Modification/Demo)
#### Configure Gemini API
Replace the API key in `app.py` with your own Google Gemini API key.

```python
genai.configure(api_key="YOUR_API_KEY")
```

---

### Features

1. **Personalized Learner Profile**: AIM collects learner information including 
- Current Job Role
- Years of Professional Experience
- AI Knowledge Level
This information is used to personalize every interaction and tailor examples to the learner's experience.

2. **AI Fundamentals Learning**: It supports learning across topics such as
- Introduction to Artificial Intelligence
- Machine Learning Fundamentals
- Deep Learning Fundamentals
- Generative AI
- Large Language Models (LLMs)
- Prompt Engineering
- AI Productivity in the Workplace
- Responsible AI and AI Ethics
- AI Adoption in Organizations
- Future of AI

3. **Explain Topic**: It is useful for providing
- Beginner-friendly explanations
- Workplace analogies
- Importance of the topic
- Common workplace applications
- Key takeaways

4. **Real-World Example**: It generates realistic workplace scenarios tailored to the learner's professional role. It includes:
- Business problem
- AI solution
- Benefits
- Limitations or considerations
- Reflection question

5. **Quiz Generator**: It creates:
- Five multiple-choice questions
- Conceptual and workplace-based questions
- Progressive difficulty
- Answers hidden until evaluation

6. **Quiz Evaluation**: AIM evaluates learner responses by:
- Checking each answer
- Revealing correct answers
- Providing explanations
- Sharing workplace examples
- Calculating the final score
- Highlighting strengths
- Identifying improvement areas
- Recommending the next learning topic

7. **Ask AIM**:
- Allows learners to ask any AI-related question
- Receive personalized guidance based on their professional profile.

---

### Architecture 

Prompt Engineering: The application uses a modular prompt architecture consisting of specialized prompts:
- Explanation Prompt
- Real-World Example Prompt
- Quiz Generator Prompt
- Feedback Prompt

Each prompt follows a consistent framework consisting of:
- Persona
- Target Audience
- Tone
- Conversation Behavior
- Objective
- Instructions
  
This modular approach enables consistent, personalized, and context-aware interactions throughout the learning experience.

---

### Future Scope

Potential enhancements include:
- Learner progress tracking
- Learning history
- Personalized learning roadmap
- Interactive quizzes with selectable options
- Integration with Learning Management Systems (LMS)

---

### Author

**Paramveer Kaur**

MBA (Data Science & AI)

---

### License

This project is intended for educational and academic purposes.

You are welcome to use, modify, and build upon this project for learning and non-commercial purposes. If you use or adapt this work, please provide appropriate credit by acknowledging the original author and including a link to this repository.

Commercial use or redistribution without prior permission is not permitted. 
