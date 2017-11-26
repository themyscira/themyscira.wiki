Implement a text-based (CLI) Chatbot in which:
- The bot will start by asking the user's name
- The bot will recognise and have pre-programmed responses to 5 phrases
- If the bot does not recognise a phrase, it will respond with "I don't know what that means"


Bonus:
- Add a keyword which when typed by the user will end the session
- Add a prompt in front of each line so you know who is speaking
- Make the bot and the user's text different colours
- Make the bot ask more questions (age, job etc) and remember the answer
- When the bot does not recognise a phrase, it should ask for the correct response and remember both 
- The bot should get bored after some time and quit the conversation
- The bot should save what it learns to a file and reload it when started again 
- Use regular expressions to partially match phrases instead of hard-coding just 5 (eg
```
User: Isn't x great?
Bot: Meh, I think x is overrated
```
)

(this project is based on this [Makers Academy challenge](https://github.com/makersacademy/chatterbox-challenge))