#CoverMax

##Usage
Currently CoverMax only takes two arguments followed by the input file:
``` shell
-c <coverage>
-n <reads>
usage: CoverMax [Options] input.fasta
```

##Insider Info
Covermax is written to take fasta files, modify the first n number of reads (specified by the -n option) and simulate a coverage specified by the command line arguments. It grabs the data 
blocks by reading the file line by line and trying to match the '>' character of the next header. It does this by using the _get\_fasta\_chunk_ function. The _amplify_ function is then 
called on this data:
``` c
FILE *filepoint=fopen(argv[5], "r");
...
for (int i=0; i<tomutate; i++)
            {
                get_fasta_chunk(filepoint, &header, &read, 100, 3000);
		amplify(&read, strlen(read), coverage);
	    }
```
The amplify function has different behaviour dependent on the 
