# 🃏 Blackjack Card Game — TypeScript

A **console-based Blackjack Card Game** built using **TypeScript**, created mainly to **revise and practice core TypeScript concepts** such as interfaces, classes, enums, and modular code structure.

This project focuses on **game logic and TypeScript fundamentals**, without using any frontend framework or UI.

---

## 🎯 Project Objective

- Revise **TypeScript basics and core concepts**
- Practice:
  - Interfaces and Enums
  - Classes and Object-Oriented Programming
  - Type safety and strict typing
  - Module imports and exports
- Implement a complete **Blackjack game loop** in TypeScript

---

## 🛠️ Tech Stack

- **TypeScript**
- **Node.js**
- Console-based application

---

## 🧠 Game Features

- ♠️ Player vs Dealer Blackjack gameplay
- 💰 Betting system with initial balance
- 🎲 Dealer follows standard rules (hits until 17)
- 🎯 Blackjack detection (21 with first two cards)
- 💥 Bust and push (tie) handling
- 🔄 Automatic deck shuffle and reset

---

## 📂 Project Structure

```
src/
├── index.ts    # Main game loop and gameplay logic
├── card.ts     # Card class implementation
├── deck.ts     # Deck creation, shuffle and dealing logic
├── types.ts    # Interfaces and enums (ICard, Suit, etc.)
└── utils.ts    # Helper functions (hand value, input, shuffle)
```

---

## 🧩 Core Concepts Used

### 🔹 Object-Oriented Programming
- `Card` class represents individual playing cards
- `Deck` class handles deck generation, shuffling, and dealing

### 🔹 TypeScript Interfaces & Enums
- `ICard` interface ensures card structure consistency
- `Suit` enum represents card suits (♠️ ♥️ ♦️ ♣️)
- `IDealable` interface defines deck behavior

### 🔹 Game Logic Implementation
- Separate player and dealer turns
- Dynamic hand value calculation (Ace = 1 or 11)
- Continuous game loop until balance reaches zero

---

## 🚀 How to Run the Project

### 1️⃣ Clone the repository
```bash
git clone https://github.com/<your-username>/Blackjack-CardGame.git
cd Blackjack-CardGame
```

### 2️⃣ Install dependencies
```bash
npm install
```

### 3️⃣ Compile TypeScript
```bash
npx tsc
```

### 4️⃣ Run the game
```bash
node dist/index.js
```
*(Output directory may vary based on your `tsconfig.json`)*

---

## 📝 Example Gameplay

```
💰 Player funds: $100

Your hand: A♠, 9♥ (Total: 20)
Dealer's hand: K♦, [Hidden]

Hit or Stand? (h/s): s

Dealer reveals: K♦, 7♣ (Total: 17)
🎉 You win! Dealer stands at 17.

💰 Balance: $110
```

---

## 🎮 Game Rules

- **Objective**: Get as close to 21 as possible without going over
- **Card Values**:
  - Number cards: Face value (2-10)
  - Face cards (J, Q, K): 10
  - Ace: 1 or 11 (calculated automatically)
- **Dealer Rules**: Must hit until reaching at least 17
- **Blackjack**: 21 with first two cards (pays 3:2)
- **Bust**: Over 21 = automatic loss
- **Push**: Tie with dealer = bet returned

---

## ⚠️ Notes

- This project is **learning-focused**
- No UI or frontend involved
- Advanced Blackjack rules (split, double down, insurance) are not implemented
- Built purely for **TypeScript revision and practice**

---

## 🎓 What I Learned

- Implementing game logic with TypeScript's type system
- Creating reusable classes and interfaces
- Working with enums for fixed sets of values
- Managing game state and flow control
- Building modular, maintainable code structure

---

## 🚧 Future Enhancements

- [ ] Add split functionality
- [ ] Implement double down feature
- [ ] Add insurance betting option
- [ ] Multiple deck support
- [ ] Save/load game state
- [ ] Statistics tracking

---

## 👤 Author

**Anuj Soni**

---

## ⭐ Feedback & Contribution

If you find this project useful:

- ⭐ **Star** the repository
- 🍴 **Fork** it and extend the game
- 🧠 Add new features or improvements
- 📝 Share feedback via issues

---

## 📄 License

This project is open source and available for educational purposes.

---

**Happy Coding! 🎉**
