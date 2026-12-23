# Philstats

This is the lecture notes for [Sean Walsh](https://swalsh108.org)'s [Philos 133C in Winter 2027](https://bruinlearn.ucla.edu/courses/245781). Questions? Email walsh at ucla.edu

See chapters to the left. Each chapter roughly corresponds to a day of class.

## Aims and goals

This is an overview of the philosophy of statistics. The first half of course is focused on philosophical aspects of estimation and hypothesis testing in the founding figures of Neyman-Pearson, Fisher, de Finetti and their modern proponents in philosophy and statistics like Mayo and Royall and Howson-Urbach. The second half of the course is topics, including: how statistical learning complicates the previous picture, different accounts of causality (both potential outcomes and causal modeling), and philosophical applications of divergences. We are going to use the historical development to orientate the discussion.

## Prerequistes

This course does not presuppose any prior familiarity with statistics. In terms of prior knowledge, this is structured so that its topic is to statistics roughly what medical ethics is to medicine. Everyone should be able to get a lot out of it, due in part to the ubiquity of statistics in our everyday lives. We will use the historical development to orientate the discussion.  

## Acknowledgements

Thanks to the wonderful students in Phlios 133C in Spring 2024 for their feedback on this material. This material owes a lot to that of my former colleague [Kent Johnson's course](https://sites.socsci.uci.edu/~johnsonk/CLASSES/ScientificInference/ScientificInference.html). I also learned a lot from [Cosmo Grant's](https://uk.linkedin.com/in/cosmo-grant) philosophy of statistics courses which he ran while he was a post-doc a couple of years ago, and from the University of Minnesota's Summer teaching workshop on [Integrating statistics into philosophy instruction](https://cla.umn.edu/mcps/news-events/events/summer-teaching-workshop-integrating-statistics-philosophy-instruction).

## Examples and python

Philosophy works best when there are good examples at play to motivate a position or to assess a position. And it is all the better when it is easy for everyone, with just a little bit of time and creativity, to come up with the examples. In statistics, the recent popularity of python has made coming up with worked out examples easier than ever. Hence, there are many bits of python code scattered throughout the text, mostly to illustrate key ideas with nice graphics, but also to provide an easy way to work out specific examples. 

To manipulate the python code one can just copy and paste the code into your favorite Python interpreter and run it. Most modern LLMs also run basic python code. Other traditional easy ways to run python are the following:

- [Programiz](https://www.programiz.com/python-programming/online-compiler/) (no set-up required; but don't use this if you want/need to easily save)
- VS Code, which has both an [online version](https://vscode.dev/) and a [desktop app](https://code.visualstudio.com/) (requires about an hour to set up for use on desktop machines)

## Rough Outline

Each class day corresponds to a chapter. See Chapters to the left. The chapters will appear as we progress through the term. 

Week 1 Monday. Probability introduction/review.
- Eagle, A (2011). Probability Primer. In Philosophy of Probability: Contemporary Readings (pp. 1–24). Routledge. {cite}`Eagle2011-eb`

Week 1 Wednesday. Probability distributions and the task of statistics.
- Stigler, S. M. (2016). Chapter 1: Aggregation, From Tables and Means to Least Squares. In The Seven Pillars of Statistical Wisdom (pp. 13–43). Harvard University Press. {cite}`Stigler2016-lx`


Week 2 Monday. Classical statistics, estimation.
- * Neyman, J. (1957). “Inductive behavior” as a basic concept of philosophy of science. Revue de l’Institut international de statistique, 25(1/3), 7. {cite}`Neyman1957-qw`
- Selections TBD from Chapter 3 of: Peterson, M. (2017). An Introduction to Decision Theory. Cambridge University Press. Second Edition. {cite}`Peterson2017-bk`


Week 2 Wednesday. Classical statistics, hypothesis testing.
- Mayo, D. G. (1996). Selections from Chapter 6: Severe Tests and Methodological Underdetermination. In Error and the Growth of Experimental Knowledge (pp. 174–213). University of Chicago Press. {cite}`Mayo1996-xb`
- Otsuka, J. (2022). Selections TBD from Chapter 3: Classical Statistics. In Thinking about statistics: The philosophical foundations (pp. 74–108). Routledge. {cite}`Otsuka2022-lp`.


Week 3 Monday. Bayesian statistics.
Howson, C., & Urbach, P. (Eds.). (2006). Selections from Chapter 8 Bayesian Induction: Statistical Theories. In Scientific Reasoning: The Bayesian Approach (pp. 237–264). Open Court Publishing. {cite}`Howson2006-ni`


Week 3 Wednesday. Bayesian statistics and De Finetti.
* de Finetti, B. (1992). Selections TBD from Foresight: Its logical laws, its subjective sources. In S. Kotz & N. L. Johnson (Eds.), Breakthroughs in Statistics Vol I: Foundations and Basic Theory (pp. 134–174). Springer. {cite}`Kotz1992-nw`. Originally published as: De Finetti, B. (1937). La prévision: ses lois logiques, ses sources subjectives. In Annales de l’institut Henri Poincaré (Vol. 7, pp. 1–68). {cite}`De_Finetti1937-yn`


Week 4 Monday. Likelihood
Royall, R. (Ed.). (2017). Selections from Chapter 1: A First Principle. In Statistical Evidence: A Likelihood Paradigm. Routledge. {cite}`Royall2017-gc`

Week 4 Wednesday. Other aspects of likelihood: Fisher and Sober
- * Fisher, R. A. (1932). Inverse probability and the use of Likelihood. Mathematical Proceedings of the Cambridge Philosophical Society, 28(3), 257–261. {cite}`Fisher1932-tr`
- Forster, M., & Sober, E. (2010). Why Likelihood? In M. L. Taper & S. R. Lele (Eds.), The Nature of Scientific Evidence: Statistical, Philosophical, and Empirical Considerations (pp. 153–190). {cite}`Forster2010-on`


Week 5 Monday (online). Review.
- Sprenger, J. (2016). Bayesianism vs. Frequentism in Statistical Inference. In The Oxford Handbook of Probability and Philosophy (pp. 382–405). {cite}`Sprenger2016-xc`.
- Fletcher, S. C., & Mayo-Wilson, C. (2023). Evidence in classical statistics. In The Routledge Handbook of the Philosophy of Evidence (1st Edition., pp. 515–527). London: Routledge. {cite}`Fletcher2023-yn`


Week 5 Wednesday (exam, in-class)

Week 6. Statistical Learning.
Readings TBD, but will include selections from:
- *Vapnik, V. N. (1998). Statistical Learning Theory. Wiley. {cite}`Vapnik1998-bz`
- Harman, G., & Kulkarni, S. (2012). Reliable Reasoning: Induction and Statistical Learning Theory. MIT Press. {cite}`Harman2012-so`


Week 7. Causation: potential outcomes
Readings TBD, but will include selections from: 
- Angrist, J. D., & Pischke, J.-S. (2008). Mostly harmless econometrics: An empiricist’s companion. Princeton, NJ: Princeton University Press. {cite}`Angrist2008-xx`
- Paul, L. A., & Hall, E. J. (2013). Causation: A User’s Guide. Oxford University Press. {cite}`Paul2013-ea`


Week 8. Causation: causal models
Readings TBD, but will include selections from: 
- Pearl, J., Glymour, M., & Jewell, N. P. (2016). Causal inference in statistics: A primer. {cite}`Pearl2016-db`
- Hitchcock, C. (2009). Causal Modeling. In The Oxford Handbook of Causation (pp. 299–314). {cite}`Hitchcock2009-yj`


Week 9. Divergences.
Readings TBD, but will include selections from:
- Pettigrew, R. (2026). Divergences for Philosophers. {cite}`Pettigrew2026-vx`


Week 10. Review and Exam. Review is on Monday, exam is on Wednesday, in-class. Note that there is no exam during finals week.