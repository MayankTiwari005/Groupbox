# Groupbox, a personal chat-room for you near ones

A real-time group chat application built with Flask and Socket.IO. Create or join rooms instantly and chat with anyone who has the room code. A small low level
designed model for bi-directional chating and discussions that are disposable.
A good use is that they are disposable so ya, they are one time unique id rooms where you can discuss on specific topics or add multiple people,which can be limited
according to user.

---

## Features

- Create a room and get a unique room code
- Join any existing room with a code
- Real-time messaging with no page refresh
- Date time mentioned chats
- System notices when someone joins or leaves
- Send messages with the Send button
- Rooms auto-delete when everyone leaves or if single person present in room and refreshes the page

---

## Tech Stack

- **Backend** — Python, Flask, Flask-SocketIO
- **Frontend** — HTML, CSS, Vanilla JavaScript
- **Real-time** — Socket.IO
- **Environment** — python-dotenv

---

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/MayankTiwari005/Groupbox.git
cd Groupbox
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Create a `.env` file

```
SECRET_KEY= write_or_simply_use_this_line
You can use this same line but should be inside .env file
```

### 4. Run the app

```bash
python main.py
use it then in the localhost :)
```

Open `http://127.0.0.1:5000` in your browser.

---

## Project Structure

```
Groupbox/
├── static/
│   └── css/
│       └── style.css
├── templates/
│   ├── base.html
│   ├── home.html
│   └── room.html
├── main.py
├── requirements.txt
├── .gitignore
```

---

## Environment Variables

| Variable | Description |
|---|---|
| `SECRET_KEY` | Flask session secret key — keep this private |

---

## Deployment

This app is ready to deploy on [Render](https://render.com):

# Future Scope
- Can add better UI
- Better security features using JWT or Oauth for using the application
- Security and privacy can be enhanced by region limit
- Major CSS changes for appealing look

## Author

**Mayank Tiwari**
