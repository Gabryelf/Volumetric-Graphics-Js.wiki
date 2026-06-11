# Socket.IO Мультиплеер: Полная реализация

## 📋 Структура документации
Каждый шаг содержит **три части**:
1. **Сервер (Server)** — код на Node.js/Fastify
2. **NetworkManager** — клиентский менеджер сети
3. **Game (Main)** — интеграция в основной игровой цикл

---

## 🚀 Шаг 1: Настройка сервера и подключение Socket.IO

### 1.1 Сервер (server.js)
```javascript
import Fastify from "fastify";
import fastifyStatic from '@fastify/static';
import { Server } from 'socket.io';
import { fileURLToPath } from 'url';
import { dirname, join } from 'path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
const fastify = Fastify({ logger: false });
const port = 3000;

fastify.register(fastifyStatic, { root: __dirname });
fastify.get('/', (_, reply) => reply.sendFile('index.html'));

fastify.listen({ port, host: '0.0.0.0' }, () => {
    console.log(`Сервер: http://localhost:${port}`);
});

const io = new Server(fastify.server);
const sessions = new Map();
```

### 1.2 NetworkManager (NetworkManager.js)
```javascript
import { io } from 'socket.io-client';

export class NetworkManager {
    constructor() {
        this.socket = null;
        this.sessionId = null;
        this.playerName = null;
        this.modelIndex = null;
        this.onInit = null;
        this.onPlayerJoined = null;
        this.onPlayerMoved = null;
        this.onPlayerLeft = null;
        this.position = { x: 0, y: 0, z: 0 };
        this.rotation = { x: 0, y: 0, z: 0 };
    }
}
```

### 1.3 Game (main.js)
```javascript
class Game {
    constructor() {
        this.networkManager = null;
        this.remotePlayers = new Map();
        this.init();
    }
    
    init() {
        const urlParams = new URLSearchParams(window.location.search);
        const sessionId = urlParams.get('session');
        
        if (sessionId) {
            this.networkManager = new NetworkManager();
        }
    }
}
```

---

## 🔌 Шаг 2: Событие JOIN — подключение игрока к сессии

### 2.1 Сервер: обработка `join`
```javascript
class PlayerData {
    constructor(socketId, playerName, currentModel) {
        this.id = socketId;
        this.name = playerName;
        this.currentModel = currentModel || 0;
        this.position = { x: 0, y: 0, z: 0 };
        this.rotation = { x: 0, y: 0, z: 0 };
    }
}

io.on('connection', (socket) => {
    socket.on('join', (sessionId, playerName, currentModel) => {
        if (!sessions.has(sessionId)) {
            sessions.set(sessionId, new Map());
        }
        
        const session = sessions.get(sessionId);
        const playerData = new PlayerData(socket.id, playerName, currentModel);
        
        session.set(socket.id, playerData);
        sessions.set(socket.id, playerData);
        
        const otherPlayers = Array.from(session.values())
            .filter(p => p.id !== socket.id);
        socket.emit('init', otherPlayers);
        
        socket.broadcast.emit('playerJoined', playerData);
    });
});
```

### 2.2 NetworkManager: отправка `join` и приём `init`/`playerJoined`
```javascript
export class NetworkManager {
    connect(sessionId, playerName, modelIndex = 0) {
        this.sessionId = sessionId;
        this.playerName = playerName;
        this.modelIndex = modelIndex;
        this.socket = io();
        
        this.socket.on('connect', () => {
            this.socket.emit('join', sessionId, playerName, modelIndex);
        });
        
        this.socket.on('init', (players) => {
            if (this.onInit) this.onInit(players);
        });
        
        this.socket.on('playerJoined', (player) => {
            if (this.onPlayerJoined) this.onPlayerJoined(player);
        });
    }
}
```

### 2.3 Game: реализация колбеков для `init` и `playerJoined`
```javascript
class Game {
    init() {
        const urlParams = new URLSearchParams(window.location.search);
        const sessionId = urlParams.get('session');
        
        if (sessionId) {
            const playerName = urlParams.get('name') || `Player_${Math.floor(Math.random() * 1000)}`;
            this.networkManager = new NetworkManager();
            
            this.networkManager.onInit = (players) => {
                players.forEach(player => this.addRemotePlayer(player));
            };
            
            this.networkManager.onPlayerJoined = (player) => {
                this.addRemotePlayer(player);
            };
            
            this.networkManager.connect(sessionId, playerName, 0);
        }
    }
    
    addRemotePlayer(playerData) {
        if (this.remotePlayers.has(playerData.id)) return;
        
        this.remotePlayers.set(playerData.id, {
            model: null,
            targetPosition: playerData.position,
            targetRotation: playerData.rotation
        });
    }
}
```

---

## 🎮 Шаг 3: Событие MOVE — синхронизация позиций

### 3.1 Сервер: обработка `move`
```javascript
io.on('connection', (socket) => {
    socket.on('join', (sessionId, playerName, currentModel) => {
        // ... 
    });
    
    socket.on('move', (position, rotation) => {
        const player = sessions.get(socket.id);
        
        if (player) {
            player.position = position;
            player.rotation = rotation;
            
            socket.broadcast.emit('playerMoved', {
                id: socket.id,
                position: position,
                rotation: rotation
            });
        }
    });
});
```

### 3.2 NetworkManager: отправка `move` и приём `playerMoved`
```javascript
export class NetworkManager {
    connect(sessionId, playerName, modelIndex = 0) {
        this.sessionId = sessionId;
        this.playerName = playerName;
        this.modelIndex = modelIndex;
        this.socket = io();
        
        this.socket.on('connect', () => {
            this.socket.emit('join', sessionId, playerName, modelIndex);
        });
        
        this.socket.on('init', (players) => {
            if (this.onInit) this.onInit(players);
        });
        
        this.socket.on('playerJoined', (player) => {
            if (this.onPlayerJoined) this.onPlayerJoined(player);
        });
        
        this.socket.on('playerMoved', (data) => {
            if (this.onPlayerMoved) this.onPlayerMoved(data);
        });
        
        setInterval(() => {
            if (this.socket && this.socket.connected) {
                this.socket.emit('move', this.position, this.rotation);
            }
        }, 50);
    }
    
    sendPosition(position, rotation) {
        this.position = { ...position };
        this.rotation = { ...rotation };
    }
}
```

### 3.3 Game: отправка позиции и приём движений других игроков
```javascript
class Game {
    init() {
        const urlParams = new URLSearchParams(window.location.search);
        const sessionId = urlParams.get('session');
        
        if (sessionId) {
            const playerName = urlParams.get('name')
            this.networkManager = new NetworkManager();
            
            this.networkManager.onInit = (players) => {
                players.forEach(player => this.addRemotePlayer(player));
            };
            
            this.networkManager.onPlayerJoined = (player) => {
                this.addRemotePlayer(player);
            };
            
            this.networkManager.onPlayerMoved = (data) => {
                const remote = this.remotePlayers.get(data.id);
                if (remote && remote.model) {
                    remote.targetPosition = data.position;
                    remote.targetRotation = data.rotation;
                }
            };
            
            this.networkManager.connect(sessionId, playerName, 0);
        }
    }
    
    updateLocalShip(deltaTime) {
        if (!this.localShip) return;
        
        if (this.networkManager) {
            this.networkManager.sendPosition(
                this.localShip.position,
                this.localShip.rotation
            );
        }
    }
}
```

---

## 👋 Шаг 4: Событие LEAVE — отключение игрока

### 4.1 Сервер: обработка `disconnect`
```javascript
io.on('connection', (socket) => {
    socket.on('join', (sessionId, playerName, currentModel) => {
        // ... 
    });
    
    socket.on('move', (position, rotation) => {
        // ... 
    });
    
    socket.on('disconnect', () => {
        for (const [sessionId, session] of sessions) {
            if (session.has(socket.id)) {
                session.delete(socket.id);
                socket.broadcast.emit('playerLeft', socket.id);
                
                if (session.size === 0) {
                    sessions.delete(sessionId);
                }
                
                sessions.delete(socket.id);
                break;
            }
        }
    });
});
```

### 4.2 NetworkManager: приём `playerLeft`
```javascript
export class NetworkManager {
    connect(sessionId, playerName, modelIndex = 0) {
        this.sessionId = sessionId;
        this.playerName = playerName;
        this.modelIndex = modelIndex;
        this.socket = io();
        
        this.socket.on('connect', () => {
            this.socket.emit('join', sessionId, playerName, modelIndex);
        });
        
        this.socket.on('init', (players) => {
            if (this.onInit) this.onInit(players);
        });
        
        this.socket.on('playerJoined', (player) => {
            if (this.onPlayerJoined) this.onPlayerJoined(player);
        });
        
        this.socket.on('playerMoved', (data) => {
            if (this.onPlayerMoved) this.onPlayerMoved(data);
        });
        
        this.socket.on('playerLeft', (playerId) => {
            if (this.onPlayerLeft) this.onPlayerLeft(playerId);
        });
        
        setInterval(() => {
            if (this.socket && this.socket.connected) {
                this.socket.emit('move', this.position, this.rotation);
            }
        }, 50);
    }
    
    sendPosition(position, rotation) {
        this.position = { ...position };
        this.rotation = { ...rotation };
    }
}
```

### 4.3 Game: удаление игрока из сцены
```javascript
class Game {
    init() {
        const urlParams = new URLSearchParams(window.location.search);
        const sessionId = urlParams.get('session');
        
        if (sessionId) {
            const playerName = urlParams.get('name') || `Player_${Math.floor(Math.random() * 1000)}`;
            this.networkManager = new NetworkManager();
            
            this.networkManager.onInit = (players) => {
                players.forEach(player => this.addRemotePlayer(player));
            };
            
            this.networkManager.onPlayerJoined = (player) => {
                this.addRemotePlayer(player);
            };
            
            this.networkManager.onPlayerMoved = (data) => {
                const remote = this.remotePlayers.get(data.id);
                if (remote && remote.model) {
                    remote.targetPosition = data.position;
                    remote.targetRotation = data.rotation;
                }
            };
            
            this.networkManager.onPlayerLeft = (playerId) => {
                const remote = this.remotePlayers.get(playerId);
                if (remote && remote.model) {
                    this.sceneManager.getScene().remove(remote.model);
                    this.remotePlayers.delete(playerId);
                }
            };
            
            this.networkManager.connect(sessionId, playerName, 0);
        }
    }
}
```

---

## 🎨 Шаг 5: Полная реализация удалённых игроков (3D модели)

### 5.1 Game: метод `addRemotePlayer` с полной загрузкой модели
```javascript
class Game {
    addRemotePlayer(playerData) {
        if (this.remotePlayers.has(playerData.id)) return;
        
        const remoteLoader = new ModelLoader(this.sceneManager.getScene());
        new Ship(remoteLoader, playerData.currentModel || 0);
        
        const checkInterval = setInterval(() => {
            if (remoteLoader.model) {
                clearInterval(checkInterval);
                
                remoteLoader.model.position.copy(playerData.position);
                remoteLoader.model.rotation.copy(playerData.rotation);
                
                this.remotePlayers.set(playerData.id, {
                    model: remoteLoader.model,
                    targetPosition: { ...playerData.position },
                    targetRotation: { ...playerData.rotation }
                });
            }
        }, 50);
    }
}
```

### 5.2 Game: плавная интерполяция в анимационном цикле
```javascript
class Game {
    animate() {
        requestAnimationFrame(() => this.animate());
        const delta = this.clock.getDelta();
        
        this.updateLocalShip(delta);
        
        const interpolationFactor = 0.3;
        
        for (const [id, remote] of this.remotePlayers) {
            if (!remote.model) continue;
            
            if (remote.targetPosition) {
                remote.model.position.lerp(remote.targetPosition, interpolationFactor);
            }
            
            if (remote.targetRotation) {
                remote.model.rotation.x += (remote.targetRotation.x - remote.model.rotation.x) * interpolationFactor;
                remote.model.rotation.y += (remote.targetRotation.y - remote.model.rotation.y) * interpolationFactor;
                remote.model.rotation.z += (remote.targetRotation.z - remote.model.rotation.z) * interpolationFactor;
            }
        }
        
        if (this.cameraManager) {
            this.renderer.render(this.sceneManager.getScene(), this.cameraManager.getCamera());
        }
    }
}
```


---

## ✅ Финальный чеклист реализации

### Сервер (server.js)
- [ ] Fastify сервер с @fastify/static
- [ ] Socket.IO прикреплён к fastify.server
- [ ] Хранилище `sessions` (Map)
- [ ] Класс `PlayerData`
- [ ] Обработчик `join` с созданием сессии и рассылкой
- [ ] Обработчик `move` с обновлением и broadcast
- [ ] Обработчик `disconnect` с очисткой

### Клиент (NetworkManager.js)
- [ ] Подключение через `io()`
- [ ] Отправка `join` внутри `connect` события
- [ ] Обработка `init`, `playerJoined`, `playerMoved`, `playerLeft`
- [ ] Интервал отправки позиции (50ms)
- [ ] Метод `sendPosition(position, rotation)`

### Игра (game.js)
- [ ] Чтение `session` из URL параметров
- [ ] Создание NetworkManager только при наличии сессии
- [ ] Реализация всех 4 колбеков
- [ ] Метод `addRemotePlayer` с загрузкой модели
- [ ] Интерполяция позиций в `animate()`
- [ ] Отправка позиции из `updateLocalShip()`

---

## Тестирование

```bash
node server.js
```

```bash
http://localhost:3000/?session=test&name=Player1
http://localhost:3000/?session=test&name=Player2
http://localhost:3000/?session=test&name=Player3
```