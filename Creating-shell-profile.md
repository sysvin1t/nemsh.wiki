## This page was created to explain how to create your own nemsh profile (like .bashrc)

(Actually that's really simple)

Here's step by step tutorial:

1. Create ```~/.config/nemsh/rc.py```
2. Write any code you want (in Python) to this file (```rc.py```) and it should be executed when the shell starts
3. Make sure you have the ```main``` function and all other functions called in it (if you have them) in your code, because exactly the ```main``` function will be executed

simple ```rc.py``` file:
```python
def main():
    print("Hello nemsh user")
```