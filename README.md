# CLICSS: Scalable and Interpretable Malware Detection Using Inductive Logic Programming

Martim Cruz Silva Jales  
M.Sc. in Computer Science and Engineering, Instituto Superior Técnico, Universidade de Lisboa, 2026

Supervisors: Prof. José Fragoso Santos and Prof. Inês Lynce

Final Grade: 19/20

[Read the thesis (PDF)](thesis.pdf)

## Abstract
Malware detection increasingly relies on machine learning models trained on large and highly dimensional
datasets derived from static and dynamic analysis. Although these models can achieve strong predictive
performance, their complexity often limits the transparency of classification decisions. Inductive Logic
Programming, ILP, offers a symbolic alternative by learning explicit logical rules that can be directly
inspected.

This thesis investigates whether ILP can support effective and interpretable malware detection while
remaining applicable to large feature spaces. To address the computational limitations of applying ILP
directly, we introduce CLICSS, a classification pipeline that combines clustering and feature selection
with ILP. Clustering partitions the data into smaller regions, feature selection reduces the number of
attributes considered within each region, and Popper learns logical rules for classification.

CLICSS is evaluated on NSL KDD, DREBIN 215, and the full DREBIN feature space. The evaluation
considers predictive performance, scalability, computational cost, and the contribution of the individual
pipeline components. Results show that CLICSS achieves predictive performance comparable to a De-
cision Tree baseline while substantially reducing the dimensionality presented to the ILP learner. They
also show that clustering and feature selection are important for scaling ILP to larger feature spaces,
although rule learning remains the main computational limitation.

Overall, the results indicate that ILP is a viable approach to interpretable malware detection when
combined with appropriate dimensionality reduction mechanisms.
