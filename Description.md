This is a program designed to facilitate the creation of primers for CRISPR interference in _Mycobacteria_.  It uses the primer design guidelines set forth in [Rock et al. _Nat Micr_ 2017](https://www.nature.com/articles/nmicrobiol2016274) to build forward and reverse primers that anneal each other and have overhangs suited for cloning into BsmBI-linearized pJR962. In brief, the algorithm works as follows:

1. Search the user-input coding sequence (single gene of interest + upstream promoter) for each of the strong PAM sites outlined in the paper
2. For each strong PAM site found, if it is far enough from the 3' end of the gene to actually design primers against, it will design the primers
3. If no strong PAM sites are found, it gives the user the option to look for weaker PAM sites and design primers for those
4. If no weak PAM sites are found, it reports that the input sequence cannot be knocked down using this exact technique

In addition to designing primers for CRISPR interference, the program can design primers for CRISPR.  In practice, for the user, this is as simple as selecting a check button in the UI.  For the program, this adds additional steps - most notably:

5. Reverse complement the input coding sequence to create a template sequence
6. Searches for strong/weak PAM sites are done on both strands, since with CRISPR, the goal is not to block transcription but rather to make a double-stranded cut in the DNA

As this program is merely a tool designed to speed up the process of designing CRISPR(i) sgRNA primers (primarily by finding PAM sites for you), you should always check the primers returned to verify that they make sense and are likely to achieve your desired knockdown/knockout.