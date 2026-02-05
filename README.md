# Stacked Card Hover Effect

A frontend experiment demonstrating how to create an interactive "deck of cards" layout using pure CSS.

## 🌟 Features
- **Stacked Layout:** Uses `position: absolute` and negative `rotate` values to create a fanned-out deck look.
- **Interactive Hover:** Manipulates `z-index` on hover to bring cards to the front.
- **Responsive Images:** Uses `object-fit: cover` to ensure images maintain aspect ratio within the cards.

## 🛠️ Technologies
- **HTML5** (Structure)
- **CSS3** (Flexbox, Positioning, Transforms)

## 🚀 How it Works
The cards are stacked using absolute positioning. When a user hovers over a card that is "buried" in the stack, the CSS updates its stacking context:
```css
#card2:hover {
  z-index: 5; /* Brings the card to the top */
}

## 📸 Project Screenshot
![Card Hover Effect](preview.png)