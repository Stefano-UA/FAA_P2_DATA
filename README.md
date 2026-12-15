To add the repo as a submodule run this command on the : 

`git submodule add https://github.com/Stefano-UA/FAA_P2_DATA.git data/`


Change the **data/** folder for any other location you may want to store the datasets

Try to follow the standard convention for the names of the folders (**data_Name**) where Name stands for your own name to make it easy to identify as well as the datasets to be named as **original**, *base* (optional, it's the normalized version), **pca** and **autoencoder**. 

Example of structure:

```bash
 data_Jose
 |-original.csv
 |-pca.csv
 |-base.csv
 |-README.md
 |-autoencoder.csv
```

Now run the following commands to go to the folder you have chosen (lets suppose it is *data/*) to copy your dataset:
```bash
cd data
cp -r ../data_Name/ .
git add .
git commit -m "add: Name's dataset"
git push origin main
```
