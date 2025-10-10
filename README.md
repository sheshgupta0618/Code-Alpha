import random

# Step 1: Dictionary of categories
words_dict = {
    "Fruits": ["apple", "banana", "mango", "orange", "grapes", "papaya"],
    "Vegetables": ["carrot", "potato", "tomato", "onion", "cabbage", "spinach"],
    "Things": ["laptop", "bottle", "mobile", "charger", "pencil", "keyboard"]
}

# Step 2: Randomly select category and word
category = random.choice(list(words_dict.keys()))
word = random.choice(words_dict[category])
word_letters = list(word)
guessed_letters = ["_"] * len(word)

# Step 3: Hangman stages (6 incorrect guesses allowed)
hangman = [
    """
       -----
       |   |
           |
           |
           |
           |
    =========
    """,
    """
       -----
       |   |
       O   |
           |
           |
           |
    =========
    """,
    """
       -----
       |   |
       O   |
       |   |
           |
           |
    =========
    """,
    """
       -----
       |   |
       O   |
      /|   |
           |
           |
    =========
    """,
    """
       -----
       |   |
       O   |
      /|\\  |
           |
           |
    =========
    """,
    """
       -----
       |   |
       O   |
      /|\\  |
      /    |
           |
    =========
    """,
    """
       -----
       |   |
       O   |
      /|\\  |
      / \\  |
           |
    =========
    """
]

# Step 4: Game loop
tries = 0
print("🎮 Welcome to Hangman Game!")
print(f"👉 HINT: Word ek *{category}* hai.")  # Category instruction
print("Word:", " ".join(guessed_letters))

while tries < 6 and "_" in guessed_letters:
    guess = input("✍ Enter a letter: ").lower()

    # Input check
    if len(guess) != 1 or not guess.isalpha():
        print("❌ Please enter only one alphabet letter!")
        continue

    # Guess check
    if guess in word_letters:
        for i in range(len(word)):
            if word[i] == guess:
                guessed_letters[i] = guess
        print("✅ Correct!")
    else:
        tries += 1
        print("❌ Wrong guess!")
        print(hangman[tries])

    print("Word:", " ".join(guessed_letters))

# Step 5: Result
if "_" not in guessed_letters:
    print(f"🎉 Congratulations! You guessed the word: {word}")
else:
    print(f"💀 Game Over! The word was: {word}")
