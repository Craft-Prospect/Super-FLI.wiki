Visualization requirements
```
sudo pip3 install snakeviz
```

To see CPU usage of any python script
```
cd [python_script directory]
python3 -m cProfile -o [profile_name.prof] [python_script.py]
snakeviz [profile_name.prof]
```
Latest Results:
![Selection_002](uploads/61d771aa7a458f6029e1dc8eea2df661/Selection_002.png)