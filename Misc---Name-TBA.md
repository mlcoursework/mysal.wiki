
***

### Environment Variables

Hiding Passwords and Secret Keys in Environment Variables ([Corey Schafer vid](https://www.youtube.com/watch?v=5iWhQWVXosU)): 

1. Navigate to home directory (just `cd` might work)
2. Open the dot file where we set env variables: `nano .bash_profile`
3. Add:<br>
   `export VAR_NAME="var_value"` (notice no spaces between = and "").
4. save, etc.
5. in a script, read/get the env variables:<br>
   `import os`<br>
    `var_value = os.environ.get('VAR_NAME')`


It looks like you can create specific files per project/intended repo. Check out [hackernoon post](https://hackernoon.com/how-to-use-environment-variables-keep-your-secret-keys-safe-secure-8b1a7877d69c).
***