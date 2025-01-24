# Jarvis - AI Chatbot Wiki

Welcome to the official wiki for **Jarvis**, an AI chatbot inspired by J.A.R.V.I.S. from Iron Man. Jarvis is a fully functional assistant with voice recognition and text input capabilities. It can search Wikipedia, provide news updates, download and play media, and much more!

---

## Table of Contents

- [About](https://github.com/ry207/Jarvis/wiki/Home/_edit#about)
- [Installation](https://github.com/ry207/Jarvis/wiki/Home/_edit#installation)
- [Features](https://github.com/ry207/Jarvis/wiki/Home/_edit#features)
- [Usage](https://github.com/ry207/Jarvis/wiki/Home/_edit#usage)
- [Requirements](https://github.com/ry207/Jarvis/wiki/Home/_edit#requirements)
- [Contributions](https://github.com/ry207/Jarvis/wiki/Home/_edit#contributions)
- [Known Issues](https://github.com/ry207/Jarvis/wiki/Home/_edit#known-issues)

---

## About

Jarvis is designed to be a fun and practical chatbot that can perform various tasks through both voice and text commands. Whether you're looking to retrieve information, control your system, or just have fun, Jarvis has you covered!

---

## Installation

### Prerequisites
Ensure you have the following Python packages installed:

```
pip install SpeechRecognition pyttsx3 colorconsole beautifulsoup4 yt-dlp
```

Alternatively, install all dependencies using the requirements file:

```
pip install -r requirements.txt
```

### Running Jarvis

1. Clone the repository.
2. (Optional) Create and activate a virtual environment:

```
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

3. Run the chatbot:

```
python3 speech.py
```

---

## Features

Jarvis can perform a wide range of tasks, including:

- **General Commands:**
  - `help` - Shows available commands.
  - `shut down` - Powers off your machine.
  - `system` - Execute terminal commands (e.g., `ls`, `echo`).

- **Entertainment:**
  - `joke` - Displays a funny animation.
  - `random` - Tells a random fact.
  - `movie` - Plays a media file.
  - `get video` - Downloads any youtube video from URL

- **Information Retrieval:**
  - `search` - Searches Wikipedia for a topic.
  - `news` - Fetches hacker news headlines.
  - `download` - Saves a Wikipedia page locally.
  - `dictionary` - Search any word and get a definition.
  
- **System Utilities:**
  - `who am I` - Displays network details.
  - `tree` - Shows active tasks.
  - `terminal` - SSH into your local machine.
  - `memory` - Shows memory usage and more.

---

## Usage

Interact with Jarvis by using voice or text input. In speech mode, press `Enter` to activate listening.

Or use in text mode for more precise searches and downloads

Note - For these example commands I use some example info so you may not get the same results.

**Example Commands:**

```
Jarvis >> search 
>> What would you like to search: Adam Sandler
>> Searching...
>> searching at https://en.wikipedia.org/w/index.php?title=Adam_Sandler&action=info
>> American comedian and actor (born 1966)

```

```
Jarvis >> terminal 
>> Whats the device name:  bernard
>> 102.129.154.255
>> Copy the ip above then paste here: <the ip provided>102.129.154.255
>> Now enter your password and continue.
>> <host name>@<ip>'s password: <device password>
>> bernard@102.129.154.255 $ 

```

```

Jarvis >> new project
>> What should this folder be named: <name of folder>
Jarvis >> 

```
*now you should have a new folder in your home directory. Want to add better functionality at some point.*

```

Jarvis >> new project
>> What should this folder be named: <name of folder>
Jarvis >> 

```

```

Jarvis >> get video
>> URL: <youtube video url>

```

Now we can view the file with the movie command

```

Jarvis >> movie
>> Name of video file: 'Me at the zoo.webm'

```

```

Jarvis >> hack
>> Select level 0-34: 0
>> Password is bandit0, good luck.
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

>> bandit0@bandit.labs.overthewire.org's password: 

>> bandit0@bandit:~$ 


```

```

Jarvis >> download
>> Wikipage to get: Mark Zuckerberg
>> Serving HTTP on 127.0.0.1 port 8000 (http://127.0.0.1:8000/) ...


```

```

Jarvis >> definition
>> Word to search: negligent
>> searching at: https://www.merriam-webster.com/dictionary/negligent?src=search-dict-hed
-------------------------------------------------------------------
Word:           negligent

Definition:      1    a   : marked by or given to neglect especially habitually or culpably was a careless workman, negligent of details—Edith Hamilton       b   : failing to exercise the care expected of a reasonably prudent person in like circumstances negligent about traffic regulations       
-------------------------------------------------------------------
Jarvis >> 



```
---

## Requirements

To run Jarvis smoothly, you need the following:

- Python 3.x
- Libraries: `SpeechRecognition`, `pyttsx3`, `colorconsole`, `beautifulsoup4`, `yt-dlp`
- A working microphone (for speech mode)

---

## Contributions

We welcome contributions! Feel free to suggest new features, report issues, or submit pull requests.

---

## Known Issues

- Speech recognition may struggle with unclear or fast speech.
- Certain commands may not work on all operating systems.

---

Thank you for using Jarvis! 🚀

