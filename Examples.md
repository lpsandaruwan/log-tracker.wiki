### Dump a log file

* `dump.yml` in the resource directory.

```
name: dump_log
hostname: localhost
username: root
password: pwd@111
log: /var/log/Xorg.0.log
```

* Entry in `TASKS` in tasks_list.py

```python
TASKS = {
    "dump_log": tasks.dump_log
}
```

* Custom function in tasks.py

```python
def dump_log(text_stream):
    # load text file object
    text_stream.load()

    # write data
    for line in text_stream.get_text_stream():
        with open("xorg_log.txt", "a+") as output_file:
            output_file.write(line)

```


### Tail and save a log file

* `tail_and_save.yml` in resource directory.

```
name: tail_and_save
hostname: localhost
username: root
password: pwd@111
log: /var/log/Xorg.0.log
```

* Entry in `TASKS` in tasks_list.py

```python
TASKS = {
    "tail_and_save": tasks.tail_and_save
}
```

* Custom function in tasks.py

```python
def tail_and_save(text_stream):
    # load text file object
    text_stream.load()

    # write data
    for line in text_stream.tail():
        with open("xorg_log.txt", "a+") as output_file:
            output_file.write(line)

```
