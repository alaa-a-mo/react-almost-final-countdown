# ⏱️ Almost Final Countdown

A React timer challenge app where you try to stop a countdown as close as possible to the target time.

The project was built as part of my React learning journey, with a focus on working with **Refs, `forwardRef`, `useImperativeHandle`, Portals, and timers**.

## 📸 Screenshot

![Almost Final Countdown](./src/assets/almost-final-countdown.png)

## 🚀 Features

- Set a player name
- Choose from multiple timer challenges
- Start and stop countdown challenges
- Receive a result when the timer is stopped
- Calculate a score based on how close you were to the target time
- Display the result in a modal dialog
- Automatically detect when the timer expires
- Reset the challenge after closing the result modal

## 🛠️ Built With

- React
- JavaScript (ES6+)
- Vite
- HTML5
- CSS3

## 🧠 React Concepts Practiced

### `useState`

Used to manage:

- Player name
- Remaining timer time

### `useRef`

Used to:

- Access the player name input
- Store the timer interval
- Access the modal component

### `forwardRef`

Used to allow the parent `TimerChallenge` component to pass a ref to the `ResultModal` component.

### `useImperativeHandle`

Used to expose an `open()` method from `ResultModal` to its parent:

dialog.current.open();

This allows `TimerChallenge` to open the modal without directly accessing the underlying `<dialog>` element.

### React Portals

The result modal is rendered using `createPortal()` so that it is mounted in the dedicated `#modal` element outside the main React root.

### Timers

`setInterval()` and `clearInterval()` are used to create and control the countdown.

## 📂 Project Structure

src/
├── assets/
│ └── almost-final-countdown.png
├── components/
│ ├── Player.jsx
│ ├── ResultModal.jsx
│ └── TimerChallenge.jsx
├── App.jsx
├── index.css
└── main.jsx

public/
└── vite.svg

index.html
package.json
vite.config.js

## 💻 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/alaa-a-mo/react-almost-final-countdown.git
```

### 2. Navigate to the project

```bash
cd react-almost-final-countdown
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local development URL shown in your terminal.

## 📚 What I Learned

This project helped me understand how React refs can be used for more than simply accessing DOM elements.

I practiced using refs to interact with browser APIs and timers, exposing controlled functionality from child components with `useImperativeHandle`, and rendering modal content outside the main DOM hierarchy using React Portals.

It also gave me more practice combining React state, refs, event handlers, and conditional rendering in a single application.
