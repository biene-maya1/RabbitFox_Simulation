# Foxes vs Rabbits — Predator-Prey Simulation

A modular predator-prey simulation written in C++ featuring foxes, rabbits, and strawberries evolving on a dynamic grid-based ecosystem.

The project combines object-oriented programming, simulation systems, modular architecture, and graphical rendering with SFML.

![Simulation Screenshot](images/simulation.png)

---

## Features

- Predator-prey ecosystem simulation
- Two animal species:
  - Rabbits
  - Foxes
- Hunger and survival mechanics
- Reproduction system
- Dynamic movement on a 2D grid
- Strawberries as a food source for rabbits
- Real-time graphical rendering with SFML
- Export system for simulation frames
- Unit tests with Doctest
- Modular C++ architecture


---

## Building & Running

### CLI Version

```bash
make main
./main
```

### SFML Version

```bash
make sfml
./sfml_sim
```

### Unit Tests

```bash
make test
./test
```

## Dependencies

- C++17
- SFML 2.5+
- Doctest

---

## Design Highlights

### Coord
Handles 2D coordinates and neighbor relationships.

### Ensemble
Custom data structure used for ID and neighborhood management.

### Animal
Represents animals with:
- species
- hunger
- position
- behavior logic

### Population
Tracks all animals and manages updates and unique IDs.

### Grille
Maintains the 2D world representation and object placement.

### Jeu
Main simulation engine coordinating:
- turns
- movement
- feeding
- reproduction
- interactions between species

---

## SFML Interface

The SFML version provides:
- real-time simulation rendering
- animated ecosystem visualization
- interactive simulation launching
- graphical representation of animals and food

---

## Unit Testing

The project includes unit tests covering:
- coordinate validity
- custom structures
- animal behavior
- population management
- grid consistency
- simulation engine logic

---

## Learning Goals

This project was developed to explore:
- object-oriented programming
- software engineering
- simulation systems
- modular C++ design
- graphical rendering with SFML
- unit testing
- ecosystem modeling
