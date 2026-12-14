# 🌐 TTS Converter with Language Translation

A simple Python project that translates English text into Hindi and converts the translated text into speech using Google Text-to-Speech (gTTS).

## 🚀 Features

- Translate text from English to Hindi
- Convert translated text into speech
- Automatically save audio as an MP3 file
- Play generated speech automatically
- Simple command-line interface

## 🛠️ Technologies Used

- Python
- gTTS (Google Text-to-Speech)
- deep-translator

## 📂 Project Structure

```
TTS-Converter-with-Language-Translation/
│
├── main.py
└── README.md
```

## 📦 Installation

1. Clone the repository:

```bash
git clone https://github.com/Ayush-Sharmaaa/TTS-Converter-with-Language-Translation.git
```

2. Navigate to the project directory:

```bash
cd TTS-Converter-with-Language-Translation
```

3. Install the required dependencies:

```bash
pip install gtts deep-translator
```

## ▶️ Usage

Run the program:

```bash
python main.py
```

Enter the text when prompted:

```text
Please enter a text: Hello, how are you?
```

Output:

```text
Original: Hello, how are you?
Translated: नमस्ते, आप कैसे हैं?
```

An audio file named `speech.mp3` will be generated and played automatically.

## 💻 Example

Input:

```text
Artificial Intelligence is transforming the world.
```

Translated Output:

```text
कृत्रिम बुद्धिमत्ता दुनिया को बदल रही है।
```

Audio Output:

```text
speech.mp3
```

## 🔧 How It Works

1. User enters text in English.
2. GoogleTranslator translates the text to Hindi.
3. gTTS converts the translated text into speech.
4. The speech is saved as an MP3 file.
5. The generated audio plays automatically.

## 📈 Future Improvements

- Support multiple languages
- Add a graphical user interface (GUI)
- Allow users to choose source and target languages
- Save translation history
- Web application deployment using Streamlit

## 🤝 Contributing

Contributions are welcome. Feel free to fork the repository and submit a pull request.

## 📜 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Ayush Sharma**

Engineering student of Artificial Intelligence & Machine Learning 

- GitHub: https://github.com/Ayush-Sharmaaa

⭐ If you found this project useful, consider giving it a star!
