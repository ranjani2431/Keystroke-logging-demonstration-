!pip install pynput
import pynput
from pynput.keyboard import Listener
# Listener

def on_press(key):
  print(str(key))

with Listener(on_press=on_press) as listener:
     listener.join()
