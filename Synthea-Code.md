**Using basic setup:**

```
cd /Users/vaniatjanggra/downloads
java -jar synthea-with-dependencies.jar -p 2000 -m *cancer -k keep.json --exporter.fhir.export=false --exporter.csv.export=true
```

This code will generate 2000 cancer patient data and outputs to csv files.
Don't forget to change the directory to the place you downloaded synthea to.