# skill-vir
import tkinter as tk
from tkinter import messagebox
import random

# Generate random number
secret_number = random.randint(1, 100)

# Attempt counter
attempts = 0


# Function to check guess
def check_guess():
    global attempts

    try:
        guess = int(entry_guess.get())
        attempts += 1

        if guess < secret_number:
            result_label.config(text="Too Low! Try Again.", fg="blue")

        elif guess > secret_number:
            result_label.config(text="Too High! Try Again.", fg="orange")

        else:
            result_label.config(
                text=f"Correct! You guessed in {attempts} attempts.",
                fg="green"
            )
            messagebox.showinfo(
                "Congratulations!",
                f"You guessed the number in {attempts} attempts!"
            )

    except ValueError:
        messagebox.showerror("Invalid Input", "Please enter a valid number")


# Function to restart game
def restart_game():
    global secret_number, attempts

    secret_number = random.randint(1, 100)
    attempts = 0

    entry_guess.delete(0, tk.END)
    result_label.config(text="Game Restarted! Guess Again.", fg="purple")


# Main window
root = tk.Tk()
root.title("Number Guessing Game")
root.geometry("400x300")
root.config(bg="lightyellow")

# Heading
title_label = tk.Label(
    root,
    text="Guess The Number",
    font=("Arial", 18, "bold"),
    bg="lightyellow"
)
title_label.pack(pady=15)

# Instruction
instruction_label = tk.Label(
    root,
    text="Enter a number between 1 and 100",
    font=("Arial", 12),
    bg="lightyellow"
)
instruction_label.pack()

# Entry box
entry_guess = tk.Entry(root, font=("Arial", 14), justify="center")
entry_guess.pack(pady=10)

# Guess button
guess_button = tk.Button(
    root,
    text="Check Guess",
    font=("Arial", 12),
    bg="lightblue",
    command=check_guess
)
guess_button.pack(pady=5)

# Restart button
restart_button = tk.Button(
    root,
    text="Restart Game",
    font=("Arial", 12),
    bg="lightgreen",
    command=restart_game
)
restart_button.pack(pady=5)

# Result label
result_label = tk.Label(
    root,
    text="",
    font=("Arial", 12, "bold"),
    bg="lightyellow"
)
result_label.pack(pady=20)

# Run GUI
root.mainloop()
