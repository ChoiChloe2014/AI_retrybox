# AI_retrybox

## 1. About This Project

- This project is a streamlit application that helps you study, especially review. This project will help us to study better because it is way more easy and fun than just studying.
- Data is only in session storage. So, if you close your browser, data will be deleted.
- Try it:  https://ai-retrybox.streamlit.app/

## 2. Features

- Feature 1: This project make cards out of the problems you got wrong, and save them so that you can review easily. You can also delete the cards.
- Feature 2: AI makes you a twin question, which is a question similar to what you got wrong but in different values.
- Feature 3: This program will tell you why you made a mistake.

## 3. Technologies Used

- Language: Python
- Libraries / Frameworks: Streamlit/GROQ
- Tools: GROQ AI

## 4. How to Run

1. Download or clone this repository.
2. Use UV to install the required libraries.
3. Copy secret.toml.example and change file name to secrets.toml.
4. Get a GROQ key in console.groq.com. Then put the GROQ key in the secrets.toml file.
5. Run the main program.

```bash
uv run streamlit run streamlit_app.py
```

## 5. Screenshots
<img width="1920" height="1080" alt="ai-retry-box" src="https://github.com/user-attachments/assets/f6bb5cfe-35f5-443d-a058-f0eec6cf6ba3" />



## 6. Challenges and Solutions

**Challenge:**
What was difficult? 
- To use GROQ AI, I need GROQ key but I couldn't get the GROQ key from secret.toml file.

**Solution:**
I used print `GROQ key`, changed the `GROQ key`, and checked other stuff until I found out that I forgot `"` in the end.


## 7. What I Learned

- I learned how to use GROQ AI API and GROQ key in my code, fix bug when ai toggle doesn't work, and use ai API in many ways.
- I improved my understanding of using ai API and streamlit in my code.
- I learned that ai API key is important in this code because without it, everything that uses ai doesn't work.

## 8. Future Improvements

- [ ] Learn how to use GROQ API key more easily.
- [ ] Improve on my debugging skills.
- [ ] Add more events to my program such as saving a hard problem for tomorrow.
