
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
into small chunks. The input is split into the latter half using a pointer to the middle 
of the input string and the first half by copying n bytes with _strncpy_.
``` c
char *var1=malloc(sizeof(char)*2500); // define our output buffers
char *var2=malloc(sizeof(char)*2500);
size_t midpoint = sizes/2;            // find the midpoint of the string
var2=*source+midpoint+1;              // set the var2 to be the 2nd half of the string 
strncpy(var1, *source, midpoint);     // copy the first half into var1
mutate(var1, coverage, strlen(var1)); // pass to mutate
mutate(var2, coverage, strlen(var2));
```
Each small simulated read is passed to the _mutate_ function. 

###_mutate_
Surprisingly, it is actually the _mutate_ function that multiplies the number of reads up 
to the simulated coverage and writes them to the output file.
``` c
void mutate(char *source, size_t coverage, size_t length)
```
The amplification of reads is achieved by utilising a _for_ loop. The header is printed 
for each simulated read using a random number generator and the function now moves along 
the sequence of bases, either doing nothing or mutating in some way:
``` c
for (int i=0; i<coverage; i++) // amplify up to the coverage
    {
        strcpy(mutatedstring, source); // reset the mutated string
        fprintf(fout, ">%d-%d-%d-mutate.fasta\n", rand(), rand(), i); // print header
        for (int pos=0; pos<mutatedstringlen; pos++)  // iterate along each base
        { 
	      ...

```
The mutation mode is picked depending on where a variable falls beetween 1 and 0. If that 
number is below a certain threshold, no change will be made to that base. This is 
achieved by _#define SKIP 0.8_ at the top of the header. If the variable falls between 
0.8 and 0.98, a point mutation will occur at that base, with the base being replaced with 
an equal probability by any of A, C, G or T. If the variable is above 0.98, a k-mer will 
be removed from the sequence:
``` c
drawmutationmode=rand()/(double)RAND_MAX;  // random between 0 and 1
if (drawmutationmode > SKIP && drawmutationmode <= INDELRATE) // between 0.8 and 0.95
{
	mutatedstring[pos]=generateindel(); // replace the base with another one
					    // nb misnamed function
}
if (drawmutationmode > INDELRATE)
{
	int kmerdeletedlen=generatekmerdel(&mutatedstring, pos, strlen(mutatedstring));
	// pass the mutatedstring to a function to remove a number of bases following 
that position
}
// do nothing if none of these conditions are satisfied and 'skip over' this base

```

###_generatekmerdel_
Returns the number of bases that were deleted after the position specified:
``` c
int generatekmerdel(char **input, int mutation_pos, size_t length)
```
A random number between 4 and 6 is generated and this number of bases are removed from 
the string:
``` c
    int kmersize=(rand()%3)+4;          //kmer length between 4-6
    char *beforedel=malloc(sizeof(char)*length);
    char *afterdel=malloc(sizeof(char)*length);
    beforedel=*input;                   // first half
    afterdel=*input+mutation_pos;      // second half
    *afterdel='\0';                   // terminate first string using NULL character
    afterdel+=kmersize;               // move the pointer forward 'deleting' the bases
    strcpy(*input, beforedel);       // overwrite the string with first half
    strcat(*input, afterdel);        // copy in the second half afterwards
```
