## Model Normal System Behavior for Intrusion Detection
### A single command to profile behavior and detect anomalies. It's that simple.

Once you have run our [graph analysis](https://github.com/crimson-unicorn/graphchi-cpp/wiki), you can finally see our experimental results. Simply run the following commands for all experiments:
```
python model.py --train_dir <directory of all training sketch files> --test_dir <directory of all testing sketch files>
```

In our experiments, to easily tell the difference between normal behavior in testing file (for false positives) and abnormal behavior in testing file (for false negative), we include the word `attack` in the file names of all abnormal behavior files. You should do that too if you decide to name your files your own way.

We have implemented a version using `OpenTuner`, an open source framework that allows us to automatically tune various parameters introduced in our [graph analysis framework](https://github.com/crimson-unicorn/graphchi-cpp/wiki). The [code](https://github.com/crimson-unicorn/modeling/blob/master/model_ot.py) is currently outdated, however.  