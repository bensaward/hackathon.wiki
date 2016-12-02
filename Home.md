#Welcome to the hackathon wiki!
:octocat::octocat:
This page attempts to explain how the tools we have used in this hackathon work.

##[Canu Assembler](http://canu.readthedocs.io/en/stable/index.html)
The Canu Assembler was the main workhorse of this project. It is an offshoot of the depreciated Celera Assembler we planned to use which is optimised for dealing with high noise single 
molecule sequencing such as Oxford Nanopore Technology's MinIon device.

##[NanoPolish](https://github.com/jts/nanopolish)
NanoPolish was the tool we originally planned to clone and modify. However, the machine learning algorithm implemented was much more complicated than we had initially imagined and reverse 
engineering the C++11 code was especially difficult. 

##The Plan
We opted to instead chain together the Canu Assembler and NanoPolish to see what the result of modifying their order of execution on was on whole genome de-novo assembly. We planned to test 
this initially on some _S. Pombe_ data we had obtained thanks to the Nieduszynski lab, Dunn School of Pathology, Oxford. Our initial experimentation was cut short on account of the coverage 
being too low to assemble a consensus sequence. This lead to us writing a tool called CoverMax to simulate more reads to try and increase the converage in order to create a consensus 
sequence.

##[CoverMax](https://github.com/bensaward/hackathon/wiki/covermax)
CoverMax attempts to amplify the reads present in a fasta file up to a certain coverage in order to aid with generating a consensus sequence. For more information see its [wiki 
page](https://github.com/bensaward/hackathon/wiki/covermax).
