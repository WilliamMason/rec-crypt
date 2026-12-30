---
subtitle: "**[Open the Bifid Worksheet](bifid_worksheet.html)**"
---

# Bifid Worksheet Guide

The Bifid Worksheet helps you solve a Bifid cipher by hand, using SHMOO's method of "Js" from his article [*Easy Bifid Via Worksheet* (The Cryptogram, SO2021)](bifid_worksheet_guide_graphics/SHMOO-Bifid-Worksheet-SO2021.pdf). You type plaintext you suspect (a tip or a crib), and the worksheet turns it into the equalities between rows and columns that Bifid gives, drawn as SHMOO's J shapes. You merge the Js, number them on the Key Table, and the worksheet fills in every letter the numbered Js force, deciphers what it can, and points out contradictions.

The worksheet does the clerical work: copying, drawing and checking. You make every inference.

![The worksheet before any text is entered](bifid_worksheet_guide_graphics/bifid-worksheet-guide.010.png){.indent}

## How Bifid makes equalities

In Bifid each letter of the key square has a row and a column, numbered 1 to 5. To encipher a period group, the rows of its plaintext letters are written out, followed by their columns; the resulting string of digits is read off two at a time as the rows and columns of the ciphertext letters.

So every plaintext letter's row and column are each equal to a row or a column of some ciphertext letter in its period group. Once you know a plaintext letter, you know two such equalities without knowing any of the numbers involved: for instance, "T's row is the same as N's column". SHMOO writes T's row as a dark square and a column as a light one; the worksheet does the same.

An equality between a letter's row and its own row (a *natural*) says nothing, and is left out.

## Entering the ciphertext

Type or paste the ciphertext into the **Ciphertext** box, type the period in the **Period** box, then press **Enter** or click **Start solving**.

- Only letters (and, in a 6x6 key, digits) count; spaces and punctuation are ignored.
- The letter J in the ciphertext is read as I, as in the usual 25-letter Bifid square.
- Tick **6x6 key (letters and digits)** for a 36-symbol square holding the 26 letters and the digits 0 to 9. It is ticked by itself when the ciphertext has a digit, and can be changed only before solving starts.
- Zero is shown as &Oslash;, as The Cryptogram prints it, so it is not taken for the letter O. Typing either 0 or &Oslash; works.

Once solving starts, the box is replaced by the ciphertext split into period groups, each with its plaintext beneath it. Drag the box's bottom-right corner to fit more or fewer groups on a line.

![The ciphertext area once solving starts](bifid_worksheet_guide_graphics/bifid-worksheet-guide.020.png){.indent}

### Changing the period

The period can be changed at any time: type the new period and press **Enter**. Changing it changes every equality your tip gives, so if you have merged or numbered any Js, the worksheet warns you first that they will be lost. Undo cannot bring them back.

## The ciphertext and plaintext

Each period group shows, from top to bottom:

- the ciphertext;
- the row and the column of each plaintext letter, when **Show coordinates** is ticked (a dot where it is not known yet);
- the plaintext.

Hover over any letter to see its position in the message, counting from 1.

### Plaintext colors

- **Blue**: deciphered from the Key Table.
- **Red**: deciphered from the Key Table, and changed by your last change.
- <span style="color:green">**Green**</span>: typed by you, and not given by the Key Table yet.
- <u>Underlined</u>: typed by you, and given by the Key Table too.
- <span style="background:#ffb0b0"><s>Struck out</s></span>: typed by you, but the Key Table gives a different letter. Hover over it to see which.
- <span style="background:#ffc870">**Orange**</span>: the crib being tried (see [Crib search](#crib-search)).
- **-**: not known yet.

![Plaintext colors](bifid_worksheet_guide_graphics/bifid-worksheet-guide.030.png){.indent}

### Typing plaintext

1. Click a plaintext letter, including a hyphen. It is highlighted.
2. Type a letter. The selection moves on to the next plaintext letter, so a whole tip can be typed in one go.

Other keys:

| Key | Effect |
|---|---|
| Delete, hyphen or Space | Clears the selected letter. Delete leaves the selection where it is. |
| Backspace | Clears the letter before the selection and moves back to it. |
| Left and right arrows | Move the selection along the plaintext. |
| Esc | Cancels the selection. |

The letters you type are your tip. Every one of them makes two equalities, which appear at once in the Js panel.

## The Js

SHMOO calls his J-shaped diagrams "Js", and so does the worksheet.

![The Js panel](bifid_worksheet_guide_graphics/bifid-worksheet-guide.040.png){.indent}

A J records letters whose rows and columns are known to be equal, without saying which row or column it is:

- The **dark arm**, running left to right, holds letters whose rows are equal.
- The **light arm**, running upward, holds letters whose columns are equal, and that column has the same number as the row.
- The **corner box** at the bend holds a letter that is on both arms. Its row and column are the same number, so it is on the key square's main diagonal. A corner box holds a single cell, so only one letter can be there.

For example, a J with the row arm P T U R and the column arm C Y T (T in the corner) says that P, T, U and R share a row, that C, Y and T share a column, that the column has the same number as the row, and so T is on the diagonal.

Each equality starts as a two-letter J of its own. As you merge them, the Js grow.

### Tracing a J

- Click a letter in a J to see where it came from: the positions in the ciphertext and plaintext that give it are marked, dark for a row and light for a column, as SHMOO shades them.
- Click the corner box to trace the whole J. If the corner box holds a letter, the first click traces that letter, and a second click the whole J.
- Click anywhere else to stop tracing.

![Tracing a J](bifid_worksheet_guide_graphics/bifid-worksheet-guide.050.png){.indent}

### Merging Js

Two Js that share a letter on the same arm describe the same row (or column), so they can be merged into one. Merging is always your decision: the worksheet never merges by itself.

- Drag a J onto another J to merge it in. The J you drop it on is outlined in blue dashes.
- Or click **Merge Js: 1 into 2**, click the yellow box of the J to merge, then the yellow box of the J to merge it into, and click **Merge**.

Js with different numbers cannot be merged while **Check for contradictions** is ticked.

### Splitting Js

A merge you no longer believe in can be taken back:

- Right-click a J and choose **Split**.
- Or click **Split Js**, click the yellow boxes of the Js to split, and click **Perform Split**.

A split J goes back into the two-letter Js it was made of. Letters you added to it (see below) are dropped.

### Adding a deduced letter

Sometimes you can deduce that a letter belongs on a J's row or column arm even though the tip does not say so; for instance, the only letter that can stand on its diagonal. Right-click the J and choose **Add a row letter** or **Add a column letter**, then type the letter.

![The J right-click menu](bifid_worksheet_guide_graphics/bifid-worksheet-guide.060.png){.indent}

Added letters are shown *<u>underlined in italics</u>*, so you can tell them from what the tip gives. Once a J holds letters you added, its right-click menu gains a line for each of them, naming the letter and its arm. Choose that line to take the letter out again. Here H was added to the row arm of the J **FO**, and the menu offers **Take out H from the row arm**:

![The menu of a J with an added letter](bifid_worksheet_guide_graphics/bifid-worksheet-guide.065.png){.indent}

A letter whose row (or column) is already in another J cannot be added: merge the two Js instead.

### Numbering Js

When you decide which row and column of the key square a J stands for, give it that number:

- Drag the J onto a row label or column label of the Key Table. The J's number appears beside its corner box.
- Drag a numbered J back into the Js panel to take its number off.
- Placing one of a J's letters in the Key Table numbers the J too.

Here is an example of what you see when you drag a J onto the Key Table.  First, press and hold the left mouse button over the J you want to number:

![Clicking the J diagram in preparation for the drag-and-drop](bifid_worksheet_guide_graphics/bifid-worksheet-guide.066.png){.indent}

Next, drag the J onto the row 1 label. A blue dashed rectangle marks the label you are about to drop it on:

![Hovering the J diagram over row 1 of the Key Table](bifid_worksheet_guide_graphics/bifid-worksheet-guide.067.png){.indent}

Release the mouse. The J is numbered 1: E, I and N appear beside row 1, A, E and F above column 1, and E, its corner letter, is filled in at 1,1 in purple. E is grayed in the labels because it is now placed:

![The J numbered 1](bifid_worksheet_guide_graphics/bifid-worksheet-guide.068.png){.indent}

A J whose letters are all placed in the Key Table is dimmed: it has nothing more to tell you.

## The Key Table

![The Key Table with its labels](bifid_worksheet_guide_graphics/bifid-worksheet-guide.070.png){.indent}

The Key Table is the 5x5 (or 6x6) key square, with SHMOO's outer squares turned into labels:

- **Beside each row**: the letters numbered Js put in that row.
- **Above each column**: the letters numbered Js put in that column.

A label letter already placed in the Key Table is shown in gray.

### Placing letters

1. Click a cell. It is highlighted.
2. Type a letter.

Delete, Backspace, hyphen or Space clears the cell. Esc cancels the selection. Each letter appears in the Key Table only once: typing a letter that is already elsewhere moves it.

### Forced placement

When a letter's row and its column both come from numbered Js, its cell is known. The worksheet fills it in for you, in <span style="color:#a000a0">purple</span>. The coordinates above the plaintext come from the numbered Js too, so more of the plaintext can be deciphered.

Purple letters are not yours: they come and go as you number and unnumber Js. To keep one, type it into its cell.

### Swapping rows and columns

The rows of a Bifid key square can be reordered as long as the columns are reordered the same way: the plaintext stays the same, since every coordinate is renumbered alike. This is how you move the diagonal letters around to discover the keyword and how the square was written in.

1. Click **Swap rows in key** (or **Swap columns in key**). Yellow boxes appear beside the rows (or under the columns).
2. Click the yellow boxes of two rows (or columns).
3. Click **Swap**, or **Cancel** to go back.

The matching columns (or rows) are swapped too, and numbered Js are renumbered to match.

## Contradictions

While **Check for contradictions** is ticked, the worksheet marks in red everything that cannot be true. Hover over a red mark to see why.

| Where | What it means |
|---|---|
| A J outlined in red | More letters on an arm than the key square has rows; more than one letter in the corner box; the J numbered two ways; one of its letters also in a J with another number; or two letters the Js would put in the same cell. |
| A Key Table cell | Two letters the numbered Js put in one cell, or a letter placed where its J's numbers do not allow. |
| A row or column label | More letters than the row or column can hold. |
| A struck-out plaintext letter | The letter you typed is not the one the Key Table gives. |

The "same cell" check reads chains of Js: if A and B's rows are tied by one J, and their columns by another, they would have to share a cell, and the tooltip names the Js that tie them.

Here the J **ACD/N** was dragged onto label 1, although N is placed at 1,2, which numbers the J 2. The J is outlined in red with both numbers, and the tooltip on N's cell explains why:

![A contradiction and its explanation](bifid_worksheet_guide_graphics/bifid-worksheet-guide.080.png){.indent}

Untick **Check for contradictions** to work without the checks, for instance while trying out a merge you know is temporarily inconsistent. The worksheet remembers the setting.

## Crib search

A crib is a probable word whose position you do not know. The worksheet finds every position where it can go.

1. Type the crib in the **Crib** box and press **Enter** or click **Find crib**.
2. The crib is placed at the first position where it fits, and shown in <span style="background:#ffc870">**orange**</span>, letters you already typed included. A line below the buttons lists every position where it fits.
3. Click **Crib right ->** and **<- Crib left** to move it to the next or previous position that fits. Moving past either end wraps around.
4. Click **Accept crib** to type it in at its current position, or **Cancel crib** to take it off.

A position fits when the crib agrees with the letters you have typed and with the Key Table, and when everything it would add is still consistent: taking all the equalities together as if every J were merged, no row or column may hold too many letters, no two letters may share a cell, and no group may get two different numbers. This is the test of BION's Bifid crib drag.

A period in a crib stands for an unknown letter: `YOU....WHENYOU` is YOU, any four letters, then WHENYOU. A hyphen works too, and spaces are ignored, so a crib can be typed as words. Any other symbol, such as `*` or `?`, is refused with a warning.

Here `DIPLO.ATIC` is tried, the period standing for the M. It fits at one position only, 93:

![The status line of a crib search](bifid_worksheet_guide_graphics/bifid-worksheet-guide.095.png){.indent}

![Trying a crib](bifid_worksheet_guide_graphics/bifid-worksheet-guide.090.png){.indent}

## Buttons

### Start over

Empties the Key Table, the typed plaintext and the Js, keeping the ciphertext and the period. This can be undone.

### Erase cipher

After you confirm, erases the ciphertext and all work on it.

### Undo and Redo

**Undo** reverses the last change; **Redo** brings back the last change undone. Changes that can be undone include:

- placing or clearing a letter in the Key Table;
- typing or clearing plaintext, and accepting a crib;
- merging, splitting and numbering Js, and adding or taking out letters;
- swapping rows and columns;
- **Start over**.

A change of period cannot be undone.

### Save work to disk, Retrieve work from disk, Clear work from disk

- **Save work to disk** stores the ciphertext, the period, the Key Table, your typed plaintext and the Js (with their merges, numbers and added letters) in this browser. A new save replaces the previous one.
- **Retrieve work from disk** loads the saved work, replacing the current work.
- **Clear work from disk** deletes the saved work.

The work is kept in the browser's local storage, not in a file, so it is only available in the same browser on the same computer.

### Copy ct/pt/key to clipboard

Copies the work as plain text, ready to paste into a text editor or an e-mail: each line of period groups as the box shows it (the ciphertext, the coordinates while **Show coordinates** is ticked, and the plaintext), a blank line after each, and then the Key Table:

::: indent
```{.frame}
REEGANL NNBMMGB ENANIAA NUTNRPR FAVDDEL
431111. 1212... 1112211 1245441 .121..2
.2112.. ....... 2132121 2434143 .2.11..
--een-- ------- nei-ane ncrypti on-e---
...

  1 2 3 4 5
1 e n i - -
2 a - - c -
3 - - - - -
4 p q r t u
5 - - - y -
```
:::

Selecting part of the box and pressing **Ctrl+C** copies the period groups you selected in the same layout.

### Show coordinates, Check for contradictions, Hide instructions

- **Show coordinates** shows or hides the two lines of rows and columns above the plaintext.
- **Check for contradictions** turns the checks on and off (see [Contradictions](#contradictions)).
- **Hide instructions** and **Show instructions** fold the short instructions away. The worksheet remembers your choice.

### Guide and About

- **Guide** opens this guide.
- **About** shows the worksheet's version and what is new in it.

## The solving cycle

Most of a Bifid solve is one loop around three parts of the worksheet:

- **Ciphertext area: where guesses start.** Type the tip, try cribs, and look for words in the partial plaintext. Every letter typed makes two equalities.
- **Js panel: where the equalities are organized.** Merge Js that share a letter on the same arm. Look for letters that land in a corner box: they are on the diagonal. Add letters you can deduce.
- **Key Table: where the answer is built.** Number Js by dragging them onto the labels, starting with a free choice of where to put the diagonal letters. Every forced letter deciphers more plaintext, which leads you back to the ciphertext area.

::: highlight
Click **Save work to disk** before every guess. If the guess leads to a contradiction, **Retrieve work from disk** takes you straight back.
:::

## Worked example

Let's demonstrate an entire Bifid-solving session, following the example SHMOO solves in his article *Easy Bifid Via Worksheet* in the SO2021 issue of The Cryptogram: E-11 from the JA2020 issue.

### The entire con

::: indent
```{.frame}
E-11. Bifid. Powerful, but misused. (an encryption) ALCIBIADES
REEGA NLNNB MMGBE NANIA ANUTN RPRFA VDDEL NMIFV EUPSN PMNZA AGHMH
QGVGE QNRGH EPQPC TYLUL UILNQ OPTUE GADVL FHGKG XGZCN AARPD EFQUL
LIWFG GUZWN CIIPR W.
```
:::

The con comes with a hint ("Powerful, but misused") and a tip, "an encryption", whose position is not given. As SHMOO notes, the standard chi-square test gives a period of 7.

### Entering the ciphertext

Paste the ciphertext into the box and type 7 as the period:

![The worksheet primed with the ciphertext](bifid_worksheet_guide_graphics/bifid-worksheet-guide.100.png){.indent}

Press **Enter**. The ciphertext is split into period groups of seven letters:

![The ciphertext area once solving starts](bifid_worksheet_guide_graphics/bifid-worksheet-guide.020.png){.indent}

### Placing the tip

Type `anencryption` in the **Crib** box and press **Enter**. The worksheet places it at the first position where it fits, and lists the others:

![The tip fits at eight positions](bifid_worksheet_guide_graphics/bifid-worksheet-guide.110.png){.indent}

The tip could go at any of eight positions. SHMOO's statistics place it at position 19, which happens to be the first, so it is already there, shown in orange:

![The tip tried at position 19](bifid_worksheet_guide_graphics/bifid-worksheet-guide.115.png){.indent}

Click **Accept crib**. The tip is typed in, in green, since the Key Table does not give any of it yet:

![The tip typed in](bifid_worksheet_guide_graphics/bifid-worksheet-guide.120.png){.indent}

### The Js

Every letter of the tip gives two equalities, and each one appears in the Js panel as a two-letter J:

![The tip's Js](bifid_worksheet_guide_graphics/bifid-worksheet-guide.130.png){.indent}

Read each J as SHMOO does. **C/N**, with C on the dark arm and N on the light arm, says that C's row is the same as N's column. **EN** says that E and N share a row. The J with T alone in its corner box says that T's row is the same as T's column: T is on the diagonal.

To see where a J came from, click it. Here **C/N** is traced: the plaintext C at position 23 is marked dark (its row) along with the ciphertext letter and coordinate that give it:

![Tracing the J C/N](bifid_worksheet_guide_graphics/bifid-worksheet-guide.140.png){.indent}

### Consolidating the Js

Js that share a letter on the same arm can be merged. **EN** and **IN** both hold N's row, so drag **EN** onto **IN**. They become one J, **EIN**:

![EN merged into IN](bifid_worksheet_guide_graphics/bifid-worksheet-guide.150.png){.indent}

Keep going until no two Js share a letter on the same arm. SHMOO stresses taking great care to find every consolidation, since each one improves the odds of recovering the key. The worksheet makes the search easy: a letter appears on a given arm in only one J once you are done. Here is the result, the same seven Js as SHMOO's "Full Tip Fill-in":

![The consolidated Js](bifid_worksheet_guide_graphics/bifid-worksheet-guide.160.png){.indent}

Two letters landed in corner boxes: E and T are on the main diagonal.

### The free choice

SHMOO's first step is a free choice. With the Key Table still empty, the diagonal letters can go in any diagonal cells: every arrangement is an equivalent key square, which deciphers the same way. Inspection of the Js suggests that E is in the keyword and T is not, so put E at 1,1 and T at 4,4.

Drag **INE/FAE** onto row label 1, and **PRUT/YCT** onto row label 4. E and T appear in purple, filled in by the worksheet:

![E and T placed by numbering their Js](bifid_worksheet_guide_graphics/bifid-worksheet-guide.170.png){.indent}

The Js now carry their numbers:

![The numbered Js](bifid_worksheet_guide_graphics/bifid-worksheet-guide.175.png){.indent}

### Forced placement

SHMOO's second step comes for free. The labels show what the numbered Js say: I and N are in row 1, and P, R and U in row 4; A and F are in column 1, and C and Y in column 4. And since the coordinates of E and T are known, every E and T in the plaintext is deciphered:

![The plaintext after the free choice](bifid_worksheet_guide_graphics/bifid-worksheet-guide.180.png){.indent}

::: highlight
Now is a good time to click **Save work to disk**. The next steps are guesses.
:::

### Assumed letters

SHMOO's fifth step risks some guesses. P, R and U surround T in what is likely row 4, and placing U after T, at 4,5, is a natural start. Click cell 4,5 and type `u`:

![U placed at 4,5 forces Y at 5,4](bifid_worksheet_guide_graphics/bifid-worksheet-guide.190.png){.indent}

Placing U numbers the J **Y/U** as 5, since U is in column 5, so Y's row is 5. Y's column is 4, from **PRUT/YCT**, so Y is forced to 5,4: under T, as SHMOO hoped.

Next, R at 4,3 numbers **/RI** as 3, which forces I into row 1 at 1,3. P and Q go at 4,1 and 4,2:

![R, P and Q placed](bifid_worksheet_guide_graphics/bifid-worksheet-guide.200.png){.indent}

### Placing N

SHMOO next looks at how ACD/N and EIN constrain each other. N is in row 1, and E and I already hold 1,1 and 1,3. The J **ACD/N** puts A, C and D in the row numbered like N's column. N at 1,4 would put them in row 4, which is full; N at 1,5 would put them in row 5, which SHMOO expects to hold V, W, X, Y and Z. So N is at 1,2:

![N placed at 1,2 forces A and C](bifid_worksheet_guide_graphics/bifid-worksheet-guide.210.png){.indent}

N at 1,2 numbers **ACD/N** as 2, so A, C and D are in row 2. A's column is 1 and C's column is 4, so both are forced: A at 2,1 and C at 2,4, exactly as SHMOO found. D could be at 2,5, but nothing forces it yet.

The plaintext begins to read:

![The plaintext after N is placed](bifid_worksheet_guide_graphics/bifid-worksheet-guide.220.png){.indent}

### Dragging cribs

From here SHMOO turns to conventional methods; the worksheet's crib search does the work. The end of the message reads `...atican- ... icati--`, which looks like "diplomatic and ... communication". Try the crib `communication`:

![communication fits at only one position](bifid_worksheet_guide_graphics/bifid-worksheet-guide.230.png){.indent}

It fits at only one position, 114. Click **Accept crib**. Its letters bring a crowd of new Js:

![The Js after communication is typed](bifid_worksheet_guide_graphics/bifid-worksheet-guide.240.png){.indent}

Many are already numbered, because their letters are in the Key Table, and those whose letters are all placed are dimmed. Merge them as before:

![The Js after merging](bifid_worksheet_guide_graphics/bifid-worksheet-guide.250.png){.indent}

Notice the new J **Z/MZ**: Z is in a corner box, on the diagonal. Constructors often put Z at 5,5, as SHMOO points out. The merged Js force G, W, D, F and O into the Key Table:

![The Key Table after communication](bifid_worksheet_guide_graphics/bifid-worksheet-guide.260.png){.indent}

![The plaintext after communication](bifid_worksheet_guide_graphics/bifid-worksheet-guide.265.png){.indent}

The group `aticand` ends "diplomatic and", and is followed by `-----ar y COMMUNICATION`. Try `military`: it too fits only at one position, 106. Accept it and merge the new Js. The Key Table fills up, Z landing at 5,5:

![The Key Table after military](bifid_worksheet_guide_graphics/bifid-worksheet-guide.270.png){.indent}

![The plaintext after military](bifid_worksheet_guide_graphics/bifid-worksheet-guide.280.png){.indent}

The opening `t-eenig mama---` can only be "the enigma machine", which fits the hint "Powerful, but misused". The crib `theenigmamachine` fits only at position 1. Accept it and merge:

![The Key Table after the enigma machine](bifid_worksheet_guide_graphics/bifid-worksheet-guide.290.png){.indent}

![The plaintext after the enigma machine](bifid_worksheet_guide_graphics/bifid-worksheet-guide.300.png){.indent}

The Js have come down to five, one for each number. Each is a whole row and column of the key square: **GIMNE/PFAE**, numbered 1, holds all of row 1 (E G I M N) and four letters of column 1 (A E F P):

![Five Js, one per row and column](bifid_worksheet_guide_graphics/bifid-worksheet-guide.310.png){.indent}

### Recovering the keyword

`NEi-ANE NCRYPTI ON` is "is an encryption". Click the hyphen at position 18 and type `s`. After merging, S is forced into 2,2:

![S forced into 2,2](bifid_worksheet_guide_graphics/bifid-worksheet-guide.320.png){.indent}

The Key Table now reads ENIGMAS, followed by the rest of the alphabet: SHMOO's free choice was right. Only K, V and X are missing, and the alphabet order puts them at 3,3, 5,1 and 5,3:

![The completed Key Table](bifid_worksheet_guide_graphics/bifid-worksheet-guide.330.png){.indent}

![The completed plaintext](bifid_worksheet_guide_graphics/bifid-worksheet-guide.340.png){.indent}

::: highlight
Had the free choice put the diagonal letters in a different order, the key would still decipher correctly, but the keyword would be scrambled. **Swap rows in key** and **Swap columns in key** reorder the square until the keyword reads.
:::

The solution reads: "*The Enigma machine is an encryption device developed and used in the twentieth century to protect commercial, diplomatic and military communication.*" The hint fits: powerful, but misused.

Click **Copy ct/pt/key to clipboard** to keep a record of the solution:

::: indent
```{.frame}
REEGANL NNBMMGB ENANIAA NUTNRPR FAVDDEL
4311111 1212231 1112211 1245441 3121512
4211234 5151423 2132121 2434143 5251134
theenig mamachi neisane ncrypti ondevic

NMIFVEU PSNPMNZ AAGHMHQ GVGEQNR GHEPQPC
1215133 4122124 2121143 1451141 1432114
1511145 1151255 2153242 1421243 1424124
edevelo pedandu sedinth etwenti ethcent

TYLULUI LNQOPTU EGADVLF HGKGXGZ CNAARPD
4454344 3412423 1114212 3214331 2412212
5344513 5414445 5513431 4531455 1434125
urytopr otectco mmercia ldiplom aticand

EFQULLI WFGGUZW NCIIPRW
1131424 5231141 1224131
5343413 4455552 3414352
militar ycommun ication

  1 2 3 4 5
1 e n i g m
2 a s b c d
3 f h k l o
4 p q r t u
5 v w x y z
```
:::

Congratulations, we solved it!
