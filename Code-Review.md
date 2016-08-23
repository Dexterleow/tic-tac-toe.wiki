# Tic-Tac-Toe Grading Rubric

## HTML
- [x] proper DOCTYPE, html, head, and body tags
- [x] good indentation
- [x] each id is only used once
- [x] classes are applied on elements
- [x] links to CSS file, doesn't use `style` attribute
- [x] links to JS file, doesn't embed JavaScript

## CSS
- [ ] good indentation
- [x] sensible id, class names
- [x] no redundancy. Redundant styles are extracted as classes.

## JavaScript
- [ ] no syntax errors
- [ ] good indentation
- [x] good variable names
- [x] minimal global variables
- [x] handles DOM loading without problems
- [ ] functions have good scope (variables aren't declared outside functions)
- [ ] functions use parameters
- [x] functions are used to reduce redundancy

### General comments for JS: 
- nice use of psuedo code! 
- remember that you need to use `&&` to check for 'and' conditions. A single `&` will not work.
- be careful with upper and lower cases. "x" will not be === to "X"
- currently, computerMove() seems a bit too complicated. maybe you can just check if cell.innerHTML === "" (i.e. it's empty, execute computerMove. Else if it's already taken, computerMove() will need to find another cell. 
- In your array in line 135, you need to set each element as a string, in order for javascript to understand it.
```var gameBoard =['box-1','box-2','box-3','box-4','box-5','box-6','box-7','box-8','box-9']```

## Gameplay Requirements
- [ ] clicking on a box sets X or O
- [ ] alternating clicks switches between X and O
- [ ] X and O boxes display as different colors
- [x] a cell is not replayable after it's marked
- [ ] a reset button clears the board (does not refresh the page)

## Overall Design
- [x] one function handles click events for all boxes
- [x] gather user input from `<input>` tags, not `prompt()`
- [x] display messages in HTML, not using `alert()`

## Bonus
- [ ] displays current turn
- [ ] able to detect wins
- [ ] win detection uses a helpful parameterized function
- [x] includes a simple AI

## Licensing
All content is licensed under a CC­BY­NC­SA 4.0 license.
All software code is licensed under GNU GPLv3. For commercial use or alternative licensing, please contact legal@ga.co.