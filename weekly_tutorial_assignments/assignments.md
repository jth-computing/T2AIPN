
# Assignment Description
These assignments follow the Electricity Price Forecasting Tutorial. In the tutorial, students see each lecture concept applied to price forecasting. In the assignments they reuse the same template for a classifier of document images and then extend it with an agent that calls both services as tools. Each student works in a group and builds one repository, so every assignment starts from the previous one.

## A0: VM, template and baseline
**Goal**. 
A VM you can rebuild from a script and a repository with a tested classification baseline.
**Tasks**
1.  Secure and configure your VM with the setup script from section 1 (SSH key login, Docker). Commit the script.
2.  Create your repository from the tutorial template, create the environment and run its tests and the price baselines.
3.  Add the docclass package with the same layout. Use the provided starter: a loader for the image corpus, preprocessing (resize and normalise), a baseline that is cheap on a CPU (for example a small pretrained image network used as a fixed feature extractor, with logistic regression on top), a stratified split, and metrics (accuracy, macro-F1 and per-class F1). Replace only the problem-specific modules.
4.  Add at least one test for the classifier code.
5.  Write docs/gap-list.md: at least five things that would stop the system from working if you ran it again in six months, with the cause of each (data, code, configuration, environment or infrastructure).

**Acceptance**
[ ] A clean clone of your repository passes pytest and reproduces the baseline scores.
[ ] docker run --rm hello-world works without sudo.
[ ] The baseline macro-F1 and per-class F1 are in the README.
[ ] The gap list names at least five concrete risks, each with a cause.

## A1: Failure analysis and problem definition
**Goal**. 
Say precisely what the classifier has to do, what failure costs, and how you will know.
**Tasks**
1.  Analyse one public incident of a failed AI or ML system, or the case from the lecture, in one page. Separate the model failure from the system failure, trace the cause, and name the check that would have caught it.
2.  Write docs/problem-definition.md for the classifier, following the structure of the problem section of the tutorial: who uses the output and for which decision, what each kind of error costs, and the quality requirements with numbers (for example macro-F1, a minimum recall for the most important class, p95 latency per image on a CPU and throughput), and the image conditions it must handle (resolution, scan or photo quality, rotation).
3.  Define the evaluation protocol: how you split the corpus, why that split matches how the model will be used, and what could leak between train and test, for example the same document scanned or photographed twice.
4.  List at least five risks, each with likelihood, impact and the first check you would add.
5.  Sketch the agent in half a page: example user questions, which tools it calls, what a correct answer looks like, and three ways it could fail.
**Acceptance**
[ ] Every quality requirement has a number and a way to measure it.
[ ] The evaluation protocol states what is held out and why.
[ ] The incident analysis separates cause from symptom.
[ ] The agent sketch names both services as tools and lists failure modes.

