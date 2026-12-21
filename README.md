# Decorate my Tree

<<<<<<< HEAD
A website where friends can leave me gifts with messages on my Christmas tree. Everyone who visits can see the gifts and tap them to read what people wrote. The tree updates live for all visitors.

Made for Hack Club Advent, Day 7, with HTML, CSS, JavaScript and Firebase.

**Live site:** https://alexitozambrano62-byte.github.io/tree-site/

![Screenshot of my tree with a gift on it](arbol.png)

## What it does

- Shows my hand-drawn Christmas tree with every gift people have left.
- Lets visitors place a gift anywhere on the tree.
- Saves each gift (name, message, picture and position) in a Firebase Realtime Database.
- Opens a pop-up with the message when someone taps a gift.
- Counts how many gifts are on the tree.

## How to use it

1. Press **Leave me a gift!**
2. Tap the spot on the tree where you want your gift to hang.
3. Pick a gift, write your name and a message, and press **Hang gift on tree**.
4. Your gift appears on the tree for everyone. Tap any gift to read its message.

Messages are public: everyone who visits the page can read them.

## How it works

1. JavaScript works out where you tapped, as a percentage across and down the tree picture.
2. The form saves the gift in Firebase with that position.
3. Firebase tells every open copy of the page that a new gift was added.
4. Each page draws the gift on the tree at that position.

Firebase security rules only allow adding gifts: they cannot be edited or deleted from the website, and names and messages have length limits.

## Built with

- HTML for the structure and the pop-ups (`<dialog>`)
- CSS for the styling
- JavaScript for the interaction
- Firebase Realtime Database for storing the gifts
- All the art (the tree and the gifts) is hand-drawn by me, with no AI-generated assets

## Run it locally

1. Clone this repository.
2. Open the folder in VS Code and start it with the Live Server extension, or open `index.html` in a browser.

## Files

- `index.html`: page structure and pop-ups
- `main.css`: styles
- `script.js`: Firebase connection and all the interaction
- `tree.png`, `gift1.png`, `gift2.png`, `gift3.png`: my drawings
- `screenshot.png`: screenshot used in this README
=======
A website where friends can leave me gifts with messages on my Christmas tree.
Made with HTML, CSS, JavaScript and Firebase for Hack Club Advent, Day 7.

## How it works
1. Press "Leave me a gift!"
2. Tap the spot on the tree where you want your gift.
3. Pick a gift, write your name and a message, and send it.
4. Your gift appears on the tree for everyone. Tap any gift to read its message.

## Screenshot
![Screenshot of the tree](screenshot.png)

## Live site
https://TU-USUARIO.github.io/NOMBRE-REPO/

## Built with
HTML, CSS, JavaScript, Firebase Realtime Database. All art is hand-drawn by me.
>>>>>>> 770518193461df1c064d907a2b24254a780c1e22
