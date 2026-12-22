# Lab 2 - Face System
Name:Taghrood
Student ID: 2316741

## Quiz answers
Q1: _  Q2: _  Q3: _  Q4: B
Q5: A  Q6: D  Q7: B  Q8: C
Q9: D  Q10: C Q11: B Q12: D
Q13: C Q14: C Q15: B Q16: D

## My results
Genuine average score: 0.77
Impostor average score: -0.03
EER: 4.7% at threshold 0.48
Rank-1 accuracy: 90.0%
My threshold for a phone: 0.40 (FMR 8.41%  FNMR 2.0%)
My threshold for a bank vault: 0.70 (FMR 0.28%  FNMR 24.0%)

## Reflection (2 sentences each)
1. What was the most difficult step and how did you solve it?
Tuning the threshold and interpreting the 1:N vs 1:1 error trade-offs required careful comparison of the histogram and error curves. Checking the Step 31 table alongside the stranger test clarified why multi-template matching increases false accepts.

2. Why is identification (1:N) harder than verification (1:1)?
In 1:1 verification, a probe is compared against only one claimed template, so impostors rarely pass by accident. In 1:N identification, it is tested against every enrolled template at once, giving many more chances for a lucky high score and raising false accepts.

3. Where could a face system like this be used, and what could go wrong (privacy, bias, wrong matches)?
It could be used for low-risk access control or attendance prototypes, though Eigenfaces are sensitive to lighting, pose, and occlusions and can produce wrong matches. Storing templates without consent or fairness testing also creates privacy risks and uneven error rates across demographic groups.
