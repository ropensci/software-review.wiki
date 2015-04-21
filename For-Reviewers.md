General Review criteria:

-   Does the code comply with general principles in the [Mozilla reviewing guide](https://mozillascience.github.io/codeReview/review.html)?
-   Does the code comply with the [ROpenSci packaging guide](https://github.com/ropensci/packaging_guide)?
    - Could the code be DRYed out? Is there a lot of code duplication?
    - Are there user interface improvements that could be made?
    - Are there performance improvements that could be made?
    - Is documentation (installation instructions/vignettes/examples/demos) adequate?
    - Does the package seem like a good fit for rOpenSci?

Review procedures:

-  Check that tests pass locally
-  Run the vingettes and README examples line-by-line
-  Examine source of functions as you run these
-  Examine source of of any other functions
-  Attempt to implement your own use-case if you have one

Submit the review:

-  As a PR with line-level comments or changes
-  As a series of issues
-  All with [INITIALS review DATE] in title