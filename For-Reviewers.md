# General Review criteria

-   Does the code comply with general principles in the [Mozilla reviewing guide](https://mozillascience.github.io/codeReview/review.html)?
-   Does the code comply with the [ROpenSci packaging guide](https://github.com/ropensci/packaging_guide)?
    - Could the code be DRYed out? Is there a lot of code duplication?
    - Are there user interface improvements that could be made?
    - Are there performance improvements that could be made?
    - Is documentation (installation instructions/vignettes/examples/demos) clear and sufficient?

Review procedures:

-  Check that tests pass for you locally.
-  Run the vingettes and README examples.
-  Examine source of package functions (both exported and unexported)

Submitting the review

- Please strive to complete your review in a timely manner. Comments are welcome in the same issue as a package onboarding request. If your review comes as a series of issues, please submit those directly to the authors' repository and make a note in the review issue.