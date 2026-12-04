<p align="center">
<img src="https://i.imgur.com/IaocaW1.png" height="40%" width="60%" alt="Linux"/>
</p>

# Linux Exercise: Piping

In this exercise, I...

Credit to Colt Steele’s Udemy course, **The Linux Command Line Bootcamp: Beginner to Power User**, for providing both the exercise and the knowledge needed to complete it.
<br />

## Commands and Options

- `` — 
  - `` — 

## The Exercise

Complete the following challenges using the starter files.  Make sure that you navigate to the `PokemonExercise/` directory, **but do NOT run any of the following commands from inside the `PokeDex/`** folder.  I repeat: any files that you create for the exercise should live inside of `PokemonExercise/` NOT `PokeDex/`

- Count the number of Pokemon files in the `PokeDex/` folder.  You'll need to combine commands to make this work!
- Next, create a new single file called `all-pokemon.txt` in the `PokemonExercise` folder (NOT the `PokeDex` folder)that contains the LOWERCASED name of every single Pokemon file in the directory, sorted in numerical order!  The end result should look like this:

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

- Now that we have this file that includes all the Pokemon in numerical order, let's print out the three pigeon-related Pokemon: pidgey, pidgeotto, and pidgeot.  Using the command-line, print out lines 16-18.  It should look like this:

16pidgey
17pidgeotto
18pidgeot
​
- Next, up let's isolate the original 151 Pokemon. Using a single pipeline...
  - output the first 151 lines of the all-pokemon.txt file
  - remove all digits 0-9 from the lines (using `tr`)
  - sort the now number-less lines alphabetically
  - store the new result in a file called original-151.txt in PokemonExercise
abra
aerodactyl
alakazam
...
wigglytuff
zapdos
zubat

## What I Did

**1. Create a new file called `all-species.txt` that contains the combined contents of `angela-survey.txt`, `nico-survey.txt`, and `juan-survey.txt`. Do this using a single command!**
<p>
<img src="https://i.imgur.com/jd6jyTm.png" height="100%" width="100%"/>
</p>

I first used `cat` to display the contents of `angela-survey.txt`, `nico-survey.txt`, and `juan-survey.txt` individually so I would have a reference for comparison. I then used `cat angela-survey.txt nico-survey.txt juan-survey.txt > all-species.txt` to combine the contents of all three files and redirect the standard output into a new file called `all-species.txt`. Finally, I used `cat all-species.txt` to verify that the contents of all three original files were successfully included in the new file.

<br />
<br />

**2. The `all-species.txt` file contains duplicate entries! Use a single command to sort the lines in alphabetical order, only sorting unique entries, and send the output to a new file called `sorted-animals.txt`**
<p>
<img src="https://i.imgur.com/t9tfBFr.png" height="100%" width="100%"/>
</p>

I used `sort -u all-species.txt > sorted-animals.txt` to sort the contents of `all-species.txt` alphabetically while excluding duplicate entries. The `-u` option ensures that only unique entries are included in the sorted output, and the `>` redirection operator sends that output to a new file called `sorted-animals.txt`. I then used `cat sorted-animals.txt` to confirm that the entries were sorted alphabetically and that no duplicates remained.

<br />
<br />

**3. Now, you go out for a nice morning stroll and stumble upon a large anaconda sunning itself on a log. You should add this observation to the list of species! Start by appending the current date to the end of the `sorted-animals.txt` file using a command (don't open the file manually!). Then append the text "Green Anaconda" to the end of `sorted-animals.txt`**
<p>
<img src="https://i.imgur.com/KDVqP6n.png" height="100%" width="100%"/>
</p>

I first used `date >> sorted-animals.txt` to append the current date and time to the end of the file, then used `cat` to verify that the information had been added successfully. I then used `echo "Green Anaconda" >> sorted-animals.txt` to append the new species to the file. The `>>` redirection operator allowed me to append the output of both commands without overwriting the existing contents. Finally, I used `cat sorted-animals.txt` again to confirm that both additions were present at the end of the file.

<br />
<br />

**4. Run the non-existent command `ughhh` and redirect any error messages so that they are appended to the `sorted-animals.txt` file.**
<p>
<img src="https://i.imgur.com/myObnPY.png" height="100%" width="100%"/>
</p>

I used `ughhh &>> sorted-animals.txt` to execute a nonexistent command and append its resulting error message to the end of the file. The `&>>` redirection operator appends both standard output (`stdout`) and standard error (`stderr`) without overwriting the existing contents. I then used `cat sorted-animals.txt` to confirm that the error message, `ughhh: command not found`, had been successfully appended to the file. Alternatively, I could have used `2>>` to append only standard error rather than both standard output and standard error.

<br />
<br />

✨ After my last Linux exercise, which I found particularly challenging, this one was a nice change of pace! It was short, sweet, and fun to complete. I really enjoyed learning about redirection operators and discovering how they can be used alongside commands to accomplish even more directly from the Linux terminal.
