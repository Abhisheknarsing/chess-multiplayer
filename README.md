# Chess Multiplayer Game

A complete chess game application with multiple modes including AI opponents, learning tools, puzzles, and multiplayer functionality.

## Features

- **Play vs AI**: Challenge our advanced Stockfish AI opponent with adjustable difficulty levels
- **Learning Mode**: Interactive teaching game with real-time tips and move explanations
- **Chess Puzzles**: Solve tactical puzzles to sharpen your chess skills
- **Two Player Mode**: Play against a friend on the same device
- **Game Analysis**: Analyze your games with computer evaluation
- **Statistics Tracking**: Track your progress with detailed statistics

## Project Structure

```
├── index.html          # Main landing page
├── game.html           # Play vs AI mode
├── two-player.html     # Two player local mode
├── puzzles.html        # Chess puzzles mode
├── chess-teaching-game.html  # Learning mode
├── analysis.html       # Game analysis mode (referenced in index)
├── settings.html       # Settings and preferences (referenced in index)
```

## Getting Started

### Prerequisites

- A modern web browser
- Python 3 (for running the local server)

### Running the Application

1. Clone or download this repository
2. Navigate to the project directory
3. Run the Python HTTP server:

```bash
python3 -m http.server 8000
```

4. Open your browser and go to `http://localhost:8000`

### Alternative Server Options

If you have Node.js installed, you can also use:

```bash
npx serve
```

Or with Node.js http-server:

```bash
npx http-server
```

## Game Modes

### 1. Play vs AI
Challenge our advanced AI opponent powered by Stockfish. Adjust difficulty levels to match your skill level.

### 2. Learning Mode
Interactive teaching game with real-time tips and move explanations to help you learn chess strategy.

### 3. Chess Puzzles
Solve tactical puzzles to improve your pattern recognition and tactical awareness.

### 4. Two Player Mode
Play against a friend on the same device. Perfect for local matches and teaching.

## Technologies Used

- HTML5
- CSS3 (Tailwind CSS)
- JavaScript
- Stockfish.js (for AI functionality)

## Local Development

The application uses localStorage to save:
- Game statistics
- Recent games
- User preferences
- Puzzle progress

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Stockfish](https://stockfishchess.org/) - Open source chess engine
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework