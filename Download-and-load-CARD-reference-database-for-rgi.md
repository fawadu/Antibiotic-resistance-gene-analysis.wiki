### Download the latest AMR reference data from CARD
```
wget https://card.mcmaster.ca/latest/data
```

### Unzip the downloaded file
```
tar -xvf data
```

### Load the CARD reference data
```
rgi load --card_json /path/to/card.json --local
```

### check the Database Version
```
rgi database --version
```