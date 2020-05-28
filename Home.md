# Installation

1. Clone this repository
2. Use the scripts as outlined below; if any files are missing, a prompt for your WWU Gitlab credentials will appear and they will be automatically downloaded.


# Using MultiMutant
## multiMutant.sh
Use multiMutant.sh to perform multiple mutations over a range of residues. Invoked from within the `/regular/` folder.

Argument format:
`./multiMutant.sh pdbID chainID startresidue:endresidue` + flags.

### Flags:

`-em` (perform energy minimization)

`-hphilic` (mutate to only hydrophilic amino acids)

`-hphobic` (mutate to only hydrophobic amino acids)

### Example
`./multiMutant.sh 1PEF A 7:10 -em`

## sequentialPipelineInvocation.sh
This script runs the Kinari curation and rigidity analysis pipeline on the output created by multiMutant.sh. It is invoked from within the output directory created by a run of multiMutant.sh; use the -v flag to see pipeline output in the console.

Note that when this is first run, a full build of the Kinari Pipeline will occur, which will take some time. Subsequent invocations will use the existing pipeline and take less time.