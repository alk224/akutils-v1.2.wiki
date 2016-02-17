### fasta_length_histogram.sh - histogram file of fasta sequence lengths  

**Usage:**  

    fasta_length_histogram.sh <fasta_file>

        Input fasta must have valid extension (.fasta, .fa, .fas, .fna).

Builds a text-based histogram of read lengths in a fasta file.  Output
will be named like the input except preceded by "histogram" and with
".txt" extension.

**Example:**  

    fasta_length_histogram.sh seqs.fna

Output: histogram.seqs.txt