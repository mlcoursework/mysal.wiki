
***

### Environment Variables

Hiding Passwords and Secret Keys in Environment Variables ([Corey Schafer vid](https://www.youtube.com/watch?v=5iWhQWVXosU)): 

1. Navigate to home directory (just `cd` might work)
2. Open the dot file where we set env variables: `nano .bash_profile`
3. Add:<br>
   `export VAR_NAME="var_value"` (notice no spaces between = and "").
4. save, etc.<br>
4.5. You might need to run `source ~/.bash_profile` to make the new env variable available.
5. in a script, read/get the env variables:<br>
   `import os`<br>
    `var_value = os.environ.get('VAR_NAME')`

Notes: 
+ you'll need to _restart_ any terminal sessions (e.g. Jupyter notebook) in order to make the env var available there. Restarting kernel would not be enough.
+ To test if it was added you can run `echo $VARNAME` in terminal, and it should show the value.


It looks like you can create specific files per project/intended repo. Check out [hackernoon post](https://hackernoon.com/how-to-use-environment-variables-keep-your-secret-keys-safe-secure-8b1a7877d69c).
***

#### 'Refreshing' bash_profile

`source ~/.bash_profile`

[source](https://stackoverflow.com/a/32928990)

***

### Bash vs Shell

> Bash ( bash ) is one of many available (yet the most commonly used) Unix shells. Bash stands for "Bourne Again SHell", and is a replacement/improvement of the original Bourne shell ( sh ). Shell scripting is scripting in any shell, whereas Bash scripting is scripting specifically for Bash.

[source](https://www.quora.com/What-is-the-difference-between-Shell-scripting-and-Bash-Shell-scripting).

Also read: https://stackoverflow.com/questions/5725296/difference-between-sh-and-bash



***

#### Seeing all available environments<br>
`conda info --envs`


***

#### Launching Sublime from command-line

So you could so `subl filename.txt` like you do `nano filename.txt`.

+ [Udacity](https://www.udacity.com/wiki/ud775/sublime)
+ [Video](https://www.youtube.com/watch?v=s_eFuGauy6k)



***

### Tidbits

+ `ls` files of certain type: 'ls *.txt`
+ `ls` for filenames starting with X: `ls X*`.
+ `ls` for filenames containing certain string: `ls *xyz*` (can also use `*abc*xyz*.*` for example.)

Navigating folders:
+ To navigate to your home directory, use "cd" or "cd ~"
+ To navigate up one directory level, use "cd .."
+ To navigate to the previous directory (or back), use "cd -"
+ To navigate into the root directory, use "cd /"

[source](http://www.openforis.org/tools/sepal/tutorials/using-the-command-line.html)