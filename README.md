<p align="center">
<img src="https://i.imgur.com/IaocaW1.png" height="40%" width="60%" alt="Linux"/>
</p>

# Linux Exercise: Piping

In this exercise, I used pipelines to combine Linux commands, count directory entries, sort and transform text, extract specific lines from files, and redirect processed output into new files.

Credit to Colt Steele’s Udemy course, **The Linux Command Line Bootcamp: Beginner to Power User**, for providing both the exercise and the knowledge needed to complete it.
<br />

## Commands, Options, and Operators

### Commands & Options

- `ls` — Lists directory contents.
  - `-1` — Displays one directory entry per line.
- `wc` — Counts lines, words, and bytes.
  - `-l` — Displays the line count.
- `sort` — Sorts lines of text.
  - `-n` — Sorts numerically rather than lexicographically.
- `tr` — Translates or deletes characters from standard input.
  - `A-Z a-z` — Converts uppercase letters to lowercase.
  - `-d` — Deletes characters in the specified set.
  - `0-9` — Specifies the range of numerical digits from 0 to 9.
- `head` — Displays the first 10 lines by default.
  - `-<number>` — Specifies the number of lines to display from the beginning of the input.
- `tail` — Displays the last 10 lines by default.
  - `-<number>` — Specifies the number of lines to display from the end of the input.
- `cat` — Displays or combines the contents of files.
- `less` — Allows for interactive viewing and navigation of file contents.
- `man` — Displays the manual page for a command.

### Shell Operators

- `|` — Passes the standard output (stdout) of one command to the standard input (stdin) of the next command, forming a pipeline.
- `>` — Redirects standard output (stdout) to a file, creating the file if it does not exist or overwriting its existing contents.

## The Exercise

Complete the following challenges using the starter files. Make sure that you navigate to the `PokemonExercise/` directory, **but do NOT run any of the following commands from inside the `PokeDex/`** folder. I repeat: any files that you create for the exercise should live inside `PokemonExercise/`, NOT `PokeDex/`.

1. Count the number of Pokemon files in the `PokeDex/` folder. You'll need to combine commands to make this work!
2. Next, create a new single file called `all-pokemon.txt` in the `PokemonExercise` folder (NOT the `PokeDex` folder) that contains the LOWERCASED name of every single Pokemon file in the directory, sorted in numerical order! The end result should look like this:

```bash
1bulbasaur
2ivysaur
3venusaur
4charmander
5charmeleon
6charizard
7squirtle
8wartortle
9blastoise
10caterpie
11metapod
12butterfree
...
```

3. Now that we have this file that includes all the Pokemon in numerical order, let's print out the three pigeon-related Pokemon: pidgey, pidgeotto, and pidgeot. Using the command line, print out lines 16-18. It should look like this:

```bash
16pidgey
17pidgeotto
18pidgeot
```
​
4. Next, let's isolate the original 151 Pokémon. Using a single pipeline...
  - output the first 151 lines of the `all-pokemon.txt` file
  - remove all digits 0-9 from the lines (using `tr`)
  - sort the now number-less lines alphabetically
  - store the new result in a file called `original-151.txt` in `PokemonExercise`

```bash
abra
aerodactyl
alakazam
...
wigglytuff
zapdos
zubat
```

## What I Did

**1. Count the number of Pokemon files in the `PokeDex/` folder. You'll need to combine commands to make this work!**
<p>
<img src="https://i.imgur.com/LyYscFr.png" height="100%" width="100%"/>
</p>

On my first attempt, I used `cat PokeDex/ | wc -l`, which resulted in an error because `cat` cannot read the contents of a directory. After consulting the manual page using `man ls`, I learned that the `-1` option displays one directory entry per line. I then used `ls -1 PokeDex/ | wc -l`, using the pipe operator (`|`) to pass the standard output of `ls` to the standard input of `wc`. The `-l` option counted the resulting lines, confirming that the `PokeDex/` directory contained 718 Pokémon files.

<br />
<br />

**2. Next, create a new single file called `all-pokemon.txt` in the `PokemonExercise` folder (NOT the `PokeDex` folder) that contains the LOWERCASED name of every single Pokémon file in the directory, sorted in numerical order!**
<p>
<img src="https://i.imgur.com/vFqsU5f.png" height="100%" width="100%"/>
</p>

I used `ls -1 PokeDex/ | sort -n | tr A-Z a-z > all-pokemon.txt` to accomplish this task in a single line. The `ls -1` command listed the filenames one per line, `sort -n` sorted them numerically, and `tr A-Z a-z` converted all uppercase letters to lowercase. I used pipes (`|`) to pass the output of each command to the next, then used the `>` redirection operator to send the final output to a new file called `all-pokemon.txt`.

I then used `ls` to confirm that the new file was created in the `PokemonExercise` directory, followed by `head -12 all-pokemon.txt` to verify that the first 12 entries matched the expected output provided in the exercise.

<br />
<br />

**3. Now that we have this file that includes all the Pokemon in numerical order, let's print out the three pigeon-related Pokemon: pidgey, pidgeotto, and pidgeot. Using the command line, print out lines 16-18.**
<p>
<img src="https://i.imgur.com/xm5VCP9.png" height="100%" width="100%"/>
</p>

On my first attempt, I used `head -18 all-pokemon.txt | tail -3 all-pokemon.txt`, which unexpectedly displayed the last three lines of the entire file rather than lines 16–18. To troubleshoot this, I first used `less all-pokemon.txt` to confirm that the entries were sorted numerically. I then executed `head -18 all-pokemon.txt` separately and verified that it returned the expected output, narrowing down the issue to the second command in the pipeline.

I realized that by specifying the filename again in the `tail` command, I was instructing it to read directly from the file rather than from the standard output of `head`. I corrected this by using `head -18 all-pokemon.txt | tail -3`, allowing `tail` to receive its input through the pipe. This successfully displayed lines 16–18, matching the expected output provided in the exercise.

<br />
<br />

**4. Next, let's isolate the original 151 Pokémon. Using a single pipeline, 1) output the first 151 lines of the `all-pokemon.txt` file, 2) remove all digits 0-9 from the lines (using `tr`), 3) sort the now number-less lines alphabetically, and 4) store the new result in a file called `original-151.txt` in `PokemonExercise`.**
<p>
<img src="https://i.imgur.com/6eKyJWu.png" height="100%" width="100%"/>
</p>

I used `head -151 all-pokemon.txt | tr -d 0-9 | sort > original-151.txt` to complete all four requirements using a single pipeline. The `head -151` command retrieved the first 151 lines of the file, `tr -d 0-9` removed all numerical digits, and `sort` arranged the remaining Pokémon names alphabetically. I then used the `>` redirection operator to send the final output to a new file called `original-151.txt`.

I used `ls` to confirm that the new file was created in the `PokemonExercise` directory, followed by `head -3 original-151.txt` and `tail -3 original-151.txt` to verify that the first and last three entries matched the expected output provided in the exercise.

<br />
<br />

✨ I really enjoyed this exercise! It was challenging but manageable, and it touched on something I highly value: efficiency. Finding more efficient ways to accomplish tasks is one of the reasons I'm interested in learning automation as part of my career. If I can accomplish something using a single pipeline rather than running several commands individually, I'm all for it. I'm looking forward to discovering even more ways to work efficiently in the Linux terminal.
