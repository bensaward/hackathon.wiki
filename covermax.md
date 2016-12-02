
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
The amplify function has different behaviour dependent on the size of the input read. It will recursively call itself to break the number of bases within a mutated strand down to ~2kbp.
The mutate function will iterate through each base in the sequence and either cause a 
point mutation or it will delete a k-mer, then print the string to the output 
covermax.fasta file.

##Technical Details on functions
###_get\_fasta\_chunk_
The function takes several arguments and is defined as such:
``` c
int get_fasta_chunk(FILE *fp, char **header_var, char **data, size_t header_size, size_t 
data_size)
```
The function returns an integer to demonstate whether all of the fasta data was copied 
into the _data_ variable. The function does not check whether or not all of the header 
data was copied as this is less important for our primary aim. Take note of the 
variables for _header\_var_ and _data_ being passed to the function by pointer (ie. 
dereference the variables with &). The header is first collected with _fgets_:
``` c
char *buffer=malloc(sizeof(char)*256);
fgets(buffer, 255, fp); 
```
The string within the buffer is checked to see if it contains the '>' character, the 
newline is chopped off and the buffer is copied into the header_var variable using the 
buffer 
safe _strncpy_ to avoid SIGSEV:
``` c
if (strchr(buffer, '>') != NULL )	 // check for '>'
    {
        strtok(buffer, "\n");            // cut trailing newline
        strncpy(*header_var, buffer, header_size);    // copy across to header_var 
    }
```
More data is read into the buffer and copied over into the _data_ variable and this keeps 
going until a '>' is detected (ie. the next header enters the buffer). The number of 
bytes written to the _data_ variable is count and checked to avoid SIGSEV. Each time a 
new line is read in, the trailing newline is cut out with _strtok_. The function 
returns 0 on success and -1 on avoiding a buffer overflow.
``` c
 while (strchr(buffer, '>')== NULL)
    {
       ..
        byteswritten+=strlen(buffer); 	// keep count of bytes written to data
        strtok(buffer, "\n"); 	        // cut trailing newline
        if (byteswritten < data_size)   // check there is space in _data_ left
        {
           strncat(*data, buffer, data_size); // write to data variable
        }
        else  				// if there isnt any more space...
        {
            return -1; // abort and return -1 to avoid SIGSEV/buffer overflow
        }
        fgets(buffer, 255, fp); // if all is well, get more data
    }
```
If the buffer contains '>' the position in the file the data is being read from is 
rewound to the start of the line containing '>' so the same function can be called many 
times over with expected behaviour.
``` c
lastpipeposition=strlen(buffer);  // Keep count of how many bytes have been read
...
while (strchr(buffer, '>')== NULL)
{
	...
	lastpipeposition+=strlen(buffer);  // keep count inside the loop
}
fseek(fp, lastpipeposition, SEEK_SET); 
// rewind to the start of the line (ie the number of bytes since the start of the file)
```
###_amplify_
The _amplify_ function is defined as such:
```c
int amplify (char **source, size_t sizes, size_t coverage);
```
The function returns an integer depending on how many times it called the _mutate_ 
function. It returns 4 if _mutate_ is called more than 4 times. The use of passing by 
pointer to this function is perhaps unneccessary but might be faster than passing by 
value. The behaviour of the 
function is dependant on the length of the input. In all cases the length of the 
simulated read will be less than 2.5kbp. For an input larger than 3kbp the following 
method is used to generate reads:
```
|------------------------------------ input read ------------------------------|

|------------------------------------------||----------------------------------|  
		Simulated Read				Simulated Read
			
			 |-----------------------------------|
				     Simulated Read
```
If the input is larger than 5kp, the input is split in the same way as the diagram above 
and each of these is fed back into the _amplify_ function to recursively split the input 
into small chunks. Each small simulated read is passed to the _mutate_ function.

###_mutate_

