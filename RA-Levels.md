# Initial Plan

We forked the [neural network from AMongomerie](https://github.com/AMontgomerie/CEFR-English-Level-Predictor), modified it to accept API calls, containerized, and use that plus ARI value to get our original GSE 10-90 levels. This ended up not being as accurate as we wanted.

# Plan to retool

I wanted to use the NN to get the base value, calculate the mean and SD (for some text-complexity measurement TBD) of the known articles in AMontgomerie's training set, and use the z-score of the result to modify the RA Level up or down form the N's result. We did some tests and some correlations.

# Final Implementation

We found that the text-readability npm's textStandard function produced a value which almost perfectly correlated with the mean of the NN evaluation, so we just decided to remove the NN from the process, change our levels to the 0-18 from the textStandard function. (Why overengineer?)

![image](https://github.com/bodangren/reading-advantage/assets/17874742/9ac630db-2f80-4edb-9225-193b25f80031)
![image](https://github.com/bodangren/reading-advantage/assets/17874742/35eb10bc-f705-46de-9316-bb0da73364b6)

