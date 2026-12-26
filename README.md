# Mathematics of deep learning field guide

**[Open the AMATH deep learning course tutorial](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/)** · [Cheat sheet (PDF)](cheatsheet.pdf) · [Lecture notes and papers](#lecture-notes-and-papers) · [All 39 units](#units-and-the-course-outline) · [Download the guide](https://github.com/michellejdong/math-of-deep-learning-field-guide/archive/refs/heads/main.zip)

How well can a neural network approximate a function? Can gradient descent find the weights? If the network fits the training data, what can we say about its error on new data?

[The three errors](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn@three) in Unit 1 give a way to keep these questions separate. They come up again in [approximation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn), [optimization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn) and [generalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn).

[![Course map with the 14 core units grouped under foundations, approximation, optimization and generalization](docs/screenshots/course-map.jpg)](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#map)

*Open the course map above, or jump to the [gradient descent demo](#try-one-unit) and the [classifier timeline](#generations) below.*

This is an independent study guide for AMATH 446/646, *Introduction to the Mathematics of Deep Learning*, at the University of Waterloo. In Winter 2025 and Winter 2026, Waterloo offered the topic as [AMATH 495/900](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course).

Units 1 to 14 follow the department's [published outline](https://uwaterloo.ca/applied-mathematics/current-undergraduates/undergraduate-course-list). The five [Preliminaries](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn) cover the probability and machine learning the outline takes for granted. The last twenty units go beyond it, from [networks as dynamical systems](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn) to [neural operators](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn). The notes, figures and problems are the guide's own.

## Try one unit

For example, how big a step can gradient descent take before it starts to diverge?

1. **[Learn](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@step)**. In Unit 7, compare the step size $1/L$ with the stability threshold $2/L$ on a quadratic.
2. **[Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-play)**. Leave the condition number at 10. Move the slider for $\eta L$ from 1 to 2, then just past 2. Watch the path in the valley and the graph of the loss. What happens to the steepest component at exactly 2?
3. **[Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-prove)**. Try the $O(1/k)$ rate for a smooth convex function. Write the inequality for one step and see which terms cancel when you sum. Then compare your proof with the worked solution.
4. **[Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-quiz)**. Check the step size on a one-dimensional quadratic. Each answer comes with an explanation.
5. **[Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-sources)**. Read [Garrigos and Gower](https://arxiv.org/abs/2301.11235) for the convergence proofs. For linear convergence without strong convexity, go back to the [Polyak-Łojasiewicz inequality](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@pl).

[![Gradient descent zigzags toward the minimum of a quadratic. At a condition number of 10 and a step size of 1.8/L, the loss falls by a factor of one million in 33 steps.](docs/screenshots/gradient-descent.jpg)](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-play)

*[Try the same example](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-play) with $\kappa = 10$ and $\eta L = 1.8$. Why does the path zigzag even though the loss decreases at every step?*

## Cheat sheet and reference pages

[Open the eight-page PDF](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/cheatsheet.pdf) or [view it on GitHub](cheatsheet.pdf). The first two pages fit on the two sides of one sheet. In the [interactive cheat sheet](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet), the section numbers under each block take you back to the notes.

| PDF page | What to look up |
|---|---|
| [1](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/cheatsheet.pdf#page=1) | Risk, backpropagation, density, rates, depth and the gradient descent bounds |
| [2](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/cheatsheet.pdf#page=2) | Acceleration, SGD, saddle points, generalization bounds, proof techniques and common mistakes |
| [3](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/cheatsheet.pdf#page=3) | Probability, likelihood, bias and variance, classical methods and unsupervised learning |
| [4](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/cheatsheet.pdf#page=4) | Symmetries, dynamics, reinforcement learning and verification |
| [5](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/cheatsheet.pdf#page=5) | Wide networks, implicit bias, initialization, normalization and diffusion |
| [6](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/cheatsheet.pdf#page=6) | Mean-field networks, random matrices, adaptive optimizers and scaling laws |
| [7](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/cheatsheet.pdf#page=7) | Definability, circuits, regularity and approximation complexity |
| [8](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/cheatsheet.pdf#page=8) | Convolutions, recurrent networks, state space models, transformers, graph networks and neural operators |

Use the [glossary](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#glossary) to look up a symbol, the [formula sheet](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#sheet) to check hypotheses and the [tables](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables) to compare bounds. The [concept web](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#web) shows how the results depend on one another.

## Lecture notes and papers

These are suggested readings to go with the guide. The [course page](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course) gives the university's description. Each unit has its own **Sources** page, and the [library](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#library) lets you filter by unit or kind of source.

| Notes | Where to start |
|---|---|
| Tengyu Ma, [Lecture Notes for Machine Learning Theory](https://github.com/tengyuma/cs229m_notes/blob/main/master.pdf) (Stanford CS229M, [PDF](https://raw.githubusercontent.com/tengyuma/cs229m_notes/main/master.pdf)) | Start with Chapter 1 for empirical risk minimization. For [Units 11 and 12](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn), read Sections 4.1 and 4.2 on uniform convergence, then 4.4 and 4.5 on Rademacher complexity. Chapters 5 and 6 work out bounds for specific models. |
| Chinmay Hegde, [Foundations of Deep Learning](https://chinmayhegde.github.io/fodl/) (NYU) | Compare [memorization](https://chinmayhegde.github.io/fodl/representation01/) with [universal approximation](https://chinmayhegde.github.io/fodl/representation02/) before [Unit 5 on depth](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn). The [optimization primer](https://chinmayhegde.github.io/fodl/optimization01/) leads into Unit 7. |
| Bruno Loureiro, [Topics on the mathematics of deep learning](https://brloureiro.github.io/teaching/iasd2026) (course page and chapter schedule) | Chapters 2 and 3 connect dimension with approximation. Chapters 5 and 6 use random matrices to study ridge regression and double descent. Compare with [Unit 24](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn). |
| Mufan Li, [Lecture Notes on Neural Network Scaling Limits](https://mufan-li.github.io/files/Lecture%20Notes/nn_scaling.pdf) (Waterloo STAT 946, draft PDF) | Compare Chapter 2 on the [neural tangent kernel](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn) with Chapter 4 on [feature learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn). What changes during training in each limit? Chapter 3 treats double descent and Chapter 5 treats depth scaling. |

<details>
<summary>Waterloo STAT 946 · All 19 scribed lectures (PDFs)</summary>

These are the student notes for [Mufan Li's Fall 2025 course](https://mufan-li.github.io/teaching/2025-fall-946). Each number opens a separate PDF.

| Topic | Lecture | Related unit |
|---|---|---|
| Motivation and scaling limits | [1](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_1.pdf) · [2](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_2.pdf) | [19. Infinite width](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn) |
| Gaussian processes and the neural tangent kernel | [3](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_3.pdf) · [4](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_4.pdf) · [5](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_5.pdf) · [6](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_6.pdf) | [19. Infinite width](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn) |
| Random matrices, random projections and double descent | [7](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_7.pdf) · [8](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_8.pdf) · [9](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_9.pdf) · [10](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_10.pdf) | [24. Random matrices](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn) |
| Feature learning and mean-field limits | [11](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_11.pdf) · [12](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_12.pdf) · [13](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_13.pdf) | [23. Mean-field networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn) |
| Depth scaling and covariance dynamics | [14](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_14.pdf) · [15](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_15.pdf) · [16](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_16.pdf) · [17](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_17.pdf) · [18](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_18.pdf) | [16. Networks as dynamical systems](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn) |
| Feature learning in the proportional limit | [19](https://mufan-li.github.io/files/STAT946_F2025_Scribe/STAT_946_Lecture_19.pdf) | [23. Feature learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn) |

</details>

<details>
<summary>NYU Foundations of Deep Learning · Introduction and nine chapters</summary>

- [Introduction](https://chinmayhegde.github.io/fodl/introduction/)
- **Representation** · [Memorization](https://chinmayhegde.github.io/fodl/representation01/) · [Universal approximation](https://chinmayhegde.github.io/fodl/representation02/) · [Depth separation](https://chinmayhegde.github.io/fodl/representation03/)
- **Optimization** · [Gradient descent](https://chinmayhegde.github.io/fodl/optimization01/) · [Wide networks and the neural tangent kernel](https://chinmayhegde.github.io/fodl/optimization02/) · [The PL* condition (outline)](https://chinmayhegde.github.io/fodl/optimization03/)
- **Generalization** · [Implicit bias](https://chinmayhegde.github.io/fodl/generalization01/) · [PAC learning](https://chinmayhegde.github.io/fodl/generalization02/) · [Algorithmic stability](https://chinmayhegde.github.io/fodl/generalization03/)

</details>

<details>
<summary>38 more books, papers and sets of notes, grouped by topic</summary>

**Across the course.** [Petersen and Zech](https://arxiv.org/abs/2407.18384) follow the same three errors as Unit 1. [Telgarsky](https://mjt.cs.illinois.edu/dlt/) gives compact proofs and [Berner, Grohs, Kutyniok and Petersen](https://arxiv.org/abs/2105.04026) give a survey. For more background, see [Bach](https://www.di.ens.fr/~fbach/ltfp_book.pdf), [Arora and coauthors](https://www.cs.princeton.edu/courses/archive/fall19/cos597B/lecnotes/bookdraft.pdf), [Hanin](https://hanin.princeton.edu/nn-notes.pdf) and [Jentzen, Kuckuck and von Wurstemberger](https://arxiv.org/abs/2310.20360). For statistical learning theory, see [Shalev-Shwartz and Ben-David](https://doi.org/10.1017/CBO9781107298019) or [Mohri, Rostamizadeh and Talwalkar](https://cs.nyu.edu/~mohri/mlbook/). [Tony Feng's Berkeley Math 270 notes](https://math.berkeley.edu/~fengt/2025F_270_notes.pdf) give a mathematician's introduction to modern deep learning.

| Units | Question | Suggested reading |
|---|---|---|
| 1 to 2 | How do we differentiate the loss through a network? | [Higham and Higham on backpropagation and SGD](https://arxiv.org/abs/1801.05894) |
| 3 to 4 | What is the difference between density and a rate? | [Pinkus on the multilayer perceptron](https://pinkus.net.technion.ac.il/files/2021/02/acta.pdf) and [DeVore, Hanin and Petrova on network approximation](https://arxiv.org/abs/2012.14501) |
| 5 to 6 | When does depth help? | [Telgarsky](https://arxiv.org/abs/1602.04485) and [Eldan and Shamir](https://arxiv.org/abs/1512.03965) on depth separation, [Yarotsky on ReLU error bounds](https://arxiv.org/abs/1610.01145) and [Poggio and coauthors on dimension](https://arxiv.org/abs/1611.00740) |
| 7 to 9 | Which assumptions give which convergence rate? | [Garrigos and Gower on gradient methods](https://arxiv.org/abs/2301.11235), [Bubeck on convex optimization](https://arxiv.org/abs/1405.4980), [Bottou, Curtis and Nocedal on SGD](https://arxiv.org/abs/1606.04838), [Su, Boyd and Candès on acceleration](https://arxiv.org/abs/1503.01243) and [Karimi, Nutini and Schmidt on the Polyak-Łojasiewicz condition](https://arxiv.org/abs/1608.04636) |
| 10 | Does avoiding a saddle point mean escaping it quickly? | Compare [Lee and coauthors on gradient descent](https://arxiv.org/abs/1602.04915) and [first-order methods](https://arxiv.org/abs/1710.07406) with the escape-time results of [Ge and coauthors](https://arxiv.org/abs/1503.02101) and [Jin and coauthors](https://arxiv.org/abs/1703.00887). |
| 11 to 12 | How can we measure the size of a class of networks? | [Bartlett and Mendelson on Rademacher complexity](https://www.jmlr.org/papers/v3/bartlett02a.html), [Bartlett and coauthors on VC-dimension](https://arxiv.org/abs/1703.02930), [Neyshabur, Tomioka and Srebro on norms](https://arxiv.org/abs/1503.00036), [Bartlett, Foster and Telgarsky on margins](https://arxiv.org/abs/1706.08498) and [Golowich, Rakhlin and Shamir on size-independent bounds](https://arxiv.org/abs/1712.06541) |
| 13 | Can a generalization bound give a useful number for a trained network? | [Alquier's introduction to PAC-Bayes](https://arxiv.org/abs/2110.11216) and [Dziugaite and Roy's numerical bounds](https://arxiv.org/abs/1703.11008) |
| 14 | How can a network interpolate and still generalize? | [Zhang and coauthors on random labels](https://arxiv.org/abs/1611.03530), [Belkin and coauthors on double descent](https://arxiv.org/abs/1812.11118), [Nagarajan and Kolter on the limits of uniform convergence](https://arxiv.org/abs/1902.04742), [Bartlett, Montanari and Rakhlin's statistical viewpoint](https://arxiv.org/abs/2103.09177) and [Belkin on interpolation](https://arxiv.org/abs/2105.14368) |

</details>

## Open it offline

1. [Download the field guide as a ZIP file](https://github.com/michellejdong/math-of-deep-learning-field-guide/archive/refs/heads/main.zip) and unzip it.
2. Open `index.html` in a browser. Keep `assets`, `css`, `data` and `js` next to it.

The notes, equations, figures, problems and quizzes work offline. Videos and links to outside readings need an internet connection. When you open the guide from disk, video cards open on YouTube. To play them inside the guide, run the following command from the unzipped folder.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local guide](http://127.0.0.1:8000/) and press Ctrl+C in the terminal when you're done.

## What is inside

| | |
|---|---|
| Units | 39, in ten parts (the Preliminaries and Parts I to IX), each with five stages: Learn, Play, Prove, Quiz, Sources |
| Notes | 191 sections with 220 numbered definitions, theorems, propositions, lemmas, settings, examples and remarks, and 127 proofs or proof ideas |
| Why it matters | a line under every definition and theorem in the notes, every glossary term and every formula: the question it answers, or what goes wrong without it |
| Labeled equations | braces under the parts of the displayed equations, each with a few words on what that part is or does |
| Figures | 40 figures you operate, with 119 missions that are ticked off when you find the phenomenon |
| Clips | 60 short animated clips: 52 in the units' notes (every unit has at least one) and one per lineage on the Generations page, each with captions you can read along and a transcript that jumps to its moment |
| Key ideas | the key idea of each of the 191 sections, highlighted under its title and listed in the unit's outline, with a "Key ideas only" view to skim a unit |
| Study pet | Relu, a small neuron whose smile is a ReLU: review cards for key ideas and terms on a spaced schedule, a notebook for questions, next steps, progress and the term's dates with your own deadlines |
| Focus room | a timer with breaks, lofi beats and ambient sounds made live in the browser, a focus mode without menus, and reading comfort settings |
| Diagrams in the notes | 145 interactive diagrams and graphs, next to the definitions, theorems and equations they illustrate; each says what it plots, with the formula and current values, and has a live readout of the numbers |
| Reading the plots | every plot has a title, and every figure a "How to read this plot" box: the axes in words, what each curve and color stands for, and what the plot shows |
| Videos | 97 videos at the end of the units' notes, chosen because they show the ideas visually |
| Tables | 38 comparison and connection tables, each in its unit and all on the Tables page, including a live table of generalization bounds for a network you set up |
| Concept web | 282 definitions, results, methods and ideas, and 467 links that say how one leads to another, as a graph you can explore |
| At the frontier | at the end of every unit's notes, two or three short notes on how its ideas are used in current research, and three for each lineage of the Generations page: 105 notes, each naming its paper, 93 papers in all |
| Generations | 8 lineages, from classifiers and optimizers to network architectures and generative models, with 119 methods and 124 arrows: a map of each by generation and branch, what every step kept, changed, gained and cost, and a side-by-side comparison of any two methods |
| Cheat sheet | the outline on two printed pages, and the Preliminaries and Parts V to IX on one more page each, also available as a [PDF](cheatsheet.pdf) |
| Problems | 71 longer problems with worked solutions |
| Quiz | 173 multiple-choice questions that check themselves and explain the answer |
| Library | 403 checked links: 285 books, notes, surveys, papers, courses and one code repository, and 118 videos |
| Reference | a glossary of 263 terms, each with its symbol and defining equation where it has one, clickable wherever the terms appear; and a formula sheet of 147 statements with their conditions |

Reading and working through everything is about 50 hours: 14 for the outline's units, 6 for the Preliminaries, 5 each
for Parts V, VI and VII, 4 for Part VIII, 7 for Part IX, 2 for the Generations page and 1 for the notes at the frontier.

### Units and the course outline

| Part | Unit | Outline item |
|---|---|---|
| Preliminaries | [P1. Probability for learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn) | background the outline takes for granted |
| | [P2. Linear models and maximum likelihood](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn) | |
| | [P3. Bias, variance and model selection](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn) | |
| | [P4. Classical methods](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn) | |
| | [P5. Unsupervised learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-learn) | |
| I. Foundations | [1. The learning problem](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn) | Introduction to learning with neural networks |
| | [2. Neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn) | |
| II. Approximation | [3. Universal approximation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn) | Density |
| | [4. Rates of approximation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn) | Approximation degree, lower and upper bounds |
| | [5. Benefits of depth](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn) | Benefits of depth |
| | [6. The curse of dimensionality](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn) | The curse of dimensionality |
| III. Optimization | [7. Gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn) | Gradient descent, convergence analysis |
| | [8. Acceleration](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn) | Accelerated gradient descent |
| | [9. Stochastic gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn) | Stochastic gradient descent |
| | [10. Saddle points](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn) | Avoidance of saddle points |
| IV. Generalization | [11. Uniform convergence and VC-dimension](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn) | Generalization bounds, VC-dimension |
| | [12. Rademacher complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn) | Rademacher complexity |
| | [13. PAC-Bayes bounds](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn) | PAC-Bayes bounds |
| | [14. Rethinking generalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn) | Rethinking the generalization of deep neural networks |
| V. Beyond the outline | [15. Architectures and their symmetries](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn) | not in the outline |
| | [16. Networks as dynamical systems](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn) | not in the outline |
| | [17. Reinforcement learning and optimal control](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn) | not in the outline |
| | [18. Robustness and verification](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn) | not in the outline |
| VI. Further topics | [19. Infinite width and the neural tangent kernel](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn) | not in the outline |
| | [20. The implicit bias of gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn) | not in the outline |
| | [21. Initialization and normalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-learn) | not in the outline |
| | [22. Generative models and diffusion](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn) | not in the outline |
| VII. Advanced topics | [23. Mean-field networks and feature learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn) | not in the outline |
| | [24. Random matrices, PCA in high dimensions and benign overfitting](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn) | not in the outline |
| | [25. Adaptive optimizers and schedules](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn) | not in the outline |
| | [26. Scaling laws](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-learn) | not in the outline |
| VIII. Algorithmic approximation | [27. Definable networks and o-minimality](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn) | not in the outline |
| | [28. Circuits and algorithms as networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn) | not in the outline |
| | [29. Regularity, adaptivity and complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn) | not in the outline |
| IX. Neural network families | [30. Convolutional networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn) | not in the outline |
| | [31. Recurrent networks and state space models](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn) | not in the outline |
| | [32. Transformers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn) | not in the outline |
| | [33. Graph neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn) | not in the outline |
| | [34. Neural operators](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn) | not in the outline |

### Part V: beyond the outline

The department's outline lists the topics of Parts I to IV. Part V adds four units it does not list, as a projection
of what such a course may also touch, chosen from the instructor's research. Jun Liu holds a Canada Research Chair in
Hybrid Systems and Control; he co-wrote a book on model-based reinforcement learning, and his recent papers learn
Lyapunov functions with physics-informed networks that solve Zubov's equation, verify them with SMT solvers (the
LyZNet tool), and compute controllers by policy iteration with such networks. The course may not cover any of this.

- **15. Architectures and their symmetries**: convolution and translation equivariance, residual networks,
  vanishing and exploding gradients in recurrent networks and the LSTM, self-attention, and graph networks with the
  Weisfeiler-Leman limit.
- **16. Networks as dynamical systems**: residual networks as Euler steps, Lyapunov functions and the Lyapunov
  equation, physics-informed networks, learning Lyapunov functions from Zubov's equation, and barrier functions as
  safety filters.
- **17. Reinforcement learning and optimal control**: Markov decision processes, the Bellman contraction and value
  iteration, policy gradients, the deadly triad, the linear-quadratic regulator, and policy iteration for nonlinear
  optimal control.
- **18. Robustness and verification**: adversarial examples, Lipschitz certificates, interval bound propagation,
  exact verification with mixed-integer programs and why it is NP-complete, and checking learned controllers.

Each has the same five stages as the other units, with 4 or 5 diagrams in the notes, a figure under Play with three
missions, problems, a quiz, sources and videos. On the map, Part V sits under the other four; the Course page says why
these topics were chosen and where they could fit in a term.

### Part VI: further topics

Part VI adds four more units that are not tied to the instructor's research: topics that most courses and recent
textbooks on the theory of deep learning now cover, each answering a question that Parts I to IV leave open. Like
Part V, they are this guide's choice, not the course's.

- **19. Infinite width and the neural tangent kernel**: kernels and random features, the neural tangent kernel and
  training in function space, why the kernel of a wide network stays fixed, convergence of gradient descent on wide
  networks, and lazy training against feature learning.
- **20. The implicit bias of gradient descent**: the closest interpolant, the maximum-margin limit on separable data
  and its 1/log t rate, mirror descent, diagonal linear networks and the scale of initialization, and why large
  steps select flat minima.
- **21. Initialization and normalization**: the variance and gradient recursions of a random deep network, the He and
  Glorot scales, order, chaos and the edge of chaos, batch and layer normalization, and scale invariance.
- **22. Generative models and diffusion**: maximum likelihood and normalizing flows, the evidence lower bound and
  variational autoencoders, the optimal discriminator of a GAN, scores, Langevin dynamics and denoising score
  matching, and the forward and reverse processes of diffusion models.

Each has the same five stages, with 4 or 5 diagrams in the notes, a figure under Play with three missions, problems,
a quiz, sources and videos. The figures are computed in the page: a network that is trained next to its
linearization, the interpolants of gradient descent and of a diagonal network, signals and gradients through 40 random
layers, and 2,000 particles sampled by running a diffusion backward. The Course page says why these topics were
chosen and where they fit.

### Preliminaries

Five units come before Part I, on the machine learning that the outline takes for granted. They skip linear algebra
and calculus.

- **P1. Probability for learning**: probability spaces and σ-algebras, random variables and expectation,
  conditioning, Gaussians, and the inequalities the generalization bounds use.
- **P2. Linear models and maximum likelihood**: least squares, maximum likelihood and where the losses come from,
  logistic and softmax regression, and features.
- **P3. Bias, variance and model selection**: under- and overfitting, the bias-variance decomposition, ridge
  and lasso, cross-validation and early stopping.
- **P4. Classical methods**: nearest neighbors, decision trees, bagging and random forests, boosting, and which to use
  when.
- **P5. Unsupervised learning**: principal components, k-means, Gaussian mixtures and the EM algorithm, and
  autoencoders.

### Part VII: advanced topics

Part VII goes further than Parts V and VI while staying general:

- **23. Mean-field networks and feature learning**: the NTK and mean-field scalings, units as particles and the
  Wasserstein gradient flow, convexity in the distribution of units, the maximal update parametrization, and what
  learned features buy over kernels.
- **24. Random matrices, PCA in high dimensions and benign overfitting**: the Marchenko–Pastur law, the BBP
  transition, ridge and ridgeless regression in high dimensions, and the effective-rank conditions for benign
  overfitting.
- **25. Adaptive optimizers and schedules**: preconditioning, AdaGrad and its regret, RMSProp, Adam and AdamW and
  when Adam fails, and learning-rate schedules, noise and batch size on a noisy quadratic.
- **26. Scaling laws**: power laws in size, data and compute, compute-optimal allocation, where power laws come
  from, and how to fit and extrapolate them.

### Part VIII: algorithmic approximation

Part VIII follows a newer line of work, by Kratsios and co-authors and in the o-minimal literature, that measures
what a network costs by algorithmic complexity instead of smoothness.

- **27. Definable networks and o-minimality**: o-minimal structures, cell decomposition and uniform finiteness,
  Pfaffian functions, which activations are definable (with the formats of their Pfaffian chains), why one sine unit
  has infinite VC-dimension while every definable architecture has finite sample complexity, and the
  Kurdyka–Łojasiewicz inequality.
- **28. Circuits and algorithms as networks**: circuits, their size and depth, Boolean gates and comparators as exact
  ReLU units, the theorem that compiles a circuit into a network, min-plus algebra with shortest paths and sorting
  networks, and power iteration, Newton steps and ODE solvers as deep networks.
- **29. Regularity, adaptivity and complexity**: why fixed-size tame networks are not universal and superexpressive
  activations are not tame, rates for Hölder, Besov and analytic targets, graded knots and nonlinear approximation,
  and a square root against a Brownian path: the same smoothness, very different costs.

Each Part VII and VIII unit has the same five stages, with diagrams in the notes, a figure under Play with three
missions, problems, a quiz, sources and videos. The Course page says why these topics were chosen and where they fit
in a term.

### Part IX: neural network families

Unit 15 gives each architecture one section. Part IX gives each family a unit of its own, with the theory behind
what it is good and bad at:

- **30. Convolutional networks**: the convolution theorem and frequency responses, the receptive field of a stack and
  why its effective part grows only like the square root of the depth, strides and aliasing, Mallat's scattering
  transform and stability to deformations, and group convolutions with what equivariance buys in samples.
- **31. Recurrent networks and state space models**: backpropagation through time and gates, recurrent networks as
  universal computers and what finite precision leaves of that, linear recurrences as convolutions and the curse of
  memory, the HiPPO-LegS recurrence with a full proof, S4 and selective (Mamba) state space models, and parallel
  scans.
- **32. Transformers**: attention as a kernel smoother and a modern Hopfield network, rotary position embeddings,
  why pure attention collapses tokens together and what skip connections and layer normalization do about it,
  in-context learning as gradient descent and induction heads, and the limits of fixed-depth transformers, chain of
  thought and linear attention as a recurrence.
- **33. Graph neural networks**: message passing and why sum aggregation is injective on multisets while mean and max
  are not, the Weisfeiler–Leman limit and how to go past it, spectral filters and the GCN as a low-pass filter,
  oversmoothing and personalized PageRank, and oversquashing with curvature and rewiring.
- **34. Neural operators**: learning maps between function spaces and discretization invariance, the universal
  approximation theorem for operators, DeepONet and its reconstruction bound, Fourier neural operators and zero-shot
  super-resolution, the curse of parametric complexity, and physics-informed operator learning.

Each has the same five stages, with two or three diagrams in the notes, a figure under Play with three missions,
problems, a quiz, sources and videos. The figures are computed in the page: a filter you design tap by tap, a fixed
and a selective state space model recalling a marked token, gradient descent run by a stack of linear attention
layers, propagation on a graph from too little smoothing to too much, and a Fourier layer trained on one grid and
tested on another. On the Course page, the pacing note says after which earlier units each one reads best.

### Pages

- **[Map](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#map)**: the route through the outline's units, with progress rings, and the table of contents of all ten parts.
- **[Concept web](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#web)**: the definitions, results, methods and ideas of the course as a graph (see below).
- **[Generations](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations)**: how the main methods grew, one generation after another, in eight lineages (see below).
- **[Figures](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#figures)**: all forty figures in one list.
- **[Review](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#review)**: five questions drawn at random from the whole guide or from one part.
- **[Library](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#library)**: every source, filtered by kind, by unit or by a search.
- **[Glossary](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#glossary)**: every defined term with its symbol, its defining equation and the section that defines it.
- **[Formulas](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#sheet)**: the main statements, with their conditions and why each matters.
- **[Cheat sheet](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet)**: the course on eight printed pages (see below).
- **[Tables](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables)**: 38 tables that compare results side by side or show how ideas connect, with filters and a search.
- **[Course](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course)**: what the university publishes about the course, with the offerings, their meeting times and rooms,
  links to the official pages, and why the Preliminaries and Parts V to IX cover what they do.
- **[Progress](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#progress)** (the level badge in the top bar): points, level, badges, a table by unit, and a button to start over.

The search box in the top bar finds units, sections, glossary terms, tables, sources and the methods of the
Generations page.

### Why it matters

Every definition and theorem in the notes ends with a line headed **Why it matters**: the question it answers, the
problem it solves, or what would go wrong without it. The same lines appear under each glossary term, on each card
of a clickable term, and under each statement of the formula sheet. Each one links to the concept in the concept web.

### Labeled equations

Most displayed equations, in the notes, the worked solutions and the formula sheet, have braces under (or over)
their parts, each labeled with what that part is or does: in the descent lemma, the tangent plane and the curvature
term; in the VC bound, the training error, the complexity term and the confidence term; in the evidence
lower bound, the ELBO and the gap. Equations inside quiz questions have none, so that the labels do not give the
answer away. Abbreviations are spelled out where they first appear and in the glossary; PAC, for example, stands for
*probably approximately correct*: with probability at least 1 − δ over the sample, the risk is within ε of what the
bound says (Valiant, 1984).

### Concept web

The Concept web page draws the course as a graph: 282 definitions, results, methods and ideas, joined by 467 links
that say how one leads to another: builds on, implies, bounds, is compared with, is a case of, leads to. Concepts of
the same part sit together, and those of the same unit closer still. Drag to move; zoom with the + and − buttons, a
pinch, or Ctrl (Cmd on a Mac) and the scroll wheel. Select a concept, by click or by Tab and Enter, for a panel with
what it says, why it matters, the section that teaches it, its glossary terms and formula, and its connections
grouped by kind, each of which jumps to the next concept. The arrow keys move to the nearest concept in that
direction. Filters by part and kind and a search narrow the picture, and a list view shows the same content as text.

### Generations

The Generations page follows eight lineages through their generations: **classifiers** (Fisher's discriminant to
tabular foundation models), **optimizers** (Newton and Cauchy to Shampoo, Sophia and Muon), **network architectures**
(the threshold neuron to state-space models and neural operators), **generative models** (Boltzmann machines to
consistency models and flow matching), **training ingredients** (activations, initializations, normalizations,
regularizers and scaling rules), **generalization theory** (VC dimension to double descent and scaling laws),
**approximation theory** (Weierstrass to tame and algorithmic approximation) and **reinforcement learning** (value
iteration to RLHF and DPO). In all: 43 generations, 119 methods and 124 arrows. Each method has its year, authors and
source, and 96 of them name the units of this guide that teach them.

[![Six generations of classifiers with the path from the perceptron through residual networks to the vision transformer and CLIP highlighted](docs/screenshots/classifier-generations.jpg)](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@classifiers-vit)

*In the [classifier map](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@classifiers-vit), select the vision transformer to see what it kept from residual networks and what CLIP borrowed from it.*

Each lineage has:

- **a map**: generations as columns, oldest at the left, and branches as rows. An arrow goes from a method to one that
  builds on it, solid when it continues the same line and dashed when an idea is borrowed from another branch.
  Arrows are drawn with right angles and never pass behind a box. Select a method (by click, or by Tab and Enter;
  the arrow keys move along the arrows and within a column, Escape clears): what it descends from and what descends
  from it stay lit, the rest fades, and its own arrows get numbered badges;
- **a panel** under the map: the method's idea, then, under the same numbers as the badges, for each arrow into it
  what changed, what was kept, what got better and what it cost, then what came next, its main traits, the sections
  of this guide that teach it and its source;
- **a comparison** of the selected method with any other method of the lineage: whether one descends from the other
  and by which steps, or their nearest common ancestor, and a table of the two side by side, trait by trait;
- **key ideas and a clip**: the lineage's three key ideas beside an animated clip of its main steps;
- **Try it**, in four lineages: a live comparison you can change. Optimizers: gradient descent, Nesterov momentum and
  Adam race on a tilted valley, a curved valley or a saddle at a learning rate you choose. Training ingredients: three
  generations of activation functions and their slopes, with the mean squared slope that decides whether gradients
  vanish. Generalization: double descent in least squares with many weak features, with label noise and a ridge
  penalty to change. Generative models: a density blurred by noise and its score, the quantity a diffusion model learns;
- **cards**, one per generation: the problem it faced, the idea that answered it, the price it paid, and its methods;
- **where it is heading**: three notes on recent work that carries the lineage past its last generation, each naming
  its paper;
- **a table** of all methods with their traits and what each builds on; selecting a name shows the method on the map.

A unit whose methods appear on the page ends its notes with a box that lists them, each with a link that opens the map
at that method. `#generations@optimizers-adam` opens a lineage at a method. On a narrow screen the map scrolls sideways,
and a method chosen from the panel, the cards or the table is brought into view.

### Clips

Short animated clips explain a step that a still figure cannot: a convolution sliding along a signal, Euler steps
turning into a flow, a cobweb iteration settling at its fixed point, Langevin sampling with and without annealing, the
outlier eigenvalue of the BBP transition leaving the bulk, a sine unit realizing all sixteen labelings of four points.
Each clip is drawn in the page from the same palette as everything else, so it follows the colors and the light or
dark side. A clip never plays by itself: it shows a still frame until you press play. Captions run under it, the
transcript lists them with their times (select a line to jump there), and the speed can be 0.5, 1 or 1.5 times.
Keys, once the clip has focus: Space or K plays and pauses, the arrows step two seconds, Home and End jump to the ends.
A clip pauses when it scrolls out of view, when the tab is hidden, or when another clip starts.

### Key ideas

Under the title of each section, a highlighted sentence gives its key idea; the outline at the top of the unit lists
the sections with their key ideas, and **Key ideas only** hides everything else, to skim or review a unit. On the
Generations page each lineage opens with its three key ideas next to its clip. Relu can highlight the key ideas on
every page more strongly, and turns them into review cards.

### At the frontier

Every unit ends its notes with **At the frontier**: two or three short notes on how the unit's ideas are used in
research now, each naming its paper. A few examples: exchangeability, from P1, behind conformal guarantees for
generated text; the three errors of Unit 1 in the scaling laws that size language models, and test-time compute;
momentum orthogonalized in Muon (Unit 8); PAC-Bayes compression bounds that are non-vacuous for language models
(Unit 13); policy gradients with a group baseline in the training of reasoning models (Unit 17); verifiers that won
every international verification competition since 2021 (Unit 18); diffusion models for proteins, weather and text
(Unit 22); Shampoo and SOAP (Unit 25); graph networks and neural operators that forecast the weather (Units 33
and 34). The outline at the top of the unit links to the box, `#u-gd@frontier` opens a unit's notes at it, and the
unit's Sources stage lists the same papers under **At the frontier**. On the Generations page each lineage gets
**Where it is heading** after its cards. In the Library, **At the frontier** shows only these papers, each tagged,
and the search finds the notes by their words.

### Cheat sheet

The Cheat sheet page condenses the course into 46 blocks: definitions, theorems and rates in the notation of the
notes, which tool to use when, numbers to know, common mistakes and proof techniques, each block with links to the
sections it comes from. **Print or save as PDF** prints the fourteen units of the outline on the two sides of one
letter or A4 sheet, and the Preliminaries and Parts V to IX on one more page each, in light colors whatever the theme. The [PDF](cheatsheet.pdf) is ready to print.

### Videos

Each unit's notes end with **Watch**: one to four videos that show its ideas visually, 97 in all. Among them are
3Blue1Brown's chapters on neural networks, gradient descent, backpropagation, convolution and attention, and its
guest video on diffusion models; StatQuest, Welch Labs, Visually Explained, Mutual Information, deeplizard, Arxiv
Insights, Andrej Karpathy and Steve Brunton; and lectures and talks from Caltech, COLT, the Simons Institute, the
Isaac Newton Institute, Stanford, the University of Pennsylvania and ETH Zürich. Parts VII and VIII add talks by
Andrea Montanari, Lénaïc Chizat, Greg Yang, Peter Bartlett, Jared Kaplan, Tom Scanlon, Gal Binyamini, Anastasis
Kratsios, Dmitry Yarotsky and Ron DeVore; Part IX adds Stéphane Mallat's Turing Lecture, Erik Bekkers on group
equivariant deep learning, Qianxiao Li on the curse of memory, Albert Gu and Tri Dao on S4 and Mamba, Razvan Pascanu,
Chris Olah on induction heads, Johannes von Oswald on in-context learning, Petar Veličković, Michael Bronstein, Anima
Anandkumar, and Ben Moseley and Siddhartha Mishra on neural operators. Each card names the channel or speaker, the
length where known, and what the video shows for that unit. Every video's ID was checked against its YouTube title in
December 2026. The videos are also in the library and in each unit's Sources.

They play inside the page when the folder is served (see "Open it"), through youtube-nocookie.com. Opened from disk,
or inside a viewer that does not allow embedded pages, each card opens the video on YouTube instead.

### The chapters sidebar

On a wide window the chapters sit in a sidebar at the left. Each part folds, and each unit opens to its numbered
sections and to its Play, Prove, Quiz and Sources stages; on a Learn page the section you are reading is highlighted
as you scroll. The panel button at the far left of the top bar (or the « button in the sidebar) collapses it to a rail
of unit numbers with progress rings, and the choice is remembered. On a phone or a narrow window the same button opens
the sidebar as a drawer, which closes when you choose something, tap outside it or press Escape.

### Diagrams in the notes

Most sections of the notes have an interactive diagram: sliders, choices or buttons above, a graph or picture in the
middle, and a line of text that states the numbers the controls produce. They are computed in the page from the
formulas in the text, so moving a slider shows what a bound, rate or construction does. Examples: the descent lemma's
parabola and step, the ReLU identities of Section 2.2 built from a few units (absolute value, maximum, minimum,
a clipped ramp and a hat), Hoeffding's bound against the exact binomial tail, the sawtooth and Yarotsky's squaring, heavy-ball
contraction across a spectrum, Maurey's sampling in any dimension, the basins of two minima around a saddle, and the
double-descent curve of minimum-norm least squares. Diagrams labeled schematic show the shape of a statement with its
constants set to 1, not data.

### What each figure plots, and what you can change

Every chart and picture has a title above it that says what it plots; a figure with two plots numbers them Plot 1
and Plot 2. Under every figure, a box headed **How to read this plot** gives, in words:

- the horizontal and vertical axis of each plot, and which axes are on a logarithmic scale (for a picture that is
  not a chart, such as a map of the plane or a colored square, what the picture shows);
- **What you see**: what each curve, point, line and color stands for;
- **What it shows**: what the plot means, and what to change to see it.

The box can be folded away. Under every chart and picture, a key headed **Plotted** (or **Drawn**, for pictures
that are not graphs) lists each curve, line, point or colored region with its swatch, its name and the formula it
shows, with the current values filled in: for example *your line* f(x) = a + bx = −0.4 − 0.6x, or *Hoeffding's bound*
2e^(−2nt²). The key changes as you move the controls.

The controls come in two groups:

- **Formal variables** are the symbols that appear in the formula being plotted: a step size η, a sample size n,
  a noise level σ, a failure probability δ, the target function f. Each is labeled with its
  symbol.
- **Other settings** are not part of the formula: which sample is drawn, how many runs are averaged, the window or
  range shown, the resolution, and whether to show a reference curve.

Every figure has more variables than before; each new one starts at the value the figure used to fix, so the
figures look the same until you move them. A few of the new ones: the noise σ and the frequency ω of
the target in 1.1, the label noise η and the true threshold t* in 1.2, the confidence δ in 1.4,
the constant L used in the descent lemma (set it below the true constant and the parabola stops being an upper
bound), the curvature c in the Nesterov ODE, the prior's spread s_P in the change-of-measure figure, and the
fraction p of randomized labels in the random-label experiment.

### Tables

38 tables put the results of the course side by side or show how its ideas lead to one another. Each one sits in the
unit where its topic is taught (numbered Table 7.1 and so on), and all of them are on the **Tables** page, where
they can be filtered by kind (side by side, connections, live), by part and by a search. Among them:

- across the course: the four parts at a glance, the assumptions and where they are used, and pairs that are easy
  to confuse;
- Part I: risks and errors, loss functions, the inequalities behind the bounds;
- Part II: activation functions, approximation results side by side (setting, targets, error, size for accuracy ε),
  what an assumption on the target buys, one hidden layer against many;
- Part III: conditions on the loss and what they give, rates and what one more digit costs, first-order methods,
  SGD in its settings, kinds of stationary points, escaping saddles, landscapes;
- Part IV: how the complexity measures lead to one another, choices of prior and posterior, measures of
  complexity, generalization bounds for neural networks, and the regimes around the interpolation threshold;
- Part V: architectures and the structure they build in, and the ways to check a network on a whole region, from
  attacks to complete verifiers;
- Part VI: what decides the answer when many parameters fit the data, and five ways to learn a distribution;
- the Preliminaries: the classical methods side by side;
- Part VII: wide networks in their three regimes, and the optimizers with their updates, state and failure modes;
- Part VIII: the activations with the o-minimal structure each is definable in and its Pfaffian format, what gates
  and algorithms cost as ReLU networks, and what accuracy costs from continuous to analytic targets;
- Part IX: what each convolutional operation keeps (symmetry, receptive field, frequencies), sequence models by cost
  and memory, what each part of a transformer does, three limits of message passing with their remedies, and ways
  to learn the solutions of PDEs.

One table is live: **Bounds side by side for one network** (Unit 14, section 14.5). Set the number of examples n,
the weights W, the layers L, the bits per weight, the training error, the norms over the margin, and the distance
from initialization and noise level of a PAC-Bayes posterior, or load a preset such as ResNet-50 on ImageNet. The
table then shows six bounds with their complexity terms, the bound on the risk, a bar against 1, and whether each
says anything. Constants in the VC-dimension are set to 1, as in the notes.

Each row ends with the numbers of the sections it comes from; select one to open the notes there. Terms in the
tables are clickable like everywhere else. On a phone a table scrolls sideways inside its frame, with its first
column fixed.

### Clickable definitions

The first time a defined term appears in a section, quiz question, problem or figure, it is underlined with dots.
Click it, or focus it and press Enter, for a card with the definition, the symbol the notes use for it (for
example R(f), κ or Π_H(n)), its defining equation, and a link to the section that defines
it. Terms inside a card open their own cards, with a way back; Escape or a click outside closes it. On a phone the
card opens at the bottom of the screen. The same 263 terms make up the glossary page.

## Relu, the study pet

Relu sits in the bottom right corner: a small neuron with a node on its antenna and a smile shaped like the graph of a
ReLU. It takes the color of the part you are in. Select it to open its panel:

- **Today**: the next things to do, chosen from where you stopped reading, the suggested pace for the week of the
  term, review cards that are due, your open questions and units whose quiz is waiting; what is coming up in the next
  week; the key ideas of the unit you are on; and today's sections read, cards reviewed and minutes of focus.
- **Review**: cards for the key ideas of the sections (or for the glossary's terms), from the units you have started,
  this unit, or everything. Say the answer to yourself, show it, and say whether you knew it: a card you know comes
  back after 1, 2, 4, 8, 16 and then 32 days, one you did not know comes back in ten minutes.
- **Notes**: a question, a thing to review or an idea, saved with the section you were reading. Every section of the
  notes has a **Note a question** button for this. Mark a note answered or done, edit it, delete it, or copy all
  notes as Markdown.
- **Progress**: sections read, quiz answers right on the first try, cards you know well, your streak of study days,
  two weeks of sections read and minutes of focus, and each part's share of sections read.
- **Dates**: the Winter 2027 term (classes from January 11 to April 12, reading week February 13 to 21, examinations
  April 15 to 30, from the university's list of important dates), the lectures on Mondays and Wednesdays at 2:30 pm,
  and your own deadlines. The course's assignment and exam dates are in its outline on LEARN, not in public: add them
  here, and Relu reminds you two days ahead.

When you mark a section as read, Relu repeats its key idea, which is the moment it is most worth repeating. It cheers a
finished unit and points to its quiz, and naps during your breaks. **Messages** at the bottom of the panel chooses
how often it speaks (often, now and then, or only reminders), and **Tuck Relu away** makes it small. Its notes and
dates are kept with your progress in this browser; erasing your progress keeps them.

## The focus room

The headphones button in the top bar opens the focus room's controls; **Open the focus room** (or `#focus`) opens
its page.

- **Timer**: sessions of 25, 50 or 90 minutes with breaks of 5, 10 or 20 and a long break after every fourth session.
  A soft chime ends each session, Relu suggests what to do with the break (stand up, look far away, drink water), and
  the break starts by itself unless you turn that off. The time left shows in the top bar and in a small bar at the
  bottom left, on every page.
- **Sounds**: lofi beats and five ambient sounds (rain, café, fireplace, waves, brown noise), each with its own volume.
  Everything is synthesized live in the browser with the Web Audio API from oscillators and noise: jazz chords on an
  electric-piano tone, a bass line, boom-bap drums, a sparse melody and vinyl crackle, in a new key and chord
  progression each time (**New tune**), at three tempos. No recording is played and nothing is downloaded. Sound
  starts only when you press play.
- **Focus mode** hides the menus, the chapters and the search, and widens the reading column. Escape brings them back.
- **Reading comfort**: text size, line spacing, reading width, a warm amber tint for the evening, and calm motion,
  which stops every moving decoration. These apply to every page.
- After about fifty minutes of reading without a timer, Relu suggests a five-minute break.

## Colors

The round button in the top bar (between the level and the sun or moon) opens the color panel; the same palettes are
the row of dots under the start button on the map. There are eight palettes, and each has a light and a dark side:

| Palette     | Mood                                                         |
|-------------|--------------------------------------------------------------|
| Cobalt      | clear blue with a coral spark (the default)                  |
| Atrium      | pale architecture with four pure hues                        |
| Campfire    | deep space and ember orange                                  |
| Still water | lagoon teal and lavender                                     |
| Sunny side  | orange, butter yellow and sky blue                           |
| Lamplight   | plum dusk and a warm lamp                                    |
| Pop single  | hot pink, electric blue and lemon                            |
| Aurora      | polar night with green and violet light                      |

- **Brightness** in the panel chooses Light, Dark, or Match the system (the default). The sun or moon button switches
  between light and dark directly.
- **Color** in the panel chooses Vivid (the default) or Calm. Vivid gives each unit a band in its part's color at the
  top, numbers the sections on colored chips, shows the stages as pills, sets each part of the contents on its own
  tinted card, and underlines page titles with a short bar in the four core parts' hues. Calm keeps the plainer look.
- Each palette gives the ten parts of the course their own hue. Inside a unit, that hue colors the unit number,
  links, tabs, theorem boxes, buttons and sliders; on the map it colors the land under each part.
- The palette and brightness are saved with your progress, and erasing progress keeps them.
- All colors are in `css/themes.css` as named tokens (the file's opening comment lists what each one is for). Every
  color that carries text clears 4.5:1 contrast on the surfaces it is used on (running text at least 12:1), control
  borders and chart lines clear 3:1, and each palette's three chart colors stay apart for red-green color blindness.
  If you edit a token by hand, check it against those numbers.

## Progress and points

- 5 points for a section read, 15 for a mission, 10 for a problem worked, 10 for a quiz question answered correctly
  on the first try. Each is awarded once. 150 points make a level.
- Progress is kept in the browser's local storage, under the key `dlt-field-guide-v1`. It stays on that browser and
  device, and nothing is sent anywhere. Another browser starts from zero. Relu's notes, cards and dates and the focus
  room's settings are kept there too.
- **Progress > Erase my progress** clears it.

## What is and is not from the course

The outline, the course numbers and the schedule on the Course page come from the University of Waterloo's public
pages, as they stood on December 18, 2026. No offering has a room in the public schedule yet; the Course page says so
for each term and where the room will appear. Everything else was written for this guide from standard public
sources: the unit notes, figures, diagrams, problems and quiz questions. The instructor's own notes are not public
and are not in here. The Preliminaries and Parts V to IX are this guide's additions, not part of the published
outline: the Preliminaries cover background, Part V is a projection from the instructor's research, Part VI covers
topics that most courses on the subject now touch, Part VII advanced but general topics, Part VIII a newer line
of work on algorithmic approximation, and Part IX the families of networks in more depth than Unit 15. Where the course and this guide differ, the course is right about the course.

## Notes on accuracy

- Every theorem is stated with its source. Proofs marked *Proof* are complete; those marked *Proof idea* are
  outlines, and the Sources stage of each unit says where the full argument is.
- The figures compute what their captions say. Two are deliberately simple models and say so: the PAC-Bayes figure
  (a toy model for the shape of the trade-off) and the SGD figure (a one-dimensional model with exact expectations).
  Diagrams labeled *schematic* draw a formula with its constants set to 1, not data.
- The diagrams in the notes compute their curves from the formulas in the text or from small simulations run in the
  page (random features, least squares, Monte Carlo averages over a few dozen draws), and their captions say which.
  Toy models stay toy models: a one-weight PAC-Bayes comparison, a 60-point random-label experiment.
- Part VI computes limits exactly where it can. The interpolant of a diagonal linear network is computed as the
  minimizer of its implicit regularizer under the data constraints, which is the limit of its gradient flow, rather
  than by a long training run; the margin diagram integrates gradient flow, the small-step limit of gradient descent,
  out to t = 10^12; and the diffusion figure uses the exact score of its Gaussian mixture, so its only errors are the
  number of steps and the score error you add. The figure on the tangent kernel trains real networks of the width
  you choose, and the one on initialization sends a signal through 40 random layers.
- Parts VII and VIII compute exactly where they can: random-matrix figures draw the Marchenko–Pastur density and the
  limiting risk formulas next to simulations, the noisy-quadratic figure iterates exact second moments, the
  interpolation errors of powers of x are computed in closed form on each piece, every sorting network is checked on
  all of its inputs of zeros and ones, and Bellman–Ford is run exactly. Sign changes of networks are counted on grids
  fine enough for the scale shown, and the Brownian path is sampled at 2^14 points.
- Part IX computes exactly where it can: frequency responses and aliasing come from the discrete Fourier transform,
  the HiPPO-LegS state is checked against the Legendre coefficients computed by quadrature, eigenvalues come from a
  symmetric eigensolver checked to rounding error, and the DeepONet bound uses the exact spectrum of the output
  covariance on a grid of 128 points. The in-context figure averages over 60 to 200 random prompts, and the
  oversmoothing figure uses a random two-community graph of 100 nodes.
- The tables state results as the notes state them, with the notes' notation; every row links to the section it
  comes from. Where a table sums up a rate in words (for example, what one more digit of accuracy costs), the
  arithmetic is done from the theorem in that section.
- All 11,776 formulas in the text, captions, glossary, tables, concept web, cheat sheet, reading notes and notes at the
  frontier were compiled with KaTeX in strict mode, and every formula in the figures' keys and readouts typesets
  without error at the ends and the middle of every slider.
- The notes at the frontier report what their papers report, with the papers' own numbers; every claim and link was
  checked against the paper on December 25 and 26, 2026. Research moves fast: a result called the newest here may
  have been overtaken since.
- Links in the library were checked between December 18 and 26, 2026. Six sources, four classic papers and two books, are
  reachable only through a library and are marked that way.
- This is a study aid. Check statements against the sources before relying on them in an exam or in writing.

## Files

```
index.html          the page; loads everything below in order
css/themes.css      the eight palettes, light and dark, as color tokens
css/site.css        all styles, written only in those tokens
css/companion.css   the styles of Relu, the study pet, and of the focus room
js/core.js          the App namespace, saved progress, the text markup, routing, search
js/side.js          the chapters sidebar
js/terms.js         clickable definitions: finds glossary terms in the text and shows their cards
js/tables.js        the comparison tables, the live table of bounds, and the Tables page
js/howto.js         the "How to read this plot" box under each figure, and plot numbering
js/concepts.js      the "Why it matters" lines: finds the concept for a theorem, term or formula
js/web.js           the Concept web page: layout, panning and zooming, the panel, filters and the list view
js/generations.js   the Generations page: the maps and the routing of their arrows, the panel, the comparison, the
                    cards and the table, and the box at the end of a unit's notes
js/frontier.js      the "At the frontier" box of each unit and the "Where it is heading" box of each lineage
js/cheatsheet.js    the Cheat sheet page and its printed layout
js/videos.js        the Watch section at the end of each unit's notes
js/clips.js         the clip player: frames drawn as SVG from the palette, captions, transcript, keys
js/clips-1.js       the clips of the Preliminaries and Parts I to IV (clips-5.js: Parts V to VIII; clips-9.js: Part IX;
                    clips-g.js: the Generations page)
js/pet.js           Relu, the study pet: its panel, review cards, notes, next steps, progress and dates
js/focus.js         the focus room: the timer, the synthesized lofi beats and ambient sounds, focus mode and comfort
js/plot.js          line, point and contour charts with a hover readout and a table of values
js/sketches.js      static versions of the first diagrams, used only if an interactive one is missing
js/ix-core.js       shared controls and helpers for the diagrams in the notes
js/ix-0.js ... ix-9.js   the diagrams in the notes, one file per part (ix-0.js for the Preliminaries)
js/demos.js         controls, the mission list and shared numerics for the figures
js/num0.js          numerics for the Preliminaries: data sets, k-means, EM and the classical methods
js/num6.js          numerics for Part VI: small networks and their tangent kernels, the implicit-bias solvers, random
                    deep networks and the diffusion sampler
js/num7.js          numerics for Part VII: mean-field training, eigenvalues and random-matrix formulas, optimizers
js/num8.js          numerics for Part VIII: sign changes, gates, Bellman-Ford, power iteration, sorting networks,
                    interpolation on graded and adaptive knots, Brownian paths
js/num9.js          numerics for Part IX: the fast Fourier transform, a symmetric eigensolver, Legendre polynomials,
                    HiPPO-LegS, attention and linear-attention runs, graph propagation, and operator learning
js/demos-a.js       figures for Parts I and II
js/demos-b.js       figures for Part III
js/demos-c.js       figures for Part IV
js/demos-d.js       figures for Part V
js/demos-e.js       figures for Part VI
js/demos-p.js       figures for the Preliminaries
js/demos-f.js       figures for Part VII
js/demos-g.js       figures for Part VIII
js/demos-h.js       figures for Part IX
js/views.js         the map and the unit page
js/pages.js         figures list, review, library, glossary, formula sheet, course, progress
data/part0.js ... part9.js   the text of the units (part0.js for the Preliminaries)
data/quiz.js        quiz questions and worked problems (quiz0.js and quiz5.js to quiz9.js for the other parts)
data/insights.js    the sentence shown under each completed mission
data/library.js     the sources
data/glossary.js    the glossary (term, definition, symbol, defining equation, phrases to link) and the formula sheet
                    (glossary0.js and glossary5.js to glossary9.js for the other parts)
data/tables.js      the 38 tables: columns, rows, notes, and where each one sits in the notes
data/reading.js     what each figure's axes, curves and colors mean, for the "How to read this plot" boxes
                    (reading0.js and reading5.js to reading9.js for the other parts, with their mission insights)
data/concepts.js    the concepts and their links, with the "Why it matters" lines (concepts0.js and concepts5.js to
                    concepts9.js for the other parts)
data/cheatsheet.js  the blocks of the cheat sheet
data/videos.js      the videos at the end of each unit, with what each one shows
data/keys.js        the key idea of every section, and three for each lineage of the Generations page
data/frontier.js    the notes at the frontier: two or three per unit and three per lineage, each with its papers
data/generations.js the Generations page's lineages: classifiers, optimizers, network architectures, generative models
                    (generations2.js: training ingredients, generalization, approximation, reinforcement learning)
assets/katex        KaTeX 0.16.9, which typesets the formulas (MIT license)
assets/fonts        Atkinson Hyperlegible Next, the text typeface (SIL Open Font License)
```

### Changing the text

The unit text is plain text inside the `data` files. The markup is small:

- `$...$` for a formula in a line and `$$...$$` on its own paragraph for a displayed one (LaTeX, as KaTeX reads it);
- `**bold**`, `*italic*`, `[link text](https://...)`;
- a line starting with `- ` for a list item, or with `1. ` for a numbered one;
- blocks opened by `:::thm Theorem | name`, `:::proof Proof idea`, `:::note Title`, `:::fig diagram-name` or
  `:::clip clip-name`, and closed by a line with `:::` alone. A `:::clip` block plays the clip registered under that
  name in `js/clips-*.js` (with `CL.add('name', ...)`), and its text becomes the caption. Theorems are numbered automatically within a unit. A `:::fig` block draws the
  diagram registered under that name in `js/ix-*.js` (with `I.add('name', ...)`), and its text becomes the caption;
- a line `:::table id` on its own draws the table with that id from `data/tables.js`. In a table cell,
  `@unit/section` (for example `@gd/pl`) becomes a link to that section, labeled with its number.

Two things to avoid inside the text, because it sits in JavaScript template strings: the backtick character, and a
dollar sign directly followed by an opening brace.

To add a quiz question, copy an entry in `data/quiz.js` and set `a` to the position of the correct option, counting
from 0. To add a source, add a line to `data/library.js` and cite its id in a unit's `read` or `watch` list. To add a
video, add a line to the unit's list in `data/videos.js` with its YouTube ID; it then also appears in the library.
To add a note at the frontier, add the paper to `data/library.js` and a line `I('Heading', T`text`, 'paper-id')` to the
unit's list in `data/frontier.js`; the paper then appears in the unit's Sources stage and under At the frontier in
the library.

## What was tested

In headless Chrome 158, on this copy:

- every page and every stage of every unit (210 views, four of them on the Generations page) at 1280 and 390 pixels
  wide: no script errors, no failed requests, no unrendered formulas, no sideways overflow;
- each of the 119 missions completed through the figure's own controls, and none completed at the start;
- reading marks, problems, quizzes by mouse and keyboard, review, library and glossary filters, search, the theme
  button, the color panel (by mouse and keyboard), saved progress and colors across a reload, and erasing progress;
- the contrast of every piece of text as rendered, on 34 pages including the Concept web, the Cheat sheet and the
  Tables page, again on the stages of the units of the Preliminaries and Parts V to IX, and on the Generations page
  with and without a method selected, the text inside its maps included, in all eight palettes, light and dark:
  none below 4.5:1;
- the top bar at every width from 700 to 1600 pixels, with the guide's font and with a fallback font: no link cut off;
- the page still works when the browser refuses local storage; progress then lasts until the tab is closed;
- all 145 diagrams in the notes and all 40 figures: each starts and draws, has a Plotted key with typeset formulas,
  has every control in one of the two groups with each formal variable showing its symbol, every slider changes
  what it shows at its ends and middle, every checkbox, choice and button works, and no readout or key shows a
  missing number or a formula error;
- the clickable terms: on every page and stage, no term is marked inside a formula, heading, bold definition or
  control, and "unit" is never marked in the sense of a course unit; the card opens by mouse and keyboard, shows the
  right term with typeset formulas, opens nested terms and goes back, jumps to the defining section, closes with
  Escape or a click outside, returns focus to the term, and stays on screen on a phone;
- the sidebar: folding, expanding, jumping to a section of the same or another unit, the section in view while
  scrolling, the rail, keyboard focus, the phone drawer (Escape, tapping outside, choosing a link) and the saved choice;
- the tables: each of the 36 placed in the notes appears in its section with its number, its shape, a fixed first
  column and links to sections; a section link opens the right unit at the right section; the Tables page shows all
  38, and its kind, part and search filters and its list of tables work; the site search finds tables; the live
  table follows its controls and presets; on a phone no page scrolls sideways and each wide table scrolls inside its
  frame;
- the reading notes: every one of the 185 figures has a title over each plot and a "How to read" box that describes
  as many plots as the figure has, typesets without error, and sits just before the caption;
- "Why it matters": all 220 definitions and theorems in the notes, all 263 glossary terms, the term cards and all 147
  formula sheet statements show one, and its link opens the concept web at that concept;
- the concept web: every concept and link is drawn, selecting a concept opens its panel, following a connection
  moves to the next concept, the panel closes, the part and kind filters and the search narrow the graph, the arrow
  keys move between concepts, the zoom buttons work, the list view shows the same content, and a link from the notes
  opens the web at the right concept, at 1366 and 390 pixels wide;
- the Generations page, at 1280 and 390 pixels wide: every lineage draws all its methods and arrows; no arrow passes
  through a box or touches another arrow, and no arrow runs along the edge of a box it does not belong to; selecting
  each of the 119 methods (all at 1280, four per lineage at 390) lights the right methods and arrows and numbers its
  own arrows as the panel does; the comparison, the clear button, Enter, the arrow keys and Escape work; a link opens
  the right lineage at the right method; a method chosen from the table or by a link is in view on the map, on a phone
  too; the boxes at the end of the 36 units with methods on the page link to them;
- the live comparisons on the Generations page, at 1280 and 390 pixels wide: each mounts in its lineage, and every
  slider at its ends and middle, every choice and every checkbox redraws it without a missing number or a formula error;
- the notes at the frontier, at 1280 and 390 pixels wide: every unit shows its box at the end of its notes with one
  link per paper, all https, and an entry in its outline; every Sources stage lists the same papers; the
  `@frontier` link and the search open the box; every lineage shows its box before the table; the library filter
  shows exactly the papers cited; no text shows a missing number or a formula error, and no page scrolls sideways;
  the text in the boxes clears 4.5:1 in all eight palettes, light and dark, measured against the pixels behind it;
- the cheat sheet: every block typesets, and printing gives two pages for the outline and one each for the
  Preliminaries and Parts V to IX, eight in all, on letter and on A4 paper;
- the clips: all 60 are placed, each draws 25 moments without a missing number, its captions start at 0, play and
  pause work, the scrubber and the transcript change the caption, the keys work, and nothing overflows at 390 pixels;
  the text inside every clip clears 4.5:1 at four moments of the clip in all eight palettes, light and dark;
- Relu and the focus room: the greeting, every tab of the panel, the key idea repeated when a section is marked read,
  a question noted from a section with its place, a review card shown and scheduled, a deadline added and counted, the
  timer, the lofi beats (Relu puts on headphones), the focus room page, text size, focus mode and Escape, the panel on
  a phone; ten seconds of the sound rendered offline are finite, audible and below clipping; the text on the vivid
  color layer's tints, the panel and the focus room clears 4.5:1 (3:1 for large text) in all eight palettes, light and
  dark, measured against the pixels behind it;
- the data: every formula in the text, captions, glossary, tables, concept web, cheat sheet and reading notes
  compiles in KaTeX's strict mode, every theorem, glossary term and formula has exactly one concept, every section
  reference points to a section that exists, and no formula in an ordinary string has lost its backslashes;
- the labeled equations: at 1024 and 1280 pixels no displayed equation is wider than its column; at 390 pixels no
  equation scrolls sideways because of its braces (each one was typeset again without them to compare), and the long
  ones scroll inside their own frame.

Not tested: Firefox, Safari, real phones or tablets, and the videos playing inside the page, which needs a server
and a connection to YouTube. The figure with draggable points (Unit 11) also
works from the keyboard: focus a point and use the arrow keys.

## The materials zip

The [lecture notes and papers](#lecture-notes-and-papers) are available through the links above. The separate December 18, 2026 materials pack, `AMATH446-646_Math-of-Deep-Learning_materials.zip`, contains 22 PDFs (Ma, Loureiro, Li and the 19 STAT 946 lectures), Hegde's chapter sources and figures, and a script that lists 38 additional readings. The guide runs without the pack. The [field guide ZIP](https://github.com/michellejdong/math-of-deep-learning-field-guide/archive/refs/heads/main.zip) includes the [cheat sheet](cheatsheet.pdf) and the interactive site.

## Credits

- KaTeX, copyright Khan Academy and other contributors, MIT license ([license](assets/katex/LICENSE.txt)).
- Atkinson Hyperlegible Next, copyright Braille Institute of America, SIL Open Font License 1.1
  ([license](assets/fonts/LICENSE.txt)).
- The books, papers and videos in the library belong to their authors and publishers. The guide links to them and
  copies nothing from them.
