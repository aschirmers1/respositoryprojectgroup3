## Challenges and Troubleshooting

- One of our main challenges was running BLAST. We initially tried BLASTn and MegaBLAST in two separate terminals using for loops, but neither completed after several hours. We referred back to the Class 18 notes and resolved the issue by creating a local BLAST database.

- We initially struggled to formulate a research question that was simple but encompassed the entire analysis.

- When rerunning the analysis, we accidentally duplicated some of the locus files, which approximately doubled the magnitude of the log-likelihood and caused confusion when interpreting our results. We resolved it with rm and -nc.

- We occasionally encountered issues with software availability because we forgot to activate the bioinformatics environment or were working in the wrong terminal.

- We initially struggled to interpret the differences in branch support between IQ-TREE and ASTRAL, particularly because the two methods use different measures of statistical support.
