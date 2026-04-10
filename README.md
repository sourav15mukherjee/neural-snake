# Neural Snake 🧠🐍

A neural network-based Snake game that learns to play using Genetic Algorithms. Watch AI evolve from random movements to strategic gameplay in real-time.

![Neural Snake Demo](demo.gif)

## 🎯 What This Is

Neural Snake demonstrates **neuroevolution** - training neural networks using Darwinian evolution instead of traditional backpropagation. The AI starts as a complete beginner and evolves sophisticated behaviors like food-hunting and self-avoidance over generations.

## ✨ Features

- **Real-time Evolution**: Watch 20 AI snakes compete and evolve generation by generation
- **Neural Network Visualization**: See the "brain" in action with live input/output displays
- **Interactive Training**: Adjust hyperparameters (hidden nodes, population size, mutation rate) on the fly
- **Progress Tracking**: Visual charts showing fitness improvement over generations
- **Champion Highlighting**: Best-performing snakes get the gold treatment

## 🚀 Live Demo

Open `index.html` in any modern browser. No server required - runs entirely client-side!

```bash
# Clone the repo
git clone https://github.com/sourav15mukherjee/neural-snake.git

# Navigate and open
cd neural-snake
open index.html  # or double-click the file
```

## 🧠 How It Works

### Neural Network Architecture

```
Input Layer (11 neurons)
├── Danger Detection (3)
│   ├── Straight ahead
│   ├── Left
│   └── Right
├── Current Direction (4)
│   ├── Up, Down, Left, Right (one-hot)
└── Food Direction (4)
    ├── Up, Down, Left, Right

Hidden Layer (16 neurons, configurable)
└── ReLU activation

Output Layer (3 neurons)
├── 0: Go Straight
├── 1: Turn Left
└── 2: Turn Right
```

### Genetic Algorithm

1. **Population**: 20 random neural networks per generation
2. **Fitness Function**: `(score × 1000) + steps_taken`
   - Rewards eating food (1000 points each)
   - Rewards survival (1 point per step)
3. **Selection**: Tournament selection from top 8 performers
4. **Crossover**: Uniform crossover (50/50 gene mixing)
5. **Mutation**: 5% chance per weight, ±0.5 adjustment
6. **Elitism**: Top 4 snakes cloned unchanged to next generation

## 🎮 Controls

| Control | Description |
|---------|-------------|
| Speed Slider | 1x to 100x simulation speed |
| Pause/Resume | Freeze/unfreeze evolution |
| Hidden Nodes | Configure neural network size (4-64) |
| Population Size | Number of snakes per generation (10-200) |
| Mutation Rate | Evolution randomness (0.01-1.0) |
| Apply & Retrain | Reset with new hyperparameters |
| Download Stats | Export generation history as JSON |

## 📊 Training Results

Typical evolution timeline:

| Generation | Best Score | Average Fitness |
|------------|------------|-----------------|
| 1 | 1-3 | ~500 |
| 10 | 5-8 | ~3,000 |
| 25 | 12-18 | ~8,000 |
| 50 | 25-35 | ~15,000 |
| 100+ | 40-60+ | ~30,000+ |

## 🔬 Technical Details

### Fitness Function Rationale

The dual-component fitness function creates selection pressure for both:
- **Food consumption**: Primary goal (1000× multiplier)
- **Survival**: Secondary goal (prevents early death)

Without the survival bonus, snakes would rush toward food recklessly. Without the food bonus, snakes might just circle forever avoiding walls.

### Mutation Strategy

- **Rate**: 5% balances exploration vs exploitation
- **Magnitude**: ±0.5 allows significant but not catastrophic changes
- **Scope**: All weights and biases eligible for mutation

### Termination Conditions

Snakes die when they:
1. Hit a wall (out of bounds)
2. Collide with their own body
3. Exceed 200 steps without eating food (prevents infinite loops)

## 🛠️ Customization

Edit the configuration section in `index.html`:

```javascript
const GRID_SIZE = 20;           // Game board size
let POPULATION_SIZE = 20;       // Snakes per generation
const INPUTS = 11;              // Neural network inputs
let HIDDEN = 16;                // Hidden layer neurons
const OUTPUTS = 3;              // Output actions
const MAX_STEPS_WITHOUT_FOOD = 200;  // Timeout threshold
let MUTATION_RATE = 0.05;       // Evolution randomness
```

## 🎓 Learning Resources

This project demonstrates:
- **Neural Networks**: Feedforward architecture with ReLU activation
- **Genetic Algorithms**: Selection, crossover, mutation, elitism
- **Neuroevolution**: Evolving network weights instead of training with gradients
- **Fitness Landscapes**: How selection pressure shapes behavior

## 📈 Future Improvements

- [ ] Save/load trained models
- [ ] Multiple food items
- [ ] Obstacle courses
- [ ] Multi-species competition
- [ ] Recurrent neural networks (memory)
- [ ] Visual mode (see what the snake "sees")

## 📝 License

MIT License - feel free to use, modify, and share!

## 🙏 Acknowledgments

Inspired by:
- [Neuroevolution of Augmenting Topologies (NEAT)](http://nn.cs.utexas.edu/downloads/papers/stanley.ec02.pdf)
- [Code Bullet's Snake AI](https://www.youtube.com/watch?v=3bhP7zulFfY)
- [Genetic Algorithms in AI](https://en.wikipedia.org/wiki/Genetic_algorithm)

---

**Made with 💚 and a lot of mutations**

[Live Demo](https://sourav15mukherjee.github.io/neural-snake) • [Report Bug](../../issues) • [Request Feature](../../issues)
