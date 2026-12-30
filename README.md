Vibe coded with Claude using basic HTML, CSS and JavaScript. 

What it is
Cat-egories is a Klondike-style solitaire game in which cards belong to word or emoji categories instead of suits. It's a single HTML file that runs in any modern browser, with no installs and no external audio or image files. It has a warm brown theme with a cat and paw-print motif.

How it plays

• Foundations: There are 4 foundation slots. A category's label card has to go down first. Its word or emoji cards can then follow in any order.
• Clearing a category: When you complete a category, its slot clears so another can start.
• Tableau: There are 5 columns. You stack cards only on the same category, and you can move a whole same-category run at once. Any card can go into an empty column.
• Draw pile: The game draws 3 cards at a time and allows 2 redeals.
• Each game: It picks 14 categories at random from a pool of 117.
• Undo: Undo steps back up to 80 moves.

Categories

• The pool mixes word categories and emoji categories.
• The categories range from everyday (Birds, Cheeses, Weather) to more niche (Canadian-themed sets, Dog Breeds, Composers, Mythical Creatures).
• Two-word names wrap onto two lines. Flag emoji use a smaller size so they fit on a card.

Nine lives

• Attempts: An attempts counter runs from 1 to 9.
• Restart: Restart replays the same deal and uses up a life. New Game resets to attempt 1.
• Outcomes: The game detects wins and stuck positions automatically.
  ◦ Your first-attempt win is "Purrfection!"
  ◦ A loss prompts "Try again?" with your lives remaining.
  ◦ On the final life you get a last-life warning. After that, only New Game is offered.
