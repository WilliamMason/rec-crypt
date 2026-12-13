---
subtitle: "**[Open the Playfair Worksheet](playfair.html)**"
---

# Playfair Worksheet Guide

The Playfair Worksheet helps you solve a Playfair cipher by hand. You type plaintext you suspect (a tip or a guessed word), build up the key square letter by letter, and the worksheet deciphers every ciphertext pair the Key Table can already decipher. Statistics and a tool for combining the forms of several pairs help you find where letters belong in the key square.

The worksheet needs a screen at least 1000 pixels wide.

![The tool before any text is inserted](playfair_guide_graphics/playfair-guide.010.png){.indent}

## Entering the ciphertext

Type or paste the ciphertext into the **Ciphertext** box, then click **Start solving** or press **Ctrl+Enter**.

- Only letters count; spaces, digits and punctuation are ignored.
- J is read as I, as in the usual 25-letter Playfair square.
- The ciphertext is split into pairs. A cipher with an odd number of letters is refused.

Once solving starts, the box is replaced by the ciphertext pairs, each with its plaintext pair beneath it.

![The ciphertext area once solving starts](playfair_guide_graphics/playfair-guide.020.png){.indent}

## The ciphertext and plaintext

Each ciphertext pair has a plaintext pair below it. Hover over either one to see its position in the message, counting from 1.

### Plaintext colors

- **Blue**: deciphered from the Key Table.
- **Red**: deciphered from the Key Table, and changed by your last change to the Key Table.
- **Green**: typed by you.
- **-**: not known yet.

Letters you type always take the place of what the Key Table would show.

![Plaintext colors once the Key Table is filled in](playfair_guide_graphics/playfair-guide.030.png){.indent}

### Typing plaintext

1. Click a plaintext letter, including a hyphen. It is highlighted.
2. Type a letter. The selection moves on to the next plaintext letter, so a whole tip can be typed in one go.

Other keys:

| Key | Effect |
|---|---|
| Delete, hyphen or Space | Clears the selected letter. Delete leaves the selection where it is. |
| Backspace | Clears the letter before the selection and moves back to it. |
| Esc | Cancels the selection. |

### Checking typed plaintext against the Key Table

A ciphertext pair whose plaintext you typed is highlighted:

- **Green**: the Key Table deciphers the pair to the letters you typed.
- **Red**: the Key Table contradicts what you typed, or the typed letters cannot encipher to this ciphertext in Playfair (a letter cannot encipher as itself).
- **No highlight**: the Key Table cannot tell yet.

Pairs deciphered by the Key Table alone are not highlighted, since there is nothing to check them against.

Tick **Color-blind display** to show agreement by underlining and conflict by striking through, instead of green and red.

### The forms of one pair

![Right-clicking a ciphertext or plaintext pair opens shapes](playfair_guide_graphics/playfair-guide.040.png){.indent}

Right-click a ciphertext or plaintext pair to open a window showing the shapes the pair can take in the key square:

- **Horizontal**: all four letters in one row.
- **Vertical**: all four letters in one column.
- **Rectangle**: the four letters at the corners of a rectangle.

A dot (&middot;) stands for a gap of unknown size. When the plaintext and ciphertext share a letter, the pair forms a three-letter chain, and only the horizontal and vertical forms are possible. The window's title gives the pair and its position.

The pair needs at least one plaintext letter, typed or deciphered.

## The Key Table

The Key Table starts as an empty 5x5 square.

![The Key Table starts as an empty square](playfair_guide_graphics/playfair-guide.050.png){.indent}

### Placing letters

1. Click a cell. It is highlighted.
2. Type a letter.

Delete, Backspace, hyphen or Space clears the cell. Esc cancels the selection. Each letter appears in the Key Table only once: typing a letter that is already elsewhere moves it.

### Growing and shrinking the table

While you work out where letters go, you often know how letters sit relative to each other before you know where they sit in the square. In the early stages of solving you may find you temporarily need more rows or columns to insert letter forms in the Key Table. The Key Table can grow beyond 5x5 to hold them.

- **+** buttons, above, below, left and right of the table: add an empty row or column on that side.
- **&minus;** buttons, beside each **+**: remove that side's row or column. Only an empty row or column can be removed, and the table never shrinks below 5x5.

![An expanded Key Table](playfair_guide_graphics/playfair-guide.060.png){.indent}

### Wrapping around

In Playfair, rows and columns wrap around: the letter after the last in a row is the first in that row. The worksheet wraps a row or column when it is exactly 5 cells long, or when it holds 5 adjacent letters: a complete Playfair line, whose first and last letters are therefore neighbors. For example, a column reading s, t, o, n, a with empty rows below it deciphers NS as **oa**, since S follows A. Otherwise, in a wider table it is not yet known which letters lie past the edge, so a letter that would need to wrap is shown as **-**.

To bring a wide table down to 5x5, delete its empty rows and columns with **Delete rows/columns**.

## Buttons

### Start over

Clears the Key Table and all typed plaintext, and returns to the ciphertext box with the ciphertext still in it.

### Erase cipher

After you confirm, erases the ciphertext and all work on it.

### Clear Key Table

Empties the Key Table and returns it to 5x5. The ciphertext and typed plaintext are kept. This can be undone.

### Undo and Redo

**Undo** reverses the last change; **Redo** brings back the last change undone. Changes that can be undone include:

- placing or clearing a letter in the Key Table;
- typing or clearing plaintext;
- adding or removing rows and columns;
- swapping rows with rows or columns with columns, merging, inserting, deleting and rotating;
- clearing the Key Table.

Undo also restores the Key Table's size.

### Save work to disk, Retrieve work from disk, Clear work from disk

- **Save work to disk** stores the ciphertext, the Key Table (with its size) and your typed plaintext in this browser. A new save replaces the previous one.
- **Retrieve work from disk** loads the saved work, replacing the current work.
- **Clear work from disk** deletes the saved work.

The work is kept in the browser's local storage, not in a file, so it is only available in the same browser on the same computer.

### Show statistics

Opens the Statistics window:

![The statistics window](playfair_guide_graphics/playfair-guide.070.png){.indent}

- **Frequency Count**: each letter's count in the ciphertext, highest first. A gap separates the letters that occur at least as often as the average from those that occur less often.
- **Digram Frequency Count**: each ciphertext pair's count, highest first, with ties in alphabetical order.
- **List of REVERSALS**: ciphertext pairs that also occur reversed, such as EW and WE, with their counts. In Playfair a reversed ciphertext pair deciphers to the reversed plaintext pair.
- **Combined Frequency Tally**: for each letter, the letters that come before it (to the left of the dots, read leftward) and after it (to the right) within the ciphertext pairs. On each side the most frequent letters are nearest the letter, with ties in alphabetical order.

### Combine digram forms

Opens a window for combining the forms of several pairs into one arrangement of letters, following LANAKI's method.

![A partially filled Combine digram forms window](playfair_guide_graphics/playfair-guide.080.png){.indent}

The window lists each pair with at least one plaintext letter that Playfair could encipher as its ciphertext, for example `Position 9: er=DZ`. A pair that occurs more than once is listed only at its first position.

Each pair offers the forms **none**, **vertical**, **horizontal** and **diagonal** (the rectangle form). A pair that forms a chain has no diagonal form.

- When the window opens, each pair that the Key Table fully deciphers starts on the form the Key Table gives it. The others start on **none**.
- **Combine** merges every pair whose form is not **none**, and shows the result below the buttons. The heading lists the forms used, for example `1/h - 7/v - 16/d`. In the arrangement, a dot (&middot;) marks letters known to share a row or column at a distance not yet known, and **-** marks a plaintext letter not known yet. If the chosen forms contradict each other, a red message names the pair that cannot be combined, and with which forms.
- **Refresh** adds pairs whose plaintext was typed since the window was opened. Forms you chose are kept; pairs still on **none** take the form the Key Table gives them.
- **Close** closes the window.

The window can be resized by dragging its bottom-right corner; the list of positions grows with it.

The next five sections cover the buttons in the frame labeled **Key Table**. All of them rearrange the Key Table.

### Swap rows or columns

1. Click the yellow boxes of two rows or two columns.
2. Click **Swap**, or **Cancel** to go back.

A row can be swapped with a column only while the Key Table is square. Swapping a row with a column cannot be undone.

### Merge row/column 1 into 2

1. Click the yellow box of the row or column to merge from (marked 1), then the one to merge into (marked 2).
2. Click **Merge**, or **Cancel** to go back.

The letters of row or column 1 move into the matching cells of row or column 2. The merge is refused if any of those cells already holds a letter.

### Insert row below and Insert column on right

1. Click the yellow box of a row (or column).
2. Click **Insert**, or **Cancel** to go back.

An empty row is inserted below the chosen row, or an empty column to the right of the chosen column.

### Delete rows/columns

1. Click the yellow boxes of the rows and columns to delete. Rows and columns can be chosen together.
2. Click **Delete**, or **Cancel** to go back.

Only empty rows and columns can be deleted: those holding letters get gray boxes, which cannot be clicked. The Key Table never shrinks below 5x5.

### Rotate rows down and Rotate columns right

- **Rotate rows down** moves every row down one; the bottom row goes to the top.
- **Rotate columns right** moves every column right one; the right-most column goes to the left.

::: indent
Rotating rows or columns in a Playfair square is non-destructive: every rotation of the Key Table is an equivalent key that enciphers every pair exactly the same way, so no ct/pt pair is ever broken.
:::

### Guide and About

- **Guide** opens this guide.
- **About** shows the worksheet's version.

### Windows

The Statistics, Combine digram forms and pair forms windows can be moved by dragging their title bars.

## The solving cycle

Most of a Playfair solve is one loop around three parts of the worksheet:

![The solving cycle](playfair_guide_graphics/playfair-guide.solving-cycle.svg){.indent}

- **Ciphertext area: where guesses start.** Look for words in the partial plaintext and type them in. Watch the highlights: green confirms a guess, red flags a conflict. A red pair does not always mean a wrong guess. It may only mean the Key Table needs rearranging.
- **Combine digram forms: where guesses are tested.** Click **Refresh** after typing new plaintext, then try each form of the new pair. A red message rules a form out; if only one form fits, you have learned something certain. Keep the window open while you work.
- **Key Table: where the answer is built.** Copy the combined arrangement in. Expand the table when you need more than a 5x5 square to hold tentative letter forms. Leave a blank row or column wherever two letters are not proven to be neighbors. Swap, merge, insert, delete and rotate freely, since rotations never change the key. Every letter placed deciphers more pairs, which leads you back to the ciphertext area.

::: highlight
Click **Save work to disk** before every guess. If the guess leads to a contradiction, **Retrieve work from disk** takes you straight back.
:::

## Worked example

Let's demonstrate an entire Playfair-solving session, showing every step performed and every feature used. We'll solve BION's Playfair con found in the JA2026 issue of The Cryptogram.

### The entire con

::: indent
```{.frame}
E-17. Playfair. Only one kind of food. BION
MA RU SG TN VS FE ME MA DB NS QO SX YA TN OR FH RD PE BH KC GF BD
SO TA NO FD WS EV MO SB BR TO BD NA YZ FE ME ON SL TN.
(GF BD=ic he atsnothin-)
```
:::

The puzzle comes complete with a ciphertext, a hint ("Only one kind of food"), and a tip ("GF BD=ic he atsnothin-"). Here is what the tool looks like with the ciphertext ready to solve:

![The tool primed with the ciphertext](playfair_guide_graphics/playfair-guide.090.png){.indent}

### Entering the tip

To place the tip, we'll use BION's ["Playfair and Seriated Playfair Crib Drag" gadget](https://williammason.github.io/rec-crypt/gadget_forms/seriated_playfair_crib_drag.html) to locate the placement position:

![Placing the tip with the Playfair crib drag](playfair_guide_graphics/playfair-guide.100.png){.indent}

Luckily the tip can be positioned in only one way. We insert the plaintext in the ciphertext area. You can insert it easily by clicking the hyphen under "GF":

![Highlighting the first plaintext letter position](playfair_guide_graphics/playfair-guide.110.png){.indent}

and typing "icheatsnothin":

![After filling in the plaintext tip](playfair_guide_graphics/playfair-guide.120.png){.indent}

### Building the key square

To take advantage of the tip, we need to fill in the Key Table. Doing so will decrypt additional digrams, which will help with the solution. The general method is to join ct/pt pairs' forms (i.e., vertical, horizontal, and diagonal) together in a consistent fashion.

To help us do this, we will make ample use of the "Combine digram forms" feature.

### Using the "Combine digram forms" button

The "Combine digram forms" feature makes it easy to join different ct/pt pairs together in an error-free fashion.

We begin by clicking the "Combine digram forms" button:

![The initial combine digram forms window](playfair_guide_graphics/playfair-guide.130.png){.indent}

The rows in this window correspond to the ct/pt pairs in the ciphertext area. All of the rows have an initial state of 'none', meaning that we have not yet decided the form of that digram pair.

### Selecting the first digrams to join

We're looking for ct/pt pairs that share letters, and immediately notice positions 23 (`at=SO`) and 24 (`sn=TA`). Set their states to 'vertical' and click `Combine`:

![Positions 23 and 24 combine vertically](playfair_guide_graphics/playfair-guide.140.png){.indent}

This tells us that positions 23 and 24 can be joined vertically as `ASTON`.

But, you may ask, can they both be joined in any other combination? You can answer this by playing with the radio buttons and clicking Combine. If the digrams cannot be joined, you will see a warning message in <span style="color:red">red</span>. Here are two invalid combinations:

![Positions 23 and 24 do not combine vertically and horizontally](playfair_guide_graphics/playfair-guide.150.png){.indent}

![Positions 23 and 24 do not combine vertically and diagonally](playfair_guide_graphics/playfair-guide.160.png){.indent}

It is true that they can both be joined horizontally:

![Positions 23 and 24 combine horizontally](playfair_guide_graphics/playfair-guide.170.png){.indent}

At this stage, we arbitrarily join them vertically. We may find eventually that the square needs to be transposed (rows and columns swapped).

### Inserting the joined digrams into the Key Table

Let's insert the joined digrams in the Key Table:

![After inserting the first joined digrams](playfair_guide_graphics/playfair-guide.180.png){.indent}

We can see immediate gains:

- The plaintext letters we inserted manually are in <span style="color:green">green</span>.
- The manually entered ct/pt pairs that agree with the Key Table have their ciphertext highlighted in <span style="color:green">green</span>.
- New ct/pt pairs derived from the Key Table are in <span style="color:red">red</span> or <span style="color:blue">blue</span>.
  - See the section above titled [Plaintext colors](#plaintext-colors) for the differences between the colors.

Since position 25 (`ot=NO`) has all of its letters in common with the Key Table, let's set it to "vertical" and click "Combine":

![Adding position 25 to the joined digrams](playfair_guide_graphics/playfair-guide.190.png){.indent}

As expected, it is consistent with the Key Table.

To keep the Combine digram forms window up-to-date, click the "Refresh" button:

![A refreshed Combine digram forms window](playfair_guide_graphics/playfair-guide.200.png){.indent}

::: highlight
The Combine digram forms window can stay open all the time, refreshing it whenever necessary. Should the window be closed, reopening it will reinitialize all lines in the window to what it sees in the ciphertext area.
:::

### Inserting another digram into the Key Table: `ng=WS`

There are no other complete tip digrams with two or more letters in common with those already in the Key Table, so we're going to search for other tip digrams we can join.

For our next step, let's extend the plaintext "nothin" by adding an obvious "g" in the ciphertext area to make it "nothing". Refreshing the Combine window shows:

![After adding g to make nothing](playfair_guide_graphics/playfair-guide.210.png){.indent}

The new digram pair (`ng=WS`) has two letters in common with the existing Key Table. Using the Combine digram forms window, we find the only way to join this new digram pair is diagonally:

![Joining the new digram pair to the existing ones](playfair_guide_graphics/playfair-guide.220.png){.indent}

Here's what the Key Table looks like now:

![The Key Table after adding ng=WS](playfair_guide_graphics/playfair-guide.230.png){.indent}

::: highlight
If you prefer that your Key Table look exactly like the Combine window's diagram, just use the Key Table's swap, insert, and rotate buttons to rearrange the rows and columns. Rearranging our Key Table to match the Combine window's diagram gives us the following Key Table.
:::

![Rearranged Key Table](playfair_guide_graphics/playfair-guide.240.png){.indent}

### Completing a plaintext phrase ("to <u>do</u> so")

The last six letters of the plaintext look like "to do so", so we insert "do" in position 39.

![After integrating to do so](playfair_guide_graphics/playfair-guide.250.png){.indent}

Refreshing the Combine digram forms window and checking the three possible states, we see the new pair (`do=SL`) can only be joined to the Key Table in diagonal mode:

![The Combine window](playfair_guide_graphics/playfair-guide.251.png){.indent}

We can combine the new pair (`do=SL`), in diagonal mode, into the existing Key Table:

![Key Table after 'to do so'](playfair_guide_graphics/playfair-guide.255.png){.indent}

::: highlight
Notice that, in our tentative Key Table, we have inserted a blank column as the right-most column. This was done deliberately; without the empty column, the letters S and D would be cyclically adjacent, which we have not yet established.

This is an important point to keep in mind while using the worksheet. We will see other examples later on.
:::

### Integrate position 21 (`ic=GF`)

By now we know the routine: refresh the Combine window, and see whether a digram pair can be joined in vertical, horizontal, or diagonal state. The Combine window will show us what digram pairs need to be integrated.

![The current Combine digram forms window](playfair_guide_graphics/playfair-guide.260.png){.indent}

Let's attempt to integrate `ic=GF` at position 21. We find that this digram pair can be integrated in either vertical or diagonal mode:

::: indent
| Vertical  | Diagonal  |
|---|---|
| ![Vertical](playfair_guide_graphics/playfair-guide.270.png) | ![Diagonal](playfair_guide_graphics/playfair-guide.271.png) |
:::

Using the process of elimination, we will try to integrate the pair in vertical mode. If this proves invalid, we will integrate in diagonal mode.

::: highlight
Using the process of elimination is a common and powerful method when solving Playfair ciphers.

To enable you to backtrack to the current worksheet state if necessary, make frequent use of the "Save work to disk" feature before embarking on a process of elimination. Saving the current state allows you to return to the point just before testing different lines of thought.
:::

Click the "Save work to disk" button in the main window before proceeding. This will enable us to test the diagonal mode should vertical mode fail.

#### Integrating `ic=GF` in vertical mode

Here is the Key Table when `ic=GF` is integrated in vertical mode:

![ic=GF integrated in vertical mode](playfair_guide_graphics/playfair-guide.280.png){.indent}

::: highlight
Here we have another example of inserting blank rows/columns to suppress non-proven cyclic adjacency.

In the above Key Table, we do not yet know whether the letters G and F are vertically adjacent. We therefore add a blank row at the bottom of the Key Table to prevent this.
:::

The tool has updated the ciphertext area:

![ic=GF integrated in vertical mode](playfair_guide_graphics/playfair-guide.290.png){.indent}

The digram pair in position 26 (`hi=FD`) turned red because of the changes we made to the Key Table. This, on its own, does not invalidate the vertical mode hypothesis. We need to see if we can rearrange the Key Table so this pair becomes valid again, while preserving everything else in a valid state.

Right-clicking position 26 shows the different letter forms of the pair:

![Possible letter forms for hi=FD](playfair_guide_graphics/playfair-guide.300.png){.indent}

This is the challenging part of this integration: comparing these letter forms with the Key Table, we can prove that no amount of merging, swapping, or inserting of rows/columns can insert any of the three letter forms into the Key Table. The problem is that the position of the letter G <b>prevents I and D from ever sharing a common row or column</b>.

Having eliminated vertical mode, backtrack to our last safe state by (a) clicking the "Retrieve work from disk" button, and (b) inserting the diagonal mode letter form in the Key Table:

![ic=GF integrated in diagonal mode](playfair_guide_graphics/playfair-guide.310.png){.indent}

::: highlight
You can make use of the "Insert column on right" and the bottom "+" buttons to set up your new Key Table.
:::

It is reassuring to see that the entire ciphertext area shows no pairs in red and nothing conflicts with the Key Table:

![Ciphertext area after ic=GF integrated in diagonal mode](playfair_guide_graphics/playfair-guide.320.png){.indent}

### Take a snapshot of the current state

As mentioned, since we are in a valid-looking state, take a snapshot of the current state by clicking "Save work to disk".

### Position 26 (`hi=FD`) can only be joined in diagonal mode

![The Combine window showing position 26 integrated in diagonal mode](playfair_guide_graphics/playfair-guide.330.png){.indent}

The Key Table now looks like:

![The Key Table set up for position 26 in diagonal mode](playfair_guide_graphics/playfair-guide.340.png){.indent}

### Integrate position 20 (`wh=KC`) diagonally

Positions 20-27 in the ciphertext area look like "<u>wh</u>ich eats nothing", so we will insert `wh=KC` in the ciphertext area and refresh the Combine digram forms window:

![The Combine window showing position 20 integrated in diagonal mode](playfair_guide_graphics/playfair-guide.350.png){.indent}

`wh=KC` only fits diagonally:

![After integrating wh=KC](playfair_guide_graphics/playfair-guide.360.png){.indent}

::: highlight
We used <b>Swap rows or columns</b> to rearrange the Key Table.
:::

### Integrate position 22 (`he=BD`) diagonally

Position 22 (`he=BD`) only integrates in diagonal mode:

![After integrating he=BD](playfair_guide_graphics/playfair-guide.370.png){.indent}

### "The only bird to do so"

Looking at the Combine window, we see we've integrated every digram pair in the ciphertext area. To continue, we'll need to guess at probable plaintext to assimilate more letters into the Key Table.

Let's look at the ciphertext area:

![Ciphertext area when all Combine lines are integrated](playfair_guide_graphics/playfair-guide.380.png){.indent}

The highlighted letters suggest the phrase "the only bird to do so". We know the drill:

- Insert the plaintext letters in the ciphertext area
- Refresh the Combine window
- Determine how the digram pairs will be integrated into the Key Table

First, insert the suspected plaintext:

![Ciphertext area when 'ly' and 'rd' inserted](playfair_guide_graphics/playfair-guide.390.png){.indent}

Refreshing the Combine window:

![The refreshed Combine window](playfair_guide_graphics/playfair-guide.400.png){.indent}

Playing with the letter form modes shows that:

- `ly=YZ` fits only in horizontal mode
- `rd=ME` fits only in diagonal mode

![Both ly=YZ and rd=ME are joined](playfair_guide_graphics/playfair-guide.410.png){.indent}

Setting the Key Table:

![After setting the Key Table](playfair_guide_graphics/playfair-guide.420.png){.indent}

::: highlight
Before proceeding, now is a good time to save the current state by clicking "Save work to disk".
:::

### Consolidating the Key Table

One path forward is to guess at more plaintext, which you can probably do easily (e.g., "which eats nothing <u>but leaves</u> ..."). We will take a different path: consolidating the Key Table by merging rows/columns within the square:

![The current Key Table](playfair_guide_graphics/playfair-guide.430.png){.indent}

The red-rectangled row (i.e., b-f-h-c) currently sits outside of the five rows (i.e., beginning with "stona"). It can be merged (not swapped!) into two of the rows, highlighted in green. Only one of the merges should be valid, so we'll use the process of elimination to identify the correct row merge.

First, let's merge the `b-f-h-c` row into the `t` row. To merge, click the "Merge row/column 1 into 2" button:

![During the merge rows step](playfair_guide_graphics/playfair-guide.440.png){.indent}

Click "Merge" to complete the merge:

![After the merge rows step](playfair_guide_graphics/playfair-guide.450.png){.indent}

So far, so good: no contradictions or problems encountered.

The bottom-most row in the Key Table (i.e., "r-m") must be merged into the "a" row. Performing the merge and trimming unnecessary blank rows (note: we need the bottom empty row to prevent unwanted cyclic adjacency) gives:

![After the second merge and trimming](playfair_guide_graphics/playfair-guide.460.png){.indent}

Refreshing the Combine window shows three more partial pairs to integrate:

![Combine window after the second merge and trimming](playfair_guide_graphics/playfair-guide.470.png){.indent}

All three pairs (i.e., positions 13, 15, and 31) integrate into the existing Key Table with no changes, leaving no more digram pairs to integrate:

![No more unassigned digrams in the Combine window](playfair_guide_graphics/playfair-guide.480.png){.indent}

### A dead end: `th=MA`

With no more candidate digram pairs to merge into the Key Table, we must come up with more plaintext. A good guess is `th=MA`, which occurs twice in the ciphertext. The ciphertext area has highlighted `th=MA` in red, denoting a problem. The problem is that T and H are on the same row in the Key Table, and (a) there is no room to add the letters A and M to the same row, and (b) A already belongs to a different row:

![Ciphertext area - the proposed merge will not work](playfair_guide_graphics/playfair-guide.490.png){.indent}

![Key Table - the proposed merge will not work](playfair_guide_graphics/playfair-guide.500.png){.indent}

Since `th=MA` does not fit, <u>no obvious plaintext presents itself</u>. This configuration is not proven wrong, but let's try the other row merge to see whether it leads to a solution.

Backtrack to the last known snapshot by clicking "Retrieve work from disk". This time:

- Merge row "b-f-h-c" into row 'a' (rather than row 't')
- Merge row "r-m" into row 't'
- Trim unneeded rows

![Key Table after the two merges and trimming](playfair_guide_graphics/playfair-guide.510.png){.indent}

![Ciphertext area after the two merges and trimming](playfair_guide_graphics/playfair-guide.515.png){.indent}

### Guessing "but leaves"

The plaintext suggests the text <code>which eats nothing <u>but leaves</u>, the only bird to do so</code>. Insert the plaintext, use the Combine window, and update the Key Table:

![Combine window after inserting 'but' and 'leaves'](playfair_guide_graphics/playfair-guide.520.png){.indent}

![Key Table after inserting 'but' and 'leaves'](playfair_guide_graphics/playfair-guide.530.png){.indent}

![Ciphertext area after inserting 'but' and 'leaves'](playfair_guide_graphics/playfair-guide.540.png){.indent}

### `ei=SG`

In position 3, `SG` seems to be `ei`. Filling in the plaintext shows a red digram pair:

![Ciphertext area after inserting 'ei'](playfair_guide_graphics/playfair-guide.550.png){.indent}

Can we rearrange the Key Table so `ei=SG` is valid and green? Yes! We can arrange the Key Table to support the horizontal letter form:

![The three possible letter forms for ei=SG](playfair_guide_graphics/playfair-guide.560.png){.indent}

Use the insert, swap and merge operations to integrate the digram letter form into the Key Table. We begin with this:

![Key Table before integrating ei=SG](playfair_guide_graphics/playfair-guide.570.png){.indent}

and with careful column manipulation we integrate `ei=SG` into this:

![Key Table after integrating ei=SG](playfair_guide_graphics/playfair-guide.580.png){.indent}

![Ciphertext area after integrating ei=SG](playfair_guide_graphics/playfair-guide.585.png){.indent}

### "South America"

The sequence:

![Partial plaintext sequence](playfair_guide_graphics/playfair-guide.590.png){.indent}

suggests "south america". Filling in the ciphertext area gives two invalid digram pairs:

![Invalid pairs in the ciphertext area](playfair_guide_graphics/playfair-guide.600.png){.indent}

We are able to massage the Key Table to revalidate these two pairs. Here are their letter forms:

![Letter forms for ha=FH](playfair_guide_graphics/playfair-guide.610.png){.indent}

![Letter forms for ca=BH](playfair_guide_graphics/playfair-guide.615.png){.indent}

Integrating them into the Key Table, we get:

![Key Table after integration](playfair_guide_graphics/playfair-guide.620.png){.indent}

![Ciphertext area after integration](playfair_guide_graphics/playfair-guide.625.png){.indent}

### Recovering the keyword

The final step is to rotate the rows/columns to discover the keyword and writing-in method:

![After rotating the Key Table](playfair_guide_graphics/playfair-guide.630.png){.indent}

So the keyword is DIGESTION and the writing-in method is a clockwise spiral from the top-left corner. We can complete the square:

![The completed Key Table square](playfair_guide_graphics/playfair-guide.640.png){.indent}

![The completed ciphertext area](playfair_guide_graphics/playfair-guide.645.png){.indent}

The solution can now be read: "<i>There is one bird, the Hoatzin of South America, which eats nothing but leaves, the only bird to do so.</i>" The hint indeed hinted at the solution: "Only one kind of food".

Congratulations, we solved it!