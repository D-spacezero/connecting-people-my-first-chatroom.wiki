# Socket.io

We hebben een debriefing en uitleg gehad van Socket.io en kunnen hiermee direct van slag. We hebben een basis opzet gekregen en deze kunnen we voor onszelf bekijken en in zijn werking ontleden. Voor meer informatie konden we altijd meer vinden op: https://socket.io/docs/v4/

Voor we binnen 'Visual Studio Code' van slag gaan is het naast npm init & npm install belangrijk via de terminal ook npm install socket.io te gebruiken. Zo weten we zeker dat benodigde middelen aanwezig zijn.

Het opzetten van de HTML is eenvoudig dit doe je als elk andere keer.

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ulti-Tv Chatroom</title>
  <link rel="stylesheet" href="/style.css">
</head>
<body>
  <main>
    <section>
      <header>
        <div class="grid-container">
          <div class="logo-container">
            <img src="/media/ulti.svg" alt="Ulti-Tv logo" />
          </div>
          <div class="user-count-container">
            <span class="user-count">0</span>&nbsp;<span class="user-label">users</span>&nbsp;online
          </div>
        </div>
      </header>
      <ul></ul>
      <form>
        <input type="text" autocomplete="off" placeholder="Chat live with different people...">
        <button><span>Send</span></button>
      </form>
    </section>
  </main>

  <!--- Import Socket.io en refereer naar de script.js  ---->
  <script src="/socket.io/socket.io.js"></script>
  <script src="/script.js"></script>
</body>

</html>

```
# Script.js
Bekijk hier de script.js en zie hoe de verschillende functionaliteiten als het geven van nieuwe kleuren per bericht voor onderscheid. En het weergeven wat de User count.

``` javascript
let socket = io();
let messages = document.querySelector('section ul');
let input = document.querySelector('input');
let userCount = document.querySelector('.user-count');
let previousColor = '';

document.querySelector('form').addEventListener('submit', (event) => {
  event.preventDefault();
  if (input.value) {
    const color = getRandomWhiteSmokeColor();
    socket.emit('message', {
      content: input.value,
      color: color !== previousColor ? color : getRandomWhiteSmokeColor(),
    });
    input.value = '';
  }
});

socket.on('message', (message) => {
  addMessage(message);
});

socket.on('history', (history) => {
  history.forEach((message) => {
    addMessage(message);
  });
});

function addMessage(message) {
  const li = document.createElement('li');
  li.textContent = message.content;
  li.style.backgroundColor = message.color;
  messages.appendChild(li);
  messages.scrollTop = messages.scrollHeight;
  previousColor = message.color;
}

function getRandomWhiteSmokeColor() {
  const shadesOfWhiteSmoke = [
    '#D8FFF4',
    '#FFD0B5',
    '#E2D6FF',
    '#989BFF',
    // Add more shades here if needed
  ];

  // Shuffle the array
  for (let i = shadesOfWhiteSmoke.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [shadesOfWhiteSmoke[i], shadesOfWhiteSmoke[j]] = [shadesOfWhiteSmoke[j], shadesOfWhiteSmoke[i]];
  }

  const currentIndex = shadesOfWhiteSmoke.indexOf(previousColor);
  const nextIndex = (currentIndex + 1) % shadesOfWhiteSmoke.length;
  return shadesOfWhiteSmoke[nextIndex];
}

// Update the online user count in the header
socket.on('userCount', (count) => {
  const userCountElement = document.querySelector('.user-count');
  const userLabelElement = document.querySelector('.user-label');

  userCountElement.textContent = count;
  userLabelElement.textContent = count === 1 ? 'user' : 'users';
});

```

# Server.js
Bekijk hoe kort en bondig de code van de server.js eigelijk is.

``` javascript
import * as path from 'path';
import { Server } from 'socket.io';
import { createServer } from 'http';
import express from 'express';

const app = express();
const http = createServer(app);
const io = new Server(http);
const port = process.env.PORT || 4242;

const historySize = 50;
let history = [];
let onlineUsers = 0;

app.use(express.static(path.resolve('public')));

io.on('connection', (socket) => {
  onlineUsers++;
  console.log('A user connected. Online users:', onlineUsers);
  io.emit('userCount', onlineUsers);
  
  io.emit('history', history);

  socket.on('message', (message) => {
    while (history.length > historySize) {
      history.shift();
    }
    history.push(message);
    io.emit('message', message);
  });

  socket.on('disconnect', () => {
    onlineUsers--;
    console.log('A user disconnected. Online users:', onlineUsers);
    io.emit('userCount', onlineUsers);
  });
});

http.listen(port, () => {
  console.log('Listening on http://localhost:' + port);
});

```

