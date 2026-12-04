# Project Title
Word Guessing game.

## Table of Contents
  - [Overview](#overview)
  - [Views](#views)
  - [Process Breakdown](#process-breakdown)
  - [How to Run](#how-to-run)
  - [Tutorial Source](#tutorial-source)
    - [Links](#links)
  - [Author](#author)

## Overview

The game has three categories for the user to choose. Once that is done a page with blank lines and an entry field will show it for the user to guess a letter into the entry field and press the button. Whether the user guess it right or wrong or clicks on the button without an entry, a message will pop-up. All the words are case sensitive. Once the user guess all the letters right, the page will show a message congfratulating the user and asking if they would like to play again.


## Views

<div align="center">
  <img width="250" height="" alt="" src="imgs/start-page.png" />
</div>
<br>
<div align="center">
  <img width="250" height="" alt="" src="imgs/category-page.png" />
</div>
<br>
<div align="center">
  <img width="250" height="" alt="" src="imgs/game-page.png" />
</div>


## Process Breakdown

Starting by importing the libraries that are expected to be used in this project, which include the libraries: `JSON`, `random`, and `tkinter`. These libraries will generate the GUI of the application, import the JSON file that contains the data for the game and to randomly get data items and disply it to the user.

The code contains five classes total and an external function to call the master class for the application to work. All classes contain the `__init__` function to correctly initialize each one without throwing an error or crashing the game.

The master class is called `Application` and it contains the main function called `__init__` with the window title and size, the JSON import to be used to retrieve the data for the game, the logic that is responsible for the window change inside the GUI when a button is clicked by raising to the front of the other screens, and the logic that allows the user to choose a category for the game to start.

```
# For Loop for the screen change 
for Page in (startPage, categoryPage, gamePage, resultsPage):
    frame = Page(container, self)
    self.frames[Page] = frame
    frame.grid(row=0, column=0, sticky='nsew') # Make sure every screen is on the same position
```

The second class is the `starPage`, that contains a simple welcome title and two buttons, one to start the game and one to close the game. The close game button uses the *controller.destroy* to close the game when the button is clicked. The start button uses the *controller* to call the category class `show_fram()` that is referencing the window (class) that will open. 

For the `categoryPage` class, besides the *controller* parameter that is used for the button actions, there the title of the window and the buttons themselves. Four total, three for the categories and one to return to the main page metioned in the previous paragraph. Each category button uses the command parameter to call the `start_game` function from the `Application` class. The function will get the category assigned to the function when the button was clicked and check if that item is in the JSON file, if there is a match, the function will retreave all the content from the item match and send it to the next page to be used in the game.

```
# Button chosen by the user
self.cat1Button = ttk.Button(self, text='Countries', command=lambda: controller.start_game('Countries'))
self.cat1Button. pack(fill='x', padx=15, pady=(15,2), anchor='n')
```
```
# Check category chosen for the game
  def start_game(self, category):

    # Check if the selection is in the JSON file
    for item in self.words_data:
      if item['category'] == category: # Check which category is selected
        selected_word = item['options']
        game_page = self.frames[gamePage]
        game_page.load_category(category, selected_word)

        # show Game Page
        self.show_frame(gamePage)
        break
```

After the category is chosen and checked by the main class function, the game window will appear and it in the class `gamePage` that is starts with the *controller* paramenter and the *current_word* variable with nothing assigned. Following are the visual elemnts of the game page, including title, category, a section to show the blank space for the word and the guessed letters, an entry field for the user to type the letter for the guessing, a small section to print feedback to the user, and two buttons, one for the guessing and one for exiting the game at any time. 

The two functions at the end of the class are the responsible for the logic of the game. The `load_category` display the category chosen by the user, randomly get a word from the JSON file that is assigned to the category chosen using the **random.choice()**. The length of the chosen word is checked with the `len()` and uses that information to print underscores characters (_) representing each letter of the word, and each underscore is replaced when the letter is guessed correctly, along with a feedback message.

The words containing spaces and hyphens are showing normally but it is not possible for the user to guess them because they fall under special characters and only letter of the alphabet are allowed in the guess to prevent errors. For this reason a function called `check specials` will be created in a future update to check if the word to be guessed by the user contains any special characters and it will print that special character so the user doesn't need to guess it.

The following function is the `check_letters` which will get the entry from the user and check if there is a match in any index of the word from the JSON file. Starting by checking if the user type the limit of one character and if that character a number, special character or alphabetical, followed by an **if statement* where it checks if the word contains the letter guessed by the user, inside it also checks if the user guess when capitalized matches the capital letter from the word to guess. If the statement is true, the underscore is replaced by the letter and the feedback is sent to the user, any wrong guess, letter excessiveness or no letter at all, a feedback to the user is printed on screen. When the user clicks the button to check, regardless of the answer, the entry field is cleaned for the user to type a new guess. Currently the enter key is not active in the code for the guesses.

```
# Check user entry and match with word characters
if letter.casefold() in self.current_word.casefold():
  self.charPosition = [i for i, char in enumerate(self.current_word) if char == letter]
  for position in self.charPosition:
    self.guessedLetters[position] = letter
  self.feedbackLabel.config(text='You got it right')
```
```
# Check the capitalized letter
if letter.capitalize() in self.current_word:
  self.charPosition = [i for i, char in enumerate(self.current_word) if char == letter.capitalize()]
  for position in self.charPosition:
    self.guessedLetters[position] = letter.capitalize()
  self.feedbackLabel.config(text='You got it right')
```

Last in the `gamePage` there is an **if statement** where it checks if all the letters were guessed in the game, if so it redirects the user to the `resultPage` class, where it prints a simple message to the user and presents two buttons, one to exit the game, that will send the user to the main page to close the game, and one button to play again, that send the user to the category page to chose a new category.

One thing to notice in this project is that is focused on using classes, which is something that it hasn't been done fully in previous small projects. There are still improvements to do in this particular one since the main goal was initally to have a life score system where three mistakes ends the game. There is also the issue with the hyphened words and compound words where, in the future, the goal is that the hyphen and spaces are shown since the beginning so the user will focus only on the letters. 


## How to Run

Download the folder `12-word-guessing-game/`. For this project it is necessary to download the folder because of the JSON file and the import of the same.

Open your terminal and find the where the folder was downloaded, then follow the steps below.

```
# (Optional)Create a Virtual Environment
python3 -m venv venv
```
```
# (Optional)Active Virtual Environment
source .venv/bin/activate
```
```
# Run the Code
python3 12-word-guessing-game/wordGuessing.py
```

**NOTE:** The code will NOT run on the terminal, a window with the GUI application will open instead.


## Tutorial Source

### Links
These are the links that were used as reference and guide to adapt the original code to its current source.

- [Python Program for word Guessing Game](https://www.geeksforgeeks.org/python/python-program-for-word-guessing-game/) - Wording guessing game created to run on the terminal
- [Python Tkinter Tutorial: build a jumbled words game from scratch](https://www.educative.io/blog/python-tkinter-jumbled-words-game) - Using the article as reference for the game creation.
- [Python Classes Documentation](https://docs.python.org/3/tutorial/classes.html) - Understanding classes and instances to use in the project.
- [Using Classes for Functionality and Organization](https://www.youtube.com/watch?v=X5yyKZpZ4vU&t=103s) - Tutorial for Using Classes for Functionality and Organization 
- [Intro To Object Oriented Tkinter - Object Oriented Tkinter 1](https://www.youtube.com/watch?v=zstcMt9_80w) - Understanding how to apply Object Orientation with Tkinter
- [Switch between two frames in tkinter?](https://stackoverflow.com/questions/7546050/switch-between-two-frames-in-tkinter/7557028#7557028) - Topic with a similar code structure used to understand and adapt code to the game
- [Tk Tutorials](https://tkdocs.com/tutorial/index.html) - Tutorial to understand and use Tk 

## Author

- Developed by Nathalia Santos 🐉<br><br>
[![LinkedIn Badge](https://img.shields.io/badge/-Nathalia_Santos-blue?style=flat-square&logo=Linkedin&logoColor=white&link=https://www.linkedin.com/in/naathcs/)](https://www.linkedin.com/in/naathcs/)