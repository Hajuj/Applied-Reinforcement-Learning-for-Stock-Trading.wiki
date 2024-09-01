 [A Comparison of Global Sensitivity Analysis Methods for Explainable AI With an Application in Genomic Prediction](https://ieeexplore.ieee.org/document/9903639?denied=)

### Goal of the paper
The paper aims to conduct a survey into global sensitivity methods in an Explainable AI  context and present both a qualitative and a quantitative analysis of these methods under different conditions

#### Sensitivity Analysis Methods:
**1. Global**
- focus on the variation of all inputs, leading to an overall analysis of the importance of each feature
- can account for interactions between variables
- do not depend on the choice of a nominal point
- are used to explain a model in its entirety

**2. Local** (e.g. model agnostic LIME, Shapley values and model-dependent Saliency Maps, adversarial examples)
- study the local variations around some local points
- are used to explain a particular prediction
  
#### Sensitivity Analysis Methods:
- derivative-based methods
- variance-based methods
- density-based methods


### Data
The paper uses the transformed, multi-modal Rastrigin function from the Black-Box Optimization Benchmarking (BBOB) test suite within the COCO framework as the function to analyze

![function](https://github.com/user-attachments/assets/d2e179cd-0135-4db1-8531-ec67a0105e72)


### VARIANCE-BASED METHODS
**Idea:** variance is sufficient to describe the output uncertainty

A. SOBOL
