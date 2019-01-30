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