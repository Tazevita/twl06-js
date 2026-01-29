# TWL06 DAWG Dictionary (Node.js)

> JavaScript/Node.js port of the original Python TWL06 DAWG dictionary by [Michael Fogleman](https://github.com/fogleman/TWL06).

A fast, self-contained **Scrabble Tournament Word List (TWL06)** dictionary module for Node.js.  
Designed for word games, anagram solvers, and prefix lookups with **very low memory usage**.

This project is a Node.js port of the original Python TWL06 DAWG implementation.

---

## Features

- ✅ Check if a word exists in the TWL06 dictionary  
- ✅ Iterate over all dictionary words  
- ✅ Get valid next letters for a given prefix  
- ✅ Generate all valid anagrams from a set of letters (with wildcard support)  
- ✅ Extremely small memory footprint (DAWG compressed binary table)  
- ✅ Self-contained (no external dictionary files)

---

## Dictionary Details

- **Source:** TWL06 (Official North American Scrabble Tournament Word List)  
- **Word Count:** 178,691  
- **Language:** American English  

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Tazevita/twl06-js.git
cd twl06-js
```

## Usage
#### Import Module
```javascript
const twl = require('./twl'); // adjust path if needed
```
#### Check If a Word Exists
```javascript
twl.check('dog');
// true
-----------------
twl.check('dgo');
// false
```
#### Iterate Over All Words
```javascript
let count = 0;

for (const word of twl.iterator()) {
  count++;
}

console.log(count);
// 178691
```
#### Get Valid Next Letters (Prefix Search)
Returns all valid letters that can follow a given prefix.
```javascript
twl.children('dude');
// ['$', 'd', 'e', 's']
```
$ indicates a valid word ending.

#### Find Anagrams
Generate all valid dictionary words that can be formed from a bag of letters.
```javascript
[...twl.anagram('top')];
// ['op', 'opt', 'pot', 'to', 'top']
```
#### Wildcard Support
Use ? as a wildcard character.
```javascript
[...twl.anagram('c?t')];
// ['cat', 'cot', 'cut']
```
### How It Works
This dictionary is implemented using a DAWG (Directed Acyclic Word Graph).

Why DAWG?
- Much smaller memory footprint than plain word lists
- Efficient prefix traversal
- Fast dictionary lookup
- Ideal for word games and Scrabble-style applications

### Data Encoding Format
The DAWG is stored as a compressed binary lookup table:
- Base64 encoded
- Zlib compressed
- Each node record is packed into a 32-bit integer

Record Layout
MLLLLLLL IIIIIIII IIIIIIII IIIIIIII

| Field | Description |
|-------|------------|
| M     | More flag (more siblings follow) |
| L     | ASCII letter |
| I     | Link index (pointer) |

Each record is decoded as:

```javascript
{
  more: Boolean,
  letter: Char,
  link: Integer
}
```

### Example Applications
Scrabble / Word game engines
Word puzzle solvers
Autocomplete engines
Spell checking
Educational language tools

### Requirements
Node.js 14+
Built-in zlib module

## Credits & Attribution
This project is a Node.js / JavaScript port of the original Python implementation created by Michael Fogleman.

Original Python Project: TWL06
Github Link: https://github.com/fogleman/TWL06/blob/master/twl.py

Author: Michael Fogleman

All core ideas, data structures, and the DAWG encoding format are derived from the original Python version.
This repository focuses on providing the same functionality and data in a Node.js-friendly, self-contained JavaScript module.