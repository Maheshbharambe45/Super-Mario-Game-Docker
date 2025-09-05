# Super Mario Bros - Browser Game

A fully functional Super Mario Bros game built with TypeScript, HTML5 Canvas, and modern web technologies. This game runs entirely in the browser and includes classic Mario mechanics like jumping, enemy stomping, coin collection, and platform physics.


## 🏗️ Project Structure

```
├── src/
│   ├── game/
│   │   ├── entities/
│   │   │   ├── Player.ts          # Player character with physics and controls
│   │   │   ├── Enemy.ts           # Enemy AI and behavior
│   │   │   ├── Coin.ts            # Collectible coins with animations
│   │   │   └── Platform.ts        # Platform/ground collision objects
│   │   ├── Game.ts                # Main game controller and state management
│   │   ├── GameRenderer.ts        # Rendering engine for all game objects
│   │   ├── InputHandler.ts        # Keyboard input management
│   │   ├── SoundManager.ts        # Audio effects using Web Audio API
│   │   └── CollisionDetector.ts   # Physics collision detection system
│   ├── styles/
│   │   └── game.css               # Game UI and canvas styling
│   └── main.ts                    # Application entry point and game loop
├── index.html                     # Main HTML file
├── Dockerfile                     # Container configuration
├── package.json                   # Dependencies and scripts
└── README.md                      # This file
```


## 🚀 Getting Started

### Prerequisites
- Node.js 18 or higher
- npm or yarn package manager

### Local Development

1. **Clone and install dependencies:**
```bash
git clone <repository-url>
cd super-mario-game
npm install
```

2. **Start the development server:**
```bash
npm run dev
```

3. **Open your browser and navigate to the local development URL**

### Building for Production

```bash
npm run build
npm run preview
```

## 🐳 Docker Containerization

This application can be containerized using Docker for easy deployment and distribution.

### Building the Docker Image

1. **Build the image:**
```bash
docker build -t super-mario-game .
```

2. **Run the container:**
```bash
docker run -p 8080:8080 super-mario-game
```

3. **Access the game:**
Open your browser and navigate to `http://localhost:8080`

### Docker Image Details

The Dockerfile:
- Uses Node.js 18 Alpine for a lightweight base image
- Installs dependencies and builds the application
- Serves the built files using http-server
- Exposes port 8080 for web access
- Includes proper .dockerignore for optimized builds

### Production Deployment

For production deployment, you can push the Docker image to a container registry:

```bash
# Tag for registry
docker tag super-mario-game your-registry/super-mario-game:latest

# Push to registry
docker push your-registry/super-mario-game:latest

# Deploy to your container platform
docker run -d -p 80:8080 your-registry/super-mario-game:latest
```
# credits - Abhishek.Veeramalla