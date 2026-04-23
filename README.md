# Rock-Paper-Scissor-Game

Rock, paper and scissor game in python

import random

def play_game():
    print("Welcome to Rock, Paper, Scissors!")
    choices = ["rock", "paper", "scissors"]
    
    while True:
        # Get user input
        user_choice = input("\nEnter rock, paper, or scissors (or 'q' to quit): ").lower()
        
        # Check if user wants to quit
        if user_choice == 'q':
            print("Thanks for playing!")
            break
            
        # Validate input
        if user_choice not in choices:
            print("Invalid choice. Please choose rock, paper, or scissors.")
            continue
            
        # The computer makes a choice INSIDE the loop
        # This ensures a new, random choice every round
        computer_choice = random.choice(choices)
        print(f"Computer chose: {computer_choice}")
        
        # Determine the winner
        if user_choice == computer_choice:
            print("Result: It's a tie!")
        elif (user_choice == "rock" and computer_choice == "scissors") or \
             (user_choice == "paper" and computer_choice == "rock") or \
             (user_choice == "scissors" and computer_choice == "paper"):
            print("Result: You win!")
        else:
            print("Result: You lose!")

if __name__ == "__main__":
    play_game()
