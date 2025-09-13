# Basic Conversational Chatbot for Hackathon Experimentation

A **modular, extensible chatbot framework** built in Python using keyword matching, simple NLP, and designed for easy integration of AI/ML features. Perfect for hackathons, prototyping, and learning conversational AI concepts.

![Python](https://img.shields.io/badge/Python-3.7+-blue)
![Flask](https://img.shields.io/badge/Flask-2.3+-green)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-Ready%20for%20Hackathon-red)

## 🚀 Features

### Core Functionality
- ✅ **Natural Language Understanding**: Keyword matching and intent classification
- ✅ **Conversation Logging**: Comprehensive logging with analytics
- ✅ **Extensible Architecture**: Easy integration of AI/ML features
- ✅ **Multi-Interface Support**: Terminal and web interfaces
- ✅ **Context Awareness**: Basic conversation memory
- ✅ **Help System**: Built-in help and feature discovery

### Built-in Capabilities
- 🤝 **Greetings & Small Talk**: Natural conversation starters
- ❓ **FAQ Handling**: Answers common questions about AI
- 😄 **Entertainment**: Jokes and light humor
- ⏰ **Utility Functions**: Time, date, and basic information
- 📊 **Analytics**: Conversation statistics and insights

### Advanced Features (Extensible)
- 🧠 **Sentiment Analysis**: Detect user emotions (with TextBlob)
- 🤖 **ML Intent Classification**: Machine learning-based intent detection (with scikit-learn)
- 💭 **Context Management**: Remember conversation history
- 🎭 **Personality Engine**: Adaptive response styles
- 🔌 **API Integration**: Ready for external service integration

## 📁 Project Structure

```
chatbot_project/
├── chatbot_core.py          # Main chatbot implementation
├── flask_app.py             # Flask web interface
├── chat_terminal.py         # Terminal interface runner
├── config.py                # Configuration settings
├── extensions.py            # AI/ML extension examples
├── requirements.txt         # Python dependencies
├── templates/
│   └── chat.html           # Web interface template
├── chat_logs.json          # Conversation logs (generated)
└── README.md               # This file
```

## 🛠️ Installation & Setup

### 1. Clone or Download

```bash
# Download the chatbot files to your project directory
mkdir hackathon_chatbot
cd hackathon_chatbot
# Copy all the provided files into this directory
```

### 2. Install Dependencies

```bash
# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install basic dependencies
pip install flask

# Optional: Install NLP extensions
pip install nltk spacy textblob scikit-learn

# Or install from requirements file
pip install -r requirements.txt
```

### 3. Optional: Setup NLTK (for advanced text processing)

```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')
```

## 🎮 Usage

### Terminal Interface (Quick Start)

```bash
# Basic usage
python chat_terminal.py

# With custom settings
python chat_terminal.py --personality casual
python chat_terminal.py --no-logging
python chat_terminal.py --log-file my_chat.json
```

**Sample Terminal Conversation:**
```
👤 You: hello
🤖 Bot: Hello! How can I help you today? 😊

👤 You: tell me a joke
🤖 Bot: Why don't scientists trust atoms? Because they make up everything! 😄

👤 You: what is AI?
🤖 Bot: AI (Artificial Intelligence) is the simulation of human intelligence in machines...

👤 You: help
🤖 Bot: I can help you with:
• General conversation and greetings
• Answer questions about AI
• Tell jokes
• Provide information on various topics
• Type 'help' anytime for this menu
```

### Web Interface (Full Experience)

```bash
# Start Flask web server
python flask_app.py

# Visit in browser:
# http://localhost:5000
```

**Web Interface Features:**
- 🎨 Modern, responsive design
- 💬 Real-time chat interface
- 🚀 Quick action buttons
- 📊 Analytics dashboard
- 📱 Mobile-friendly

### Direct Integration

```python
from chatbot_core import ChatBot

# Initialize chatbot
bot = ChatBot(enable_logging=True)

# Process single message
response = bot.process_message("Hello!")
print(response)

# Get analytics
if bot.enable_logging:
    analytics = bot.logger.get_analytics()
    print(analytics)
```

## 🧪 Testing & Examples

### Basic Conversation Testing

```python
# Test different types of inputs
test_messages = [
    "hello",
    "what is artificial intelligence?",
    "tell me a joke",
    "help",
    "what time is it?",
    "who are you?",
    "goodbye"
]

bot = ChatBot()
for message in test_messages:
    response = bot.process_message(message)
    print(f"Input: {message}")
    print(f"Output: {response}\n")
```

### Analytics Testing

```python
bot = ChatBot(enable_logging=True)

# Have some conversations
responses = [
    bot.process_message("hello"),
    bot.process_message("tell me about AI"),
    bot.process_message("that's interesting"),
    bot.process_message("tell me a joke")
]

# View analytics
analytics = bot.logger.get_analytics()
print("Analytics:", analytics)
```

## 🔧 Configuration

### Basic Configuration (`config.py`)

```python
class ChatBotConfig:
    ENABLE_LOGGING = True
    LOG_FILE = "chat_logs.json"
    FLASK_PORT = 5000
    BOT_PERSONALITY = "friendly"  # friendly, professional, casual, humorous
    MAX_MESSAGE_LENGTH = 500
```

### Personality Customization

```python
# Modify responses in config.py
PERSONALITY_RESPONSES = {
    "friendly": {
        "greeting": ["Hello! How can I help you today? 😊"],
        "unknown": ["I'm not quite sure about that. Could you try rephrasing?"]
    },
    "professional": {
        "greeting": ["Good day. How may I assist you?"],
        "unknown": ["I do not have information on that topic."]
    }
}
```

## 🚀 Extension Examples

### 1. Adding Sentiment Analysis

```python
from extensions import SentimentAnalyzer

# Initialize sentiment analyzer
sentiment = SentimentAnalyzer()

# Analyze user input
def enhanced_process_message(user_input):
    sentiment_result = sentiment.analyze_sentiment(user_input)

    # Adapt response based on sentiment
    if sentiment_result['label'] == 'negative':
        return "I'm sorry you're feeling that way. How can I help?"
    else:
        return standard_response(user_input)
```

### 2. Adding ML Intent Classification

```python
from extensions import MLIntentClassifier

# Train and use ML classifier
classifier = MLIntentClassifier()
classifier.train()

def ml_process_message(user_input):
    intent, confidence = classifier.predict_intent(user_input)
    return generate_response_for_intent(intent, confidence)
```

### 3. Adding Context Memory

```python
from extensions import ContextManager

context = ContextManager()

def context_aware_response(user_input, bot_response, intent):
    # Add to context
    context.add_exchange(user_input, bot_response, intent)

    # Check if user is referencing previous conversation
    if context.should_reference_context(user_input):
        context_summary = context.get_context_summary()
        return f"Regarding our previous conversation about {context_summary}: {bot_response}"

    return bot_response
```

## 📊 Analytics & Logging

### Conversation Analytics

The chatbot automatically tracks:
- Total conversation count
- Intent distribution
- Average confidence scores
- Most common topics
- User interaction patterns

### Log Format

```json
{
  "timestamp": "2024-01-15T10:30:00",
  "user_input": "hello",
  "bot_response": "Hello! How can I help you today?",
  "intent": "greeting",
  "confidence": 0.95
}
```

### Accessing Analytics

```python
# Terminal
python chat_terminal.py
# Type "analytics" in chat

# Web interface
# Visit: http://localhost:5000/analytics

# Programmatically
analytics = bot.logger.get_analytics()
print(f"Total conversations: {analytics['total_conversations']}")
```

## 🌐 Web Interface API

### Endpoints

- `GET /` - Chat interface
- `POST /chat` - Send message
- `GET /analytics` - Get conversation analytics
- `GET /health` - Health check

### API Usage

```javascript
// Send message to chatbot
fetch('/chat', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({message: 'Hello!'})
})
.then(response => response.json())
.then(data => console.log(data.bot_response));
```

## 🔮 Future Extensions

### Easy Integration Points

1. **Advanced NLP**:
   ```python
   # Add spaCy for better text processing
   import spacy
   nlp = spacy.load("en_core_web_sm")
   ```

2. **Machine Learning**:
   ```python
   # Add scikit-learn for ML classification
   from sklearn.feature_extraction.text import TfidfVectorizer
   from sklearn.svm import SVC
   ```

3. **External APIs**:
   ```python
   # Add weather, news, or other APIs
   import requests
   weather_data = requests.get(f"api.weather.com/current/{city}")
   ```

4. **Database Integration**:
   ```python
   # Add SQLite/PostgreSQL for persistent storage
   import sqlite3
   # Store conversation history in database
   ```

5. **Voice Integration**:
   ```python
   # Add speech recognition/synthesis
   import speech_recognition as sr
   import pyttsx3
   ```

## 🛡️ Error Handling & Robustness

### Built-in Error Handling

- Input validation and sanitization
- Graceful degradation when NLP libraries unavailable
- Comprehensive logging of system events
- Recovery from network/file system errors

### Testing Your Extensions

```python
def test_chatbot_robustness():
    bot = ChatBot()

    # Test edge cases
    test_cases = [
        "",  # Empty input
        "a" * 1000,  # Very long input
        "!@#$%^&*()",  # Special characters
        "hello" * 100,  # Repetitive input
    ]

    for test_input in test_cases:
        try:
            response = bot.process_message(test_input)
            print(f"✅ Handled: {test_input[:50]}...")
        except Exception as e:
            print(f"❌ Failed: {e}")
```

## 🎯 Hackathon Tips

### Quick Setup (5 minutes)

1. **Copy files** to your project directory
2. **Install Flask**: `pip install flask`
3. **Run terminal version**: `python chat_terminal.py`
4. **Test basic functionality**: Try greetings, jokes, help
5. **Launch web interface**: `python flask_app.py`

### Demo Script

```python
# Perfect for live demos
demo_messages = [
    "hello",                    # Show greeting
    "what can you do?",        # Show capabilities
    "tell me about AI",        # Show knowledge
    "tell me a joke",          # Show personality
    "analytics",               # Show analytics
    "goodbye"                  # Show conclusion
]

bot = ChatBot()
for msg in demo_messages:
    print(f"👤 Demo: {msg}")
    print(f"🤖 Bot: {bot.process_message(msg)}\n")
```

### Customization for Your Project

1. **Update intents** in `chatbot_core.py` for your domain
2. **Modify responses** to match your project theme
3. **Add domain-specific patterns** and keywords
4. **Integrate with your existing APIs** or databases
5. **Customize web interface** styling in `chat.html`

## 📚 Learning Resources

### Chatbot Development
- [Building Chatbots with Python](https://realpython.com/build-a-chatbot-python-chatterbot/)
- [Natural Language Processing with Python](https://www.nltk.org/book/)
- [Flask Web Development Tutorial](https://flask.palletsprojects.com/tutorial/)

### NLP & Machine Learning
- [spaCy Documentation](https://spacy.io/usage)
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)
- [TextBlob Documentation](https://textblob.readthedocs.io/)

### Hackathon Resources
- [Chatbot Architecture Patterns](https://blog.botframework.com/2019/05/01/chatbot-architecture-patterns/)
- [Conversational AI Best Practices](https://developers.google.com/assistant/conversational/best-practices)

## 🤝 Contributing

This is a hackathon project designed for experimentation and learning. Feel free to:

- Fork and modify for your needs
- Add new intent patterns and responses  
- Implement additional AI/ML features
- Improve the web interface
- Add new personality types
- Create domain-specific extensions

## 📄 License

MIT License - Feel free to use in hackathons, learning projects, and commercial applications.

## 🆘 Support & Troubleshooting

### Common Issues

1. **Import Errors**:
   ```bash
   # Missing dependencies
   pip install flask

   # Optional NLP libraries
   pip install nltk spacy textblob
   ```

2. **Port Already in Use**:
   ```python
   # Change port in flask_app.py
   app.run(port=5001)
   ```

3. **Permission Errors**:
   ```bash
   # Make sure you have write permissions for log files
   chmod 755 .
   ```

4. **NLTK Data Missing**:
   ```python
   import nltk
   nltk.download('all')
   ```

### Getting Help

- Check the conversation logs in `chat_logs.json`
- Review system logs in `chatbot_system.log`
- Test with simple inputs first
- Verify all dependencies are installed

---

**Ready to build amazing conversational AI? Start chatting!** 🚀🤖

---

*Built for hackathons, designed for extensibility, powered by Python.* ✨
