### Simple command to analyze your sequence against the Database
```
rgi main --input_sequence my_genome.fna --output_file my_output
```
`my_genome.fna` - file containing your sequence.  
`my_output` - file where RGI will write the results.

### Command to cut a specific field from the result file
```
cut -f 1 -d $'\t' my_output.txt
```
`-f` - identify the field/column you want to analyze.  
`-d` - use the delimiter specific to the file.  

### check the number of entries in the my_output.txt file
```
cut -f 1 -d $'\t' my_output.txt | wc -l
```
` | ` - used to pipe commands.  
`wc` - represents word count.  
`-l` - used to count the number of lines.  