# Mathematics of deep learning field guide

**[Open the AMATH deep learning course tutorial](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/)** · [Key Chapters/Highlights](#key-chaptershighlights) · [Cheat sheet (PDF)](cheatsheet.pdf) · [Lecture notes and papers](#lecture-notes-and-papers) · [Mathematical reference](#mathematical-reference) · [All 39 units](#units-and-the-course-outline) · [Pages](#pages) · [Download the guide](https://github.com/michellejdong/math-of-deep-learning-field-guide/archive/refs/heads/main.zip)

How well can a neural network approximate a function? Can gradient descent find the weights? If the network fits the training data, what can we say about its error on new data?

[The three errors](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn@three) in Unit 1 give a way to keep these questions separate. They come up again in [approximation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn), [optimization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn) and [generalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn).

[![Course map with the 14 core units grouped under foundations, approximation, optimization and generalization](docs/screenshots/course-map.jpg)](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#map)

*Open the course map above, or jump to the [gradient descent demo](#try-one-unit) and the [classifier timeline](#generations) below.*

This is an independent study guide for AMATH 446/646, *Introduction to the Mathematics of Deep Learning*, at the University of Waterloo. In Winter 2025 and Winter 2026, Waterloo offered the topic as [AMATH 495/900](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course).

Units 1 to 14 follow the department's [published outline](https://uwaterloo.ca/applied-mathematics/current-undergraduates/undergraduate-course-list). The five [Preliminaries](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn) cover the probability and machine learning the outline takes for granted. The last twenty units go beyond it, from [networks as dynamical systems](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn) to [neural operators](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn). The notes, figures and problems are the guide's own.

## Key Chapters/Highlights

For a first pass, read [the three errors (1.3)](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn@three), [the sawtooth construction (5.2)](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn@sawtooth), [the descent lemma (7.1)](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@descent), and [the random-label experiment (14.1)](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn@experiment). Each chapter title below opens the full lesson.

### What are we trying to learn?

- **[1. The learning problem](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn)**. Risk is the expected loss on a fresh example. Approximation, optimization, and generalization errors tell us where a predictor can fall short.
- **[2. Neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn)**. A ReLU network composes piecewise linear maps. Backpropagation runs the chain rule backward to compute the gradient with respect to every weight.

### How big does the network need to be?

- **[3. Universal approximation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn)**. One sufficiently wide ReLU layer with a linear output can approximate any continuous function on a compact set. How wide is wide enough?
- **[4. Rates of approximation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn)**. Double the number of equal intervals in a piecewise linear interpolant. The error bound halves for a Lipschitz function and drops to a quarter for a function with bounded second derivative.
- **[5. Benefits of depth](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn)**. Compose the tent map ten times. Ten hidden ReLU layers can do this with 20 hidden units in total. A single hidden layer needs at least 1,023 for an exact match.
- **[6. The curse of dimensionality](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn)**. For general smooth functions, the cost of a given accuracy can grow exponentially with dimension. Under Barron’s Fourier condition, $`n`$ units give a mean squared error bound of order $`1/n`$. The constant can still depend on dimension.

### When does training work?

- **[7. Gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn)**. For an $`L`$-smooth loss, a step of $`1/L`$ decreases the loss by at least $`\|\nabla f(x)\|^2/(2L)`$. What can we conclude when the gradient is small?
- **[8. Acceleration](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn)**. For smooth convex losses, Nesterov’s method evaluates the gradient at a look-ahead point and improves the loss gap bound from $`O(1/k)`$ to $`O(1/k^2)`$ after $`k`$ steps.
- **[9. Stochastic gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn)**. A random mini-batch makes each step cheaper. With independent draws, doubling the batch size halves the variance of the gradient estimate.
- **[10. Saddle points](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn)**. A zero gradient can hide a downhill direction. At a strict saddle, a Hessian eigenvector with a negative eigenvalue gives us such a direction.

### What does a good fit tell us about new data?

- **[11. Uniform convergence and VC-dimension](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn)**. What’s the largest set of points the class can label in every possible way? This number helps bound the gap between training error and risk.
- **[12. Rademacher complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn)**. Keep the inputs and assign random signs. The better the class can fit these signs on average, the higher its empirical Rademacher complexity.
- **[13. PAC-Bayes bounds](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn)**. For a randomized predictor, the bound balances average training loss against the KL divergence from a prior chosen before seeing the sample.
- **[14. Rethinking generalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn)**. The same network can fit real and shuffled labels perfectly, yet give very different test errors. What does a parameter count miss?

### Three extensions beyond the course outline

- **[19. Infinite width and the neural tangent kernel](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn)**. The neural tangent kernel measures how a gradient step on one example changes the prediction on another. Under the scaling studied here, the kernel becomes nearly constant during training as width grows.
- **[20. The implicit bias of gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn)**. Which exact fit does training find? For least squares, gradient descent from zero with a sufficiently small fixed step selects the solution of minimum Euclidean norm.
- **[32. Transformers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn)**. Attention averages values using weights computed from queries and keys. Positional information lets the model distinguish different orders of the same tokens.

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
| [Units](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#map) | 39, in ten parts (the Preliminaries and Parts I to IX), each with five stages: Learn, Play, Prove, Quiz, Sources |
| Notes | 191 sections with 220 numbered definitions, theorems, propositions, lemmas, settings, examples and remarks, and 127 proofs or proof ideas |
| Why it matters | a line under every definition and theorem in the notes, every glossary term and every formula: the question it answers, or what goes wrong without it |
| Labeled equations | braces under the parts of the displayed equations, each with a few words on what that part is or does |
| [Figures](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#figures) | 40 figures you operate, with 119 missions that are ticked off when you find the phenomenon |
| Clips | 60 short animated clips: 52 in the units' notes (every unit has at least one) and one per lineage on the Generations page, each with captions you can read along and a transcript that jumps to its moment |
| Key ideas | the key idea of each of the 191 sections, highlighted under its title and listed in the unit's outline, with a "Key ideas only" view to skim a unit |
| Study pet | Relu, a small neuron whose smile is a ReLU: review cards for key ideas and terms on a spaced schedule, a notebook for questions, next steps, progress and the term's dates with your own deadlines |
| [Focus room](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#focus) | a timer with breaks, lofi beats and ambient sounds made live in the browser, a focus mode without menus, and reading comfort settings |
| Diagrams in the notes | 145 interactive diagrams and graphs, next to the definitions, theorems and equations they illustrate; each says what it plots, with the formula and current values, and has a live readout of the numbers |
| Reading the plots | every plot has a title, and every figure a "How to read this plot" box: the axes in words, what each curve and color stands for, and what the plot shows |
| Videos | 97 videos at the end of the units' notes, chosen because they show the ideas visually |
| [Tables](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables) | 38 comparison and connection tables, each in its unit and all on the Tables page, including a live table of generalization bounds for a network you set up |
| [Concept web](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#web) | 282 definitions, results, methods and ideas, and 467 links that say how one leads to another, as a graph you can explore |
| At the frontier | at the end of every unit's notes, two or three short notes on how its ideas are used in current research, and three for each lineage of the Generations page: 105 notes, each naming its paper, 93 papers in all |
| [Generations](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations) | 8 lineages, from classifiers and optimizers to network architectures and generative models, with 119 methods and 124 arrows: a map of each by generation and branch, what every step kept, changed, gained and cost, and a side-by-side comparison of any two methods |
| [Cheat sheet](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet) | the outline on two printed pages, and the Preliminaries and Parts V to IX on one more page each, also available as a [PDF](cheatsheet.pdf) |
| Problems | 71 longer problems with worked solutions |
| Quiz | 173 multiple-choice questions that check themselves and explain the answer |
| [Library](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#library) | 403 checked links: 285 books, notes, surveys, papers, courses and one code repository, and 118 videos |
| Reference | a [glossary](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#glossary) of 263 terms, each with its symbol and defining equation where it has one, clickable wherever the terms appear; and a [formula sheet](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#sheet) of 147 statements with their conditions |

Reading and working through everything is about 50 hours: 14 for the outline's units, 6 for the Preliminaries, 5 each
for Parts V, VI and VII, 4 for Part VIII, 7 for Part IX, 2 for the Generations page and 1 for the notes at the frontier.

### Units and the course outline

Each unit title opens that chapter’s **Learn** page in the tutorial on my website.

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

### [Part V: beyond the outline](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@beyond)

The department's outline lists the topics of Parts I to IV. Part V adds four units it does not list, as a projection
of what such a course may also touch, chosen from the instructor's research. Jun Liu holds a Canada Research Chair in
Hybrid Systems and Control; he co-wrote a book on model-based reinforcement learning, and his recent papers learn
Lyapunov functions with physics-informed networks that solve Zubov's equation, verify them with SMT solvers (the
LyZNet tool), and compute controllers by policy iteration with such networks. The course may not cover any of this.

- **[15. Architectures and their symmetries](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn)** · convolution and translation equivariance, residual networks,
  vanishing and exploding gradients in recurrent networks and the LSTM, self-attention, and graph networks with the
  Weisfeiler-Leman limit.
- **[16. Networks as dynamical systems](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn)** · residual networks as Euler steps, Lyapunov functions and the Lyapunov
  equation, physics-informed networks, learning Lyapunov functions from Zubov's equation, and barrier functions as
  safety filters.
- **[17. Reinforcement learning and optimal control](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn)** · Markov decision processes, the Bellman contraction and value
  iteration, policy gradients, the deadly triad, the linear-quadratic regulator, and policy iteration for nonlinear
  optimal control.
- **[18. Robustness and verification](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn)** · adversarial examples, Lipschitz certificates, interval bound propagation,
  exact verification with mixed-integer programs and why it is NP-complete, and checking learned controllers.

Each has the same five stages as the other units, with 4 or 5 diagrams in the notes, a figure under Play with three
missions, problems, a quiz, sources and videos. On the map, Part V sits under the other four; the Course page says why
these topics were chosen and where they could fit in a term.

### [Part VI: further topics](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@further)

Part VI adds four more units that are not tied to the instructor's research: topics that most courses and recent
textbooks on the theory of deep learning now cover, each answering a question that Parts I to IV leave open. Like
Part V, they are this guide's choice, not the course's.

- **[19. Infinite width and the neural tangent kernel](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn)** · kernels and random features, the neural tangent kernel and
  training in function space, why the kernel of a wide network stays fixed, convergence of gradient descent on wide
  networks, and lazy training against feature learning.
- **[20. The implicit bias of gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn)** · the closest interpolant, the maximum-margin limit on separable data
  and its 1/log t rate, mirror descent, diagonal linear networks and the scale of initialization, and why large
  steps select flat minima.
- **[21. Initialization and normalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-learn)** · the variance and gradient recursions of a random deep network, the He and
  Glorot scales, order, chaos and the edge of chaos, batch and layer normalization, and scale invariance.
- **[22. Generative models and diffusion](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn)** · maximum likelihood and normalizing flows, the evidence lower bound and
  variational autoencoders, the optimal discriminator of a GAN, scores, Langevin dynamics and denoising score
  matching, and the forward and reverse processes of diffusion models.

Each has the same five stages, with 4 or 5 diagrams in the notes, a figure under Play with three missions, problems,
a quiz, sources and videos. The figures are computed in the page: a network that is trained next to its
linearization, the interpolants of gradient descent and of a diagonal network, signals and gradients through 40 random
layers, and 2,000 particles sampled by running a diffusion backward. The Course page says why these topics were
chosen and where they fit.

### [Preliminaries](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@prelim)

Five units come before Part I, on the machine learning that the outline takes for granted. They skip linear algebra
and calculus.

- **[P1. Probability for learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn)** · probability spaces and σ-algebras, random variables and expectation,
  conditioning, Gaussians, and the inequalities the generalization bounds use.
- **[P2. Linear models and maximum likelihood](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn)** · least squares, maximum likelihood and where the losses come from,
  logistic and softmax regression, and features.
- **[P3. Bias, variance and model selection](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn)** · under- and overfitting, the bias-variance decomposition, ridge
  and lasso, cross-validation and early stopping.
- **[P4. Classical methods](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn)** · nearest neighbors, decision trees, bagging and random forests, boosting, and which to use
  when.
- **[P5. Unsupervised learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-learn)** · principal components, k-means, Gaussian mixtures and the EM algorithm, and
  autoencoders.

### [Part VII: advanced topics](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@advanced)

Part VII goes further than Parts V and VI while staying general:

- **[23. Mean-field networks and feature learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn)** · the NTK and mean-field scalings, units as particles and the
  Wasserstein gradient flow, convexity in the distribution of units, the maximal update parametrization, and what
  learned features buy over kernels.
- **[24. Random matrices, PCA in high dimensions and benign overfitting](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn)** · the Marchenko-Pastur law, the BBP
  transition, ridge and ridgeless regression in high dimensions, and the effective-rank conditions for benign
  overfitting.
- **[25. Adaptive optimizers and schedules](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn)** · preconditioning, AdaGrad and its regret, RMSProp, Adam and AdamW and
  when Adam fails, and learning-rate schedules, noise and batch size on a noisy quadratic.
- **[26. Scaling laws](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-learn)** · power laws in size, data and compute, compute-optimal allocation, where power laws come
  from, and how to fit and extrapolate them.

### [Part VIII: algorithmic approximation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@algorithmic)

Part VIII follows a newer line of work, by Kratsios and co-authors and in the o-minimal literature, that measures
what a network costs by algorithmic complexity instead of smoothness.

- **[27. Definable networks and o-minimality](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn)** · o-minimal structures, cell decomposition and uniform finiteness,
  Pfaffian functions, which activations are definable (with the formats of their Pfaffian chains), why one sine unit
  has infinite VC-dimension while every definable architecture has finite sample complexity, and the
  Kurdyka–Łojasiewicz inequality.
- **[28. Circuits and algorithms as networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn)** · circuits, their size and depth, Boolean gates and comparators as exact
  ReLU units, the theorem that compiles a circuit into a network, min-plus algebra with shortest paths and sorting
  networks, and power iteration, Newton steps and ODE solvers as deep networks.
- **[29. Regularity, adaptivity and complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn)** · why fixed-size tame networks are not universal and superexpressive
  activations are not tame, rates for Hölder, Besov and analytic targets, graded knots and nonlinear approximation,
  and a square root against a Brownian path: the same smoothness, very different costs.

Each Part VII and VIII unit has the same five stages, with diagrams in the notes, a figure under Play with three
missions, problems, a quiz, sources and videos. The Course page says why these topics were chosen and where they fit
in a term.

### [Part IX: neural network families](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@families)

Unit 15 gives each architecture one section. Part IX gives each family a unit of its own, with the theory behind
what it is good and bad at:

- **[30. Convolutional networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn)** · the convolution theorem and frequency responses, the receptive field of a stack and
  why its effective part grows only like the square root of the depth, strides and aliasing, Mallat's scattering
  transform and stability to deformations, and group convolutions with what equivariance buys in samples.
- **[31. Recurrent networks and state space models](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn)** · backpropagation through time and gates, recurrent networks as
  universal computers and what finite precision leaves of that, linear recurrences as convolutions and the curse of
  memory, the HiPPO-LegS recurrence with a full proof, S4 and selective (Mamba) state space models, and parallel
  scans.
- **[32. Transformers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn)** · attention as a kernel smoother and a modern Hopfield network, rotary position embeddings,
  why pure attention collapses tokens together and what skip connections and layer normalization do about it,
  in-context learning as gradient descent and induction heads, and the limits of fixed-depth transformers, chain of
  thought and linear attention as a recurrence.
- **[33. Graph neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn)** · message passing and why sum aggregation is injective on multisets while mean and max
  are not, the Weisfeiler–Leman limit and how to go past it, spectral filters and the GCN as a low-pass filter,
  oversmoothing and personalized PageRank, and oversquashing with curvature and rewiring.
- **[34. Neural operators](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn)** · learning maps between function spaces and discretization invariance, the universal
  approximation theorem for operators, DeepONet and its reconstruction bound, Fourier neural operators and zero-shot
  super-resolution, the curse of parametric complexity, and physics-informed operator learning.

Each has the same five stages, with two or three diagrams in the notes, a figure under Play with three missions,
problems, a quiz, sources and videos. The figures are computed in the page: a filter you design tap by tap, a fixed
and a selective state space model recalling a marked token, gradient descent run by a stack of linear attention
layers, propagation on a graph from too little smoothing to too much, and a Fourier layer trained on one grid and
tested on another. The [pacing note for Part IX](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@families) suggests which units to read first.

### Pages

| Page | What you can do |
|---|---|
| **[Map](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#map)** | Follow the course outline or jump to any of the 39 units. |
| **[Concept web](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#web)** | Explore how definitions and results connect. Start with [the three errors](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#web@excess) or [the descent lemma](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#web@descent-lemma). |
| **[Generations](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations)** | Trace a method through its predecessors. Try [Adam](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@optimizers-adam) or [the vision transformer](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@classifiers-vit). |
| **[Figures](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#figures)** | Choose from 40 interactive figures or try [gradient descent on a quadratic](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-play). |
| **[Review](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#review)** | Answer five random questions from the entire guide or one part. |
| **[Library](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#library)** | Search the readings and videos by topic, source type, or unit. |
| **[Glossary](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#glossary)** | Look up a term, its symbol, and the section where it is defined. |
| **[Formulas](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#sheet)** | Check a formula, the conditions it needs, and why it matters. |
| **[Cheat sheet](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet)** | Review the main results, [proof techniques](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@proofs), and [common mistakes](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@pitfalls). |
| **[Tables](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables)** | Compare results side by side or [test six bounds on the same network](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@bounds-live). |
| **[Course](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course)** | Find the Waterloo course description, schedule, and links to the official listings. |
| **[Progress](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#progress)** | Check your level, points, badges, and progress in each unit. |
| **[Focus room](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#focus)** | Set a study timer, schedule breaks, and adjust the reading settings. |

<details>
<summary>Open a specific activity, video list, or research section for any of the 39 units</summary>

Click a unit title to open its notes. **Play** opens the interactive figures, **Prove** the problems and worked solutions, **Quiz** the questions, and **Sources** the readings. **Watch** goes straight to the videos. **Research** goes to *At the frontier*.

| Unit | Activities and resources |
|---|---|
| [P1. Probability for learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn@frontier) |
| [P2. Linear models and maximum likelihood](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn@frontier) |
| [P3. Bias, variance and model selection](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn@frontier) |
| [P4. Classical methods](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn@frontier) |
| [P5. Unsupervised learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-learn@frontier) |
| [1. The learning problem](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn@frontier) |
| [2. Neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn@frontier) |
| [3. Universal approximation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn@frontier) |
| [4. Rates of approximation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn@frontier) |
| [5. Benefits of depth](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn@frontier) |
| [6. The curse of dimensionality](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn@frontier) |
| [7. Gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@frontier) |
| [8. Acceleration](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn@frontier) |
| [9. Stochastic gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn@frontier) |
| [10. Saddle points](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn@frontier) |
| [11. Uniform convergence and VC-dimension](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn@frontier) |
| [12. Rademacher complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn@frontier) |
| [13. PAC-Bayes bounds](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn@frontier) |
| [14. Rethinking generalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn@frontier) |
| [15. Architectures and their symmetries](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn@frontier) |
| [16. Networks as dynamical systems](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn@frontier) |
| [17. Reinforcement learning and optimal control](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn@frontier) |
| [18. Robustness and verification](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn@frontier) |
| [19. Infinite width and the neural tangent kernel](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn@frontier) |
| [20. The implicit bias of gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn@frontier) |
| [21. Initialization and normalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-learn@frontier) |
| [22. Generative models and diffusion](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn@frontier) |
| [23. Mean-field networks and feature learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn@frontier) |
| [24. Random matrices, PCA in high dimensions and benign overfitting](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn@frontier) |
| [25. Adaptive optimizers and schedules](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn@frontier) |
| [26. Scaling laws](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-learn@frontier) |
| [27. Definable networks and o-minimality](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn@frontier) |
| [28. Circuits and algorithms as networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn@frontier) |
| [29. Regularity, adaptivity and complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn@frontier) |
| [30. Convolutional networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn@frontier) |
| [31. Recurrent networks and state space models](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn@frontier) |
| [32. Transformers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn@frontier) |
| [33. Graph neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn@frontier) |
| [34. Neural operators](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn) | [Play](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-play) · [Prove](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-prove) · [Quiz](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-quiz) · [Sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-sources) · [Watch](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn@videos) · [Research](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn@frontier) |

</details>

<details>
<summary>Jump to any of the 46 topics on the interactive cheat sheet</summary>

| Part | Cheat sheet topics |
|---|---|
| Across the course | [Which tool, when](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@which) · [Numbers to know](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@numbers) · [Common mistakes](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@pitfalls) · [Proof techniques](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@proofs) |
| Preliminaries | [Probability](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@prob) · [Linear models and likelihood](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@linmod) · [Bias, variance and model choice](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@bvsel) · [Classical methods](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@classic) · [Unsupervised learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@unsup) |
| I. Foundations | [Risk and the three errors](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@risk) · [Hoeffding’s inequality](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@hoeffding) · [Networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@nets) · [Backpropagation and symmetries](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@backprop) |
| II. Approximation | [Density](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@density) · [Rates](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@rates) · [Depth](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@depth) · [Dimension and Barron](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@curse) |
| III. Optimization | [Conditions](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@conditions) · [Gradient descent with η = 1/L](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@gd) · [Acceleration](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@accel) · [Stochastic gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@sgd) · [Saddle points](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@saddles) |
| IV. Generalization | [Finite classes and VC-dimension](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@vc) · [Rademacher complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@rademacher) · [PAC-Bayes](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@pacbayes) · [Rethinking generalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@rethinking) |
| V. Beyond the outline | [Architectures](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@arch) · [Dynamics and certificates](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@dyn) · [Reinforcement learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@rl) · [Verification](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@verify) |
| VI. Further topics | [Wide networks and kernels](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@wide) · [Implicit bias](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@bias) · [Initialization and normalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@initnorm) · [Generative models](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@gen) |
| VII. Advanced topics | [Mean-field networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@meanf) · [Random matrices](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@rmtx) · [Adaptive optimizers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@adapt) · [Scaling laws](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@scal) |
| VIII. Algorithmic approximation | [Definable networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@tame) · [Circuits as networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@circ) · [Regularity and complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@regul) |
| IX. Neural network families | [Convolutional networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@cnnx) · [Recurrences and state spaces](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@seqx) · [Transformers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@trfx) · [Graph neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@gnnx) · [Neural operators](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@opx) |

</details>

<details>
<summary>Open any of the 38 comparison tables</summary>

| Part | Comparison tables |
|---|---|
| Across the course | [The four parts at a glance](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@parts) · [Assumptions and where they are used](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@assumptions) · [Pairs that are easy to confuse](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@confusable) · [Rates and the cost of one more digit](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@rates) |
| Preliminaries | [Classical methods and networks side by side](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@classical) |
| I. Foundations | [Risks and errors](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@risks) · [Loss functions](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@losses) · [The inequalities behind the bounds](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@concentration) |
| II. Approximation | [Activation functions](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@activations) · [Approximation results side by side](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@approx-results) · [What an assumption on the target buys](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@approx-ladder) · [One hidden layer against many](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@depth-width) |
| III. Optimization | [Conditions on the loss and what they give](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@conditions) · [First-order methods side by side](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@methods) · [Stochastic gradient descent in its settings](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@sgd-variants) · [Kinds of stationary points](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@stationary) · [Guarantees for escaping saddles](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@saddle-escape) · [When are local minima good enough?](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@landscape) |
| IV. Generalization | [How the complexity measures lead to one another](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@complexity-links) · [Choices of prior and posterior](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@pacbayes-cases) · [Measures of complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@complexity) · [Generalization bounds for neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@nn-bounds) · [Bounds side by side for one network (interactive)](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@bounds-live) · [Below, at and above the interpolation threshold](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@regimes) |
| V. Beyond the outline | [Architectures and the structure they build in](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@architectures) · [Ways to check a network on a whole region](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@verifiers) |
| VI. Further topics | [What decides the answer when many parameters fit the data](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@bias) · [Five ways to learn a distribution](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@generative) |
| VII. Advanced topics | [Three ways to make a network wide](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@widenets) · [Optimizers side by side](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@optimizers) |
| VIII. Algorithmic approximation | [Definable activations and their Pfaffian formats](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@definable) · [What gates and algorithms cost as ReLU networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@compile) · [What accuracy ε costs, from rough to analytic targets](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@rate-regimes) |
| IX. Neural network families | [What each convolutional operation keeps](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@cnn-layers) · [Sequence models by cost and memory](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@sequence-models) · [What each part of a transformer does](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@transformer-parts) · [Three limits of message passing](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@gnn-limits) · [Ways to learn the solutions of PDEs](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@operator-learners) |

</details>

**Course notes on the additional parts**

[Preliminaries](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@prelim) · [Part V](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@beyond) · [Part VI](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@further) · [Part VII](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@advanced) · [Part VIII](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@algorithmic) · [Part IX](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#course@families)

**Generations by topic**

[Classifiers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@classifiers) · [Optimizers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@optimizers) · [Network architectures](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@networks) · [Generative models](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@generative) · [Training ingredients](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@ingredients) · [Generalization theory](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@generalization) · [Approximation theory](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@approximation) · [Reinforcement learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@rl)

The search box in the top bar finds units, sections, glossary terms, tables, sources, and methods on the Generations page.

### Why it matters

Every definition and theorem in the notes ends with a line headed **Why it matters**: the question it answers, the
problem it solves, or what would go wrong without it. The same lines appear under each glossary term, on each card
of a clickable term, and under each statement of the formula sheet. Each one links to a node in the [concept web](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#web), such as [the descent lemma](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#web@descent-lemma).

### Labeled equations

Most displayed equations, in the notes, the worked solutions and the formula sheet, have braces under (or over)
their parts, each labeled with what that part is or does: in the descent lemma, the tangent plane and the curvature
term; in the VC bound, the training error, the complexity term and the confidence term; in the evidence
lower bound, the ELBO and the gap. Equations inside quiz questions have none, so that the labels do not give the
answer away. Abbreviations are spelled out where they first appear and in the glossary; PAC, for example, stands for
*probably approximately correct*: with probability at least 1 − δ over the sample, the risk is within ε of what the
bound says (Valiant, 1984).

### [Concept web](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#web)

The Concept web page draws the course as a graph: 282 definitions, results, methods and ideas, joined by 467 links
that say how one leads to another: builds on, implies, bounds, is compared with, is a case of, leads to. Concepts of
the same part sit together, and those of the same unit closer still. Drag to move; zoom with the + and − buttons, a
pinch, or Ctrl (Cmd on a Mac) and the scroll wheel. Select a concept, by click or by Tab and Enter, for a panel with
what it says, why it matters, the section that teaches it, its glossary terms and formula, and its connections
grouped by kind, each of which jumps to the next concept. The arrow keys move to the nearest concept in that
direction. Filters by part and kind and a search narrow the picture, and a list view shows the same content as text.

### [Generations](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations)

The Generations page follows eight lineages through their generations: **[classifiers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@classifiers)** (Fisher's discriminant to
tabular foundation models), **[optimizers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@optimizers)** (Newton and Cauchy to Shampoo, Sophia and Muon), **[network architectures](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@networks)**
(the threshold neuron to state-space models and neural operators), **[generative models](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@generative)** (Boltzmann machines to
consistency models and flow matching), **[training ingredients](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@ingredients)** (activations, initializations, normalizations,
regularizers and scaling rules), **[generalization theory](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@generalization)** (VC dimension to double descent and scaling laws),
**[approximation theory](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@approximation)** (Weierstrass to tame and algorithmic approximation) and **[reinforcement learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@rl)** (value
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
at that method. [Adam on the optimizer map](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#generations@optimizers-adam) is one example. On a narrow screen the map scrolls sideways,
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
research now, each naming its paper. A few examples: exchangeability, from [P1](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn@frontier), behind conformal guarantees for
generated text; the three errors of Unit [1](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn@frontier) in the scaling laws that size language models, and test-time compute;
momentum orthogonalized in Muon (Unit [8](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn@frontier)); PAC-Bayes compression bounds that are non-vacuous for language models
(Unit [13](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn@frontier)); policy gradients with a group baseline in the training of reasoning models (Unit [17](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn@frontier)); verifiers that won
every international verification competition since 2021 (Unit [18](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn@frontier)); diffusion models for proteins, weather and text
(Unit [22](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn@frontier)); Shampoo and SOAP (Unit [25](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn@frontier)); graph networks and neural operators that forecast the weather (Units [33](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn@frontier) and [34](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn@frontier)). For example, compare [the research notes on gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@frontier) with the papers listed under *At the frontier* in [Unit 7’s sources](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-sources). On the Generations page each lineage gets
**Where it is heading** after its cards. In the Library, **At the frontier** shows only these papers, each tagged,
and the search finds the notes by their words.

### [Cheat sheet](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet)

The [Cheat sheet](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet) page condenses the course into 46 blocks: definitions, theorems and rates in the notation of the
notes, [which tool to use when](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@which), [numbers to know](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@numbers), [common mistakes](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@pitfalls) and [proof techniques](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#cheatsheet@proofs), each block with links to the
sections it comes from. **Print or save as PDF** prints the fourteen units of the outline on the two sides of one
letter or A4 sheet, and the Preliminaries and Parts V to IX on one more page each, in light colors whatever the theme. The [PDF](cheatsheet.pdf) is ready to print.

### Videos

Each unit ends with one to four videos, 97 in all. For example, open [Watch in Unit 2](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn@videos) for backpropagation or [Watch in Unit 32](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn@videos) for attention. Among them are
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

### [What each figure plots, and what you can change](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#figures)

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

### [Tables](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables)

38 tables put the results of the course side by side or show how its ideas lead to one another. Each one sits in the
unit where its topic is taught (numbered Table 7.1 and so on), and all of them are on the **[Tables](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables)** page, where
they can be filtered by kind (side by side, connections, live), by part and by a search. Among them:

- across the course: [the four parts at a glance](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@parts), [the assumptions and where they are used](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@assumptions), and [pairs that are easy to confuse](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@confusable);
- Part I: [risks and errors](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@risks), [loss functions](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@losses), [the inequalities behind the bounds](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@concentration);
- Part II: [activation functions](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@activations), [approximation results side by side](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@approx-results) (setting, targets, error, size for accuracy ε),
  [what an assumption on the target buys](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@approx-ladder), [one hidden layer against many](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@depth-width);
- Part III: [conditions on the loss and what they give](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@conditions), [rates and what one more digit costs](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@rates), [first-order methods](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@methods),
  [SGD in its settings](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@sgd-variants), [kinds of stationary points](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@stationary), [escaping saddles](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@saddle-escape), [landscapes](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@landscape);
- Part IV: [how the complexity measures lead to one another](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@complexity-links), [choices of prior and posterior](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@pacbayes-cases), [measures of complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@complexity), [generalization bounds for neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@nn-bounds), and [the regimes around the interpolation threshold](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@regimes);
- Part V: [architectures and the structure they build in](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@architectures), and [the ways to check a network on a whole region](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@verifiers), from
  attacks to complete verifiers;
- Part VI: [what decides the answer when many parameters fit the data](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@bias), and [five ways to learn a distribution](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@generative);
- the Preliminaries: [the classical methods side by side](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@classical);
- Part VII: [wide networks in their three regimes](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@widenets), and [the optimizers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@optimizers) with their updates, state and failure modes;
- Part VIII: [the activations](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@definable) with the o-minimal structure each is definable in and its Pfaffian format, [what gates and algorithms cost as ReLU networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@compile), and [what accuracy costs from continuous to analytic targets](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@rate-regimes);
- Part IX: [what each convolutional operation keeps](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@cnn-layers) (symmetry, receptive field, frequencies), [sequence models by cost and memory](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@sequence-models), [what each part of a transformer does](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@transformer-parts), [three limits of message passing](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@gnn-limits) with their remedies, and [ways to learn the solutions of PDEs](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@operator-learners).

One table is live: **[Bounds side by side for one network](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#tables@bounds-live)** (Unit 14, section 14.5). Set the number of examples n,
the weights W, the layers L, the bits per weight, the training error, the norms over the margin, and the distance
from initialization and noise level of a PAC-Bayes posterior, or load a preset such as ResNet-50 on ImageNet. The
table then shows six bounds with their complexity terms, the bound on the risk, a bar against 1, and whether each
says anything. Constants in the VC-dimension are set to 1, as in the notes.

Each row ends with the numbers of the sections it comes from; select one to open the notes there. Terms in the
tables are clickable like everywhere else. On a phone a table scrolls sideways inside its frame, with its first
column fixed.

### [Clickable definitions](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#glossary)

The first time a defined term appears in a section, quiz question, problem or figure, it is underlined with dots.
Click it, or focus it and press Enter, for a card with the definition, the symbol the notes use for it (for
example R(f), κ or Π_H(n)), its defining equation, and a link to the section that defines
it. Terms inside a card open their own cards, with a way back; Escape or a click outside closes it. On a phone the
card opens at the bottom of the screen. You can look up all 263 terms in the [glossary](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#glossary).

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

## [The focus room](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#focus)

Select the headphones button in the top bar for the controls, or [open the focus room](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#focus) to see the timer and settings together.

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

## [Progress and points](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#progress)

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

## Mathematical reference

Choose a number below to jump to a unit in this README. Click the unit title to open the chapter on my website, or expand the list under the title to see the statements, explanations, terms, and formulas here. The section links take you to the corresponding notes, including proofs and worked examples where available.

The statements and explanations follow the field guide, with a few assumptions made explicit so you can read each result on its own. For example, **Lemma 7.2** is the second numbered statement in Unit 7. It appears in [Section 7.1](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@descent). Units 1 to 14 follow the Waterloo outline. P1 to P5 cover the background, and Units 15 to 34 go further.

The 220 numbered entries include 30 definitions, 77 theorems, 91 propositions, 7 lemmas, 1 corollary, 7 settings, 4 examples and 3 remarks. The reference also includes the 263 glossary terms and 147 entries from the formula sheet. Notation is local to each unit. For example, $`L`$ can denote the number of layers or a smoothness constant.

| Part | Units |
|---|---|
| Preliminaries | [P1](#unit-p1-probability-for-learning) · [P2](#unit-p2-linear-models-and-maximum-likelihood) · [P3](#unit-p3-bias-variance-and-model-selection) · [P4](#unit-p4-classical-methods) · [P5](#unit-p5-unsupervised-learning) |
| I. Foundations | [1](#unit-1-the-learning-problem) · [2](#unit-2-neural-networks) |
| II. Approximation | [3](#unit-3-universal-approximation) · [4](#unit-4-rates-of-approximation) · [5](#unit-5-benefits-of-depth) · [6](#unit-6-the-curse-of-dimensionality) |
| III. Optimization | [7](#unit-7-gradient-descent) · [8](#unit-8-acceleration) · [9](#unit-9-stochastic-gradient-descent) · [10](#unit-10-saddle-points) |
| IV. Generalization | [11](#unit-11-uniform-convergence-and-vc-dimension) · [12](#unit-12-rademacher-complexity) · [13](#unit-13-pac-bayes-bounds) · [14](#unit-14-rethinking-generalization) |
| V. Beyond the outline | [15](#unit-15-architectures-and-their-symmetries) · [16](#unit-16-networks-as-dynamical-systems) · [17](#unit-17-reinforcement-learning-and-optimal-control) · [18](#unit-18-robustness-and-verification) |
| VI. Further topics | [19](#unit-19-infinite-width-and-the-neural-tangent-kernel) · [20](#unit-20-the-implicit-bias-of-gradient-descent) · [21](#unit-21-initialization-and-normalization) · [22](#unit-22-generative-models-and-diffusion) |
| VII. Advanced topics | [23](#unit-23-mean-field-networks-and-feature-learning) · [24](#unit-24-random-matrices-pca-in-high-dimensions-and-benign-overfitting) · [25](#unit-25-adaptive-optimizers-and-schedules) · [26](#unit-26-scaling-laws) |
| VIII. Algorithmic approximation | [27](#unit-27-definable-networks-and-o-minimality) · [28](#unit-28-circuits-and-algorithms-as-networks) · [29](#unit-29-regularity-adaptivity-and-complexity) |
| IX. Neural network families | [30](#unit-30-convolutional-networks) · [31](#unit-31-recurrent-networks-and-state-space-models) · [32](#unit-32-transformers) · [33](#unit-33-graph-neural-networks) · [34](#unit-34-neural-operators) |

### [Unit P1. Probability for learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn)

What does conditioning tell us about the best prediction we can make with the information we have?

<details>
<summary>11 numbered entries · 11 terms · 4 formulas</summary>

**[P1.1 Probability spaces and σ-algebras](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn@spaces)**

The **Borel σ-algebra** on Euclidean space is generated by its open sets. Measurability means that a question about the output, such as whether it lies in a ball, pulls back to an event in the original space.

**Definition P1.1 (σ-algebra).** Let $`\Omega`$ be a set. A collection $`\mathcal F`$ of subsets of $`\Omega`$ is a **σ-algebra** if it contains $`\Omega`$, is closed under complements ($`A\in\mathcal F\Rightarrow\Omega\setminus A\in\mathcal F`$) and is closed under countable unions ($`A_1,A_2,\ldots\in\mathcal F\Rightarrow\bigcup_iA_i\in\mathcal F`$). The pair $`(\Omega,\mathcal F)`$ is a **measurable space**, and the sets in $`\mathcal F`$ are its **events**.

*Why it matters.* If we know the probabilities of events, we also want to ask whether an event fails or whether any event in a sequence occurs. Closure under complements and countable unions makes both questions meaningful. On a countable space the full power set is one possible choice.

**Definition P1.2 (probability space).** A **probability measure** on $`(\Omega,\mathcal F)`$ is a function $`\mathbb P:\mathcal F\to[0,1]`$ with $`\mathbb P(\Omega)=1`$ that is countably additive: $`\mathbb P\bigl(\bigcup_iA_i\bigr)=\sum_i\mathbb P(A_i)`$ for disjoint $`A_1,A_2,\ldots\in\mathcal F`$. The triple $`(\Omega,\mathcal F,\mathbb P)`$ is a **probability space**. A **random variable** is a function $`X:\Omega\to\mathbb R^d`$ that is measurable, $`X^{-1}(B)\in\mathcal F`$ for every Borel set $`B`$, and its **distribution** is

$`\displaystyle P_X(B)=\mathbb P\bigl(X^{-1}(B)\bigr)=\mathbb P(X\in B).`$

*Why it matters.* Every risk, sample and bound in the guide is built on it: the data distribution $`\mathcal D`$ is the distribution of a random pair, and a sample is $`n`$ independent draws.

**Example P1.3 (the σ-algebra of a partition).** If $`\Omega`$ is split into $`k`$ blocks $`B_1,\dots,B_k`$, the σ-algebra they generate consists of the $`2^k`$ unions of blocks. A function on $`\Omega`$ is measurable with respect to it exactly when it is constant on each block. A random variable that takes $`k`$ values generates such a σ-algebra, with the blocks $`\{X=\text{value}\}`$.

*Why it matters.* It makes "information" concrete: knowing which block you are in decides exactly the events that are unions of blocks. Conditional expectations given a partition are block averages.

**[P1.2 Expectation, variance and independence](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn@expectation)**

The **covariance matrix** is $`\mathbb E[(X-\mathbb EX)(X-\mathbb EX)^\top]`$. Its diagonal gives the variances. The other entries measure how pairs of coordinates vary together.

**Definition P1.4 (variance and covariance).** For $`X`$ with $`\mathbb EX^2<\infty`$ the **variance** is

$`\displaystyle \mathrm{Var}\,X=\mathbb E(X-\mathbb EX)^2=\mathbb EX^2-(\mathbb EX)^2,`$

and the **covariance** of $`X`$ and $`Y`$ is $`\mathrm{Cov}(X,Y)=\mathbb E\bigl[(X-\mathbb EX)(Y-\mathbb EY)\bigr]`$. For a random vector, the **covariance matrix** $`\Sigma=\mathbb E\bigl[(X-\mathbb EX)(X-\mathbb EX)^\top\bigr]`$ is symmetric and positive semidefinite.

*Why it matters.* The second moment is what most of the guide controls: the noise of stochastic gradients, the fluctuation of an empirical risk, the spread of random features.

**Proposition P1.5 (the variance of an average).** If $`X_1,\dots,X_n`$ are uncorrelated with common mean $`\mu`$ and variance $`\sigma^2`$, then the sample mean $`\bar X=\frac1n\sum_iX_i`$ satisfies

$`\displaystyle \mathbb E\bar X=\mu,\qquad\mathrm{Var}\,\bar X=\frac{\sigma^2}n.`$

*Why it matters.* The $`1/\sqrt n`$ in every generalization bound and the noise reduction of a mini-batch both come from it.

**[P1.3 Conditioning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn@conditioning)**

For $`\mathbb P(B)>0`$, **conditional probability** is $`\mathbb P(A\mid B)=\mathbb P(A\cap B)/\mathbb P(B)`$. For a countable partition into positive-probability events $`B_i`$, the **law of total probability** gives $`\mathbb P(A)=\sum_i\mathbb P(A\mid B_i)\mathbb P(B_i)`$. **Bayes' rule** divides the $`i`$th summand by this total to give $`\mathbb P(B_i\mid A)`$ when $`\mathbb P(A)>0`$.

**Definition P1.6 (conditional expectation).** Let $`\mathbb E|Y|<\infty`$ and let $`\mathcal G\subseteq\mathcal F`$ be a σ-algebra. The **conditional expectation** $`\mathbb E[Y\mid\mathcal G]`$ is the $`\mathcal G`$-measurable random variable $`Z`$, unique up to events of probability zero, with

$`\displaystyle \mathbb E\bigl[Z\,\mathbf 1_A\bigr]=\mathbb E\bigl[Y\,\mathbf 1_A\bigr]\qquad\text{for every }A\in\mathcal G.`$

For a random variable $`X`$, $`\mathbb E[Y\mid X]=\mathbb E[Y\mid\sigma(X)]`$, which is a function $`g(X)`$ of $`X`$.

*Why it matters.* It defines conditioning on events of probability zero, which every continuous model needs, and it is the target of regression.

**Proposition P1.7 (the conditional expectation is the best predictor).** If $`\mathbb EY^2<\infty`$ and $`g^\star(X)=\mathbb E[Y\mid X]`$, then for every $`g`$ with $`\mathbb Eg(X)^2<\infty`$

$`\displaystyle \mathbb E\bigl(Y-g(X)\bigr)^2=\mathbb E\bigl(g^\star(X)-g(X)\bigr)^2+\mathbb E\bigl(Y-g^\star(X)\bigr)^2,`$

so $`g^\star`$ minimizes the mean squared error.

*Why it matters.* It says what learning with the squared loss estimates, and it splits the error into the part a better model can remove and the noise that no model can.

**[P1.4 Gaussians and the central limit theorem](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn@gaussians)**

A scalar Gaussian $`X\sim\mathcal N(\mu,\sigma^2)`$ has mean $`\mu`$ and variance $`\sigma^2`$. The central limit theorem describes the scale at which a sample mean has a nondegenerate limit.

**Definition P1.8 (Gaussian vector).** A random vector $`X\in\mathbb R^d`$ is **Gaussian** if every linear combination $`a\cdot X`$ is a real Gaussian, allowing variance zero. It is then determined by its mean $`\mu`$ and covariance $`\Sigma`$, written $`\mathcal N(\mu,\Sigma)`$, and when $`\Sigma`$ is invertible it has the density

$`\displaystyle p(x)=(2\pi)^{-d/2}\det(\Sigma)^{-1/2}\,\exp\Bigl(-\tfrac12(x-\mu)^\top\Sigma^{-1}(x-\mu)\Bigr).`$

*Why it matters.* Gaussians are the one family closed under affine maps and sums, which is why random initializations, noise models and the limits of wide networks are all Gaussian.

**Theorem P1.9 (central limit theorem).** Let $`X_1,X_2,\ldots`$ be independent and identically distributed with mean $`\mu`$ and variance $`\sigma^2\in(0,\infty)`$. Then for every $`t`$

$`\displaystyle \mathbb P\Bigl(\frac{\sqrt n\,(\bar X_n-\mu)}\sigma\le t\Bigr)\longrightarrow\Phi(t),`$

where $`\Phi`$ is the distribution function of $`\mathcal N(0,1)`$.

*Why it matters.* It explains why fluctuations of averages are of order $`\sigma/\sqrt n`$ and nearly Gaussian, the shape that Hoeffding's inequality then guarantees for every $`n`$.

**[P1.5 Tail bounds and the law of large numbers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn@tails)**

Apply Markov's inequality to $`(X-\mu)^2`$ to get **Chebyshev's inequality**, $`\mathbb P(|X-\mu|\ge t)\le\mathrm{Var}(X)/t^2`$ for $`t>0`$. This turns a variance calculation into a bound on the probability of a large error.

**Proposition P1.10 (Markov's inequality).** If $`X\ge0`$ and $`t>0`$, then

$`\displaystyle \mathbb P(X\ge t)\le\frac{\mathbb EX}t.`$

*Why it matters.* Every tail bound starts here: Chebyshev applies it to the square, Hoeffding and Chernoff to an exponential, and the union bound is its sum over events.

**Theorem P1.11 (weak law of large numbers).** If $`X_1,X_2,\ldots`$ are uncorrelated with mean $`\mu`$ and variance $`\sigma^2<\infty`$, then for every $`t>0`$

$`\displaystyle \mathbb P\bigl(|\bar X_n-\mu|\ge t\bigr)\le\frac{\sigma^2}{nt^2}\longrightarrow0.`$

*Why it matters.* It is the reason training error says anything about risk for one fixed predictor; Part IV makes the same statement hold for a whole class at once.

**Terms and notation**

- **Central limit theorem.** For independent, identically distributed terms with finite variance, the standardized average $`\sqrt n(\bar X_n-\mu)/\sigma`$ converges in distribution to $`\mathcal N(0,1)`$. $`\mathbb P\bigl(\sqrt n(\bar X_n-\mu)/\sigma\le t\bigr)\to\Phi(t)`$.
- **Conditional expectation.** The best guess of $`Y`$ given the information in a σ-algebra $`\mathcal G`$: the $`\mathcal G`$-measurable variable with the same averages as $`Y`$ over every event of $`\mathcal G`$. Given $`X`$, it is a function $`g(X)`$, and it minimizes the mean squared error.
- **Expectation.** The average of a random variable under $`\mathbb P`$, $`\mathbb EX=\int X\,d\mathbb P`$: a weighted sum for finitely many values, a limit of such sums in general. It is linear whatever the dependence between the variables. $`\mathbb E(aX+bY)=a\,\mathbb EX+b\,\mathbb EY`$.
- **Gaussian vector.** A random vector all of whose linear combinations are Gaussian. It is determined by its mean and covariance, stays Gaussian under affine maps, and its uncorrelated coordinates are independent. $`AX+b\sim\mathcal N(A\mu+b,\,A\Sigma A^\top)`$.
- **Independence.** Events $`A`$ and $`B`$ are independent if $`\mathbb P(A\cap B)=\mathbb P(A)\mathbb P(B)`$; random variables are independent if every event about one is independent of every event about the other. Independent variables are uncorrelated, not conversely. $`\mathbb P(A\cap B)=\mathbb P(A)\,\mathbb P(B)`$.
- **Law of large numbers.** Averages of independent copies converge to the mean. The weak law follows from Chebyshev's inequality: $`\mathbb P(|\bar X_n-\mu|\ge t)\le\sigma^2/(nt^2)`$. $`\mathbb P\bigl(|\bar X_n-\mu|\ge t\bigr)\le\frac{\sigma^2}{nt^2}\to0`$.
- **Markov's inequality.** For a nonnegative random variable, $`\mathbb P(X\ge t)\le\mathbb EX/t`$. Applied to $`(X-\mathbb EX)^2`$ it gives Chebyshev's inequality, $`\mathbb P(|X-\mathbb EX|\ge t)\le\mathrm{Var}\,X/t^2`$. $`\mathbb P(X\ge t)\le\frac{\mathbb EX}t`$.
- **Probability space.** A set $`\Omega`$ of outcomes, a σ-algebra $`\mathcal F`$ of events, and a probability measure $`\mathbb P`$: a countably additive function from $`\mathcal F`$ to $`[0,1]`$ with $`\mathbb P(\Omega)=1`$. $`\mathbb P\Bigl(\bigcup_iA_i\Bigr)=\sum_i\mathbb P(A_i)\ \text{for disjoint }A_i`$.
- **Random variable.** A measurable function $`X:\Omega\to\mathbb R^d`$: the preimage of every Borel set is an event, so $`\mathbb P(X\in B)`$ is defined. Its distribution is $`P_X(B)=\mathbb P(X\in B)`$, and $`\sigma(X)`$ is the information it carries. $`X^{-1}(B)\in\mathcal F\ \text{for every Borel }B`$.
- **Variance and covariance.** The variance is the mean squared deviation from the mean; the covariance measures how two variables move together. The covariance matrix of a random vector is symmetric and positive semidefinite.
- **σ-algebra.** A family of events containing the entire sample space and closed under complements and countable unions. Which events belong to it describes what can be observed.

**Formulas and conditions**

**Variance of an average.** $`X_1,\dots,X_n`$ uncorrelated with variance $`\sigma^2`$. The standard deviation falls like $`1/\sqrt n`$.

$`\displaystyle \mathrm{Var}\,\bar X=\frac{\sigma^2}n`$

**Best predictor.** $`\mathbb EY^2<\infty`$. The regression function of Unit 1.

$`\displaystyle \mathbb E(Y-g(X))^2=\mathbb E\bigl(\mathbb E[Y\mid X]-g(X)\bigr)^2+\mathbb E\bigl(Y-\mathbb E[Y\mid X]\bigr)^2`$

**Central limit theorem.** Independent, identically distributed, variance $`\sigma^2\in(0,\infty)`$. Says what fluctuations look like, not a bound for a given $`n`$.

$`\displaystyle \frac{\sqrt n\,(\bar X_n-\mu)}\sigma\ \xrightarrow{\ d\ }\ \mathcal N(0,1)`$

**Markov and Chebyshev.** No other assumption. Tails of order $`1/t`$ and $`1/t^2`$; compare Hoeffding's $`e^{-2nt^2}`$ for bounded terms.

$`\displaystyle \mathbb P(X\ge t)\le\frac{\mathbb EX}t,\qquad\mathbb P(|X-\mathbb EX|\ge t)\le\frac{\mathrm{Var}\,X}{t^2}`$

[Back to the reference](#mathematical-reference) · [Open Unit P1](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-probability-learn)

</details>

### [Unit P2. Linear models and maximum likelihood](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn)

Why do Gaussian errors lead to least squares and binary labels to a logistic loss?

<details>
<summary>8 numbered entries · 4 terms · 4 formulas</summary>

**[P2.1 Least squares](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn@ls)**

The **design matrix** $`X`$ has row $`x_i^\top`$ for example $`i`$. Its column space contains the vectors of predictions that a linear model can make on this sample.

**Proposition P2.1 (the normal equations).** A vector $`\hat w`$ minimizes $`\frac12\|Xw-y\|^2`$ if and only if

$`\displaystyle X^\top\bigl(y-X\hat w\bigr)=0,\qquad\text{that is}\qquad X^\top X\,\hat w=X^\top y.`$

If $`X`$ has rank $`d`$, the minimizer is unique, $`\hat w=(X^\top X)^{-1}X^\top y`$, and the fitted values $`X\hat w=Hy`$ with $`H=X(X^\top X)^{-1}X^\top`$, the orthogonal projection onto the column space of $`X`$.

*Why it matters.* It is the one learning problem solved in closed form, and every later unit uses it as a reference: kernels, double descent, implicit bias, benign overfitting.

**[P2.2 Maximum likelihood](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn@mle)**

A **statistical model** specifies a family of conditional distributions $`p_\theta(y\mid x)`$. Fitting by likelihood asks which parameter makes the observed responses most plausible given the inputs.

**Definition P2.2 (maximum likelihood).** The **maximum likelihood estimate** maximizes the likelihood of independent examples, or equivalently minimizes the average negative log-likelihood

$`\displaystyle \hat\theta\in\arg\min_\theta\ \frac1n\sum_{i=1}^n-\log p_\theta(y_i\mid x_i).`$

*Why it matters.* It turns a probabilistic model into an empirical risk, and so explains where the common losses come from: squared, logistic and cross-entropy.

**Proposition P2.3 (Gaussian noise gives least squares).** If $`y_i=w\cdot x_i+\varepsilon_i`$ with $`\varepsilon_i\sim\mathcal N(0,\sigma^2)`$ independent, then

$`\displaystyle -\log p_{w,\sigma}(y\mid X)=\frac1{2\sigma^2}\|y-Xw\|^2+\frac n2\log(2\pi\sigma^2),`$

so the maximum likelihood estimate of $`w`$ is the least squares solution, and that of $`\sigma^2`$ is the mean squared residual $`\|y-X\hat w\|^2/n`$.

*Why it matters.* It justifies the squared loss of Unit 1 as a noise model, and says what to change when the noise is not Gaussian.

**[P2.3 Logistic regression](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn@logistic)**

For $`y_i\in\{0,1\}`$ let $`\sigma(z)=1/(1+e^{-z})`$. The negative log-likelihood is $`L(w)=\sum_i[\log(1+e^{w\cdot x_i})-y_iw\cdot x_i]`$.

**Proposition P2.4 (the logistic loss is convex).** The gradient and the Hessian of $`L`$ are

$`\displaystyle \begin{gathered} \nabla L(w)=\sum_i\bigl(\sigma(w\cdot x_i)-y_i\bigr)x_i, \\ \nabla^2L(w)=\sum_i\sigma(w\cdot x_i)\bigl(1-\sigma(w\cdot x_i)\bigr)x_ix_i^\top\succeq0, \end{gathered}`$

so $`L`$ is convex, and $`\tfrac14X^\top X`$-smooth: gradient descent with step $`\eta\le4/\lambda_{\max}(X^\top X)`$ converges at the rate of Unit 7.

*Why it matters.* The Hessian is a sum of positive semidefinite matrices. This certifies convexity, but a finite minimizer can still fail to exist, as the next result shows.

**Proposition P2.5 (separable data has no maximum likelihood estimate).** If some $`w^\star`$ separates the data, $`w^\star\cdot x_i>0`$ when $`y_i=1`$ and $`w^\star\cdot x_i<0`$ when $`y_i=0`$, then $`L(cw^\star)\to0`$ as $`c\to\infty`$, while $`L(w)>0`$ for every $`w`$. The infimum is not attained, and gradient descent sends $`\|w_t\|`$ to infinity.

*Why it matters.* Training a classifier to zero loss means the weights never converge. Which direction they take is the implicit bias of Unit 20; a penalty restores a finite answer.

**[P2.4 Many classes: softmax and cross-entropy](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn@softmax)**

The **logits** $`z_j`$ are the scores before normalization. Adding the same constant to every logit leaves the probabilities unchanged.

**Definition P2.6 (softmax regression).** **Softmax regression** models

$`\displaystyle \mathbb P(y=k\mid x)=\mathrm{softmax}(z)_k=\frac{e^{z_k}}{\sum_{j=1}^Ke^{z_j}},\qquad z_k=w_k\cdot x,`$

and its negative log-likelihood is the **cross-entropy loss** $`\ell(z,y)=-\log\mathrm{softmax}(z)_y=-z_y+\log\sum_je^{z_j}`$.

*Why it matters.* Softmax turns scores into class probabilities. Cross-entropy penalizes a small probability for the observed class, which explains why a confidently wrong prediction costs so much.

**Proposition P2.7 (the gradient of the cross-entropy).** For $`p=\mathrm{softmax}(z)`$ and the one-hot vector $`e_y`$ of the true class,

$`\displaystyle \nabla_z\,\ell(z,y)=p-e_y,`$

and $`\ell`$ is convex in $`z`$, hence in the weights $`w_1,\dots,w_K`$.

*Why it matters.* It is the error signal that backpropagation starts from in every classifier, and it is the same rule as for least squares and logistic regression.

**[P2.5 From linear models to networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn@features)**

**Proposition P2.8 (a Gaussian prior gives ridge regression).** In the Gaussian linear model $`y=Xw+\varepsilon`$, $`\varepsilon\sim\mathcal N(0,\sigma^2 I)`$, with the prior $`w\sim\mathcal N(0,\tau^2I)`$, the maximum a posteriori estimate minimizes

$`\displaystyle \frac1{2\sigma^2}\|y-Xw\|^2+\frac1{2\tau^2}\|w\|^2,\qquad\text{so}\qquad\hat w=\Bigl(X^\top X+\tfrac{\sigma^2}{\tau^2}I\Bigr)^{-1}X^\top y.`$

*Why it matters.* It reads the most common regularizer, weight decay, as a belief that weights are small, the same belief that the priors of PAC-Bayes in Unit 13 encode.

**Terms and notation**

- **Cross-entropy.** The loss $`-\log p_y`$ of a predicted distribution $`p`$ on the observed class $`y`$: the negative log-likelihood of a categorical model. Its gradient in the logits is $`p-e_y`$. $`\ell(z,y)=-z_y+\log\sum_je^{z_j}`$.
- **Least squares.** Choosing the weights of a linear model to minimize $`\frac12\|Xw-y\|^2`$. The minimizers solve the normal equations $`X^\top Xw=X^\top y`$, and the fitted values are the orthogonal projection of $`y`$ onto the column space of $`X`$. $`X^\top X\,\hat w=X^\top y`$.
- **Maximum likelihood.** Estimating the parameters of a model by maximizing the probability of the observed data, or equivalently minimizing the average negative log-likelihood. It is minimum KL divergence to the data, and with Gaussian noise it is least squares. $`\hat\theta\in\arg\min_\theta\frac1n\sum_i-\log p_\theta(y_i\mid x_i)`$.
- **Softmax.** The map from $`K`$ scores (logits) to probabilities $`e^{z_k}/\sum_je^{z_j}`$. Softmax regression is a linear model followed by a softmax, trained by the cross-entropy loss. $`\mathrm{softmax}(z)_k=\frac{e^{z_k}}{\sum_je^{z_j}}`$.

**Formulas and conditions**

**Normal equations.** $`X`$ of rank $`d`$. The residual is orthogonal to every feature.

$`\displaystyle X^\top X\,\hat w=X^\top y,\qquad X\hat w=X(X^\top X)^{-1}X^\top y`$

**Logistic loss: gradient and Hessian.** Labels in $`\{0,1\}`$. Convex and $`\frac14X^\top X`$-smooth; no minimizer on separable data.

$`\displaystyle \begin{gathered} \nabla L(w)=\sum_i\bigl(\sigma(w\cdot x_i)-y_i\bigr)x_i, \\ \nabla^2L(w)=\sum_i\sigma_i(1-\sigma_i)x_ix_i^\top\succeq0 \end{gathered}`$

**Cross-entropy gradient.** $`p=\mathrm{softmax}(z)`$; Hessian $`\mathrm{diag}(p)-pp^\top\succeq0`$.

$`\displaystyle \nabla_z\bigl(-\log\mathrm{softmax}(z)_y\bigr)=p-e_y`$

**Gaussian prior and ridge.** Noise $`\mathcal N(0,\sigma^2)`$, prior $`w\sim\mathcal N(0,\tau^2I)`$.

$`\displaystyle \hat w_{\mathrm{MAP}}=\Bigl(X^\top X+\tfrac{\sigma^2}{\tau^2}I\Bigr)^{-1}X^\top y`$

[Back to the reference](#mathematical-reference) · [Open Unit P2](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-linear-learn)

</details>

### [Unit P3. Bias, variance and model selection](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn)

Why can a closer fit to the training data give a worse prediction on the next sample?

<details>
<summary>7 numbered entries · 6 terms · 5 formulas</summary>

**[P3.1 Underfitting and overfitting](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn@fit)**

A model **underfits** when it misses structure even in the training sample. **Overfitting** shows up when improved training performance fails to carry over to fresh data. Compare models on the same validation set.

**Proposition P3.1 (richer classes fit the sample better).** If $`\mathcal F_1\subseteq\mathcal F_2`$, then on every sample

$`\displaystyle \min_{f\in\mathcal F_2}\hat R_n(f)\le\min_{f\in\mathcal F_1}\hat R_n(f).`$

*Why it matters.* It is why training error cannot choose a model, and why every capacity measure of Part IV is needed: the gap between training and test error grows with the class.

**[P3.2 The bias-variance decomposition](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn@decomp)**

Fix $`x`$ and write a new response as $`y=f(x)+\varepsilon`$, with independent mean-zero noise of variance $`\sigma^2`$. **Bias** is $`\mathbb E\hat f(x)-f(x)`$. **Variance** measures how much the fitted prediction changes if we draw a new training set.

**Proposition P3.2 (the bias-variance decomposition).**

$`\displaystyle \mathbb E\bigl(\hat f(x)-y\bigr)^2=\sigma^2+\bigl(\mathbb E\hat f(x)-f(x)\bigr)^2+\mathrm{Var}\,\hat f(x),`$

where the expectations are over the training sample and the test noise.

*Why it matters.* Repeating the fit on fresh samples separates systematic error from sensitivity to the sample. Making a class richer can reduce the first term we can control while increasing the second.

**[P3.3 Ridge and lasso](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn@ridge)**

Write the singular value decomposition as $`X=\sum_jd_j u_jv_j^\top`$, with positive singular values in decreasing order. The ridge objective adds $`\lambda\|w\|^2/2`$ to the half sum of squared errors.

**Proposition P3.3 (ridge in the singular value basis).**

$`\displaystyle \begin{gathered} \hat w_\lambda=\sum_j\frac{d_j}{d_j^2+\lambda}(u_j\cdot y)\,v_j, \\  X\hat w_\lambda=\sum_j\frac{d_j^2}{d_j^2+\lambda}(u_j\cdot y)\,u_j. \end{gathered}`$

Directions in which the data vary a lot ($`d_j^2\gg\lambda`$) are kept; directions with little variation ($`d_j^2\ll\lambda`$) are suppressed. The **effective number of parameters** is $`\sum_jd_j^2/(d_j^2+\lambda)`$, which falls from the rank of $`X`$ to 0 as $`\lambda`$ grows.

*Why it matters.* It shows exactly how a penalty trades variance for bias: by damping the weak directions in which least squares divides by almost zero.

**Proposition P3.4 (soft thresholding).** If $`X^\top X=I`$, the lasso $`\min_w\frac12\|Xw-y\|^2+\lambda\|w\|_1`$ has the solution

$`\displaystyle \hat w_j=\mathrm{sign}(z_j)\max\bigl(|z_j|-\lambda,0\bigr),\qquad z=X^\top y,`$

so every coefficient smaller than $`\lambda`$ in size is set to zero, and the others are moved toward zero by $`\lambda`$.

*Why it matters.* An $`\ell_1`$ penalty selects variables as well as shrinking them, the same preference for sparse solutions that small initializations give diagonal networks in Unit 20.

**[P3.4 Validation and cross-validation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn@cv)**

Choose **hyperparameters**, such as the penalty or the width, with a validation set or cross-validation. Keep the **test set** separate to estimate performance after making that choice.

**Definition P3.5 (k-fold cross-validation).** Split the sample into $`k`$ folds of nearly equal size. For each fold, fit on the other $`k-1`$ and compute the error on the held-out fold. The **cross-validation error** is the average of the $`k`$ held-out errors; with $`k=n`$ it is **leave-one-out** cross-validation.

*Why it matters.* It is how hyperparameters are chosen in practice, with data the fit has not seen, and the reason a separate test set must stay untouched.

**Proposition P3.6 (leave-one-out for ridge without refitting).** Let $`S=X(X^\top X+\lambda I)^{-1}X^\top`$, so the ridge fit is $`\hat y=Sy`$, and let $`\hat y^{(-i)}_i`$ be the prediction at $`x_i`$ of the ridge fit computed without example $`i`$. Then

$`\displaystyle y_i-\hat y^{(-i)}_i=\frac{y_i-\hat y_i}{1-S_{ii}}.`$

*Why it matters.* It makes cross-validation free for linear smoothers, and shows that leverage, how much a point pulls its own fit, is what training error hides.

**[P3.5 Early stopping as regularization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn@early)**

**Proposition P3.7 (early stopping filters like ridge).** Gradient descent on $`\frac12\|Xw-y\|^2`$ from $`w_0=0`$ with step $`\eta<2/d_1^2`$ gives after $`t`$ steps

$`\displaystyle Xw_t=\sum_j\bigl(1-(1-\eta d_j^2)^t\bigr)(u_j\cdot y)\,u_j,`$

a shrinkage factor that, like ridge's $`d_j^2/(d_j^2+\lambda)`$, is close to 1 when $`\eta td_j^2\gg1`$ and close to $`\eta td_j^2`$ when $`\eta td_j^2\ll1`$. Stopping at step $`t`$ acts like ridge with $`\lambda\approx1/(\eta t)`$.

*Why it matters.* The number of training steps is a regularizer. In deep learning, where explicit penalties are weak, much of the regularization comes from how long and how training runs.

**Terms and notation**

- **Bias-variance decomposition.** The expected squared test error at a point is noise plus the squared bias of the average model plus the variance of the model across training samples. Richer models trade bias for variance. $`\mathbb E(\hat f(x)-y)^2=\sigma^2+\bigl(\mathbb E\hat f(x)-f(x)\bigr)^2+\mathrm{Var}\,\hat f(x)`$.
- **Cross-validation.** Estimating test error by holding out each of $`k`$ folds in turn, fitting on the rest and averaging the held-out errors; leave-one-out when $`k=n`$. Used to choose hyperparameters such as a penalty or a degree.
- **Early stopping.** Stopping gradient descent before it converges, chosen on validation data. On least squares from zero it shrinks each direction by $`1-(1-\eta d^2)^t`$, much like ridge with $`\lambda\approx1/(\eta t)`$. $`1-(1-\eta d^2)^t\approx\frac{d^2}{d^2+1/(\eta t)}`$.
- **Lasso.** Least squares with an $`\ell_1`$ penalty $`\lambda\|w\|_1`$. It sets small coefficients exactly to zero: for an orthonormal design it soft-thresholds the least squares coefficients. $`\hat w_j=\mathrm{sign}(z_j)\max(|z_j|-\lambda,0)`$.
- **Overfitting.** Fitting the noise of the training sample: low training error, high test error, because the model is flexible enough to follow the particular points. Underfitting is the opposite: a model too simple to capture the signal.
- **Ridge regression.** Least squares with a penalty $`\lambda\|w\|^2`$: $`\hat w=(X^\top X+\lambda I)^{-1}X^\top y`$. It is the MAP estimate under a Gaussian prior, shrinks every direction of the data, and trades variance for bias. $`\hat w_\lambda=(X^\top X+\lambda I)^{-1}X^\top y`$.

**Formulas and conditions**

**Bias-variance decomposition.** $`y=f(x)+\varepsilon`$, test noise independent of the sample. Expectations over the sample and the noise.

$`\displaystyle \mathbb E\bigl(\hat f(x)-y\bigr)^2=\sigma^2+\bigl(\mathbb E\hat f(x)-f(x)\bigr)^2+\mathrm{Var}\,\hat f(x)`$

**Ridge in the SVD basis.** $`X=\sum_jd_ju_jv_j^\top`$.

$`\displaystyle \begin{gathered} X\hat w_\lambda=\sum_j\frac{d_j^2}{d_j^2+\lambda}(u_j\cdot y)\,u_j, \\ \mathrm{df}(\lambda)=\sum_j\frac{d_j^2}{d_j^2+\lambda} \end{gathered}`$

**Soft thresholding.** Orthonormal design $`X^\top X=I`$, penalty $`\lambda\|w\|_1`$.

$`\displaystyle \hat w_j=\mathrm{sign}(z_j)\max\bigl(|z_j|-\lambda,0\bigr),\qquad z=X^\top y`$

**Leave-one-out for ridge.** Least squares ($`\lambda=0`$) and ridge. No refitting needed.

$`\displaystyle y_i-\hat y^{(-i)}_i=\frac{y_i-\hat y_i}{1-S_{ii}},\qquad S=X(X^\top X+\lambda I)^{-1}X^\top`$

**Early stopping and ridge.** Least squares from $`w_0=0`$, $`\eta<2/d_1^2`$; factors per singular direction.

$`\displaystyle 1-(1-\eta d^2)^t\ \approx\ \frac{d^2}{d^2+1/(\eta t)}`$

[Back to the reference](#mathematical-reference) · [Open Unit P3](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-biasvar-learn)

</details>

### [Unit P4. Classical methods](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn)

How do neighbors, trees and ensembles make predictions, and when does averaging help?

<details>
<summary>5 numbered entries · 5 terms · 4 formulas</summary>

**[P4.1 Nearest neighbors and the Bayes classifier](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn@knn)**

For binary labels, $`\eta(x)=\mathbb P(Y=1\mid X=x)`$. The **$`k`$-nearest-neighbor rule** takes a majority vote among the $`k`$ closest training inputs. Universal consistency means that the risk converges to the Bayes risk for every distribution in the stated setting.

**Proposition P4.1 (the Bayes classifier).** The classifier $`h^\star(x)=\mathbf 1[\eta(x)\ge\frac12]`$ minimizes $`\mathbb P(h(X)\ne Y)`$ over all classifiers, and its error is the Bayes risk of Unit 1 for the 0-1 loss,

$`\displaystyle R^\star=\mathbb E\min\bigl(\eta(X),1-\eta(X)\bigr).`$

*Why it matters.* It is the target every classifier approximates and the floor no classifier beats: what remains when the labels themselves are uncertain.

**Theorem P4.2 (Cover and Hart).** If $`\eta`$ is continuous and the inputs lie in a separable metric space, the risk of the one-nearest-neighbor rule tends, as $`n\to\infty`$, to a limit $`R_{1\mathrm{NN}}`$ with

$`\displaystyle R^\star\le R_{1\mathrm{NN}}\le2R^\star(1-R^\star).`$

*Why it matters.* Even if the nearest input is extremely close, its label can still be noisy. The factor of two quantifies the price of taking just one neighbor in the binary case.

**[P4.2 Decision trees](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn@trees)**

**Definition P4.3 (impurity and the greedy split).** For a node holding a set of examples in which a fraction $`p`$ belongs to class 1, the **Gini impurity** is $`G=2p(1-p)`$. A split into a left part (fraction $`\pi_L`$ of the node, impurity $`G_L`$) and a right part ($`\pi_R`$, $`G_R`$) has

$`\displaystyle \Delta G=G-\bigl(\pi_LG_L+\pi_RG_R\bigr),`$

and a tree is grown greedily: at each node, choose the coordinate and threshold with the largest $`\Delta G`$, and stop at a maximum depth or when the node is pure.

*Why it matters.* Trees are the piecewise constant counterpart of piecewise linear ReLU networks, and the building block of the strongest methods for tabular data.

**[P4.3 Bagging and random forests](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn@bagging)**

**Bagging** averages predictors fitted to bootstrap samples. A random forest also varies the candidate features at each split to make the trees less correlated.

**Proposition P4.4 (the variance of an average of correlated predictors).** If $`f_1,\dots,f_B`$ each have variance $`\sigma^2`$ and every pair has correlation $`\rho\ge0`$, then

$`\displaystyle \mathrm{Var}\Bigl(\frac1B\sum_{b=1}^Bf_b\Bigr)=\rho\sigma^2+\frac{(1-\rho)\sigma^2}B.`$

*Why it matters.* It explains bagging and random forests, and also why ensembles of networks trained from different seeds help only as much as the networks disagree.

**[P4.4 Boosting](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn@boosting)**

For AdaBoost on labels in $`\{-1,1\}`$, $`\varepsilon_t`$ is the weighted error of $`h_t`$ and $`\alpha_t=\tfrac12\log((1-\varepsilon_t)/\varepsilon_t)`$ when $`0<\varepsilon_t<1/2`$. **Gradient boosting** instead fits the next learner to the negative loss gradient at the current predictions.

**Theorem P4.5 (the training error of AdaBoost).** With $`\varepsilon_t=\frac12-\gamma_t`$, the combined classifier $`H=\mathrm{sign}\bigl(\sum_{t=1}^T\alpha_th_t\bigr)`$ satisfies

$`\displaystyle \frac1n\sum_i\mathbf 1[H(x_i)\ne y_i]\le\prod_{t=1}^T2\sqrt{\varepsilon_t(1-\varepsilon_t)}\le\exp\Bigl(-2\sum_{t=1}^T\gamma_t^2\Bigr).`$

*Why it matters.* Weak learners that each beat chance by a little combine into a strong one. Boosting is gradient descent in a space of functions, and its success after zero training error was the first margin story in learning.

**[P4.5 Choosing a method](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn@choose)**

Compare candidate methods on validation data. Local structure, sample size and label noise affect which rule performs best.

**Terms and notation**

- **Bayes classifier.** The classifier that predicts the more likely class at every input, $`h^\star(x)=\mathbf 1[\eta(x)\ge\frac12]`$ with $`\eta(x)=\mathbb P(Y=1\mid X=x)`$. It attains the Bayes risk for the 0-1 loss. $`R^\star=\mathbb E\min\bigl(\eta(X),1-\eta(X)\bigr)`$.
- **Boosting.** Combining weak learners one after another, each trained to correct the current ensemble: AdaBoost reweights the examples, gradient boosting fits the negative gradient of the loss. Training error falls exponentially when every weak learner beats chance. $`\text{training error}\le\exp\Bigl(-2\sum_t\gamma_t^2\Bigr)`$.
- **Decision tree.** A predictor that asks a sequence of questions "is $`x_j\le s`$?" and predicts a constant in each leaf: a piecewise constant function on boxes. Grown greedily by the largest drop in impurity; its depth is its capacity. $`\Delta G=G-\bigl(\pi_LG_L+\pi_RG_R\bigr),\quad G=2p(1-p)`$.
- **Nearest neighbors.** The rule that predicts the majority label among the $`k`$ training points closest to the input. One neighbor is asymptotically within a factor 2 of the Bayes risk; with $`k\to\infty`$ and $`k/n\to0`$ the rule is universally consistent.
- **Random forest.** An average of deep trees, each grown on a bootstrap sample with a random subset of coordinates tried at each split. Bagging lowers the variance; the random coordinates lower the correlation between trees, which sets the floor of that variance. $`\mathrm{Var}\Bigl(\frac1B\sum_bf_b\Bigr)=\rho\sigma^2+\frac{(1-\rho)\sigma^2}B`$.

**Formulas and conditions**

**Bayes classifier.** $`\eta(x)=\mathbb P(Y=1\mid X=x)`$. No classifier does better.

$`\displaystyle h^\star(x)=\mathbf 1\bigl[\eta(x)\ge\tfrac12\bigr],\qquad R^\star=\mathbb E\min\bigl(\eta(X),1-\eta(X)\bigr)`$

**Cover and Hart.** $`\eta`$ continuous, inputs in a separable metric space, two classes.

$`\displaystyle R^\star\le R_{1\mathrm{NN}}\le2R^\star(1-R^\star)`$

**Averaging correlated predictors.** Each $`f_b`$ has variance $`\sigma^2`$, every pair correlation $`\rho`$.

$`\displaystyle \mathrm{Var}\Bigl(\frac1B\sum_{b=1}^Bf_b\Bigr)=\rho\sigma^2+\frac{(1-\rho)\sigma^2}B`$

**AdaBoost training error.** $`\varepsilon_t=\frac12-\gamma_t`$ the weighted error of round $`t`$, vote $`\alpha_t=\frac12\ln\frac{1-\varepsilon_t}{\varepsilon_t}`$.

$`\displaystyle \frac1n\sum_i\mathbf 1[H(x_i)\ne y_i]\le\prod_t2\sqrt{\varepsilon_t(1-\varepsilon_t)}\le e^{-2\sum_t\gamma_t^2}`$

[Back to the reference](#mathematical-reference) · [Open Unit P4](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-classical-learn)

</details>

### [Unit P5. Unsupervised learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-learn)

What do we learn by keeping the directions of largest variance or by looking for clusters?

<details>
<summary>4 numbered entries · 6 terms · 4 formulas</summary>

**[P5.1 Principal components](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-learn@pca)**

Center the observations and put $`\hat\Sigma=X^\top X/n`$. Order its eigenvalues from largest to smallest. Projection onto the first $`k`$ eigenvectors keeps the largest possible share of the variance.

**Theorem P5.1 (principal components).** The unit vector $`v`$ that maximizes the variance of the projections $`v\cdot x_i`$ is a top eigenvector of $`\hat\Sigma`$:

$`\displaystyle \max_{\|v\|=1}\frac1n\sum_i(v\cdot x_i)^2=\max_{\|v\|=1}v^\top\hat\Sigma v=\lambda_1.`$

More generally, the $`k`$-dimensional subspace that keeps the most variance, equivalently the one closest to the points in mean squared distance, is spanned by the top $`k`$ eigenvectors, and the mean squared distance to it is $`\lambda_{k+1}+\dots+\lambda_d`$. In terms of the singular value decomposition $`X=\sum_j\sigma_ju_jv_j^\top`$, the best approximation of $`X`$ of rank $`k`$ in the Frobenius norm is $`\sum_{j\le k}\sigma_ju_jv_j^\top`$ (Eckart and Young, 1936).

*Why it matters.* It is the first thing to try on any data set: it compresses, denoises, and shows how many directions carry the signal. It is also the linear baseline that autoencoders, and the random-matrix spectra of later units, are compared with.

**[P5.2 k-means](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-learn@kmeans)**

Lloyd's algorithm alternates assignment to the closest center and replacement of each nonempty cluster's center by its mean. $`W`$ is the sum of squared distances to the assigned centers. **$`k`$-means++** chooses new centers with probability proportional to the squared distance to the closest center already chosen.

**Proposition P5.2 (Lloyd's algorithm never increases the objective).** With fixed tie breaking and no empty clusters, neither step of Lloyd's algorithm increases $`W`$, so $`W`$ converges, and since there are finitely many assignments the algorithm stops after finitely many steps, at an assignment that neither step can improve.

*Why it matters.* It is the simplest example of alternating minimization: two easy subproblems whose alternation always makes progress but can stop short of the global optimum. EM and many training loops share that shape.

**[P5.3 Gaussian mixtures and EM](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-learn@mixtures)**

**Theorem P5.3 (EM never decreases the likelihood).** Each iteration of EM satisfies $`\sum_i\log p_{\theta_{t+1}}(x_i)\ge\sum_i\log p_{\theta_t}(x_i)`$.

*Why it matters.* Latent variables make likelihoods hard to maximize directly. EM turns the problem into a sequence of fits with the latent variables filled in by their posterior, and the same bound is the starting point of variational autoencoders.

**[P5.4 Autoencoders and PCA](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-learn@autoencoders)**

**Proposition P5.4 (a linear autoencoder learns the principal subspace).** For linear maps $`E\in\mathbb R^{k\times d}`$ and $`D\in\mathbb R^{d\times k}`$ and centered data with $`\lambda_k>\lambda_{k+1}`$, the minimum of

$`\displaystyle \sum_{i=1}^n\|x_i-DEx_i\|^2`$

is $`n(\lambda_{k+1}+\dots+\lambda_d)`$, and it is attained exactly when $`DE`$ is the orthogonal projection onto the span of the top $`k`$ principal components (Baldi and Hornik, 1989).

*Why it matters.* It shows what a network learns in the simplest case, a known answer, and that its parameters are determined only up to symmetries. Nonlinear and variational autoencoders are measured against it.

**Terms and notation**

- **Autoencoder.** A network trained to reproduce its input through a narrow middle layer: an encoder to a short code and a decoder back. A linear autoencoder learns the principal subspace; nonlinear ones learn curved representations. $`\min_{E,D}\sum_i\|x_i-D(E(x_i))\|^2`$.
- **EM algorithm.** Expectation-maximization: for a model with latent variables, alternate computing their posterior under the current parameters (the E-step) and maximizing the expected log-likelihood under that posterior (the M-step). It is coordinate ascent on the evidence lower bound, so the likelihood never decreases. $`r_{ij}=\frac{\pi_j\mathcal N(x_i;\mu_j,\Sigma_j)}{\sum_l\pi_l\mathcal N(x_i;\mu_l,\Sigma_l)}`$.
- **Gaussian mixture.** The density $`\sum_j\pi_j\mathcal N(x;\mu_j,\Sigma_j)`$: draw a component $`j`$ with probability $`\pi_j`$, then a point from that Gaussian. It is fitted by EM; with full covariances it models elongated and tilted clusters that k-means cuts across. $`p_\theta(x)=\sum_{j=1}^k\pi_j\,\mathcal N(x;\mu_j,\Sigma_j)`$.
- **k-means.** Clustering by choosing $`k`$ centers and assigning each point to the nearest, to minimize the within-cluster sum of squares. Lloyd's algorithm alternates assigning and averaging and stops at a local minimum; k-means++ picks good starting centers. $`W=\sum_i\|x_i-\mu_{c(i)}\|^2`$.
- **Latent variable.** A variable of a model that is never observed, like the component that produced a point of a mixture or the code of a variational autoencoder. Its posterior given the data is what the E-step of EM computes and the encoder of a VAE approximates.
- **Principal components.** The eigenvectors of the sample covariance $`\hat\Sigma`$, in order of their eigenvalues. The first is the direction of largest variance; the top $`k`$ span the $`k`$-dimensional subspace closest to the data in mean squared distance, and the error is the sum of the remaining eigenvalues. $`\max_{\|v\|=1}v^\top\hat\Sigma v=\lambda_1`$.

**Formulas and conditions**

**Principal components.** Centered data, $`\hat\Sigma=\frac1nX^\top X`$ with eigenvalues $`\lambda_1\ge\dots\ge\lambda_d`$. The top eigenvectors attain both.

$`\displaystyle \begin{gathered}\max_{\|v\|=1}v^\top\hat\Sigma v=\lambda_1\\\min_{\dim V=k}\frac1n\sum_i\|x_i-\Pi_Vx_i\|^2=\lambda_{k+1}+\dots+\lambda_d\end{gathered}`$

**Eckart and Young.** $`X=\sum_j\sigma_ju_jv_j^\top`$, the singular value decomposition. A linear autoencoder reaches the same minimum.

$`\displaystyle \min_{\mathrm{rank}\,B\le k}\|X-B\|_F^2=\sum_{j>k}\sigma_j^2,\quad\text{attained by }\sum_{j\le k}\sigma_ju_jv_j^\top`$

**Lloyd's algorithm.** Neither step increases $`W=\sum_i\|x_i-\mu_{c(i)}\|^2`$; it stops at a local minimum after finitely many steps.

$`\displaystyle c(i)=\arg\min_j\|x_i-\mu_j\|^2,\qquad\mu_j=\frac1{|C_j|}\sum_{i\in C_j}x_i`$

**EM for a Gaussian mixture.** The log-likelihood never decreases (via the ELBO); EM can stop at a local maximum.

$`\displaystyle \begin{gathered}r_{ij}=\frac{\pi_j\mathcal N(x_i;\mu_j,\Sigma_j)}{\sum_l\pi_l\mathcal N(x_i;\mu_l,\Sigma_l)}\\\pi_j=\frac{N_j}n,\quad\mu_j=\frac1{N_j}\sum_ir_{ij}x_i,\quad\Sigma_j=\frac1{N_j}\sum_ir_{ij}(x_i-\mu_j)(x_i-\mu_j)^\top\end{gathered}`$

[Back to the reference](#mathematical-reference) · [Open Unit P5](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-unsupervised-learn)

</details>

### [Unit 1. The learning problem](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn)

How do the sample, the model class and the training algorithm each affect the risk?

<details>
<summary>5 numbered entries · 15 terms · 4 formulas</summary>

**[1.1 Data, loss and risk](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn@risk)**

Take an independent training sample from the distribution $`\mathcal D`$ and evaluate predictions on a fresh draw. For squared loss, assume the response has a finite second moment.

**Data distribution and sample.** Pairs $`(x,y)`$ are independent draws from an unknown distribution $`\mathcal D`$; the sample is $`S=((x_1,y_1),\dots,(x_n,y_n))`$.

*Why it matters.* Learning from examples only makes sense if new data resemble the old. Assuming that every pair, in training or later, comes from the same distribution is the one modeling assumption that lets a sample say anything about the future.

**Loss.** $`\ell(\hat y,y)\ge0`$ says how bad the prediction $`\hat y`$ is when the truth is $`y`$: the squared loss $`(\hat y-y)^2`$, the 0-1 loss $`\mathbf 1[\hat y\ne y]`$.

*Why it matters.* A learning problem needs a way to score predictions. The loss turns "a good prediction" into a number, and its choice decides what the best predictor is: for the squared loss, the conditional mean.

**Bayes risk.** $`R^\star=\inf_fR(f)`$, the infimum over all measurable predictors.

*Why it matters.* No predictor can beat it: noise in the labels sets a floor. Measuring errors from $`R^\star`$ separates what can be improved from what cannot.

**Definition 1.1 (risk).** The **risk** of a predictor $`f`$ is its expected loss on a fresh pair,

$`\displaystyle R(f)=\mathbb E_{(X,Y)\sim\mathcal D}\,\ell(f(X),Y).`$

The **Bayes risk** $`R^\star=\inf_fR(f)`$ is the infimum over all measurable predictors.

*Why it matters.* Training error is observable. Risk asks what would happen on another independent example. The Bayes risk gives the reference value even if no network in our class can attain it.

**Proposition 1.2 (the regression function).** For the squared loss, $`R(f)=\mathbb E\,\bigl(f(X)-f^\star(X)\bigr)^2+R^\star`$, where $`f^\star(x)=\mathbb E[Y\mid X=x]`$. So $`f^\star`$ attains the Bayes risk, and the excess risk of $`f`$ is its squared $`L^2`$ distance to $`f^\star`$.

*Why it matters.* It names the target of regression and turns excess risk into a distance, $`\|f-f^\star\|^2_{L^2}`$. That is what lets approximation theory, which measures distances between functions, speak about risk.

**[1.2 Empirical risk minimization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn@erm)**

Write $`\hat f_{\mathrm{ERM}}`$ for a minimizer of the training loss over $`\mathcal F`$, when one exists. A bound that holds for every member of the class also holds for this data-dependent choice.

**Predictor and hypothesis class.** A predictor is a function $`f`$ on $`\mathcal X`$. The hypothesis class $`\mathcal F`$ is the set of predictors training may return, here the networks of one architecture.

*Why it matters.* Restricting the search to a class is what makes learning possible and analyzable: the class sets how well we can approximate (Part II) and how much we can overfit (Part IV).

**Empirical risk minimization.** Return $`\hat f_{\mathrm{ERM}}\in\arg\min_{f\in\mathcal F}\hat R_n(f)`$.

*Why it matters.* Minimizing the computable proxy is the simplest learning rule, and training a network is an approximate version of it. Its catch, that the chosen predictor looks better on the sample than it is, is what Part IV is about.

**Definition 1.3 (empirical risk).** The **empirical risk** of $`f`$ on $`S`$ is its average loss on the sample,

$`\displaystyle \hat R_n(f)=\frac1n\sum_{i=1}^n\ell(f(x_i),y_i).`$

**Empirical risk minimization** (ERM) over a class $`\mathcal F`$ of predictors returns some $`\hat f_{\mathrm{ERM}}\in\arg\min_{f\in\mathcal F}\hat R_n(f)`$.

*Why it matters.* The risk cannot be computed, but its sample average can. For a predictor fixed in advance it is an unbiased estimate of the risk, which is why minimizing it is the natural thing to try.

**In this course.** $`\mathcal F`$ is the set of functions computed by a neural network of a fixed architecture as its weights vary, and training is a variant of gradient descent on $`\hat R_n`$. Gradient descent need not find an exact minimizer, which is the third source of error below.

**[1.3 The three errors](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn@three)**

**Excess risk and the three errors.** $`R(\hat f)-R^\star`$ = optimization error + generalization error + approximation error.

*Why it matters.* Splitting the excess risk into three terms splits the theory into three questions, one for each later part of the course, each with its own tools.

**Approximation error.** $`\inf_{f\in\mathcal F}R(f)-R^\star`$: how close the best member of the class can get.

*Why it matters.* It depends only on the class, so it asks a pure question about networks: what can they represent? It falls as the network grows. Part II.

**Generalization error.** $`R(\hat f_{\mathrm{ERM}})-\inf_{f\in\mathcal F}R(f)`$: the price of minimizing the empirical risk instead of the risk.

*Why it matters.* This is where a large class hurts: more functions means more ways to fit the sample by chance. Classically it grows with the class and falls with $`n`$. Part IV.

**Optimization error.** $`R(\hat f)-R(\hat f_{\mathrm{ERM}})`$: what the training algorithm loses against an exact empirical minimizer.

*Why it matters.* Training only approximately minimizes a nonconvex loss, so whether, and how fast, it gets close is a question in its own right. Part III.

**Lemma 1.4 (uniform deviations control ERM).** For every class $`\mathcal F`$ and every sample,

$`\displaystyle R(\hat f_{\mathrm{ERM}})-\inf_{f\in\mathcal F}R(f)\;\le\;2\sup_{f\in\mathcal F}\bigl|R(f)-\hat R_n(f)\bigr|.`$

*Why it matters.* Apply the deviation bound once to the chosen predictor and once to a competing predictor. The empirical minimizer wins the comparison on the sample, leaving two deviation terms.

**[1.4 One inequality to carry everywhere](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn@hoeffding)**

**Theorem 1.5 (Hoeffding's inequality).** Let $`Z_1,\dots,Z_n`$ be independent random variables with values in $`[0,1]`$ and let $`\bar Z=\frac1n\sum_iZ_i`$. Then for every $`t>0`$,

$`\displaystyle \mathbb P\bigl(|\bar Z-\mathbb E\bar Z|\ge t\bigr)\le2e^{-2nt^2}.`$

*Why it matters.* It says how fast an average of bounded variables settles at its mean: at rate $`1/\sqrt n`$, with confidence costing only $`\ln(1/\delta)`$. Every generalization bound of Part IV starts from it.

**Example.** A classifier is evaluated on $`n=10{,}000`$ fresh points. With probability at least 0.95 its test error is within $`\sqrt{\ln(40)/20000}\approx0.014`$ of its true risk.

**[1.5 A map of the course](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn@map)**

The approximation term concerns the model class, the optimization term concerns training, and the generalization term concerns the use of a finite sample.

**Terms and notation**

- **Approximation error.** The part of the excess risk due to what the class $`\mathcal F`$ cannot represent. It depends only on the class and falls as the network grows (Part II). $`\inf_{f\in\mathcal F}R(f)-R^\star`$.
- **Bayes risk.** The smallest risk of any measurable predictor. For the squared loss it is attained by the regression function $`f^\star`$. $`R^\star=\inf_fR(f)`$.
- **Data distribution.** The unknown probability distribution on input-output pairs. Every pair, in training or afterward, is an independent draw from it. $`(X,Y)\sim\mathcal D\ \text{on}\ \mathcal X\times\mathcal Y`$.
- **Empirical risk.** The average loss of $`f`$ on the training sample $`S`$. Also called training error or training loss. $`\hat R_n(f)=\frac1n\sum_{i=1}^n\ell(f(x_i),y_i)`$.
- **Empirical risk minimization.** Choosing a predictor in the class $`\mathcal F`$ with the smallest empirical risk. $`\hat f_{\mathrm{ERM}}\in\arg\min_{f\in\mathcal F}\hat R_n(f)`$.
- **Excess risk.** How much worse $`f`$ is than the best possible predictor. It splits into optimization, generalization and approximation errors. For the squared loss it equals $`\mathbb E\,(f(X)-f^\star(X))^2`$. $`R(f)-R^\star`$.
- **Generalization error.** The price of minimizing the empirical risk instead of the true one, also called estimation error. Also used loosely for the gap $`R(\hat f)-\hat R_n(\hat f)`$ between test and training error. $`R(\hat f_{\mathrm{ERM}})-\inf_{f\in\mathcal F}R(f)`$.
- **Hoeffding's inequality.** For $`n`$ independent variables $`Z_i`$ with values in $`[0,1]`$, the mean $`\bar Z`$ deviates from its expectation by $`t`$ or more with probability at most $`2e^{-2nt^2}`$. $`\mathbb P\bigl(|\bar Z-\mathbb E\bar Z|\ge t\bigr)\le2e^{-2nt^2}`$.
- **Hypothesis class.** The set of predictors a learning method chooses from. In this course it is the set of functions a network of fixed architecture computes as its weights vary. For classifiers it is written $`\mathcal H`$. $`\mathcal F=\{\Phi_\theta:\theta\in\mathbb R^p\}`$.
- **Loss.** How bad a prediction $`\hat y`$ is when the truth is $`y`$: a number at least 0. The two standard ones are the squared loss for regression and the 0-1 loss for classification.
- **Optimization error.** What the training algorithm loses against an exact empirical minimizer (Part III). $`R(\hat f)-R(\hat f_{\mathrm{ERM}})`$.
- **Predictor.** A function on the input space that turns an input $`x`$ into a prediction $`\hat y=f(x)`$. $`f:\mathcal X\to\mathcal Y,\qquad\hat y=f(x)`$.
- **Regression function.** The conditional mean of the output given the input. For the squared loss it attains the Bayes risk, and the excess risk of $`f`$ is its squared $`L^2`$ distance to $`f^\star`$. $`f^\star(x)=\mathbb E[Y\mid X=x]`$.
- **Risk.** The expected loss of a predictor on a fresh pair drawn from $`\mathcal D`$. For the 0-1 loss it is the probability of a mistake. Also called population risk or test error. $`R(f)=\mathbb E_{(X,Y)\sim\mathcal D}\,\ell(f(X),Y)`$.
- **Sample.** The training data: $`n`$ independent draws from the data distribution $`\mathcal D`$. $`S=\bigl((x_1,y_1),\dots,(x_n,y_n)\bigr)`$.

**Formulas and conditions**

**Risk and empirical risk.** Pairs drawn independently from one distribution.

$`\displaystyle R(f)=\mathbb E\,\ell(f(X),Y),\qquad\hat R_n(f)=\frac1n\sum_{i=1}^n\ell(f(x_i),y_i)`$

**The three errors.** Optimization, generalization, approximation.

$`\displaystyle R(\hat f)-R^\star=\bigl[R(\hat f)-R(\hat f_{\mathrm{ERM}})\bigr]+\bigl[R(\hat f_{\mathrm{ERM}})-\inf_{\mathcal F}R\bigr]+\bigl[\inf_{\mathcal F}R-R^\star\bigr]`$

**Uniform deviations control ERM.** Any class, any sample.

$`\displaystyle R(\hat f_{\mathrm{ERM}})-\inf_{f\in\mathcal F}R(f)\le2\sup_{f\in\mathcal F}\bigl|R(f)-\hat R_n(f)\bigr|`$

**Hoeffding.** Independent $`Z_i\in[0,1]`$; one fixed $`f`$; probability $`1-\delta`$.

$`\displaystyle \mathbb P\bigl(|\bar Z-\mathbb E\bar Z|\ge t\bigr)\le2e^{-2nt^2}\quad\Longrightarrow\quad|R(f)-\hat R_n(f)|\le\sqrt{\frac{\ln(2/\delta)}{2n}}`$

[Back to the reference](#mathematical-reference) · [Open Unit 1](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-learning-learn)

</details>

### [Unit 2. Neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn)

Which functions can we build by composing layers, and how do we differentiate them?

<details>
<summary>4 numbered entries · 13 terms · 3 formulas</summary>

**[2.1 Feedforward networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn@def)**

**Activation function.** The fixed nonlinearity $`\sigma`$ applied to each coordinate, such as $`\mathrm{ReLU}(t)=\max(t,0)`$ or the logistic sigmoid.

*Why it matters.* Without a nonlinearity every network is affine. The choice of $`\sigma`$ decides what networks can approximate, and ReLU in particular makes them piecewise linear, which most proofs exploit.

**Definition 2.1 (feedforward network).** Fix a number of layers $`L\ge1`$, widths $`d_0,d_1,\dots,d_L`$ and an **activation** $`\sigma:\mathbb R\to\mathbb R`$. A feedforward network with this architecture is a map

$`\displaystyle \Phi=A_L\circ\sigma\circ A_{L-1}\circ\cdots\circ\sigma\circ A_1,\qquad A_\ell(z)=W_\ell z+b_\ell,`$

with weight matrices $`W_\ell\in\mathbb R^{d_\ell\times d_{\ell-1}}`$ and biases $`b_\ell\in\mathbb R^{d_\ell}`$, where $`\sigma`$ acts on each coordinate. It has $`L-1`$ **hidden layers**, its **width** is the largest $`d_\ell`$, and its parameters $`\theta=(W_\ell,b_\ell)_{\ell\le L}`$ number $`\sum_{\ell=1}^Ld_\ell\,(d_{\ell-1}+1)`$.

*Why it matters.* Alternating affine maps with a fixed nonlinearity gives a class that is cheap to compute and to differentiate, can be made as large as we like by adding units or layers, and is the object of every theorem in the course.

**Example.** With ten inputs, two hidden layers of width 20 and one output, the weight and bias count is $`20\cdot11+20\cdot21+1\cdot21=661`$.

**[2.2 What a ReLU network computes](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn@cpwl)**

**Proposition 2.2 (piecewise linear functions).** Every ReLU network computes a continuous piecewise linear function: the input space splits into finitely many convex polyhedral pieces, and on each piece the network is affine.

*Why it matters.* It turns questions about ReLU networks into questions about pieces and kinks: counting pieces gives depth separations and lower bounds on the VC-dimension, and placing kinks gives approximation.

**[2.3 Building networks from networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn@calculus)**

ReLU satisfies $`\sigma(ct)=c\sigma(t)`$ for $`c\ge0`$. It gives $`\max(x,y)=y+\sigma(x-y)`$ and $`\min(x,y)=x-\sigma(x-y)`$. The identity $`xy=((x+y)^2-(x-y)^2)/4`$ reduces approximate multiplication to approximate squaring.

**Building networks from networks.** Composition adds layers, parallelization adds widths, and a linear combination keeps the depth.

*Why it matters.* Approximation proofs build big networks out of small ones. These bookkeeping rules let the costs be added up: if squaring is cheap, so are products and polynomials.

**Why this matters.** Size bounds in approximation theory come from this bookkeeping. If squaring costs $`O(\log(1/\varepsilon))`$ units, then so does multiplication (three squarings in parallel), then monomials (multiplications composed) and polynomials (linear combinations) have costs you can add up. Unit 5 does exactly this.

**[2.4 Training: the gradient by backpropagation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn@backprop)**

**Proposition 2.3 (backpropagation).** Let $`\delta_\ell`$ denote the gradient of the loss with respect to $`z_\ell`$. Then $`\delta_L`$ is the gradient of $`\ell(\cdot,y)`$ at the output $`z_L`$, and going backward through the layers

$`\displaystyle \begin{gathered} \delta_\ell=\bigl(W_{\ell+1}^\top\delta_{\ell+1}\bigr)\odot\sigma'(z_\ell), \\ \frac{\partial\ell}{\partial W_\ell}=\delta_\ell\,a_{\ell-1}^\top, \\ \frac{\partial\ell}{\partial b_\ell}=\delta_\ell. \end{gathered}`$

*Why it matters.* Gradient training needs the gradient with respect to millions of parameters. The chain rule run backward gives all of it for about the cost of one evaluation of the network, which is what makes training feasible.

**ReLU at zero.** ReLU has no derivative at zero. Using zero for the backward pass there is a convention. The chain rule at points where all pre-activations are nonzero is unaffected.

**[2.5 Symmetries, and why the loss is not convex](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn@symmetry)**

**Symmetries of the parameters.** Permuting the units of a layer ($`m!`$ copies), or rescaling a ReLU unit by $`c>0`$ and its outgoing weights by $`1/c`$, leaves the function unchanged.

*Why it matters.* They explain three facts used later: the loss is not convex in the weights; minimizers are never isolated, so strong convexity fails and weaker conditions such as PL are needed; and norms and flatness are not properties of the function.

**Proposition 2.4 (why a nonlinearity is needed).** If $`\sigma`$ is the identity, or any affine map, every network computes an affine function of $`x`$, whatever its depth and width.

*Why it matters.* It explains why the activation is there at all: without it, more layers and units add nothing. Which nonlinearities are enough is the universal approximation theorem.

**Terms and notation**

- **Activation.** The fixed function of one variable applied to each coordinate between the affine maps of a network. Common choices: ReLU, the logistic sigmoid $`1/(1+e^{-t})`$ and tanh. $`\sigma:\mathbb R\to\mathbb R,\qquad a_\ell=\sigma(z_\ell)\ \text{coordinatewise}`$.
- **Architecture.** The fixed shape of a network: the number $`L`$ of affine maps, the layer dimensions $`d_0,\dots,d_L`$ and the activation $`\sigma`$. The weights are not part of it.
- **Backpropagation.** The chain rule applied from the output backward, reusing the stored forward values $`z_\ell`$, $`a_\ell`$. It returns the gradient with respect to all parameters for a small constant times the cost of one evaluation.
- **Continuous piecewise linear function.** A continuous function that is affine on each of finitely many polyhedral pieces. ReLU networks compute exactly these functions.
- **Depth.** The number $`L`$ of affine maps (layers) of a network. A network with $`L`$ affine maps has $`L-1`$ hidden layers. $`\Phi=A_L\circ\sigma\circ\cdots\circ\sigma\circ A_1`$.
- **Feedforward network.** A composition of affine maps $`A_\ell(z)=W_\ell z+b_\ell`$ with an activation $`\sigma`$ applied coordinatewise in between; no activation follows the last map.
- **Hidden layer.** Any layer of a network between the input and the output: the vector $`a_\ell=\sigma(z_\ell)`$ for $`\ell<L`$. A network with $`L`$ affine maps has $`L-1`$ hidden layers. $`a_\ell=\sigma(W_\ell a_{\ell-1}+b_\ell),\qquad 1\le\ell<L`$.
- **Parameters.** The weights and biases of a network, which training changes. Their number grows with the square of the width. $`\theta=(W_\ell,b_\ell)_{\ell\le L},\qquad\#\theta=\sum_{\ell=1}^Ld_\ell\,(d_{\ell-1}+1)`$.
- **Realization.** The function a network computes for given parameters $`\theta`$. The map $`\theta\mapsto\Phi_\theta`$ is far from injective: permuting or rescaling units does not change the realization.
- **ReLU.** The rectified linear unit, the default activation: the identity for positive inputs and 0 otherwise. $`\mathrm{ReLU}(t)=\max(t,0)`$.
- **Shallow network.** A network with one hidden layer of $`N`$ units, written here with scalar output. $`\Phi(x)=c+\sum_{i=1}^Na_i\,\sigma(w_i\cdot x+b_i)`$.
- **Unit.** One term of a layer, also called a neuron: an affine function of the previous layer followed by the activation. In a shallow network the number $`N`$ of units measures its size. $`x\mapsto a_i\,\sigma(w_i\cdot x+b_i)`$.
- **Width.** The largest number of units in a layer of a network. $`\text{width}=\max_{1\le\ell<L}d_\ell`$.

**Formulas and conditions**

**Parameter count.** Fully connected network with widths $`d_0,\dots,d_L`$ and biases.

$`\displaystyle \#\theta=\sum_{\ell=1}^Ld_\ell\,(d_{\ell-1}+1)`$

**Backpropagation.** $`z_\ell=W_\ell a_{\ell-1}+b_\ell`$, $`a_\ell=\sigma(z_\ell)`$.

$`\displaystyle \begin{gathered} \delta_\ell=\bigl(W_{\ell+1}^\top\delta_{\ell+1}\bigr)\odot\sigma'(z_\ell), \\ \frac{\partial\ell}{\partial W_\ell}=\delta_\ell\,a_{\ell-1}^\top, \\ \frac{\partial\ell}{\partial b_\ell}=\delta_\ell \end{gathered}`$

**ReLU identities.** The second passes a value through a ReLU layer; the last turns squaring into multiplication.

$`\displaystyle \begin{gathered}|x|=\mathrm{ReLU}(x)+\mathrm{ReLU}(-x),\quad x=\mathrm{ReLU}(x)-\mathrm{ReLU}(-x),\\\max(x,y)=x+\mathrm{ReLU}(y-x),\quad\min(x,y)=x-\mathrm{ReLU}(x-y),\\\mathrm{ReLU}(cx)=c\,\mathrm{ReLU}(x)\ (c\ge0),\quad xy=\tfrac12\bigl((x+y)^2-x^2-y^2\bigr),\\\mathrm{ReLU}(x)-\mathrm{ReLU}(x-1),\\2\,\mathrm{ReLU}(x)-4\,\mathrm{ReLU}(x-\tfrac12)+2\,\mathrm{ReLU}(x-1)\end{gathered}`$

[Back to the reference](#mathematical-reference) · [Open Unit 2](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-networks-learn)

</details>

### [Unit 3. Universal approximation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn)

If we keep adding units, which continuous functions can we approximate as closely as we like?

<details>
<summary>2 numbered entries · 4 terms · 1 formula</summary>

**[3.1 The question](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn@question)**

Here $`\mathcal N(\sigma)`$ consists of finite sums $`\sum_j a_j\sigma(w_j\cdot x+b_j)`$ with arbitrary width. On a compact set $`K`$, the error is the maximum absolute difference over $`K`$.

**Density.** Shallow networks are dense in $`C(K)`$ if every continuous $`f`$ is within any $`\varepsilon`$ of some network, uniformly on $`K`$.

*Why it matters.* It is the minimal requirement for a model class: if networks of some size could not approximate a target, no amount of data or training would help.

**[3.2 The theorem](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn@theorem)**

**Theorem 3.1 (universal approximation).** Let $`\sigma:\mathbb R\to\mathbb R`$ be continuous. Then $`\mathcal N(\sigma)`$ is dense in $`C(K)`$ for every compact $`K\subset\mathbb R^d`$ and every $`d`$ if and only if $`\sigma`$ is not a polynomial.

*Why it matters.* For every continuous target and every positive tolerance, some finite width works. This alone gives neither the width required for that tolerance nor a way to find the weights.

**[3.3 One dimension, by hand](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn@one-d)**

**Proposition 3.2 (ReLU networks on an interval).** Let $`f\in C([0,1])`$ and let $`g_N`$ be its piecewise linear interpolant on the grid $`\{j/N\}`$. Then $`g_N`$ is a shallow ReLU network with $`N`$ units, and

$`\displaystyle \|f-g_N\|_\infty\le\omega_f(1/N)\longrightarrow0,\qquad\omega_f(h)=\sup_{|x-y|\le h}|f(x)-f(y)|.`$

*Why it matters.* It proves density by hand in the simplest case and gives the picture to keep: each unit adds one kink, and enough kinks follow any continuous curve. Steep targets need many units.

**[3.4 From one dimension to many](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn@many-d)**

**Ridge functions.** $`x\mapsto g(w\cdot x)`$, a function that varies in one direction only; spans of ridge functions are dense in $`C(K)`$.

*Why it matters.* Every unit of a shallow network is a ridge function, so they are the building blocks of the proof in several variables, which reduces density in $`d`$ dimensions to one dimension.

**Why polynomials are excluded.** If $`\sigma`$ is a polynomial of degree $`m`$, every element of $`\mathcal N(\sigma)`$ is a polynomial of degree at most $`m`$ in $`x`$. Those form a finite-dimensional subspace of $`C(K)`$, which is closed and not everything. More units never help. The figure shows it: with a quadratic activation the error does not move as $`N`$ grows.

**[3.5 What the theorem does not say](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn@limits)**

**Deep and narrow networks.** ReLU networks of width $`d+1`$ and unbounded depth are dense in $`C([0,1]^d)`$, and width $`d`$ is not enough (Hanin and Sellke).

*Why it matters.* Depth can replace width for universality, so universality alone cannot tell the two apart. What depth buys beyond it is the subject of Unit 5.

**Terms and notation**

- **Density.** A set of functions is dense in $`C(K)`$ if every continuous function on $`K`$ is uniformly within any tolerance $`\varepsilon`$ of some member of the set. For networks: the approximation error can be driven to zero by growing the network.
- **Modulus of continuity.** How much $`f`$ can change over a distance $`h`$. It tends to 0 with $`h`$ for a continuous function on a compact set. $`\omega_f(h)=\sup_{|x-y|\le h}|f(x)-f(y)|`$.
- **Ridge function.** A function that varies along one direction $`w`$ only, with $`g`$ a function of one variable. A shallow network is a sum of ridge functions. $`x\mapsto g(w\cdot x)`$.
- **Universal approximation theorem.** Shallow networks with a continuous activation are dense in $`C(K)`$ for every compact $`K`$ if and only if the activation is not a polynomial (Leshno, Lin, Pinkus and Schocken, 1993).

**Formulas and conditions**

**Universal approximation.** $`\sigma`$ continuous, $`K`$ compact, uniform norm.

$`\displaystyle \overline{\mathrm{span}\{\sigma(w\cdot x+b)\}}=C(K)\iff\sigma\text{ is not a polynomial}`$

[Back to the reference](#mathematical-reference) · [Open Unit 3](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-density-learn)

</details>

### [Unit 4. Rates of approximation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn)

How many units do we need for an error of at most $`\varepsilon`$?

<details>
<summary>3 numbered entries · 3 terms · 2 formulas</summary>

**[4.1 From density to degree](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn@degree)**

An **upper bound** gives a construction that works for every target in the class. A **lower bound** shows that every allowed method has a target it cannot approximate more accurately. Compare them using the same norm, parameter count and restrictions on the encoder.

**[4.2 Upper bounds](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn@upper)**

**Proposition 4.1 (piecewise linear interpolation).** Let $`g_N`$ be the piecewise linear interpolant of $`f`$ on $`N`$ equal pieces of $`[0,1]`$. If $`f`$ is $`L`$-Lipschitz then $`\|f-g_N\|_\infty\le\dfrac L{2N}`$. If $`f''`$ exists and is bounded then $`\|f-g_N\|_\infty\le\dfrac{\|f''\|_\infty}{8N^2}`$.

*Why it matters.* Density gives no size. Assuming the target is smooth turns "some $`N`$" into a number, and shows the pattern of the whole unit: more smoothness, faster rate.

**Theorem 4.2 (Mhaskar 1996).** Let $`\sigma`$ be infinitely differentiable on some interval and not a polynomial there (the logistic sigmoid, for example). There is a constant $`C`$ such that shallow networks with $`N`$ units approximate every $`f`$ in the unit ball of $`W^{s,\infty}([0,1]^d)`$ to uniform error at most $`C\,N^{-s/d}`$.

*Why it matters.* It is the benchmark rate for smooth targets: networks do as well as polynomials and splines, and the exponent $`s/d`$ already shows the tension between smoothness and dimension.

**[4.3 Lower bounds](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn@lower)**

**Theorem 4.3 (DeVore, Howard and Micchelli 1989).** Take any scheme that encodes each $`f`$ in the unit ball of $`W^{s,\infty}([0,1]^d)`$ by $`N`$ real parameters depending continuously on $`f`$, and decodes the parameters by any map. Its worst-case uniform error is at least $`c\,N^{-s/d}`$.

*Why it matters.* Continuity of the encoder matters. The theorem limits methods whose parameter choices vary continuously with the target. A discontinuous choice of weights falls outside that argument.

**[4.4 Reading a rate](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn@reading)**

If the error is $`CN^{-r}`$, plotting log error against log size gives a line of slope $`-r`$ and intercept $`\log C`$. Doubling $`N`$ multiplies the error by $`2^{-r}`$.

**[4.5 Smoothness helps, dimension hurts](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn@currency)**

Accuracy $`\varepsilon`$ costs about $`\varepsilon^{-d/s}`$ parameters: every derivative of smoothness helps, every dimension hurts.

**A caution about constants.** Rates hide constants, which can depend badly on $`d`$ and $`s`$, and they describe the limit $`N\to\infty`$. A method with a worse rate can win at the sizes you can afford.

**Terms and notation**

- **Degree of approximation.** The exponent $`r`$ when an upper bound (a construction) and a lower bound (no weights do better) on the worst-case error of $`N`$-unit networks over a class $`\mathcal K`$ match. $`E_N(\mathcal K)\asymp N^{-r}`$.
- **Lipschitz.** A function is $`L`$-Lipschitz if it changes by at most $`L`$ times the distance between its arguments. 1-Lipschitz targets are the basic class of Part II; a function is $`L`$-smooth when its gradient is $`L`$-Lipschitz. $`|f(x)-f(y)|\le L\,\|x-y\|\quad\text{for all }x,y`$.
- **Worst-case error.** The error of the best $`N`$-unit network for the hardest target in a class $`\mathcal K`$. Upper bounds on it are constructions; lower bounds say no weights do better. $`E_N(f)=\inf_{g\in\mathcal N_N}\|f-g\|,\qquad E_N(\mathcal K)=\sup_{f\in\mathcal K}E_N(f)`$.

**Formulas and conditions**

**Interpolation with ReLU units.** $`g_N`$ the piecewise linear interpolant on $`N`$ equal pieces of $`[0,1]`$: a shallow network with $`N`$ units.

$`\displaystyle \|f-g_N\|_\infty\le\omega_f(1/N),\qquad\le\frac L{2N},\qquad\le\frac{\|f''\|_\infty}{8N^2}`$

**The benchmark rate.** Upper bound: Mhaskar. Lower bound for continuous parameter selection: DeVore, Howard and Micchelli.

$`\displaystyle E_N\bigl(\text{unit ball of }W^{s,\infty}([0,1]^d)\bigr)\asymp N^{-s/d}\quad\Longleftrightarrow\quad N\approx\varepsilon^{-d/s}`$

[Back to the reference](#mathematical-reference) · [Open Unit 4](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rates-learn)

</details>

### [Unit 5. Benefits of depth](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn)

When can a few more layers replace exponentially many units?

<details>
<summary>5 numbered entries · 3 terms · 4 formulas</summary>

**[5.1 Counting pieces](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn@pieces)**

**Lemma 5.1 (counting pieces).** A ReLU network $`\mathbb R\to\mathbb R`$ with $`L`$ hidden layers of width at most $`m`$ computes a function with at most $`(m+1)^L\le(2m)^L`$ linear pieces.

*Why it matters.* Pieces measure how complicated a ReLU network can be. The bound grows exponentially with depth and only polynomially with width: the first hint that depth is powerful.

**[5.2 The sawtooth](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn@sawtooth)**

On $`[0,1]`$ the tent map is $`\Delta(x)=1-|2x-1|`$. Its $`k`$-fold composition, written $`\Delta^{\circ k}`$, doubles the number of linear pieces at each step.

**Theorem 5.2 (depth separation in one dimension).** $`\Delta^{\circ k}`$ is computed by a ReLU network with $`k`$ hidden layers of width 2, that is, by $`2k`$ units. A network with one hidden layer that equals $`\Delta^{\circ k}`$ on $`[0,1]`$ needs at least $`2^k-1`$ units. More generally, a network with $`L`$ hidden layers of width $`m`$ can equal it only if $`(m+1)^L\ge2^k`$.

*Why it matters.* It is the simplest proof that depth can be exponentially more efficient than width: composing a tent with itself doubles the pieces at a constant cost.

**[5.3 From sawtooths to squaring](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn@squaring)**

A network can reuse the intermediate tent functions to refine its approximation to $`x^2`$. The product identity in Unit 2 then gives an approximate multiplier.

**Proposition 5.3 (squaring).** For $`x\in[0,1]`$ and every $`m\ge0`$,

$`\displaystyle \Bigl|\,x^2-\Bigl(x-\sum_{s=1}^m4^{-s}\,\Delta^{\circ s}(x)\Bigr)\Bigr|\le4^{-(m+1)}.`$

The function in brackets is a ReLU network with $`m`$ hidden layers and $`O(m)`$ units.

*Why it matters.* It turns the sawtooth from a curiosity into a tool for smooth functions: $`x^2`$ to accuracy $`\varepsilon`$ with $`O(\log(1/\varepsilon))`$ units, and from there products and polynomials.

**Theorem 5.4 (Yarotsky 2017).** For every $`f`$ in the unit ball of $`W^{s,\infty}([0,1]^d)`$ and every $`\varepsilon\in(0,1)`$ there is a ReLU network with depth $`O(\log(1/\varepsilon))`$ and $`O\bigl(\varepsilon^{-d/s}\log(1/\varepsilon)\bigr)`$ weights that approximates $`f`$ to uniform error $`\varepsilon`$.

*Why it matters.* A shallow ReLU network cannot exploit smoothness beyond two derivatives in one dimension. Depth lets ReLU networks use any amount of smoothness, at the price of a logarithm.

**[5.4 Higher dimension](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn@high-d)**

**Theorem 5.5 (Eldan and Shamir 2016).** There is a bounded radial function on $`\mathbb R^d`$ that a network with two hidden layers and width polynomial in $`d`$ approximates well, while every network with one hidden layer needs width exponential in $`d`$ to approximate it to within a fixed constant, in $`L^2`$ of a suitable probability measure.

*Why it matters.* It shows a depth separation in high dimension, where it matters, and points to the mechanism: targets that are compositions of simple functions are cheap for networks that mirror the composition.

**[5.5 What these results do and do not say](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn@caveats)**

Depth separations concern which functions weights can represent, not whether training finds those weights or whether the targets we meet need them.

**Terms and notation**

- **Depth separation.** A result exhibiting functions that deep networks represent with few units and shallow networks only with exponentially many. The sawtooth is the basic example.
- **Sawtooth.** The $`k`$-fold composition of the tent map. It has $`2^{k-1}`$ teeth and $`2^k`$ linear pieces and is computed by $`2k`$ ReLU units in depth.
- **Tent map.** On $`[0,1]`$, up from 0 to 1 on the first half and back down to 0 on the second. It maps each half onto all of $`[0,1]`$, so composing it with itself doubles the number of teeth. $`\Delta(x)=2\,\mathrm{ReLU}(x)-4\,\mathrm{ReLU}\bigl(x-\tfrac12\bigr)`$.

**Formulas and conditions**

**Counting pieces.** ReLU network $`\mathbb R\to\mathbb R`$ with $`L`$ hidden layers of width $`m`$.

$`\displaystyle \#\text{pieces}\le(m+1)^L`$

**Sawtooth.** $`\Delta(x)=2\,\mathrm{ReLU}(x)-4\,\mathrm{ReLU}(x-\tfrac12)`$ on $`[0,1]`$.

$`\displaystyle \Delta^{\circ k}\text{ has }2^k\text{ pieces: }2k\text{ units in depth, at least }2^k-1\text{ in one layer}`$

**Squaring.** $`x\in[0,1]`$; a network with $`m`$ hidden layers.

$`\displaystyle \Bigl|x^2-\Bigl(x-\sum_{s=1}^m4^{-s}\Delta^{\circ s}(x)\Bigr)\Bigr|\le4^{-(m+1)}`$

**Yarotsky.** Uniform accuracy $`\varepsilon`$ on the unit ball of $`W^{s,\infty}([0,1]^d)`$ with ReLU.

$`\displaystyle \text{depth }O(\log(1/\varepsilon)),\qquad O\bigl(\varepsilon^{-d/s}\log(1/\varepsilon)\bigr)\text{ weights}`$

[Back to the reference](#mathematical-reference) · [Open Unit 5](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-depth-learn)

</details>

### [Unit 6. The curse of dimensionality](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn)

Where does the dimension enter a rate, and when can the target’s structure help?

<details>
<summary>3 numbered entries · 3 terms · 2 formulas</summary>

**[6.1 The curse, in numbers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn@numbers)**

**The curse of dimensionality.** Approximating $`s`$-smooth functions of $`d`$ variables to accuracy $`\varepsilon`$ takes about $`\varepsilon^{-d/s}`$ parameters: $`10^{10}`$ for $`d=10`$, $`s=1`$, $`\varepsilon=0.1`$.

*Why it matters.* It explains why smoothness alone cannot account for the success of networks on high-dimensional data such as images. Something more about the targets must be true.

**[6.2 Where the exponent comes from](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn@packing)**

**Proposition 6.1 (counting bumps).** Let $`\mathcal F`$ be the 1-Lipschitz functions on $`[0,1]^d`$ and $`0<\varepsilon\le\tfrac12`$. There are $`2^M`$ functions in $`\mathcal F`$, with $`M=\lfloor1/(2\varepsilon)\rfloor^d`$, any two of which differ by $`2\varepsilon`$ at some point.

*Why it matters.* It is the reason behind the exponent: a method accurate to $`\varepsilon`$ must tell all these functions apart, which takes about $`(2\varepsilon)^{-d}`$ bits. The class itself is too big.

**[6.3 Barron's theorem](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn@barron)**

An exponent independent of $`d`$ is useful only when the target's Barron constant also stays manageable. This explains why the bound applies to a restricted class of functions.

**Theorem 6.2 (Barron 1993).** Let $`f:\mathbb R^d\to\mathbb R`$ have a Fourier representation $`f(x)=\int e^{i\omega\cdot x}\hat f(\omega)\,d\omega`$ with

$`\displaystyle C_f=\int_{\mathbb R^d}\|\omega\|\,|\hat f(\omega)|\,d\omega<\infty.`$

Let $`\sigma`$ be sigmoidal, $`r>0`$, and $`\mu`$ any probability measure on the ball $`B_r=\{\|x\|\le r\}`$. Then for every $`n`$ there is a shallow network $`f_n`$ with $`n`$ units and

$`\displaystyle \int_{B_r}\bigl(f(x)-f_n(x)\bigr)^2\,d\mu(x)\le\frac{(2rC_f)^2}n.`$

*Why it matters.* It is the classical way around the curse: a condition on the Fourier transform gives a rate with no dimension in the exponent. It needs features that adapt to the target, which no fixed dictionary can match.

**[6.4 Why: Maurey's sampling argument](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn@maurey)**

**Lemma 6.3 (Maurey).** Let $`G`$ be a subset of a Hilbert space with $`\|g\|\le B`$ for all $`g\in G`$, and let $`f`$ lie in the closure of the convex hull of $`G`$. Then for every $`n`$ and every $`c>B^2`$ there are $`g_1,\dots,g_n\in G`$ with

$`\displaystyle \Bigl\|f-\frac1n\sum_{i=1}^ng_i\Bigr\|^2\le\frac cn.`$

*Why it matters.* A random average of $`n`$ terms has the right mean and a variance of order $`1/n`$ in any dimension, exactly like Monte Carlo. This sampling argument is the engine of Barron's theorem.

**[6.5 What the theorem buys, and what it costs](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn@price)**

Barron's class is small and its constant can grow with the dimension: dimension-free rates trade smoothness for other structure.

**Terms and notation**

- **Barron constant.** The first moment of the Fourier transform of $`f`$. If it is finite, $`n`$ sigmoidal units approximate $`f`$ on the ball of radius $`r`$ with squared $`L^2`$ error at most $`(2rC_f)^2/n`$: no dimension in the exponent. $`C_f=\int_{\mathbb R^d}\|\omega\|\,|\hat f(\omega)|\,d\omega`$.
- **Curse of dimensionality.** The exponential growth with the input dimension $`d`$ of what is needed when only smoothness is assumed: accuracy $`\varepsilon`$ costs about $`\varepsilon^{-d/s}`$ parameters for $`s`$-smooth targets, for every method. $`N(\varepsilon)\approx\varepsilon^{-d/s}`$.
- **Maurey's lemma.** An element $`f`$ of the closed convex hull of a set bounded by $`B`$ in a Hilbert space is within $`B/\sqrt n`$ of an average of $`n`$ elements of the set. Averages of random draws achieve it in expectation.

**Formulas and conditions**

**Barron.** $`f_n`$ a shallow sigmoidal network with $`n`$ units; any probability measure $`\mu`$ on the ball $`B_r`$.

$`\displaystyle \int_{B_r}\bigl(f-f_n\bigr)^2\,d\mu\le\frac{(2rC_f)^2}n,\qquad C_f=\int\|\omega\|\,|\hat f(\omega)|\,d\omega`$

**Maurey.** $`f`$ in the closed convex hull of $`G`$, $`\|g\|\le B`$ on $`G`$, suitable $`g_i\in G`$, Hilbert space.

$`\displaystyle \Bigl\|f-\frac1n\sum_{i=1}^ng_i\Bigr\|^2\le\frac cn\quad\text{for every }c>B^2`$

[Back to the reference](#mathematical-reference) · [Open Unit 6](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dimension-learn)

</details>

### [Unit 7. Gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn)

What does one gradient step guarantee, and what additional assumptions give a faster rate?

<details>
<summary>8 numbered entries · 8 terms · 5 formulas</summary>

**[7.1 Smoothness and the descent lemma](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@descent)**

Run $`x_{k+1}=x_k-\eta\nabla f(x_k)`$ with $`\eta>0`$. Write $`f^\star`$ for the infimum and $`x^\star`$ for a minimizer when one exists. A bound on the gradient norm alone gives no bound on the value gap without another assumption.

**Gradient descent.** $`x_{k+1}=x_k-\eta\nabla f(x_k)`$ with step size $`\eta>0`$.

*Why it matters.* Backpropagation gives the gradient of the training loss. This step specifies how to use it. The rest of the unit asks which choices of $`\eta`$ make the loss decrease.

**Definition 7.1 (smoothness).** $`f`$ is **$`L`$-smooth** if its gradient is $`L`$-Lipschitz: $`\|\nabla f(x)-\nabla f(y)\|\le L\,\|x-y\|`$ for all $`x,y`$. For twice differentiable $`f`$ this says that every eigenvalue of every Hessian lies in $`[-L,L]`$.

*Why it matters.* The constant $`L`$ bounds how fast the gradient can change. This lets us estimate how much error we make when we replace $`f`$ by its tangent plane for one step.

**Lemma 7.2 (descent lemma).** If $`f`$ is $`L`$-smooth then for all $`x,y`$

$`\displaystyle f(y)\le f(x)+\langle\nabla f(x),y-x\rangle+\tfrac L2\|y-x\|^2,`$

and therefore one gradient step satisfies

$`\displaystyle f(x_{k+1})\le f(x_k)-\eta\bigl(1-\tfrac{L\eta}2\bigr)\|\nabla f(x_k)\|^2.`$

*Why it matters.* Along the negative gradient the first-order term lowers the loss, while curvature contributes a quadratic correction. Choosing $`\eta=1/L`$ maximizes the decrease guaranteed by this quadratic upper bound.

**Theorem 7.3 (a bound on the smallest gradient norm).** Let $`f`$ be $`L`$-smooth and bounded below by $`f^\star`$, and $`\eta=1/L`$. Then

$`\displaystyle \min_{k<K}\|\nabla f(x_k)\|^2\le\frac{2L\,\bigl(f(x_0)-f^\star\bigr)}K.`$

*Why it matters.* The total loss decrease is finite, so the squared gradient cannot stay large at every step. This controls the best gradient norm seen so far and leaves open which stationary point the iterates approach.

**[7.2 Convex functions: the rate 1/k](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@convex)**

**Theorem 7.4 (convex and smooth).** Let $`f`$ be convex and $`L`$-smooth with a minimizer $`x^\star`$, and $`\eta=1/L`$. Then

$`\displaystyle f(x_k)-f^\star\le\frac{L\,\|x_0-x^\star\|^2}{2k}.`$

*Why it matters.* Convexity rules out bad stationary points and gives a guarantee on the loss itself, not only on the gradient. The rate $`1/k`$ is the baseline that acceleration improves.

**[7.3 Strong convexity: linear convergence](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@strong)**

**Definition 7.5 (strong convexity and condition number).** $`f`$ is **$`\mu`$-strongly convex** if $`f(y)\ge f(x)+\langle\nabla f(x),y-x\rangle+\tfrac\mu2\|y-x\|^2`$ for all $`x,y`$. For twice differentiable $`f`$ this says that every Hessian eigenvalue is at least $`\mu`$. The ratio $`\kappa=L/\mu`$ is the **condition number**.

*Why it matters.* Curvature bounded below makes the minimizer unique and the gradient large away from it, which gives linear convergence. The ratio $`\kappa`$ of the largest to the smallest curvature measures how hard the problem is.

**Theorem 7.6 (strongly convex and smooth).** If $`f`$ is $`\mu`$-strongly convex and $`L`$-smooth and $`\eta=1/L`$, then

$`\displaystyle f(x_k)-f^\star\le\Bigl(1-\frac1\kappa\Bigr)^k\bigl(f(x_0)-f^\star\bigr).`$

*Why it matters.* Each step removes a fixed fraction of the error, so each digit of accuracy costs the same number of steps, about $`\kappa\ln10`$. A large $`\kappa`$, a narrow valley, is what makes problems slow.

**[7.4 Linear convergence without convexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@pl)**

**Definition 7.7 (Polyak-Łojasiewicz inequality).** $`f`$ satisfies the **PL inequality** with constant $`\mu>0`$ if $`\tfrac12\|\nabla f(x)\|^2\ge\mu\,\bigl(f(x)-f^\star\bigr)`$ for all $`x`$.

*Why it matters.* Network losses are never strongly convex, because of their symmetries. PL keeps the one consequence the proof needs, a large gradient far from the optimum, without convexity or a unique minimizer.

**Theorem 7.8 (gradient descent under PL).** If $`f`$ is $`L`$-smooth and satisfies the PL inequality with constant $`\mu`$, then gradient descent with $`\eta=1/L`$ satisfies

$`\displaystyle f(x_k)-f^\star\le\Bigl(1-\frac\mu L\Bigr)^k\bigl(f(x_0)-f^\star\bigr).`$

*Why it matters.* The descent lemma measures progress using the squared gradient. PL converts that quantity into a fixed fraction of the remaining value gap, so the same fraction is removed at each step.

**Example.** Least squares $`f(w)=\tfrac12\|Aw-b\|^2`$ satisfies PL with $`\mu`$ the smallest *nonzero* eigenvalue of $`A^\top A`$, even when $`A`$ has a kernel and the minimizers form a whole subspace. Strong convexity fails; linear convergence holds. This is a problem under Prove.

**[7.5 What the theory says about the step size](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn@step)**

For a positive definite quadratic, the error in a direction with curvature $`\lambda`$ is multiplied by $`1-\eta\lambda`$. If the largest curvature is $`L`$, that component flips sign without shrinking at $`\eta=2/L`$. Above this threshold any nonzero component in that direction grows.

**Beyond the theory.** Empirically, full-batch gradient descent on networks often runs with the largest Hessian eigenvalue hovering just above $`2/\eta`$, a regime called the edge of stability (Cohen, Kaur, Li, Kolter and Talwalkar, 2021). The loss still falls over long time scales although it does not fall at every step. The classical analysis above does not cover this regime.

**Terms and notation**

- **Condition number.** The ratio of the smoothness constant to the strong convexity (or PL) constant. Gradient descent needs about $`\kappa\ln(1/\varepsilon)`$ steps, accelerated methods about $`\sqrt\kappa\ln(1/\varepsilon)`$. $`\kappa=\frac L\mu`$.
- **Descent lemma.** For an $`L`$-smooth function, the decrease guaranteed by one gradient step is at least $`\eta(1-L\eta/2)\|\nabla f(x_k)\|^2`$. At $`\eta=1/L`$ the lower bound becomes $`\|\nabla f(x_k)\|^2/(2L)`$. $`f(x_{k+1})\le f(x_k)-\eta\Bigl(1-\frac{L\eta}2\Bigr)\|\nabla f(x_k)\|^2`$.
- **Gradient descent.** The basic training algorithm: repeatedly step against the gradient, with step size $`\eta`$ (the learning rate). $`x_{k+1}=x_k-\eta\,\nabla f(x_k)`$.
- **Linear convergence.** Error shrinking by a constant factor $`q<1`$ per step: a straight line on a logarithmic axis. Sublinear rates such as $`1/k`$ are slower: each further digit of accuracy costs ten times as many steps. $`f(x_k)-f^\star\le q^k\bigl(f(x_0)-f^\star\bigr)`$.
- **Polyak-Łojasiewicz inequality.** The gradient is large wherever the value is far from optimal. It gives linear convergence of gradient descent without convexity, and holds with constant $`\mu`$ for $`\mu`$-strongly convex functions. $`\tfrac12\|\nabla f(x)\|^2\ge\mu\,\bigl(f(x)-f^\star\bigr)`$.
- **Smoothness.** A function is $`L`$-smooth if its gradient is $`L`$-Lipschitz; for a twice differentiable function every Hessian eigenvalue then lies in $`[-L,L]`$. (In approximation theory, smoothness instead means the number $`s`$ of bounded derivatives.) $`\|\nabla f(x)-\nabla f(y)\|\le L\,\|x-y\|\quad\text{for all }x,y`$.
- **Step size.** The multiplier of the gradient in one update, also called the learning rate. For an $`L`$-smooth loss, a positive step below $`2/L`$ guarantees descent away from stationary points. $`x_{k+1}=x_k-\eta\,\nabla f(x_k)`$.
- **Strong convexity.** A function is $`\mu`$-strongly convex when subtracting $`\mu\|x\|^2/2`$ leaves a convex function. For a twice differentiable function this is equivalent to all Hessian eigenvalues being at least $`\mu`$. $`f(y)\ge f(x)+\langle\nabla f(x),y-x\rangle+\tfrac\mu2\|y-x\|^2`$.

**Formulas and conditions**

**Descent lemma.** $`f`$ is $`L`$-smooth. No convexity.

$`\displaystyle f(x_{k+1})\le f(x_k)-\eta\bigl(1-\tfrac{L\eta}2\bigr)\|\nabla f(x_k)\|^2`$

**Non-convex.** $`L`$-smooth, bounded below, $`\eta=1/L`$.

$`\displaystyle \min_{k<K}\|\nabla f(x_k)\|^2\le\frac{2L\,(f(x_0)-f^\star)}K`$

**Convex.** Convex and $`L`$-smooth, $`\eta=1/L`$.

$`\displaystyle f(x_k)-f^\star\le\frac{L\,\|x_0-x^\star\|^2}{2k}`$

**Strongly convex or PL.** $`L`$-smooth with $`\tfrac12\|\nabla f\|^2\ge\mu(f-f^\star)`$, $`\eta=1/L`$.

$`\displaystyle f(x_k)-f^\star\le\Bigl(1-\frac\mu L\Bigr)^k\bigl(f(x_0)-f^\star\bigr)`$

**Quadratics.** Positive definite quadratic with extreme eigenvalues $`0<\mu\le L`$ and $`\eta>0`$. Each direction is multiplied by $`1-\eta\lambda`$ per step.

$`\displaystyle \text{stable}\iff\eta<\frac2L;\qquad\eta=\frac2{L+\mu}\ \text{contracts by}\ \frac{\kappa-1}{\kappa+1}`$

[Back to the reference](#mathematical-reference) · [Open Unit 7](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-gd-learn)

</details>

### [Unit 8. Acceleration](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn)

Why can momentum help on a long, narrow quadratic, and which guarantees extend to other losses?

<details>
<summary>4 numbered entries · 6 terms · 4 formulas</summary>

**[8.1 Is gradient descent the best possible?](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn@lower)**

**First-order method.** A method whose iterates lie in $`x_0+\mathrm{span}\{\nabla f(x_0),\dots,\nabla f(x_{k-1})\}`$.

*Why it matters.* To ask whether gradient descent is the best possible, one has to fix which methods are allowed. This class covers every method that only combines past gradients.

**Theorem 8.1 (lower bounds for first-order methods).** For every first-order method and every $`k\le(p-1)/2`$ there is a convex $`L`$-smooth function on $`\mathbb R^p`$ with

$`\displaystyle f(x_k)-f^\star\ge\frac{3L\,\|x_0-x^\star\|^2}{32\,(k+1)^2}.`$

In the $`\mu`$-strongly convex case there is, in large enough dimension, a function with

$`\displaystyle \|x_k-x^\star\|^2\ge\Bigl(\frac{\sqrt\kappa-1}{\sqrt\kappa+1}\Bigr)^{2k}\|x_0-x^\star\|^2.`$

*Why it matters.* They set the target: no first-order method beats $`1/k^2`$, or $`\sqrt\kappa\ln(1/\varepsilon)`$ steps. Gradient descent misses both, so faster methods may exist, and Nesterov's attains them.

**[8.2 Heavy ball](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn@heavy)**

Heavy ball updates $`x_{k+1}=x_k-\alpha\nabla f(x_k)+\beta(x_k-x_{k-1})`$. For a positive definite quadratic, let $`0<\mu\le L`$ bound the eigenvalues and set $`\kappa=L/\mu`$.

**Theorem 8.2 (heavy ball on quadratics).** Let $`f`$ be a quadratic with Hessian eigenvalues in $`[\mu,L]`$. With

$`\displaystyle \alpha=\frac4{(\sqrt L+\sqrt\mu)^2},\qquad\beta=\Bigl(\frac{\sqrt\kappa-1}{\sqrt\kappa+1}\Bigr)^2,`$

the distance to the minimizer contracts asymptotically by the factor $`\dfrac{\sqrt\kappa-1}{\sqrt\kappa+1}\approx1-\dfrac2{\sqrt\kappa}`$ per step.

*Why it matters.* In a narrow valley gradient descent zigzags across and creeps along. Inertia cancels the zigzag and accumulates progress along the valley, turning $`\kappa`$ into $`\sqrt\kappa`$, though the guarantee holds for quadratics only.

**Caution.** The guarantee is for quadratics. For general strongly convex smooth functions, heavy ball with these parameters can fail to converge; Lessard, Recht and Packard (2016) give a one-dimensional counterexample.

**[8.3 Nesterov's accelerated gradient](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn@nesterov)**

Nesterov's method first extrapolates to $`y_k=x_k+\beta_k(x_k-x_{k-1})`$ and then takes $`x_{k+1}=y_k-\nabla f(y_k)/L`$. The gradient is evaluated at the extrapolated point.

**Theorem 8.3 (Nesterov).** Let $`f`$ be convex and $`L`$-smooth. With $`\beta_k=\dfrac{k-1}{k+2}`$,

$`\displaystyle f(x_k)-f^\star\le\frac{2L\,\|x_0-x^\star\|^2}{(k+1)^2}.`$

If $`f`$ is also $`\mu`$-strongly convex, the constant choice $`\beta=\dfrac{\sqrt\kappa-1}{\sqrt\kappa+1}`$ gives $`f(x_k)-f^\star\le C\,\bigl(1-1/\sqrt\kappa\bigr)^k`$ with $`C=\tfrac{L+\mu}2\|x_0-x^\star\|^2`$.

*Why it matters.* It matches the lower bounds for all convex smooth functions, not only quadratics, so it is optimal among first-order methods. Taking the gradient at the look-ahead point is what makes momentum provably safe.

**[8.4 Acceleration as a differential equation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn@ode)**

**Theorem 8.4 (Su, Boyd and Candès).** The continuous-time limit of Nesterov's method with $`\beta_k=\frac{k-1}{k+2}`$ is

$`\displaystyle \ddot X+\frac3t\,\dot X+\nabla f(X)=0,\qquad X(0)=x_0,\quad\dot X(0)=0,`$

and for convex $`f`$ its solution satisfies $`f(X(t))-f^\star\le\dfrac{2\,\|x_0-x^\star\|^2}{t^2}`$.

*Why it matters.* Nesterov's original proof is famously opaque. In continuous time the method is a ball with fading friction, and a short energy argument shows where $`1/t^2`$ comes from.

**[8.5 Momentum in practice](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn@practice)**

Momentum averages successive gradients. Averaging can smooth fluctuations, but the deterministic acceleration bounds require additional analysis in the presence of noise.

**Terms and notation**

- **Acceleration.** A first-order method is accelerated if it closes the gap to the lower bounds: error of order $`1/k^2`$ on convex $`L`$-smooth functions, and about $`\sqrt\kappa\ln(1/\varepsilon)`$ steps on strongly convex ones. Nesterov's method is accelerated; heavy ball is, on quadratics.
- **First-order method.** An algorithm whose iterates only combine the gradients seen so far. No such method beats $`1/k^2`$ on convex $`L`$-smooth functions, or $`\sqrt\kappa\ln(1/\varepsilon)`$ steps on strongly convex ones. $`x_k\in x_0+\mathrm{span}\{\nabla f(x_0),\dots,\nabla f(x_{k-1})\}`$.
- **Gradient flow.** The limit of gradient descent as the step size tends to zero. Along it $`f(X(t))-f^\star\le\|x_0-x^\star\|^2/2t`$ for convex $`f`$. $`\dot X(t)=-\nabla f\bigl(X(t)\bigr),\qquad X(0)=x_0`$.
- **Heavy ball.** Polyak's momentum method. With $`\alpha=4/(\sqrt L+\sqrt\mu)^2`$ and $`\beta=\bigl((\sqrt\kappa-1)/(\sqrt\kappa+1)\bigr)^2`$ it contracts on quadratics by $`(\sqrt\kappa-1)/(\sqrt\kappa+1)`$ per step. $`x_{k+1}=x_k-\alpha\,\nabla f(x_k)+\beta\,(x_k-x_{k-1})`$.
- **Momentum.** Reusing a fraction $`\beta`$ of the previous step. Heavy ball and Nesterov's accelerated gradient are its two classical forms. $`x_{k+1}=x_k-\alpha\,\nabla f(x_k)+\beta\,(x_k-x_{k-1})`$.
- **Nesterov's accelerated gradient.** Gradient steps taken from a look-ahead point $`y_k`$. With $`\beta_k=\frac{k-1}{k+2}`$ it attains the optimal rate $`f(x_k)-f^\star\le2L\|x_0-x^\star\|^2/(k+1)^2`$. $`y_k=x_k+\beta_k\,(x_k-x_{k-1}),\qquad x_{k+1}=y_k-\tfrac1L\nabla f(y_k)`$.

**Formulas and conditions**

**Lower bound.** Any first-order method, some convex $`L`$-smooth function, $`k\le(p-1)/2`$.

$`\displaystyle f(x_k)-f^\star\ge\frac{3L\,\|x_0-x^\star\|^2}{32\,(k+1)^2}`$

**Heavy ball.** Quadratics only.

$`\displaystyle \begin{gathered}\alpha=\frac4{(\sqrt L+\sqrt\mu)^2}, \\ \beta=\Bigl(\frac{\sqrt\kappa-1}{\sqrt\kappa+1}\Bigr)^2 \\ \Longrightarrow \\ \text{rate }\frac{\sqrt\kappa-1}{\sqrt\kappa+1}\end{gathered}`$

**Nesterov.** Convex and smooth with $`\beta_k=\frac{k-1}{k+2}`$; strongly convex with $`\beta=\frac{\sqrt\kappa-1}{\sqrt\kappa+1}`$.

$`\displaystyle f(x_k)-f^\star\le\frac{2L\,\|x_0-x^\star\|^2}{(k+1)^2}\qquad\text{or}\qquad C\,\bigl(1-1/\sqrt\kappa\bigr)^k`$

**Accelerated flow.** $`f`$ convex, $`X(0)=x_0`$, $`\dot X(0)=0`$.

$`\displaystyle \ddot X+\frac3t\dot X+\nabla f(X)=0\quad\Longrightarrow\quad f(X(t))-f^\star\le\frac{2\,\|x_0-x^\star\|^2}{t^2}`$

[Back to the reference](#mathematical-reference) · [Open Unit 8](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-momentum-learn)

</details>

### [Unit 9. Stochastic gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn)

What changes when we replace the full gradient by an estimate from a mini-batch?

<details>
<summary>3 numbered entries · 5 terms · 3 formulas</summary>

**[9.1 The algorithm](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn@algorithm)**

Write $`x_{t+1}=x_t-\eta g_t`$. An **unbiased** estimate satisfies $`\mathbb E[g_t\mid x_t]=\nabla f(x_t)`$. In the bounded-variance model the conditional mean squared difference is at most $`\sigma^2`$.

**Stochastic gradient descent.** $`x_{t+1}=x_t-\eta_tg_t`$, with $`g_t`$ the gradient on a random batch of $`b`$ examples: unbiased, with variance at most $`\sigma^2`$.

*Why it matters.* A full gradient costs a pass over all $`n`$ examples. A random batch gives an unbiased estimate at a tiny fraction of the cost, which is how every large network is trained.

**[9.2 One step, in expectation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn@one-step)**

**Theorem 9.1 (SGD on a smooth nonconvex function).** Let $`f`$ be $`L`$-smooth and bounded below by $`f^\star`$, with gradient noise of variance at most $`\sigma^2`$, and let $`\eta\le1/L`$ be constant. Then

$`\displaystyle \frac1T\sum_{t=0}^{T-1}\mathbb E\,\|\nabla f(x_t)\|^2\le\frac{2\,\bigl(f(x_0)-f^\star\bigr)}{\eta\,T}+L\,\eta\,\sigma^2.`$

With $`\eta`$ of order $`1/\sqrt T`$ the right side is of order $`1/\sqrt T`$.

*Why it matters.* Noise pushes the loss up by $`O(\eta^2\sigma^2)`$ at each step while the gradient pulls it down by $`O(\eta)`$. Balancing the two explains every SGD result, and costs a square root compared with gradient descent.

**[9.3 The noise floor](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn@floor)**

**Theorem 9.2 (SGD under the PL inequality, constant step).** Under the smoothness, lower bound and unbiased noise assumptions of Theorem 9.1, if $`f`$ satisfies the PL inequality with constant $`\mu`$, then for constant $`\eta\le1/L`$

$`\displaystyle \mathbb E\,f(x_t)-f^\star\le(1-\eta\mu)^t\bigl(f(x_0)-f^\star\bigr)+\frac{L\,\eta\,\sigma^2}{2\mu}.`$

*Why it matters.* It explains step-size schedules: a constant step converges fast but only down to a floor proportional to $`\eta\sigma^2`$; a smaller step, a larger batch or a decaying step lowers it.

**[9.4 Interpolation: when the floor disappears](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn@interpolation)**

**Theorem 9.3 (SGD with noise measured at the minimizer).** Let $`f=\frac1n\sum_if_i`$ be $`\mu`$-strongly convex with each $`f_i`$ convex and $`L_{\max}`$-smooth, and let $`\sigma_\star^2=\frac1n\sum_i\|\nabla f_i(x^\star)\|^2`$. SGD with uniform independent sampling, batch size 1 and constant step $`\eta\le1/(2L_{\max})`$ satisfies

$`\displaystyle \mathbb E\,\|x_t-x^\star\|^2\le(1-\eta\mu)^t\,\|x_0-x^\star\|^2+\frac{2\,\eta\,\sigma_\star^2}\mu.`$

Under interpolation $`\sigma_\star=0`$: linear convergence to the minimizer with a constant step.

*Why it matters.* When every component has zero gradient at the same minimizer, the noise term in this bound vanishes. A fixed step can then give geometric convergence under the stated assumptions.

**[9.5 Why not just use gradient descent?](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn@cost)**

With $`n`$ observations, one pass gives one full gradient step or $`n`$ single-example steps. Comparing cost at a fixed accuracy accounts for both the cost of a step and the number of steps.

**Terms and notation**

- **Interpolation.** Fitting the training data exactly, so that the empirical risk is 0. In the interpolation regime every per-example loss is minimized at the solution, so stochastic gradients have no noise there. $`f(x_i)=y_i\quad\text{for }i=1,\dots,n`$.
- **Mini-batch.** The random set $`B_t`$ of $`b`$ examples used for one stochastic gradient. Averaging divides the gradient variance by $`b`$. $`g_t=\frac1b\sum_{i\in B_t}\nabla f_i(x_t)`$.
- **Noise floor.** The level of expected loss, proportional to $`\eta\sigma^2`$, at which SGD with a constant step $`\eta`$ stops improving. Shrinking $`\eta`$, enlarging the batch or decaying the step lowers it. $`\mathbb E\,f(x_t)-f^\star\le(1-\eta\mu)^t\bigl(f(x_0)-f^\star\bigr)+\frac{L\,\eta\,\sigma^2}{2\mu}`$.
- **Stochastic gradient.** A random estimate of the gradient that is right on average (unbiased), usually the gradient on a random example or mini-batch. $`\sigma^2`$ bounds its variance.
- **Stochastic gradient descent.** Gradient descent with each gradient replaced by the gradient on a random mini-batch $`B_t`$ of $`b`$ examples. Each step costs $`b`$ backpropagations instead of $`n`$. $`x_{t+1}=x_t-\eta_t\,g_t,\qquad g_t=\frac1b\sum_{i\in B_t}\nabla f_i(x_t)`$.

**Formulas and conditions**

**SGD, one step.** Unbiased gradient with variance at most $`\sigma^2`$.

$`\displaystyle \mathbb E\bigl[f(x_{t+1})\mid x_t\bigr]\le f(x_t)-\,\eta\bigl(1-\tfrac{L\eta}2\bigr)\|\nabla f(x_t)\|^2+\tfrac{L\eta^2}2\sigma^2`$

**SGD, nonconvex.** Constant $`\eta\le1/L`$. Of order $`1/\sqrt T`$ for $`\eta\propto1/\sqrt T`$.

$`\displaystyle \frac1T\sum_{t<T}\mathbb E\,\|\nabla f(x_t)\|^2\le\frac{2\,(f(x_0)-f^\star)}{\eta T}+L\eta\sigma^2`$

**SGD under PL.** Constant $`\eta\le1/L`$. The last term is the noise floor.

$`\displaystyle \mathbb E\,f(x_t)-f^\star\le(1-\eta\mu)^t\bigl(f(x_0)-f^\star\bigr)+\frac{L\eta\sigma^2}{2\mu}`$

[Back to the reference](#mathematical-reference) · [Open Unit 9](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sgd-learn)

</details>

### [Unit 10. Saddle points](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn)

What can we conclude from a small gradient when the loss has saddle points?

<details>
<summary>2 numbered entries · 5 terms · 1 formula</summary>

**[10.1 Stationary points of a nonconvex function](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn@kinds)**

**Stationary points and their kinds.** At a point with $`\nabla f=0`$, a positive definite Hessian implies a strict local minimum. A negative eigenvalue gives an escape direction. A zero smallest eigenvalue leaves the second-order test inconclusive.

*Why it matters.* Gradient descent only guarantees small gradients, and network losses have many saddles. Classifying stationary points by the Hessian says where a method could get stuck.

**[10.2 The linear picture](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn@linear)**

At a stationary point with Hessian $`H`$, the linearized iteration multiplies an eigenvector of eigenvalue $`\lambda`$ by $`1-\eta\lambda`$. Negative curvature therefore repels nearby iterates in that direction for every positive step size.

**[10.3 Gradient descent almost never converges to a strict saddle](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn@manifold)**

**Theorem 10.1 (Lee, Simchowitz, Jordan and Recht 2016).** Let $`f`$ be twice continuously differentiable and $`L`$-smooth, and let $`0<\eta<1/L`$. The set of starting points from which gradient descent converges to a strict saddle has Lebesgue measure zero.

*Why it matters.* A start with a density gives probability zero to this exceptional set. Avoiding a strict saddle does not bound the time spent near it or rule out convergence to a degenerate stationary point.

**[10.4 Almost never is not quickly](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn@speed)**

**Theorem 10.2 (Jin, Ge, Netrapalli, Kakade and Jordan 2017).** Let $`f`$ be $`L`$-smooth with a $`\rho`$-Lipschitz Hessian. Perturbed gradient descent, which adds a small random perturbation whenever the gradient is small, finds with high probability a point with

$`\displaystyle \|\nabla f(x)\|\le\varepsilon\qquad\text{and}\qquad\lambda_{\min}\bigl(\nabla^2f(x)\bigr)\ge-\sqrt{\rho\,\varepsilon}`$

within a number of iterations of order $`\dfrac{L\,(f(x_0)-f^\star)}{\varepsilon^2}`$, times a power of the logarithm of the dimension and of $`1/\varepsilon`$.

*Why it matters.* Almost never is not quickly: plain gradient descent can linger exponentially long near chains of saddles. A little randomness fixes that, and second-order guarantees then cost no more than first-order ones, up to logarithms.

**[10.5 When are local minima good enough?](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn@landscape)**

**When local minima are good enough.** For some nonconvex problems every local minimum is global and every saddle is strict: matrix completion, phase retrieval, orthogonal tensor decomposition.

*Why it matters.* Avoiding saddles still leaves local minima. Where every local minimum is global, avoiding saddles solves the problem, which is part of why nonconvex training can work.

**Terms and notation**

- **Hessian.** The matrix of second derivatives. Its eigenvalues decide what kind of stationary point $`x`$ is; $`L`$-smoothness says they lie in $`[-L,L]`$ and $`\mu`$-strong convexity that they are at least $`\mu`$. $`\bigl(\nabla^2f(x)\bigr)_{ij}=\frac{\partial^2f}{\partial x_i\,\partial x_j}(x)`$.
- **Perturbed gradient descent.** Gradient descent with a small random perturbation added whenever the gradient is small. It reaches approximate second-order stationary points in about $`1/\varepsilon^2`$ steps, up to logarithms.
- **Stable manifold.** The set of starting points near a saddle whose gradient descent iterates converge to it. At a strict saddle it has lower dimension, hence measure zero.
- **Stationary point.** A point where the gradient vanishes. It is second-order stationary if, in addition, the Hessian has no negative eigenvalue. $`\nabla f(x)=0`$.
- **Strict saddle.** A stationary point whose Hessian has a negative eigenvalue (local maxima included). Gradient descent is repelled from it along that direction and almost never converges to it. $`\nabla f(x)=0,\qquad\lambda_{\min}\bigl(\nabla^2f(x)\bigr)<0`$.

**Formulas and conditions**

**Escaping a saddle.** Start at distance $`\delta`$ from the stable subspace; most negative curvature $`\lambda`$.

$`\displaystyle k\approx\frac{\ln(1/\delta)}{\ln(1+\eta|\lambda|)}`$

[Back to the reference](#mathematical-reference) · [Open Unit 10](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-saddles-learn)

</details>

### [Unit 11. Uniform convergence and VC-dimension](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn)

How many different labelings can the model realize on the same sample?

<details>
<summary>5 numbered entries · 8 terms · 4 formulas</summary>

**[11.1 Why uniform convergence](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn@why)**

For binary classification use the 0-1 loss and $`n`$ independent examples with a common distribution. Throughout the probability bounds $`0<\delta<1`$ is the allowed failure probability.

**Uniform convergence.** A bound on $`\sup_{f\in\mathcal F}|R(f)-\hat R_n(f)|`$ that holds with probability $`1-\delta`$.

*Why it matters.* The trained predictor depends on the sample, so Hoeffding does not apply to it. Bounding every predictor of the class at once covers whatever training returns.

**[11.2 Finite classes](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn@finite)**

**Union bound.** $`\mathbb P\bigl(\bigcup_iA_i\bigr)\le\sum_i\mathbb P(A_i)`$.

*Why it matters.* It is the simplest way to make a guarantee hold for many predictors at once: pay a factor $`N`$ in probability, which becomes only $`\ln N`$ in the bound.

**Theorem 11.1 (finite class).** Let $`|\mathcal H|=N`$. With probability at least $`1-\delta`$, for all $`h\in\mathcal H`$ simultaneously,

$`\displaystyle |R(h)-\hat R_n(h)|\le\sqrt{\frac{\ln N+\ln(2/\delta)}{2n}}.`$

*Why it matters.* The price of choosing among $`N`$ predictors is only $`\ln N`$, the number of bits needed to name one. Infinite classes need a finer count, which is the VC-dimension.

**[11.3 Shattering and the VC-dimension](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn@shatter)**

**Definition 11.2 (growth function, shattering, VC-dimension).** For points $`x_1,\dots,x_n`$, the **restriction** of $`\mathcal H`$ to them is the set of label vectors $`\{(h(x_1),\dots,h(x_n)):h\in\mathcal H\}\subseteq\{\pm1\}^n`$. The **growth function** $`\Pi_{\mathcal H}(n)`$ is the largest size of a restriction over all choices of $`n`$ points. A set of points is **shattered** if its restriction is all of $`\{\pm1\}^n`$. The **VC-dimension** $`\mathrm{VC}(\mathcal H)`$ is the size of the largest shattered set, or infinity if arbitrarily large sets are shattered.

*Why it matters.* An infinite class can still behave in only finitely many ways on a finite sample. Counting behaviors instead of members makes the union bound work for infinite classes.

**Lemma 11.3 (Sauer-Shelah).** If $`1\le\mathrm{VC}(\mathcal H)=d<\infty`$ then for all $`n\ge d`$

$`\displaystyle \Pi_{\mathcal H}(n)\le\sum_{i=0}^d\binom ni\le\Bigl(\frac{en}d\Bigr)^d.`$

*Why it matters.* Once the VC-dimension is fixed, the number of possible labelings grows at most polynomially in the sample size. The logarithm of this count can replace a logarithm of the size of a finite class.

**Lines in the plane.** Half-planes shatter three points in general position but no set of four. If four points are in convex position, the labeling that separates the two diagonals fails; if one point is inside the triangle of the others, labeling it against the other three fails. So the VC-dimension is 3. In general, half-spaces in $`\mathbb R^d`$ have VC-dimension $`d+1`$ (a problem under Prove). The first figure under Play lets you count labelings as you move the points.

**[11.4 The VC bound](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn@bound)**

**Theorem 11.4 (Vapnik and Chervonenkis).** Let $`1\le\mathrm{VC}(\mathcal H)=d\le n`$. With probability at least $`1-\delta`$, for all $`h\in\mathcal H`$,

$`\displaystyle R(h)\le\hat R_n(h)+\sqrt{\frac{2d\ln(en/d)}n}+\sqrt{\frac{\ln(1/\delta)}{2n}}.`$

*Why it matters.* It is the first generalization bound for infinite classes, and finite VC-dimension is exactly what makes a class learnable. The test of the theory is whether it says anything for networks.

**[11.5 VC-dimension of neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn@networks)**

**Theorem 11.5 (Bartlett, Harvey, Liaw and Mehrabian).** For ReLU networks with $`W`$ weights and $`L`$ layers, classifying by the sign of the output, the VC-dimension is at most $`C\,WL\ln W`$. There are such networks with VC-dimension at least $`c\,WL\ln(W/L)`$. Here $`c`$ and $`C`$ are absolute constants.

*Why it matters.* It settles what the VC bound says for networks: with more weights than examples, nothing. So counting parameters is the wrong measure of size for networks as trained, which motivates norms and PAC-Bayes.

**Terms and notation**

- **Growth function.** The largest number of distinct labelings a class of classifiers realizes on $`n`$ points (the largest size of a restriction). $`\Pi_{\mathcal H}(n)=\max_{x_1,\dots,x_n}\bigl|\{(h(x_1),\dots,h(x_n)):h\in\mathcal H\}\bigr|`$.
- **PAC bound.** A guarantee that is *probably approximately correct* (Valiant, 1984): with probability at least $`1-\delta`$ over the sample (probably), the risk is within $`\varepsilon`$ of the empirical risk, or of the best risk in the class (approximately correct). Every generalization bound of Part IV has this form. $`\mathbb P\bigl(|R(f)-\hat R_n(f)|\le\varepsilon\bigr)\ge1-\delta`$.
- **Sauer-Shelah lemma.** A class of VC-dimension $`d`$ realizes only polynomially many labelings on $`n`$ points, although $`2^n`$ are possible. $`\Pi_{\mathcal H}(n)\le\sum_{i=0}^d\binom ni\le\Bigl(\frac{en}d\Bigr)^d`$.
- **Shattering.** A set of points is shattered by a class of classifiers if every labeling of the points is realized by some member of the class: its restriction is all of $`\{\pm1\}^n`$. $`\{(h(x_1),\dots,h(x_n)):h\in\mathcal H\}=\{\pm1\}^n`$.
- **Uniform convergence.** A bound on the largest gap between risk and empirical risk over the whole class, holding with high probability. It controls the predictor chosen by any algorithm, including ERM, since the generalization error is at most twice the uniform deviation. $`\sup_{f\in\mathcal F}\bigl|R(f)-\hat R_n(f)\bigr|`$.
- **Union bound.** The probability that at least one of several events happens is at most the sum of their probabilities. It turns a bound for one predictor into a bound for a finite class, at the price of $`\ln|\mathcal F|`$. $`\mathbb P\Bigl(\bigcup_iA_i\Bigr)\le\sum_i\mathbb P(A_i)`$.
- **Vacuous bound.** A bound that is true but says nothing, such as a bound larger than 1 on an error that lies between 0 and 1.
- **VC-dimension.** The size of the largest set of points shattered by a class of classifiers. Half-spaces in $`\mathbb R^d`$ have VC-dimension $`d+1`$. $`\mathrm{VC}(\mathcal H)=\max\{n:\Pi_{\mathcal H}(n)=2^n\}`$.

**Formulas and conditions**

**Finite class.** $`|\mathcal H|=N`$, loss in $`[0,1]`$, probability $`1-\delta`$.

$`\displaystyle \sup_{h\in\mathcal H}|R(h)-\hat R_n(h)|\le\sqrt{\frac{\ln N+\ln(2/\delta)}{2n}}`$

**Sauer-Shelah.** $`\mathrm{VC}(\mathcal H)=d`$, $`n\ge d`$.

$`\displaystyle \Pi_{\mathcal H}(n)\le\sum_{i=0}^d\binom ni\le\Bigl(\frac{en}d\Bigr)^d`$

**VC bound.** All $`h`$ in a class of VC-dimension $`d`$, probability $`1-\delta`$.

$`\displaystyle R(h)\le\hat R_n(h)+\sqrt{\frac{2d\ln(en/d)}n}+\sqrt{\frac{\ln(1/\delta)}{2n}}`$

**VC-dimensions.** $`W`$ weights, $`L`$ layers; the lower bound has $`\log(W/L)`$.

$`\displaystyle \mathrm{VC}(\text{half-spaces in }\mathbb R^d)=d+1,\qquad\mathrm{VC}(\text{ReLU networks})\asymp W\,L\log W`$

[Back to the reference](#mathematical-reference) · [Open Unit 11](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-vc-learn)

</details>

### [Unit 12. Rademacher complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn)

How well can the class fit random signs, and what does that say about its generalization error?

<details>
<summary>4 numbered entries · 5 terms · 4 formulas</summary>

**[12.1 Measuring a class by how well it fits noise](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn@definition)**

The signs $`\sigma_i`$ take values $`-1`$ and $`1`$ independently with equal probability. Unlike a count of labelings, the empirical complexity depends on the actual sample.

**Definition 12.1 (Rademacher complexity).** Let $`\mathcal F`$ be a class of real functions and $`S=(z_1,\dots,z_n)`$ a sample. Let $`\sigma_1,\dots,\sigma_n`$ be independent uniform random signs. The **empirical Rademacher complexity** of $`\mathcal F`$ on $`S`$ is

$`\displaystyle \hat{\mathfrak R}_S(\mathcal F)=\mathbb E_\sigma\,\sup_{f\in\mathcal F}\,\frac1n\sum_{i=1}^n\sigma_i\,f(z_i),`$

and the **Rademacher complexity** is its average over samples, $`\mathfrak R_n(\mathcal F)=\mathbb E_S\,\hat{\mathfrak R}_S(\mathcal F)`$.

*Why it matters.* It measures a class by how well it can fit pure noise, on the actual data and at the actual scale of its functions. Unlike the VC-dimension it can be small for huge classes with small norms.

**[12.2 The generalization bound](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn@bound)**

**Symmetrization.** Replace the risk by the empirical risk on an independent ghost sample; swapping points between the two samples is a random sign.

*Why it matters.* It is how random signs enter: the unknown risk is replaced by something computed on data, and the deviation of a class becomes its ability to fit noise.

**McDiarmid’s inequality.** For independent $`Z_i`$, if changing coordinate $`i`$ changes $`g`$ by at most $`c_i`$, then for $`t>0`$, $`\mathbb P(g-\mathbb Eg\ge t)\le e^{-2t^2/\sum_i c_i^2}`$.

*Why it matters.* Hoeffding is for averages, and the largest deviation over a class is not an average. McDiarmid only needs bounded differences, which that supremum has, with $`c_i=1/n`$.

**Theorem 12.2 (Rademacher bound).** Let $`\mathcal F`$ be a class of functions with values in $`[0,1]`$. With probability at least $`1-\delta`$ over the sample, for all $`f\in\mathcal F`$,

$`\displaystyle \mathbb E\,f(Z)\le\frac1n\sum_{i=1}^nf(z_i)+2\,\mathfrak R_n(\mathcal F)+\sqrt{\frac{\ln(1/\delta)}{2n}}.`$

The same holds with $`\mathfrak R_n`$ replaced by the empirical $`\hat{\mathfrak R}_S`$ and the last term by $`3\sqrt{\ln(2/\delta)/2n}`$.

*Why it matters.* It reduces generalization to one data-dependent quantity, which a small calculus of rules can estimate for norms, margins and networks.

**[12.3 A small calculus](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn@calculus)**

Adding one fixed function to every member leaves the expected signed supremum unchanged. Scaling the class scales the complexity by the absolute value of the factor. Taking a convex hull preserves the supremum because the signed sum is linear.

**Contraction lemma.** A $`\rho`$-Lipschitz $`\phi`$ gives $`\hat{\mathfrak R}_S(\phi\circ\mathcal F)\le\rho\,\hat{\mathfrak R}_S(\mathcal F)`$.

*Why it matters.* It lets losses and activations be peeled off: bound the complexity of the raw class, then pay the Lipschitz constant of whatever is applied on top.

**Massart’s lemma.** At most $`N`$ vectors of values in $`[-1,1]`$ on the sample: $`\hat{\mathfrak R}_S\le\sqrt{2\ln N/n}`$.

*Why it matters.* Applied to the labelings of a sample, this estimate and the Sauer-Shelah lemma give a VC bound from Rademacher complexity.

**[12.4 Linear classes: norms instead of counts](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn@linear)**

**The margin bound.** For an independent sample with binary labels, $`\gamma>0`$ fixed in advance and $`\hat R_\gamma`$ the fraction of margins at most $`\gamma`$, with probability at least $`1-\delta`$ every $`f\in\mathcal F`$ satisfies $`R(f)\le\hat R_\gamma(f)+\frac2\gamma\,\mathfrak R_n(\mathcal F)+\sqrt{\ln(1/\delta)/(2n)}`$.

*Why it matters.* Norms only mean something relative to a scale, and the margin sets it: a classifier that separates the data with room to spare can afford larger weights. This is the theory behind support vector machines.

**Theorem 12.3 (norm-bounded linear functions).** Let $`\mathcal F=\{x\mapsto\langle w,x\rangle:\|w\|_2\le B\}`$ and suppose $`\|x_i\|_2\le C`$ for all $`i`$. Then

$`\displaystyle \hat{\mathfrak R}_S(\mathcal F)\le\frac{BC}{\sqrt n}.`$

*Why it matters.* It is the first rigorous instance of the idea that carries the rest of the course: the size of the weights, not their number, can control generalization.

**[12.5 Networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn@networks)**

**Norm bounds for deep networks.** Products of Frobenius norms (Neyshabur et al.) or spectral norms (Bartlett et al.) over a margin; Golowich et al. reduce the dependence on depth.

*Why it matters.* They carry the two-layer idea to real architectures without counting parameters. Evaluated on trained networks they are still large, which keeps the question open.

**Theorem 12.4 (a two-layer network).** Let $`\sigma`$ be 1-Lipschitz with $`\sigma(0)=0`$. Consider the networks $`f(x)=\sum_{j=1}^ma_j\,\sigma(\langle w_j,x\rangle)`$ with $`\|a\|_1\le B_2`$ and $`\|w_j\|_2\le B_1`$ for all $`j`$, on data with $`\|x_i\|_2\le C`$. Their empirical Rademacher complexity is at most

$`\displaystyle \frac{2\,B_1B_2\,C}{\sqrt n},`$

whatever the width $`m`$.

*Why it matters.* It is a network bound that does not grow with the number of units: if training keeps the norms bounded, width costs nothing.

**Terms and notation**

- **Contraction lemma.** Composing a class with a $`\rho`$-Lipschitz function $`\phi`$ multiplies its empirical Rademacher complexity by at most $`\rho`$. Used to peel activations off a network and to handle margin losses. $`\hat{\mathfrak R}_S(\phi\circ\mathcal F)\le\rho\,\hat{\mathfrak R}_S(\mathcal F)`$.
- **Margin.** For a real-valued classifier $`f`$ and a labeled point $`(x,y)`$ with $`y=\pm1`$: positive when the sign is right, large when it is right with room to spare. Margin bounds pay for complexity divided by the margin $`\gamma`$. $`\text{margin of }(x,y)=y\,f(x)`$.
- **McDiarmid's inequality.** A function of independent variables that changes by at most $`c_i`$ when the $`i`$-th variable changes concentrates around its mean. $`\mathbb P\bigl(g(Z)-\mathbb E\,g(Z)\ge t\bigr)\le\exp\Bigl(-\frac{2t^2}{\sum_ic_i^2}\Bigr)`$.
- **Rademacher complexity.** How well the class correlates with random signs $`\sigma_i=\pm1`$ on the sample. The empirical version is for one sample $`S`$; $`\mathfrak R_n`$ averages it over samples.
- **Symmetrization.** Replacing the unknown expectation by the average over an independent ghost sample, then swapping points at random. It is the step that produces random signs and the factor 2 in Rademacher bounds.

**Formulas and conditions**

**Rademacher bound.** All $`f`$ in a class with values in $`[0,1]`$, probability $`1-\delta`$.

$`\displaystyle \mathbb E\,f\le\frac1n\sum_if(z_i)+2\,\mathfrak R_n(\mathcal F)+\sqrt{\frac{\ln(1/\delta)}{2n}}`$

**Linear class.** $`\|x_i\|_2\le C`$. No dimension.

$`\displaystyle \hat{\mathfrak R}_S\bigl(\{x\mapsto\langle w,x\rangle:\|w\|_2\le B\}\bigr)\le\frac{BC}{\sqrt n}`$

**Two-layer network.** $`\|a\|_1\le B_2`$, $`\|w_j\|_2\le B_1`$, $`\sigma`$ 1-Lipschitz with $`\sigma(0)=0`$. Any width.

$`\displaystyle \hat{\mathfrak R}_S\le\frac{2\,B_1B_2\,C}{\sqrt n}`$

**Margin bound.** $`\hat R_\gamma`$ is the fraction of training points with margin below $`\gamma`$.

$`\displaystyle R(f)\le\hat R_\gamma(f)+\frac2\gamma\,\mathfrak R_n(\mathcal F)+\sqrt{\frac{\ln(1/\delta)}{2n}}`$

[Back to the reference](#mathematical-reference) · [Open Unit 12](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rademacher-learn)

</details>

### [Unit 13. PAC-Bayes bounds](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn)

What does it cost to choose a distribution over predictors after seeing the data?

<details>
<summary>2 numbered entries · 5 terms · 2 formulas</summary>

**[13.1 Randomized predictors](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn@setup)**

A **Gibbs predictor** samples its weights from $`Q`$. Its risk averages the loss of that randomized rule. The prior $`P`$ is chosen independently of the sample and the posterior $`Q`$ may depend on it.

**Prior, posterior and Gibbs predictor.** A prior $`P`$ fixed before the data, a posterior $`Q`$ chosen after, and the Gibbs predictor, which draws $`h\sim Q`$ for each prediction.

*Why it matters.* Instead of a worst case over the whole class, measure how far training moved from what was expected beforehand. A network with noise added to its weights is a natural posterior.

**[13.2 The bound](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn@bound)**

**Kullback-Leibler divergence.** $`\mathrm{KL}(Q\,\|\,P)=\mathbb E_{h\sim Q}\ln\frac{dQ}{dP}(h)`$.

*Why it matters.* It is the price of the posterior in the bound: how much the data had to move the prior. It can be small even for classes of infinite VC-dimension.

**Theorem 13.1 (McAllester's bound, in Maurer's form).** Let the loss take values in $`[0,1]`$ and let $`P`$ be a prior that does not depend on the sample. With probability at least $`1-\delta`$ over a sample of size $`n\ge8`$, simultaneously for all posteriors $`Q`$,

$`\displaystyle R(Q)\le\hat R_n(Q)+\sqrt{\frac{\mathrm{KL}(Q\,\|\,P)+\ln(2\sqrt n/\delta)}{2n}}.`$

*Why it matters.* It charges for the distance from the prior instead of the size of the class, and it gave the first non-vacuous bounds for real networks.

**[13.3 Why it holds: change of measure](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn@proof)**

**Lemma 13.2 (change of measure).** For any measurable function $`\phi`$ and any distributions with $`Q`$ absolutely continuous with respect to $`P`$,

$`\displaystyle \mathbb E_{h\sim Q}\,\phi(h)\le\mathrm{KL}(Q\,\|\,P)+\ln\mathbb E_{h\sim P}\,e^{\phi(h)}.`$

*Why it matters.* The cost of changing from a sample-independent prior to a data-dependent posterior is a KL divergence. This is the step in the proof that allows the learner to select the posterior after seeing the sample.

**[13.4 Three special cases](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn@cases)**

**Gaussian prior and posterior.** $`P=N(w_0,\sigma^2I)`$ and $`Q=N(w,\sigma^2I)`$ give $`\mathrm{KL}=\|w-w_0\|^2/2\sigma^2`$.

*Why it matters.* The complexity becomes the distance traveled from the initialization, in units of the noise, with no parameter count, and it creates the trade-off between noise and training error that favors flat minima.

**[13.5 Flat minima and non-vacuous bounds](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn@nonvacuous)**

**Flat minima and non-vacuous bounds.** A minimum where the loss stays low when noise is added to the weights; optimizing a PAC-Bayes bound around such solutions gave non-vacuous bounds (Dziugaite and Roy).

*Why it matters.* Flatness lets the posterior be noisy, which keeps the KL term small without raising the training error. It is one candidate explanation of why trained networks generalize, with the caveat that flatness changes under rescaling.

**Terms and notation**

- **Flat minimum.** A minimum around which the training loss stays low when the weights are perturbed at random. A Gaussian posterior centered there has small KL divergence to a broad prior at little cost in empirical risk, which is how PAC-Bayes rewards flatness.
- **Gibbs predictor.** The randomized predictor that draws a fresh hypothesis $`h\sim Q`$ for each prediction. PAC-Bayes bounds are about its risk and empirical risk, which are averages over $`Q`$. $`R(Q)=\mathbb E_{h\sim Q}R(h),\qquad\hat R_n(Q)=\mathbb E_{h\sim Q}\hat R_n(h)`$.
- **KL divergence.** How far the posterior $`Q`$ has moved from the prior $`P`$. It is 0 only when $`Q=P`$; in PAC-Bayes bounds it plays the part of the size of the class. $`\mathrm{KL}(Q\,\|\,P)=\mathbb E_{h\sim Q}\ln\frac{dQ}{dP}(h)`$.
- **PAC-Bayes bound.** PAC stands for probably approximately correct. A generalization bound for randomized predictors: with probability at least $`1-\delta`$ over the sample, simultaneously for every posterior $`Q`$, the risk of the Gibbs predictor is at most its empirical risk plus a term in $`\mathrm{KL}(Q\,\|\,P)`$. $`R(Q)\le\hat R_n(Q)+\sqrt{\frac{\mathrm{KL}(Q\,\|\,P)+\ln(2\sqrt n/\delta)}{2n}}`$.
- **Prior and posterior.** In PAC-Bayes: a distribution $`P`$ on the hypothesis class fixed before seeing the data, and any distribution $`Q`$ chosen after seeing it. Despite the name, $`Q`$ need not come from Bayes' rule.

**Formulas and conditions**

**PAC-Bayes.** Prior $`P`$ independent of the sample; all posteriors $`Q`$ at once; probability $`1-\delta`$.

$`\displaystyle R(Q)\le\hat R_n(Q)+\sqrt{\frac{\mathrm{KL}(Q\,\|\,P)+\ln(2\sqrt n/\delta)}{2n}}`$

**Gaussian prior and posterior.** The complexity is a distance from the prior, not a parameter count.

$`\displaystyle \mathrm{KL}\bigl(N(w,\sigma^2I)\,\|\,N(w_0,\sigma^2I)\bigr)=\frac{\|w-w_0\|^2}{2\sigma^2}`$

[Back to the reference](#mathematical-reference) · [Open Unit 13](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-pacbayes-learn)

</details>

### [Unit 14. Rethinking generalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn)

How can the same network memorize random labels and generalize on real ones?

<details>
<summary>2 numbered entries · 6 terms · 2 formulas</summary>

**[14.1 The experiment](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn@experiment)**

**The random-label experiment.** Standard networks reach zero training error on random labels and on random pixels, and still generalize on the true labels (Zhang et al. 2017).

*Why it matters.* The same class and algorithm generalize on one task and cannot on the other, so any bound that depends only on the class must be vacuous. Explanations have to involve the data or the algorithm.

**[14.2 What it rules out](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn@rules-out)**

**Theorem 14.1 (finite-sample expressivity).** There is a two-layer ReLU network with $`2n+d`$ weights that can represent any function on a sample of $`n`$ distinct points in $`d`$ dimensions.

*Why it matters.* Memorizing is cheap in parameters, so it is no surprise that networks fit random labels. What needs explaining is why they do not merely memorize when the labels are real.

**[14.3 The algorithm chooses](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn@implicit)**

**Proposition 14.2 (gradient descent finds the minimum-norm interpolant).** Let $`Xw=y`$ be an underdetermined linear system whose rows are linearly independent. Run gradient descent or SGD on $`\tfrac12\|Xw-y\|^2`$ from $`w_0=0`$. If it converges to a solution of the system, the limit is $`w^\dagger=X^\top(XX^\top)^{-1}y`$, the solution of smallest Euclidean norm.

*Why it matters.* When many predictors fit the data, the algorithm chooses. Gradient descent prefers small norm without being told to, and a small norm is exactly what norm-based bounds reward.

**[14.4 Double descent and benign overfitting](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn@double)**

The interpolation threshold is where zero training error first becomes possible. A second descent means that the test error falls again as the class grows past this point.

**Double descent.** Test error against model size falls, peaks at the interpolation threshold $`p=n`$, and falls again beyond it.

*Why it matters.* It reconciles the classical U-shaped picture with overparameterized networks: past the threshold there are many interpolants, and training returns one of small norm.

**Benign overfitting.** The minimum-norm interpolant can have nearly optimal risk while fitting noisy labels exactly, when the features have many directions of small variance (Bartlett, Long, Lugosi and Tsigler).

*Why it matters.* It shows that fitting noise is not always harmful, against the classical intuition, and says precisely when.

**[14.5 Where uniform convergence fails, and what replaces it](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn@beyond)**

**Algorithmic stability.** If replacing one training example changes the loss of the output by at most $`\beta`$, the expected gap is at most $`\beta`$; SGD run for few passes is stable.

*Why it matters.* It analyzes the algorithm instead of the class, so it can explain generalization where every uniform bound over the class is vacuous.

**The limits of uniform convergence.** For some overparameterized models trained by gradient descent, every two-sided uniform convergence bound is vacuous, even restricted to what the algorithm outputs (Nagarajan and Kolter).

*Why it matters.* Shrinking the class to the predictors that training actually returns is not enough, which points to stability, PAC-Bayes and kernel limits instead.

**Neural tangent kernel.** Under the neural tangent scaling and the wide-network assumptions of Unit 19, gradient flow has a limiting description in terms of a kernel fixed at initialization.

*Why it matters.* It turns the training of very wide networks into a linear problem, to which the results on minimum-norm interpolation apply.

**[14.6 Read one paper closely](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn@paper)**

In the random-label experiment, compare the training errors on true and randomized labels first. Then compare the test errors. A model that fits both samples need only generalize on the one with a predictable pattern.

**Terms and notation**

- **Algorithmic stability.** A property of a training algorithm: replacing one training example changes the trained predictor's loss on any point by at most $`\beta`$. Uniform stability $`\beta`$ bounds the expected generalization gap by $`\beta`$, without counting the class. $`\sup_{S,i,z}\bigl|\ell(A(S),z)-\ell(A(S^{(i)}),z)\bigr|\le\beta`$.
- **Benign overfitting.** Fitting noisy training labels exactly while still predicting almost optimally. For minimum-norm linear regression it requires many directions of small variance in which the noise can be absorbed.
- **Double descent.** The shape of test error against model size: a classical U, a peak where the model first interpolates the training data, and a second descent beyond it.
- **Implicit regularization.** The preference of a training algorithm for particular solutions among the many that fit the data, such as the minimum-norm interpolant for gradient descent on least squares started at zero.
- **Interpolation threshold.** The model size at which the training data can first be fitted exactly. The test error peaks there in double descent. $`p\approx n`$.
- **Minimum-norm interpolant.** The solution of smallest Euclidean norm of an underdetermined system $`Xw=y`$ (more unknowns than equations). Gradient descent on least squares started at zero converges to it. $`w^\dagger=X^\top(XX^\top)^{-1}y=\arg\min\{\|w\|:Xw=y\}`$.

**Formulas and conditions**

**Memorizing.** Two-layer ReLU network (Zhang et al.).

$`\displaystyle 2n+d\ \text{weights fit any labels on }n\text{ points in }\mathbb R^d`$

**Minimum-norm interpolant.** The limit of gradient descent from $`w_0=0`$ on $`\tfrac12\|Xw-y\|^2`$ when $`Xw=y`$ is underdetermined.

$`\displaystyle w^\dagger=X^\top(XX^\top)^{-1}y`$

[Back to the reference](#mathematical-reference) · [Open Unit 14](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rethinking-learn)

</details>

### [Unit 15. Architectures and their symmetries](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn)

Which symmetries do convolutions, attention and message passing preserve?

<details>
<summary>11 numbered entries · 12 terms · 4 formulas</summary>

**[15.1 Symmetry as prior knowledge](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn@symmetry)**

**Definition 15.1 (equivariance and invariance).** Let a group $`G`$ act on inputs, $`x\mapsto g\cdot x`$, and on outputs, $`y\mapsto g\cdot y`$. A map $`f`$ is **equivariant** if $`f(g\cdot x)=g\cdot f(x)`$ for all $`g`$ and $`x`$, and **invariant** if $`f(g\cdot x)=f(x)`$.

*Why it matters.* It is how prior knowledge about the data enters a network exactly: equivariant layers and an invariant pooling respect a symmetry for every value of the weights, with far fewer parameters, so less has to be learned from data.

**[15.2 Convolution](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn@conv)**

**Definition 15.2 (convolution).** The **convolution** of a filter $`w\in\mathbb R^n`$ with a signal $`x\in\mathbb R^n`$ is $`(w*x)_i=\sum_{j}w_j\,x_{i-j}`$, indices taken mod $`n`$. A filter of width $`k`$ has $`w_j=0`$ for $`j\ge k`$, so it has $`k`$ parameters, where a dense linear map has $`n^2`$.

*Why it matters.* Convolution is the layer of image and signal networks. Weight sharing across positions makes the parameter count independent of the size of the input.

**Theorem 15.3 (shift-commuting maps are convolutions).** A linear map $`L:\mathbb R^n\to\mathbb R^n`$ satisfies $`LS=SL`$ if and only if $`Lx=w*x`$ for some $`w\in\mathbb R^n`$, namely $`w=Le_0`$.

*Why it matters.* It explains convolution instead of postulating it: asking a linear layer to respect translations leaves no other choice. The same argument with other groups produces the other equivariant layers.

**Remark 15.4 (convolutional networks are universal).** Restricting the weights does not cost expressiveness in the limit: deep convolutional ReLU networks approximate any continuous function on a compact set as the depth grows (Zhou, 2020). In practice exact equivariance holds only approximately: zero padding at the borders and pooling with strides both break it slightly.

*Why it matters.* Building in a symmetry could have cost expressiveness. It does not in the limit, so the gains of convolution come without giving up Part II.

**[15.3 Residual networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn@resnet)**

One residual block is $`x_{\ell+1}=x_\ell+F_\ell(x_\ell)`$. The lower bound below requires $`K<1`$ so that the residual branch cannot cancel the full change along the identity path.

**Proposition 15.5 (residual networks are bi-Lipschitz).** If every $`F_\ell`$ is $`K`$-Lipschitz, the map $`x_\ell\mapsto x_m`$ ($`\ell<m`$) satisfies

$`\displaystyle (1-K)^{m-\ell}\,\|u-v\|\le\|x_m(u)-x_m(v)\|\le(1+K)^{m-\ell}\,\|u-v\|,`$

the lower bound when $`K<1`$. With $`K=c/L`$ and $`L\ge2c`$, both factors lie between $`e^{-2c}`$ and $`e^c`$ for every depth.

*Why it matters.* When the residual branches are small enough, a skip connection gives a lower as well as an upper bound on the change in distances. The scale $`K=c/L`$ keeps the product of the bounds controlled as the depth grows.

**[15.4 Recurrent networks and long sequences](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn@rnn)**

For a recurrent update $`h_t=\sigma(Wh_{t-1}+Ux_t+b)`$, backpropagation multiplies one state Jacobian per time step. A product of many small factors can hide the effect of early inputs.

**The LSTM cell.** An additive memory $`c_t=f_t\odot c_{t-1}+i_t\odot g_t`$, whose gradient along the cell is a product of forget gates.

*Why it matters.* Gating turns remembering into a learnable choice: with forget gates near 1 the gradient path neither vanishes nor explodes.

**Proposition 15.6 (vanishing and exploding gradients).** If $`|\sigma'|\le\gamma`$ then $`\bigl\|\partial h_T/\partial h_t\bigr\|\le(\gamma\|W\|)^{T-t}`$, so with $`\gamma\|W\|<1`$ the gradient over a lag of $`k`$ steps decays like $`(\gamma\|W\|)^k`$. For the linear recurrence, $`\partial h_T/\partial h_t=W^{T-t}`$, which grows like $`\rho(W)^{T-t}`$ along an eigenvector of an eigenvalue of modulus $`\rho(W)>1`$.

*Why it matters.* It explains why plain recurrent networks cannot learn long-range dependencies by gradient descent: the signal from far back is exponentially small, or the training is unstable.

**[15.5 Attention and transformers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn@attention)**

Rows of $`X`$ are tokens. The permutation argument uses self-attention without fixed positional information or a causal mask. A positional encoding supplies information about order.

**Transformer.** Attention and a per-token network, alternating, each wrapped in a residual connection.

*Why it matters.* It is the architecture behind large language models, and with positional encodings it is a universal approximator of sequence-to-sequence functions.

**Definition 15.7 (self-attention).** With $`Q=XW_Q`$, $`K=XW_K`$ and $`V=XW_V`$, **self-attention** is

$`\displaystyle \mathrm{Attn}(X)=\mathrm{softmax}\Bigl(\frac{QK^\top}{\sqrt{d_k}}\Bigr)V,`$

the softmax taken in each row. Row $`i`$ of the output is $`\sum_j\alpha_{ij}v_j`$ with $`\alpha_{ij}=e^{q_i\cdot k_j/\sqrt{d_k}}\big/\sum_le^{q_i\cdot k_l/\sqrt{d_k}}`$.

*Why it matters.* Attention lets every token use every other token in one step, with weights computed from the content. It is the core of the transformer and of current language models.

**Proposition 15.8 (self-attention is permutation-equivariant).** For every permutation matrix $`P`$, $`\mathrm{Attn}(PX)=P\,\mathrm{Attn}(X)`$.

*Why it matters.* It says exactly what attention cannot see: order. That is why positional encodings exist, and why attention is natural for sets.

**Remark 15.9 (why scores are divided by $`\sqrt{d_k}`$).** If the coordinates of $`q`$ and $`k`$ are independent with mean 0 and variance 1, then $`q\cdot k`$ has mean 0 and variance $`d_k`$. Dividing by $`\sqrt{d_k}`$ keeps the scores of order 1. Without it the softmax would saturate to a near one-hot vector as $`d_k`$ grows, and its gradient would vanish.

*Why it matters.* Without it, attention would turn into a hard maximum with vanishing gradients as the dimension grows: a small detail that makes training possible.

**[15.6 Graph neural networks and their limit](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn@gnn)**

**Message passing on graphs.** $`h_v\leftarrow\phi(h_v,\bigoplus_{u\in N(v)}\psi(h_u))`$ with a permutation-invariant aggregate.

*Why it matters.* It is the general recipe for networks on molecules, social networks and meshes, and it respects relabelings of the nodes by construction.

**Definition 15.10 (Weisfeiler-Leman test).** **Color refinement**, the 1-dimensional Weisfeiler-Leman test, gives all nodes the same color and then repeatedly replaces the color of each node by the pair (its color, the multiset of its neighbors' colors), renamed to a new color. Two graphs are distinguished if their color histograms differ after some round.

*Why it matters.* A classical heuristic for graph isomorphism that turned out to measure exactly what message-passing networks can distinguish.

**Theorem 15.11 (message passing is at most as strong as Weisfeiler-Leman).** With matching initial node labels and a permutation-invariant graph readout, if 1-WL does not distinguish two graphs, every message-passing network gives them the same output. With enough rounds, injective aggregation, update and graph readout on the multiset domain under consideration, for example a sum followed by a multilayer perceptron (the GIN architecture), message passing distinguishes exactly the graphs that 1-WL distinguishes (Xu, Hu, Leskovec and Jegelka, 2019; Morris et al., 2019).

*Why it matters.* It is an expressiveness limit for a whole architecture family, in the spirit of Part II: it says which tasks no amount of training can solve, and which designs go further.

**Terms and notation**

- **Convolution.** The linear map $`(w*x)_i=\sum_jw_j\,x_{i-j}`$ of a filter $`w`$ applied to a signal $`x`$. The linear maps that commute with all shifts are exactly the convolutions.
- **Equivariance.** A map $`f`$ is equivariant under a group of transformations if transforming the input transforms the output in the corresponding way, $`f(g\cdot x)=g\cdot f(x)`$; it is invariant if the output does not change, $`f(g\cdot x)=f(x)`$.
- **LSTM.** Long short-term memory: a recurrent cell with an additive memory $`c_t=f_t\odot c_{t-1}+i_t\odot g_t`$ controlled by forget, input and output gates, along which gradients need not vanish.
- **Message passing.** A graph network layer that updates each node from its own vector and a permutation-invariant aggregate (sum, mean or maximum) of its neighbors' vectors.
- **Positional encoding.** A vector that depends on the position of a token and is added to it, so that a permutation-equivariant attention layer can use the order of the sequence.
- **Receptive field.** The set of input positions an output of a convolutional network depends on. With $`L`$ layers of filters of width $`k`$ and stride 1 it has $`(k-1)L+1`$ positions.
- **Recurrent network.** A network that reads a sequence with the same weights at every step, $`h_t=\sigma(Wh_{t-1}+Ux_t+b)`$, and is trained by backpropagation through time.
- **Residual network.** A network whose blocks add their output to their input, $`x_{\ell+1}=x_\ell+F_\ell(x_\ell)`$. With $`K`$-Lipschitz branches it stretches distances by at most $`(1+K)^L`$, and with step $`h`$ it is Euler's method for an ODE.
- **Self-attention.** The map $`X\mapsto\mathrm{softmax}(QK^\top/\sqrt{d_k})V`$ with $`Q=XW_Q`$, $`K=XW_K`$, $`V=XW_V`$: each token's output is an average of the values with weights computed from the data. It is permutation-equivariant. $`\mathrm{Attn}(X)=\mathrm{softmax}\bigl(QK^\top/\sqrt{d_k}\bigr)V`$.
- **Transformer.** A network that alternates self-attention, usually with several heads, and a small fully connected network applied to each token, with residual connections and normalization.
- **Vanishing and exploding gradients.** In a deep or recurrent network the gradient is a product of many Jacobians, so it can shrink or grow exponentially with depth or with the time lag. With $`|\sigma'|\le\gamma`$, gradients across $`k`$ steps of a recurrent network are at most $`(\gamma\|W\|)^k`$. $`\Bigl\|\frac{\partial h_T}{\partial h_t}\Bigr\|\le(\gamma\|W\|)^{T-t}`$.
- **Weisfeiler-Leman test.** Color refinement: give all nodes one color, then repeatedly recolor each node by its color and the multiset of its neighbors' colors. Graphs whose color histograms never differ are not distinguished, by the test or by any message-passing network.

**Formulas and conditions**

**Convolutions and shifts.** Cyclic indices; $`S`$ the shift.

$`\displaystyle (w*x)_i=\sum_jw_jx_{i-j},\qquad LS=SL\iff L_{ij}=w_{i-j},\ w=Le_0`$

**Residual blocks.** $`x_{\ell+1}=x_\ell+F_\ell(x_\ell)`$ with $`K`$-Lipschitz branches.

$`\displaystyle (1-K)^{L}\|u-v\|\le\|x_L(u)-x_L(v)\|\le(1+K)^{L}\|u-v\|`$

**Gradients through time.** $`h_t=\sigma(Wh_{t-1}+Ux_t+b)`$, $`|\sigma'|\le\gamma`$.

$`\displaystyle \Bigl\|\frac{\partial h_T}{\partial h_t}\Bigr\|=\Bigl\|\prod_{s=t+1}^TD_sW\Bigr\|\le(\gamma\|W\|)^{T-t}`$

**Attention.** $`Q,K,V=XW_Q,XW_K,XW_V`$; $`P`$ a permutation.

$`\displaystyle \begin{gathered} \mathrm{Attn}(X)=\mathrm{softmax}\Bigl(\frac{QK^\top}{\sqrt{d_k}}\Bigr)V, \\ \mathrm{Attn}(PX)=P\,\mathrm{Attn}(X) \end{gathered}`$

[Back to the reference](#mathematical-reference) · [Open Unit 15](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-architectures-learn)

</details>

### [Unit 16. Networks as dynamical systems](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn)

When can we treat a residual network as a discretized flow and certify its stability?

<details>
<summary>10 numbered entries · 8 terms · 4 formulas</summary>

**[16.1 Residual networks as flows](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn@flows)**

**Neural ordinary differential equations.** The model is the time-$`T`$ flow map of a learned vector field; gradients come from an adjoint ODE.

*Why it matters.* Taking depth to the limit gives models with continuous depth, constant memory for gradients, and the tools of ODE theory.

**Proposition 16.1 (error of Euler's method).** Let $`f`$ be $`K`$-Lipschitz in $`x`$ and let the exact solution satisfy $`\|\ddot x\|\le M`$. Then the Euler iterates satisfy

$`\displaystyle \|x_k-x(t_k)\|\le\frac{hM}{2K}\bigl(e^{Kt_k}-1\bigr).`$

*Why it matters.* It makes "a deep residual network is close to an ODE" a quantitative statement, with an error proportional to the step $`h=T/L`$.

**Proposition 16.2 (flows on the line preserve order).** For $`\dot x=f(x,t)`$ on $`\mathbb R`$ with $`f`$ Lipschitz in $`x`$, if $`x(0)<y(0)`$ then $`x(t)<y(t)`$ for all $`t`$. In particular no flow on $`\mathbb R`$ maps $`x`$ to $`-x`$.

*Why it matters.* It is a clean limit of continuous-depth models: flows are homeomorphisms and cannot change topology, which discrete networks with large steps can.

**[16.2 Stability and Lyapunov functions](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn@lyapunov)**

Stability means that starting sufficiently close keeps the trajectory close. Asymptotic stability also requires convergence to the equilibrium for nearby initial states. The **domain of attraction** contains all initial states that converge to it.

**Setting 16.3 (an equilibrium).** $`\dot x=f(x)`$ on $`\mathbb R^n`$ with $`f`$ locally Lipschitz and $`f(0)=0`$; $`\varphi_t(x)`$ is the solution from $`x`$.

*Why it matters.* These are the properties a controlled system, a learned controller or a training algorithm should have, and the domain of attraction says from where they hold.

**Theorem 16.4 (Lyapunov's theorem).** Let $`V`$ be $`C^1`$ on a neighborhood $`U`$ of 0, with $`V(0)=0`$ and $`V(x)>0`$ for $`x\ne0`$, and write $`\dot V(x)=\nabla V(x)\cdot f(x)`$. If $`\dot V\le0`$ on $`U`$, the origin is stable; if $`\dot V(x)<0`$ for $`x\ne0`$, it is asymptotically stable. If moreover a sublevel set $`\Omega_c=\{x\in U:V(x)\le c\}`$ is compact and $`\dot V<0`$ on $`\Omega_c\setminus\{0\}`$, then $`\Omega_c\subset\mathcal D`$.

*Why it matters.* It proves stability without solving the equation: one function that decreases along solutions is a certificate. Every convergence rate of Part III was proved this way.

**Theorem 16.5 (the Lyapunov equation).** The matrix $`A`$ is Hurwitz (every eigenvalue has negative real part) if and only if for some, equivalently every, $`Q\succ0`$ the equation $`A^\top P+PA=-Q`$ has a solution $`P\succ0`$. Then $`V(x)=x^\top Px`$ satisfies $`\dot V=-x^\top Qx`$ along $`\dot x=Ax`$.

*Why it matters.* For linear systems certificates can be computed by linear algebra, and they give the local certificate near an equilibrium of any smooth system.

**[16.3 Physics-informed neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn@pinn)**

**Physics-informed neural networks.** Train $`u_\theta`$ to minimize the squared residual of the equation at collocation points, plus boundary terms.

*Why it matters.* It turns solving an equation into training a network, without a mesh and in many dimensions, and it is how neural Lyapunov functions are learned.

**Proposition 16.6 (residuals control errors for stable equations).** Let $`u'=-au`$ with $`a>0`$ on $`[0,T]`$. If $`|v'+av|\le\varepsilon`$ on $`[0,T]`$ and $`|v(0)-u(0)|\le\varepsilon_0`$, then for all $`t`$

$`\displaystyle |v(t)-u(t)|\le\varepsilon_0e^{-at}+\frac\varepsilon a\bigl(1-e^{-at}\bigr)\le\varepsilon_0+\frac\varepsilon a.`$

*Why it matters.* A physics-informed network is trained on its residual, not its error. Stability is what makes a small residual mean a small error.

**[16.4 Learning Lyapunov functions: Zubov's equation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn@zubov)**

A **control Lyapunov function** admits a control that makes its derivative negative away from equilibrium. Learning a candidate and verifying the inequality over the domain are distinct steps.

**Learning and verifying neural Lyapunov functions.** Train $`W_\theta`$ on the Zubov residual, then prove $`\dot W_\theta<0`$ on $`\{W_\theta\le c\}`$ with an SMT solver.

*Why it matters.* It combines what networks do well, proposing a function, with what solvers do well, proving it right: certified regions of attraction close to the true domain.

**Theorem 16.7 (Zubov's theorem).** Let the origin be asymptotically stable with domain of attraction $`\mathcal D`$, and let $`\Omega`$ be an open set containing 0. Then $`\Omega=\mathcal D`$ if and only if there are a continuous $`W:\Omega\to[0,1)`$ and a continuous $`\Psi`$, positive definite on $`\Omega`$, with $`W(0)=0`$, $`0<W<1`$ on $`\Omega\setminus\{0\}`$, $`W(x)\to1`$ as $`x`$ approaches the boundary of $`\Omega`$, and

$`\displaystyle \dot W(x)=-\Psi(x)\bigl(1-W(x)\bigr)\qquad\text{on }\Omega,`$

the derivative taken along solutions. Then $`\mathcal D=\{W<1\}`$.

*Why it matters.* It characterizes the whole domain of attraction by a PDE, which a network can be trained to solve. It is the starting point of the instructor's work on neural Lyapunov functions.

**Proposition 16.8 (a solution of Zubov's equation).** Suppose $`V(x)=\int_0^\infty\Psi(\varphi_t(x))\,dt`$ is finite on $`\mathcal D`$. Then $`W=1-e^{-V}`$ satisfies Zubov's equation on $`\mathcal D`$.

*Why it matters.* It shows what the network is approximating: an exponentially rescaled cost-to-go, which tends to 1 exactly at the edge of the domain of attraction.

**Example 16.9 (the exact solution in one dimension).** For $`\dot x=-x+x^3`$ the origin is asymptotically stable with $`\mathcal D=(-1,1)`$. With $`\Psi(x)=x^2`$, the solution through $`x`$ satisfies $`\varphi_t(x)^2=x^2e^{-2t}/(1-x^2+x^2e^{-2t})`$, so $`V(x)=-\frac12\ln(1-x^2)`$ and

$`\displaystyle W(x)=1-\sqrt{1-x^2}.`$

Check: $`W'(x)f(x)=\frac{x}{\sqrt{1-x^2}}\cdot\bigl(-x(1-x^2)\bigr)=-x^2\sqrt{1-x^2}=-\Psi(x)\bigl(1-W(x)\bigr)`$, and $`W\to1`$ at $`\pm1`$.

*Why it matters.* A case where everything can be checked by hand, and the test problem of the figure that learns $`W`$.

**[16.5 Certificates for learned controllers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn@safety)**

**Proposition 16.10 (barrier functions keep the state in the safe set).** Let $`S=\{x:h(x)\ge0\}`$ with $`h`$ continuously differentiable. If along the closed loop $`\nabla h(x)\cdot f(x,\pi(x))\ge-\kappa\,h(x)`$ for some $`\kappa>0`$, then every solution that starts in $`S`$ stays in $`S`$.

*Why it matters.* It turns safety into a condition that can be checked pointwise, or enforced by a small correction of any controller, including a learned one.

**Terms and notation**

- **Asymptotic stability.** An equilibrium is stable if nearby solutions stay nearby, and asymptotically stable if moreover they converge to it. Its domain of attraction is the set of initial states whose solutions converge to it. $`\mathcal D=\{x:\varphi_t(x)\to0\}`$.
- **Barrier function.** A function $`h`$ whose superlevel set $`\{h\ge0\}`$ is the safe set. The condition $`\nabla h\cdot f\ge-\kappa h`$ along the closed loop keeps every solution that starts safe in the safe set. $`\nabla h(x)\cdot f(x,\pi(x))\ge-\kappa\,h(x)`$.
- **Euler's method.** The scheme $`x_{k+1}=x_k+h\,f(x_k,t_k)`$ for $`\dot x=f(x,t)`$. Its global error is of order $`h`$, and a residual network is this scheme with learned $`f`$.
- **Lyapunov equation.** The matrix equation $`A^\top P+PA=-Q`$. A matrix $`A`$ is Hurwitz exactly when it has a solution $`P\succ0`$ for $`Q\succ0`$, and then $`x^\top Px`$ is a Lyapunov function for $`\dot x=Ax`$.
- **Lyapunov function.** A positive definite function $`V`$ that does not increase along solutions, $`\dot V=\nabla V\cdot f\le0`$. Strict decrease proves asymptotic stability, and a compact sublevel set on which it strictly decreases lies in the domain of attraction. $`V(0)=0,\quad V(x)>0,\quad\dot V(x)=\nabla V(x)\cdot f(x)<0\ (x\ne0)`$.
- **Neural ODE.** A model whose output is the time-$`T`$ flow map of a learned vector field, $`\dot x=f_\theta(x,t)`$, computed with an ODE solver and differentiated through an adjoint equation. $`\dot x=f_\theta(x,t),\quad x(0)\mapsto x(T)`$.
- **Physics-informed neural network.** A network $`u_\theta`$ trained to satisfy a differential equation by minimizing the squared residual of the equation at collocation points, plus terms for boundary or initial conditions.
- **Zubov's equation.** The equation $`\dot W=-\Psi(x)(1-W)`$ with $`W(0)=0`$ and $`\Psi`$ positive definite. Its solution with values in $`[0,1)`$ and limit 1 at the boundary characterizes the domain of attraction as $`\{W<1\}`$. $`\nabla W(x)\cdot f(x)=-\Psi(x)\bigl(1-W(x)\bigr),\quad W(0)=0`$.

**Formulas and conditions**

**Euler error.** $`f`$ $`K`$-Lipschitz in $`x`$, $`\|\ddot x\|\le M`$, step $`h`$.

$`\displaystyle \|x_k-x(t_k)\|\le\frac{hM}{2K}\bigl(e^{Kt_k}-1\bigr)`$

**Lyapunov certificates.** $`V`$ positive definite, the sublevel set compact; $`A`$ Hurwitz iff $`P\succ0`$ exists.

$`\displaystyle \begin{gathered}\dot V=\nabla V\cdot f<0\text{ on }\{V\le c\}\setminus\{0\}\ \Longrightarrow\ \{V\le c\}\subset\mathcal D;\\A^\top P+PA=-Q\end{gathered}`$

**Zubov's equation.** $`\Psi`$ positive definite; $`W(0)=0`$.

$`\displaystyle \begin{gathered}\nabla W\cdot f=-\Psi\,(1-W),\\ W=1-\exp\Bigl(-\int_0^\infty\Psi(\varphi_t(x))\,dt\Bigr),\\\mathcal D=\{W<1\}\end{gathered}`$

**Barrier condition.** Safe set $`\{h\ge0\}`$ is forward invariant.

$`\displaystyle \nabla h\cdot f\ge-\kappa h\ \Longrightarrow\ h(x(t))\ge e^{-\kappa t}h(x(0))`$

[Back to the reference](#mathematical-reference) · [Open Unit 16](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-dynamics-learn)

</details>

### [Unit 17. Reinforcement learning and optimal control](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn)

How does a reward several steps in the future change the action we take now?

<details>
<summary>10 numbered entries · 6 terms · 3 formulas</summary>

**[17.1 Markov decision processes](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn@mdp)**

**Setting 17.1 (a Markov decision process).** Finite sets of states $`\mathcal S`$ and actions $`\mathcal A`$, transition probabilities $`P(s'\mid s,a)`$, rewards $`r(s,a)\in[0,R_{\max}]`$ and a discount factor $`\gamma\in[0,1)`$. A policy $`\pi(a\mid s)`$ gives the probability of each action in each state.

*Why it matters.* It is the model of sequential decisions that reinforcement learning and optimal control share.

**Definition 17.2 (value functions).** The **value** of $`\pi`$ is $`V^\pi(s)=\mathbb E\bigl[\sum_{t\ge0}\gamma^tr(s_t,a_t)\bigm|s_0=s\bigr]`$ with $`a_t\sim\pi(\cdot\mid s_t)`$ and $`s_{t+1}\sim P(\cdot\mid s_t,a_t)`$. The **action value** $`Q^\pi(s,a)`$ is the same expectation with the first action fixed to $`a`$. The optimal value is $`V^\star(s)=\sup_\pi V^\pi(s)`$.

*Why it matters.* Values summarize the whole future in one number per state, which turns a sequential problem into a fixed-point problem.

**[17.2 The Bellman equation is a contraction](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn@bellman)**

**Theorem 17.3 (the Bellman operator is a contraction).** $`T`$ and $`T^\pi`$ are $`\gamma`$-contractions in the sup norm: $`\|TV-TU\|_\infty\le\gamma\|V-U\|_\infty`$. Hence $`T`$ has a unique fixed point, which is $`V^\star`$, and **value iteration** $`V_{k+1}=TV_k`$ satisfies

$`\displaystyle \|V_k-V^\star\|_\infty\le\gamma^k\|V_0-V^\star\|_\infty.`$

A policy that is greedy with respect to $`V^\star`$ is optimal.

*Why it matters.* It is the fact that makes dynamic programming and value-based reinforcement learning work, and it gives the rate.

**Proposition 17.4 (loss of a greedy policy).** If $`\|V-V^\star\|_\infty\le\varepsilon`$ and $`\pi`$ is greedy with respect to $`V`$, then $`V^\pi\ge V^\star-\frac{2\gamma\varepsilon}{1-\gamma}`$ in every state (Singh and Yee, 1994).

*Why it matters.* Values are a means; the policy is what is used. This converts value errors into a loss of reward.

**[17.3 Policy gradients](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn@pg)**

Let $`J(\theta)`$ be expected discounted return under a differentiable policy. REINFORCE weights the log-policy gradient by a sampled return. A baseline depending on the state alone has zero expected contribution to that gradient and can reduce variance.

**Lemma 17.5 (the log-derivative identity).** For a distribution $`p_\theta`$ and a function $`f`$ that does not depend on $`\theta`$,

$`\displaystyle \nabla_\theta\,\mathbb E_{a\sim p_\theta}f(a)=\mathbb E_{a\sim p_\theta}\bigl[f(a)\,\nabla_\theta\ln p_\theta(a)\bigr].`$

*Why it matters.* It differentiates an expectation through the sampling distribution, without differentiating $`f`$, which may be a reward from an unknown environment.

**Theorem 17.6 (the policy gradient theorem).** For the expected return under the current policy, assuming we can differentiate under the expectation, the policy gradient is

$`\displaystyle \nabla J(\theta)=\mathbb E\Bigl[\sum_t\gamma^t\,\nabla_\theta\ln\pi_\theta(a_t\mid s_t)\,Q^{\pi_\theta}(s_t,a_t)\Bigr].`$

(Williams, 1992; Sutton, McAllester, Singh and Mansour, 2000.)

*Why it matters.* It makes policy optimization a stochastic gradient method that needs no model of the environment, the basis of methods used to fine-tune language models.

**[17.4 Function approximation and the deadly triad](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn@approx)**

**Proposition 17.7 (errors in approximate value iteration).** If every fit has error $`\|V_{k+1}-TV_k\|_\infty\le\varepsilon`$, then $`\limsup_k\|V_k-V^\star\|_\infty\le\frac\varepsilon{1-\gamma}`$, and in the limit the greedy policies lose at most $`\frac{2\gamma\varepsilon}{(1-\gamma)^2}`$.

*Why it matters.* With a network in place of a table every step has an error; this is how much they can add up to, and it shows that the horizon $`1/(1-\gamma)`$ amplifies them.

**Example 17.8 (off-policy learning can diverge).** Two states have features 1 and 2, so a linear value function gives them values $`w`$ and $`2w`$. The first state moves to the second with reward 0. Semi-gradient temporal-difference learning that updates only on this transition, as off-policy data may, sets $`w\leftarrow w+\alpha(\gamma\cdot2w-w)=\bigl(1+\alpha(2\gamma-1)\bigr)w`$, which diverges whenever $`\gamma>\frac12`$ (Sutton and Barto, Section 11.2). If the second state's own transitions, ending with reward 0, are also used, as they would be when following the policy, the updates converge for small step sizes.

*Why it matters.* It shows that the contraction of the Bellman operator is lost once values are fitted by least squares from off-policy data, and why DQN needed target networks.

**[17.5 Optimal control: the linear-quadratic regulator](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn@lqr)**

**Setting 17.9 (the linear-quadratic regulator).** Dynamics $`x_{t+1}=Ax_t+Bu_t`$ and cost $`\sum_{t\ge0}\bigl(x_t^\top Qx_t+u_t^\top Ru_t\bigr)`$ with $`Q\succeq0`$ and $`R\succ0`$.

*Why it matters.* It is the problem where reinforcement learning and optimal control can be compared exactly, with a known answer.

**Theorem 17.10 (the Riccati equation).** If $`(A,B)`$ is stabilizable and $`(A,Q^{1/2})`$ is detectable, the optimal cost from $`x`$ is $`x^\top Px`$, where $`P\succeq0`$ is the unique stabilizing solution of

$`\displaystyle P=Q+A^\top PA-A^\top PB\,(R+B^\top PB)^{-1}B^\top PA,`$

and the optimal control is $`u=-Kx`$ with $`K=(R+B^\top PB)^{-1}B^\top PA`$. The recursion that applies the right-hand side to $`P_k`$, starting from $`P_0=0`$, converges to $`P`$.

*Why it matters.* Value iteration in closed form: the optimal controller of a linear system, and a Lyapunov function $`x^\top Px`$ for the closed loop.

**Terms and notation**

- **Bellman operator.** $`(TV)(s)=\max_a[r(s,a)+\gamma\sum_{s'}P(s'\mid s,a)V(s')]`$. It is a $`\gamma`$-contraction in the sup norm with fixed point $`V^\star`$, so value iteration $`V_{k+1}=TV_k`$ converges like $`\gamma^k`$. $`(TV)(s)=\max_a\Bigl[r(s,a)+\gamma\sum_{s'}P(s'\mid s,a)V(s')\Bigr]`$.
- **Deadly triad.** Function approximation, bootstrapping and off-policy data. Any two together are safe; with all three, temporal-difference learning can diverge.
- **Linear-quadratic regulator.** The control problem $`x_{t+1}=Ax_t+Bu_t`$ with cost $`\sum_t(x_t^\top Qx_t+u_t^\top Ru_t)`$. Its optimal cost is $`x^\top Px`$ with $`P`$ from the Riccati equation, and its optimal control is linear, $`u=-Kx`$. $`P=Q+A^\top PA-A^\top PB(R+B^\top PB)^{-1}B^\top PA`$.
- **Markov decision process.** States, actions, transition probabilities $`P(s'\mid s,a)`$, rewards $`r(s,a)`$ and a discount factor $`\gamma\in[0,1)`$. A policy $`\pi(a\mid s)`$ chooses actions, and the goal is to maximize the expected discounted sum of rewards. $`(\mathcal S,\mathcal A,P,r,\gamma)`$.
- **Policy gradient.** The gradient of the expected return with respect to the parameters of a policy, $`\nabla J=\mathbb E[\sum_t\gamma^t\nabla\ln\pi_\theta(a_t\mid s_t)Q^{\pi_\theta}(s_t,a_t)]`$. REINFORCE estimates it from sampled returns, and a baseline reduces the variance without bias.
- **Value function.** The expected discounted return from a state, $`V^\pi(s)=\mathbb E[\sum_t\gamma^tr_t\mid s_0=s]`$, or from a state and a first action, $`Q^\pi(s,a)`$. The optimal value is $`V^\star=\sup_\pi V^\pi`$. $`V^\pi(s)=\mathbb E\Bigl[\sum_{t\ge0}\gamma^tr(s_t,a_t)\Bigm|s_0=s\Bigr]`$.

**Formulas and conditions**

**Bellman contraction.** Value iteration $`V_{k+1}=TV_k`$; a greedy policy loses at most $`2\gamma\varepsilon/(1-\gamma)`$.

$`\displaystyle \|TV-TU\|_\infty\le\gamma\|V-U\|_\infty,\qquad\|V_k-V^\star\|_\infty\le\gamma^k\|V_0-V^\star\|_\infty`$

**Policy gradient.** From $`\nabla\mathbb Ef=\mathbb E[f\nabla\ln p]`$; a baseline $`b(s)`$ can be subtracted from $`Q`$.

$`\displaystyle \nabla J(\theta)=\mathbb E\Bigl[\sum_t\gamma^t\nabla_\theta\ln\pi_\theta(a_t\mid s_t)\,Q^{\pi_\theta}(s_t,a_t)\Bigr]`$

**Riccati equation.** Linear-quadratic regulator; optimal $`u=-Kx`$, cost $`x^\top Px`$.

$`\displaystyle \begin{gathered}P=Q+A^\top PA-A^\top PB(R+B^\top PB)^{-1}B^\top PA,\\K=(R+B^\top PB)^{-1}B^\top PA\end{gathered}`$

[Back to the reference](#mathematical-reference) · [Open Unit 17](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rl-learn)

</details>

### [Unit 18. Robustness and verification](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn)

How can we certify that every input in a neighborhood gets the same label?

<details>
<summary>6 numbered entries · 6 terms · 4 formulas</summary>

**[18.1 Adversarial examples](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn@adversarial)**

The **robust error** counts an example if some allowed perturbation leads to a wrong prediction. The fast gradient sign method takes an $`\ell_\infty`$ step in the sign of the input gradient of the loss. Failure to find an attack does not certify robustness.

**Adversarial training.** $`\min_\theta\mathbb E\max_{\|\delta\|\le\varepsilon}\ell(f_\theta(x+\delta),y)`$.

*Why it matters.* The standard defense: it trains on the worst case near each example. It makes attacks harder but certifies nothing.

**Proposition 18.1 (the closest adversarial example of a linear classifier).** Let $`f(x)=w^\top x+b`$ with $`w\ne0`$ and $`f(x)>0`$. The smallest $`\|\delta\|_p`$ with $`f(x+\delta)\le0`$ is $`f(x)/\|w\|_q`$, where $`\frac1p+\frac1q=1`$.

*Why it matters.* It explains why adversarial examples are easy in high dimension: in $`\ell_\infty`$ the relevant norm is $`\|w\|_1`$, which grows with the number of coordinates.

**[18.2 Lipschitz certificates](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn@lipschitz)**

**Proposition 18.2 (a margin and a Lipschitz constant certify a radius).** Let $`f:\mathbb R^d\to\mathbb R^K`$ predict $`y`$ at $`x`$ with margin $`m(x)=f_y(x)-\max_{j\ne y}f_j(x)>0`$, and let every difference $`f_y-f_j`$ be $`L`$-Lipschitz in a norm $`\|\cdot\|`$. Then the prediction is $`y`$ at every $`x+\delta`$ with $`\|\delta\|<m(x)/L`$.

*Why it matters.* It is the simplest robustness certificate: two numbers, and a guarantee for a whole ball of inputs.

**Proposition 18.3 (the layer-wise Lipschitz bound).** For $`f=W_L\sigma(W_{L-1}\cdots\sigma(W_1x))`$ with a 1-Lipschitz activation (ReLU or tanh), $`\mathrm{Lip}_2(f)\le\prod_{\ell=1}^L\|W_\ell\|_2`$.

*Why it matters.* It is cheap to compute and to control in training, and it is the same product that appears in the margin bounds of Unit 12.

**[18.3 Interval bound propagation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn@ibp)**

The **wrapping effect** is the loss of dependence information when each layer replaces its reachable set by a box. An interval may contain combinations that no single input produces.

**Proposition 18.4 (interval bounds are sound).** For every $`x`$ in the input box, $`f(x)`$ lies in the output box computed this way.

*Why it matters.* It is the cheapest sound verifier, usable inside training, and the same interval arithmetic helps check neural Lyapunov functions.

**[18.4 Exact verification and its cost](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn@exact)**

**Proposition 18.5 (a mixed-integer encoding of the ReLU).** Suppose $`l\le z\le u`$ with $`l<0<u`$. Then $`y=\max(0,z)`$ if and only if there is $`a\in\{0,1\}`$ with

$`\displaystyle y\ge0,\quad y\ge z,\quad y\le u\,a,\quad y\le z-l(1-a).`$

*Why it matters.* It turns exact verification of a ReLU network into a standard optimization problem, with one binary variable per unstable unit.

**Theorem 18.6 (ReLU reachability is NP-complete).** For a ReLU network with rational parameters and linear input and output constraints, deciding whether **there exists** a feasible input whose output meets those constraints is NP-complete. To check a universal safety claim, pose the search for a counterexample as a reachability problem. See [Katz et al.](https://arxiv.org/abs/1702.01135) and the [reachability proof by Sälzer and Lange](https://arxiv.org/abs/2108.13179).

*Why it matters.* An activation pattern reduces the question to linear feasibility. A search may have to consider many patterns, so practical verifiers first use inexpensive bounds to rule out whole groups of them.

**[18.5 Verifying learned systems](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn@closedloop)**

**Verifying learned controllers and certificates.** Check $`\nabla V_\theta\cdot f(x,\pi_\theta(x))<0`$ on a region with sound bounds or complete solvers; retrain on counterexamples.

*Why it matters.* It is where Units 16 to 18 meet: a learned controller becomes trustworthy only when a verifier has checked its certificate.

**Terms and notation**

- **Adversarial example.** An input changed by a small perturbation, often imperceptible, that changes a network's prediction. For a linear classifier the smallest $`\ell_p`$ perturbation has size $`f(x)/\|w\|_q`$. $`\min\{\|\delta\|_p:f(x+\delta)\le0\}=\frac{f(x)}{\|w\|_q}`$.
- **Adversarial training.** Training on the worst-case loss over a ball around each example, $`\min_\theta\mathbb E\max_{\|\delta\|\le\varepsilon}\ell(f_\theta(x+\delta),y)`$, with the inner maximum approximated by projected gradient steps. $`\min_\theta\ \mathbb E\max_{\|\delta\|\le\varepsilon}\ell\bigl(f_\theta(x+\delta),y\bigr)`$.
- **Certified radius.** A radius within which a prediction provably cannot change. A margin $`m(x)`$ and a Lipschitz constant $`L`$ of the margin functions certify the radius $`m(x)/L`$. $`\|\delta\|<\frac{m(x)}{L}\ \Longrightarrow\ \arg\max_jf_j(x+\delta)=y`$.
- **Complete verification.** A verifier is sound if what it proves is true, and complete if it can prove every true property. Interval and linear bounds are sound but not complete; mixed-integer programs and SMT solvers are complete, at exponential worst-case cost.
- **Interval bound propagation.** Pushing a box of inputs through a network: a linear layer maps center $`c`$ and radius $`r`$ to $`Wc+b`$ and $`|W|\,r`$, a ReLU clips the bounds at 0. The result contains every output, but loosens with depth. $`c\mapsto Wc+b,\qquad r\mapsto|W|\,r`$.
- **Unstable unit.** A ReLU whose input takes both signs on the region being verified. Only unstable units need a binary variable in an exact encoding, so their number sets the cost of complete verification.

**Formulas and conditions**

**Closest adversarial example.** Linear $`f(x)=w^\top x+b`$ with $`f(x)>0`$.

$`\displaystyle \min\{\|\delta\|_p:f(x+\delta)\le0\}=\frac{f(x)}{\|w\|_q},\qquad\tfrac1p+\tfrac1q=1`$

**Certified radius.** $`m`$ the margin, $`L`$ a Lipschitz constant of each $`f_y-f_j`$; 1-Lipschitz activations.

$`\displaystyle \|\delta\|<\frac{m(x)}L\ \Longrightarrow\ \text{same prediction},\qquad\mathrm{Lip}_2(f)\le\prod_\ell\|W_\ell\|_2`$

**Interval propagation.** Then ReLU clips both bounds at 0.

$`\displaystyle x\in[c-r,c+r]\ \Longrightarrow\ Wx+b\in\bigl[Wc+b-|W|r,\ Wc+b+|W|r\bigr]`$

**ReLU as constraints.** Given bounds $`l\le z\le u`$ with $`l<0<u`$.

$`\displaystyle y=\max(0,z)\iff y\ge0,\ y\ge z,\ y\le ua,\ y\le z-l(1-a),\ a\in\{0,1\}`$

[Back to the reference](#mathematical-reference) · [Open Unit 18](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-verify-learn)

</details>

### [Unit 19. Infinite width and the neural tangent kernel](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn)

When does a wide network train like a kernel method?

<details>
<summary>10 numbered entries · 9 terms · 6 formulas</summary>

**[19.1 Kernels and random features](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn@kernels)**

**Definition 19.1 (kernel).** A **kernel** is a function $`k(x,x')=\langle\varphi(x),\varphi(x')\rangle`$ for some feature map $`\varphi`$ into a Hilbert space. Equivalently, $`k`$ is symmetric and every Gram matrix $`K=\bigl(k(x_i,x_j)\bigr)_{i,j\le n}`$ is positive semidefinite. **Kernel ridge regression** with $`\lambda>0`$ predicts

$`\displaystyle \hat f(x)=k(x,X)\,(K+\lambda I)^{-1}y,`$

where $`k(x,X)=\bigl(k(x,x_1),\dots,k(x,x_n)\bigr)`$. As $`\lambda\to0`$, with $`K`$ invertible, it becomes the interpolant $`k(x,X)K^{-1}y`$, the one of smallest norm in the kernel's function space.

*Why it matters.* Kernels are linear models in features that are never computed. They are the limit of networks with random, frozen features, and of very wide trained networks, so they are the reference point for what training adds.

**Proposition 19.2 (random features approximate a kernel).** Let $`k(x,x')=\mathbb E_w\bigl[\phi(w\cdot x)\,\phi(w\cdot x')\bigr]`$ for random weights $`w`$ with finite variance of the feature product, and draw $`w_1,\dots,w_m`$ independently. Then

$`\displaystyle k_m(x,x')=\frac1m\sum_{j=1}^m\phi(w_j\cdot x)\,\phi(w_j\cdot x')`$

satisfies $`\mathbb Ek_m(x,x')=k(x,x')`$ and $`\mathrm{Var}\,k_m(x,x')=\frac1m\mathrm{Var}\bigl[\phi(w\cdot x)\,\phi(w\cdot x')\bigr]`$, so $`|k_m-k|`$ is of order $`1/\sqrt m`$ (Rahimi and Recht, 2007).

*Why it matters.* It turns a network with a random first layer into a kernel method and back: a few thousand random units already behave like the kernel, and the error falls like $`1/\sqrt m`$.

**Example 19.3 (the arc-cosine kernel).** For ReLU features with $`w\sim\mathcal N(0,I)`$ the kernel depends only on the lengths of $`x`$ and $`x'`$ and the angle $`\theta`$ between them:

$`\displaystyle k(x,x')=\frac{\|x\|\,\|x'\|}{2\pi}\bigl(\sin\theta+(\pi-\theta)\cos\theta\bigr)`$

(Cho and Saul, 2009). At $`\theta=0`$ it gives $`\|x\|^2/2`$, the second moment of $`\mathrm{ReLU}(z)`$ for $`z\sim\mathcal N(0,\|x\|^2)`$.

*Why it matters.* It makes the kernels of ReLU networks explicit, so their eigenvalues, and with them the speed at which each kind of target is learned, can be computed.

**[19.2 The neural tangent kernel](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn@ntk)**

Use the squared loss $`\tfrac12\sum_i(f(x_i;\theta)-y_i)^2`$. The tangent kernel measures how changing the parameters for one example changes predictions on the others.

**Definition 19.4 (neural tangent kernel).** The **neural tangent kernel** of $`f`$ at $`\theta`$ is $`\Theta_\theta(x,x')=\nabla_\theta f(x;\theta)\cdot\nabla_\theta f(x';\theta)`$: the kernel whose feature map is the gradient of the output with respect to the parameters.

*Why it matters.* It is the kernel that governs gradient descent on any model: the outputs move by $`-\Theta`$ times the residual, whatever the architecture.

**Proposition 19.5 (training in function space).** Along gradient flow, the vector of training outputs $`u_i(t)=f\bigl(x_i;\theta(t)\bigr)`$ satisfies

$`\displaystyle \dot u=-\Theta(t)\,(u-y),`$

where $`\Theta(t)`$ is the $`n\times n`$ Gram matrix of the neural tangent kernel at $`\theta(t)`$. If $`\Theta(t)\succeq\lambda I`$ for all $`t`$, then $`\|u(t)-y\|\le e^{-\lambda t}\|u(0)-y\|`$.

*Why it matters.* The residual decays rapidly if every direction has enough curvature in the tangent kernel. A small eigenvalue leaves a slowly learned direction.

**[19.3 Why the kernel stays fixed](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn@width)**

**Setting 19.6 (a wide two-layer network).** $`f(x)=\frac1{\sqrt m}\sum_{j=1}^ma_j\,\sigma(w_j\cdot x)`$, with all $`a_j`$ and $`w_j`$ drawn independently from standard Gaussians at initialization. The factor $`1/\sqrt m`$ is the **NTK parameterization**: it keeps $`f(x)`$ of order 1 at initialization, by the central limit theorem.

*Why it matters.* The $`1/\sqrt m`$ keeps the output of order 1 at any width, which is what makes a limit $`m\to\infty`$ exist, and it decides that the limit is a kernel method.

**Proposition 19.7 (the kernel at initialization concentrates).** At initialization

$`\displaystyle \Theta_0(x,x')=\frac1m\sum_{j=1}^m\Bigl[\sigma(w_j\cdot x)\,\sigma(w_j\cdot x')+a_j^2\,\sigma'(w_j\cdot x)\,\sigma'(w_j\cdot x')\,x\cdot x'\Bigr],`$

an average of $`m`$ independent terms. It converges to the deterministic kernel $`\Theta_\infty(x,x')=\mathbb E\bigl[\sigma(w\cdot x)\sigma(w\cdot x')\bigr]+\mathbb E\bigl[\sigma'(w\cdot x)\sigma'(w\cdot x')\bigr]\,x\cdot x'`$, with fluctuations of order $`1/\sqrt m`$.

*Why it matters.* A random network of large width has a deterministic kernel, so its training is predictable before it starts.

**Theorem 19.8 (gradient descent on wide networks converges).** Let $`\|x_i\|=1`$ with no two inputs parallel, let the labels be bounded, and let $`\lambda_0>0`$ be the smallest eigenvalue of the matrix $`H^\infty_{ij}=x_i\cdot x_j\,\mathbb P_w\bigl(w\cdot x_i\ge0,\ w\cdot x_j\ge0\bigr)`$, $`w\sim\mathcal N(0,I)`$. Train only the first layer of a two-layer ReLU network with $`a_j=\pm1`$ and $`w_j\sim\mathcal N(0,I)`$. If $`m=\Omega\bigl(n^6/(\lambda_0^4\delta^3)\bigr)`$, then with probability at least $`1-\delta`$ gradient flow satisfies $`\|u(t)-y\|^2\le e^{-\lambda_0t}\|u(0)-y\|^2`$ (Du, Zhai, Póczos and Singh, 2019).

*Why it matters.* It was among the first proofs that gradient descent finds a global minimum of a nonconvex neural network loss, for any labels, once the network is wide enough.

**[19.4 Lazy training and feature learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn@lazy)**

**Theorem 19.9 (lazy training).** Multiply the model by a factor $`\alpha`$, divide the loss by $`\alpha^2`$, and let $`f(\cdot;\theta_0)=0`$. As $`\alpha\to\infty`$, gradient flow on $`\theta`$ stays uniformly close, on every bounded time interval, to gradient flow on the linearized model, and the parameters move by $`O(1/\alpha)`$ (Chizat, Oyallon and Bach, 2019).

*Why it matters.* It shows that the kernel regime is a matter of scale, not of neural networks, and it explains both what wide networks provably do and what they then cannot do.

**Remark 19.10 (feature learning).** With the **mean-field** scaling $`f(x)=\frac1m\sum_ja_j\sigma(w_j\cdot x)`$ instead, the weights of the units move by order 1 and the features change; the infinite-width limit is then a nonlinear evolution of the distribution of $`(a_j,w_j)`$, not a kernel method. For some targets, such as functions of one unknown direction of a high-dimensional input, networks that learn features need far fewer samples than any fixed kernel. The scale of initialization moves a model between the two regimes (Woodworth et al., 2020).

*Why it matters.* It is the regime in which networks beat every fixed kernel, for instance on targets that depend on one unknown direction, and so it is where the theory of deep learning still has to go.

**Terms and notation**

- **Arc-cosine kernel.** The kernel of ReLU features with Gaussian weights, $`\mathbb E_{w\sim\mathcal N(0,I)}[\mathrm{ReLU}(w\cdot x)\mathrm{ReLU}(w\cdot x')]`$, which depends only on the lengths of $`x`$ and $`x'`$ and the angle $`\theta`$ between them. $`k(x,x')=\frac{\|x\|\,\|x'\|}{2\pi}\bigl(\sin\theta+(\pi-\theta)\cos\theta\bigr)`$.
- **Feature learning.** Training in which the hidden units change by order 1, so that the features, and the kernel, adapt to the data. The mean-field scaling $`\frac1m\sum_ja_j\sigma(w_j\cdot x)`$ and a small initialization produce it; it is also called the rich regime.
- **Kernel.** A function $`k(x,x')=\langle\varphi(x),\varphi(x')\rangle`$ for some feature map $`\varphi`$ into a Hilbert space. Equivalently, a symmetric function all of whose Gram matrices $`\bigl(k(x_i,x_j)\bigr)_{i,j}`$ are positive semidefinite.
- **Kernel ridge regression.** The predictor $`\hat f(x)=k(x,X)(K+\lambda I)^{-1}y`$: ridge regression in the features of a kernel, computed from the $`n\times n`$ Gram matrix alone. As $`\lambda\to0`$ it becomes the interpolant of smallest norm in the kernel's function space. $`\hat f(x)=k(x,X)\,(K+\lambda I)^{-1}y`$.
- **Lazy training.** Training in which the parameters move so little that the model stays close to its linearization $`f(x;\theta_0)+\nabla_\theta f(x;\theta_0)\cdot(\theta-\theta_0)`$, a kernel method with the kernel of initialization. Large width with the $`1/\sqrt m`$ scaling, or a large output scale, produces it. $`f_{\mathrm{lin}}(x;\theta)=f(x;\theta_0)+\nabla_\theta f(x;\theta_0)\cdot(\theta-\theta_0)`$.
- **Neural tangent kernel.** The kernel $`\Theta_\theta(x,x')=\nabla_\theta f(x;\theta)\cdot\nabla_\theta f(x';\theta)`$, whose features are the gradients of the output with respect to the parameters. Under gradient flow on the squared loss the training outputs move by $`\dot u=-\Theta(u-y)`$.
- **NTK parameterization.** Writing a layer as $`\frac1{\sqrt m}\sum_{j=1}^ma_j\sigma(w_j\cdot x)`$ with weights of order 1, so that the output stays of order 1 by the central limit theorem and each weight has an effect of order $`1/\sqrt m`$. With the factor $`\frac1m`$ instead it is the mean-field parameterization. $`f(x)=\frac1{\sqrt m}\sum_{j=1}^ma_j\,\sigma(w_j\cdot x)`$.
- **Random features.** Features $`\phi(w_j\cdot x)`$ with random weights $`w_j`$ that are drawn once and never trained. Their average $`\frac1m\sum_j\phi(w_j\cdot x)\phi(w_j\cdot x')`$ approximates the kernel $`\mathbb E_w[\phi(w\cdot x)\phi(w\cdot x')]`$ with an error of order $`1/\sqrt m`$. $`k_m(x,x')=\frac1m\sum_{j=1}^m\phi(w_j\cdot x)\,\phi(w_j\cdot x')`$.
- **Spectral bias.** The tendency of kernel gradient descent, and of wide networks, to fit the part of a target along the top eigenvectors of the kernel first. For the kernels of ReLU networks these are the smooth, low-frequency components, so rough details are learned last.

**Formulas and conditions**

**Random features.** $`w_j`$ independent, $`\mathbb Ek_m=k`$.

$`\displaystyle \begin{gathered} k_m(x,x')=\frac1m\sum_{j=1}^m\phi(w_j\cdot x)\,\phi(w_j\cdot x'), \\ \mathrm{Var}\,k_m=\frac1m\mathrm{Var}\bigl[\phi(w\cdot x)\,\phi(w\cdot x')\bigr] \end{gathered}`$

**Arc-cosine kernel.** $`\theta`$ the angle between $`x`$ and $`x'`$.

$`\displaystyle \mathbb E_{w\sim\mathcal N(0,I)}\bigl[\mathrm{ReLU}(w\cdot x)\,\mathrm{ReLU}(w\cdot x')\bigr]=\frac{\|x\|\,\|x'\|}{2\pi}\bigl(\sin\theta+(\pi-\theta)\cos\theta\bigr)`$

**Training in function space.** Gradient flow on $`\frac12\sum_i(f(x_i)-y_i)^2`$; $`\Theta`$ the neural tangent kernel.

$`\displaystyle \dot u=-\Theta(t)\,(u-y),\qquad\Theta(t)\succeq\lambda I\ \Longrightarrow\ \|u(t)-y\|\le e^{-\lambda t}\|u(0)-y\|`$

**Kernel gradient flow.** A constant kernel, as for a linearized network.

$`\displaystyle \begin{gathered}u(t)=y+e^{-\Theta t}\bigl(u(0)-y\bigr),\\f_t(x)=f_0(x)+\Theta(x,X)\,\Theta^{-1}\bigl(I-e^{-\Theta t}\bigr)\bigl(y-u(0)\bigr)\end{gathered}`$

**NTK of a two-layer network.** $`f=\frac1{\sqrt m}\sum_ja_j\sigma(w_j\cdot x)`$, both layers trained; fluctuations $`O(1/\sqrt m)`$.

$`\displaystyle \Theta_\infty(x,x')=\mathbb E\bigl[\sigma(w\cdot x)\,\sigma(w\cdot x')\bigr]+\mathbb E\bigl[\sigma'(w\cdot x)\,\sigma'(w\cdot x')\bigr]\,x\cdot x'`$

**Wide-network convergence.** First layer of a ReLU network trained, $`\lambda_0=\lambda_{\min}(H^\infty)`$, probability $`1-\delta`$.

$`\displaystyle m=\Omega\Bigl(\frac{n^6}{\lambda_0^4\delta^3}\Bigr)\ \Longrightarrow\ \|u(t)-y\|^2\le e^{-\lambda_0t}\|u(0)-y\|^2`$

[Back to the reference](#mathematical-reference) · [Open Unit 19](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-ntk-learn)

</details>

### [Unit 20. The implicit bias of gradient descent](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn)

If several predictors fit all the labels, which one does the training algorithm choose?

<details>
<summary>6 numbered entries · 7 terms · 5 formulas</summary>

**[20.1 Many minimizers, one answer](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn@minnorm)**

**Theorem 20.1 (gradient descent finds the closest interpolant).** Let $`X\in\mathbb R^{n\times d}`$ have rank $`n<d`$ and $`L(w)=\frac12\|Xw-y\|^2`$. Gradient descent $`w_{k+1}=w_k-\eta X^\top(Xw_k-y)`$ with $`0<\eta<2/\lambda_{\max}(XX^\top)`$ converges to

$`\displaystyle w_\infty=w_0+X^\top(XX^\top)^{-1}(y-Xw_0),`$

the interpolant closest to $`w_0`$. From $`w_0=0`$ it is the minimum-norm interpolant $`X^\top(XX^\top)^{-1}y`$.

*Why it matters.* It is the simplest case of implicit bias: the loss has a whole set of minimizers, and the algorithm, not the loss, picks the one of smallest distance to where it started.

**[20.2 Separable data: the maximum margin](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn@margin)**

**Theorem 20.2 (gradient descent converges to the maximum margin).** Let the data be linearly separable, and let $`\hat w=\arg\min\{\|w\|:y_iw\cdot x_i\ge1\text{ for all }i\}`$, the hard-margin support vector machine. Gradient descent on the logistic loss with a small enough constant step satisfies

$`\displaystyle w_t=\hat w\,\log t+\rho_t,`$

with $`\rho_t`$ bounded for almost every dataset. So $`w_t/\|w_t\|\to\hat w/\|\hat w\|`$, but only at the rate $`\bigl\|\frac{w_t}{\|w_t\|}-\frac{\hat w}{\|\hat w\|}\bigr\|=O\bigl(\frac1{\log t}\bigr)`$ (Soudry, Hoffer, Nacson, Gunasekar and Srebro, 2018).

*Why it matters.* It explains why training long after the training error reaches zero still helps: the margin keeps growing, and margin bounds improve with it.

**[20.3 The geometry of the algorithm](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn@geometry)**

**Theorem 20.3 (mirror descent finds the closest interpolant in its geometry).** Let $`\psi`$ be strictly convex and differentiable, and run mirror descent $`\nabla\psi(w_{k+1})=\nabla\psi(w_k)-\eta\nabla L(w_k)`$ on $`L(w)=\frac12\|Xw-y\|^2`$ from $`w_0`$. If the iterates converge to an interpolant $`w_\infty`$, then

$`\displaystyle \begin{aligned}w_\infty&=\arg\min\bigl\{D_\psi(w,w_0):Xw=y\bigr\},\\D_\psi(w,w_0)&=\psi(w)-\bigl(\psi(w_0)+\nabla\psi(w_0)\cdot(w-w_0)\bigr),\end{aligned}`$

the interpolant closest to $`w_0`$ in Bregman divergence (Gunasekar, Lee, Soudry and Srebro, 2018).

*Why it matters.* It shows that the implicit bias belongs to the geometry of the algorithm: change the potential and the same loss yields a different answer, such as a sparse one.

**[20.4 Depth and the scale of initialization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn@diagonal)**

The two factors start with equal entries $`\alpha>0`$. The initial prediction is zero for every such $`\alpha`$, yet the parameter gradients and the selected interpolant depend on that scale.

**Setting 20.4 (a diagonal linear network).** Write the weight vector as $`w=u\odot u-v\odot v`$ with $`u,v\in\mathbb R^d`$: a linear model computed by a two-layer network with diagonal weights. Run gradient flow on $`L(u,v)=\frac12\|Xw-y\|^2`$ from $`u_0=v_0=\alpha\mathbf 1`$, so that $`w_0=0`$.

*Why it matters.* It is the smallest model in which depth changes the bias without changing what can be expressed, so the effect of the parameterization can be computed exactly.

**Theorem 20.5 (the scale of initialization moves the bias between $`\ell_1`$ and $`\ell_2`$).** If the flow converges to an interpolant $`w_\infty`$, then

$`\displaystyle \begin{aligned}w_\infty&=\arg\min\Bigl\{Q_\alpha(w)=\alpha^2\sum_{i=1}^dq\Bigl(\frac{w_i}{\alpha^2}\Bigr):Xw=y\Bigr\},\\q(z)&=2-\sqrt{4+z^2}+z\,\mathrm{arcsinh}\frac z2.\end{aligned}`$

As $`\alpha\to\infty`$, $`Q_\alpha(w)\approx\|w\|_2^2/(4\alpha^2)`$; as $`\alpha\to0`$, $`Q_\alpha(w)`$ is dominated by $`\log(1/\alpha^2)\,\|w\|_1`$ (Woodworth et al., 2020).

*Why it matters.* One number, the scale of initialization, moves the same network from the kernel regime to a sparsity-seeking one; it is a solvable picture of lazy training against feature learning.

**[20.5 Step size and flat minima](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn@flat)**

**Proposition 20.6 (large steps cannot stay in sharp minima).** Let $`\theta^\star`$ be a minimum of a twice continuously differentiable loss $`L`$, with Hessian $`H`$. If $`\lambda_{\max}(H)>2/\eta`$, then $`\theta^\star`$ is unstable for gradient descent with step $`\eta`$: arbitrarily small perturbations along the top eigenvector grow under the linearized iteration $`\theta_{k+1}-\theta^\star=(I-\eta H)(\theta_k-\theta^\star)`$.

*Why it matters.* It is a bias of the step size: among the many minimizers of an overparameterized loss, larger steps can only find flatter ones.

**Terms and notation**

- **Bregman divergence.** The gap $`D_\psi(w,w')=\psi(w)-\psi(w')-\nabla\psi(w')\cdot(w-w')`$ between a strictly convex function and its tangent. For $`\psi=\frac12\|w\|^2`$ it is $`\frac12\|w-w'\|^2`$, and for the entropy on probability vectors it is the KL divergence.
- **Diagonal linear network.** The linear model $`w=u\odot u-v\odot v`$, computed by a two-layer network with diagonal weights. From $`u=v=\alpha\mathbf 1`$ gradient flow returns $`\arg\min\{Q_\alpha(w):Xw=y\}`$: close to the minimum $`\ell_1`$ norm for small $`\alpha`$ and to the minimum $`\ell_2`$ norm for large $`\alpha`$.
- **Edge of stability.** The regime seen in full-batch training of neural networks, in which the sharpness rises to about $`2/\eta`$ and then hovers there while the loss keeps decreasing over long times, though not monotonically (Cohen et al., 2021). $`\lambda_{\max}\bigl(\nabla^2L(\theta_k)\bigr)\approx2/\eta`$.
- **Logistic loss.** The loss $`\log\bigl(1+e^{-yf}\bigr)`$ for a label $`y=\pm1`$ and a score $`f`$. On separable data it can be made as small as one likes, so it has no minimizer and only the direction of the weights converges. $`\ell(y,f)=\log\bigl(1+e^{-yf}\bigr)`$.
- **Mirror descent.** The update $`\nabla\psi(w_{k+1})=\nabla\psi(w_k)-\eta\nabla L(w_k)`$ for a strictly convex potential $`\psi`$. With $`\psi=\frac12\|w\|^2`$ it is gradient descent; with the entropy it is the multiplicative update $`w_{k+1}=w_k\odot e^{-\eta\nabla L(w_k)}`$.
- **Sharpness.** The largest eigenvalue $`\lambda_{\max}\bigl(\nabla^2L\bigr)`$ of the Hessian of the loss at a point. Gradient descent with step $`\eta`$ can converge only to minima whose sharpness is at most $`2/\eta`$.
- **Support vector machine.** The hard-margin support vector machine $`\hat w=\arg\min\{\|w\|:y_iw\cdot x_i\ge1\}`$ is the linear separator with the largest margin, $`1/\|\hat w\|`$. Its support vectors are the examples with $`y_i\hat w\cdot x_i=1`$. $`\hat w=\arg\min\{\|w\|:y_iw\cdot x_i\ge1\ \text{for all }i\}`$.

**Formulas and conditions**

**Closest interpolant.** Gradient descent on $`\frac12\|Xw-y\|^2`$, $`\mathrm{rank}\,X=n<d`$, $`0<\eta<2/\lambda_{\max}(XX^\top)`$.

$`\displaystyle w_\infty=w_0+X^\top(XX^\top)^{-1}(y-Xw_0)`$

**Maximum-margin limit.** Logistic loss on separable data; $`\hat w`$ the hard-margin support vector machine.

$`\displaystyle \begin{gathered} w_t=\hat w\log t+\rho_t, \\ \Bigl\|\frac{w_t}{\|w_t\|}-\frac{\hat w}{\|\hat w\|}\Bigr\|=O\Bigl(\frac1{\log t}\Bigr) \end{gathered}`$

**Mirror descent bias.** $`\nabla\psi(w_{k+1})=\nabla\psi(w_k)-\eta\nabla L(w_k)`$, when it converges to an interpolant.

$`\displaystyle w_\infty=\arg\min\bigl\{D_\psi(w,w_0):Xw=y\bigr\}`$

**Diagonal networks.** $`w=u\odot u-v\odot v`$ from $`u=v=\alpha\mathbf 1`$: $`\ell_2`$ as $`\alpha\to\infty`$, $`\ell_1`$ as $`\alpha\to0`$.

$`\displaystyle \begin{gathered} w_\infty=\arg\min\Bigl\{\alpha^2\sum_iq\Bigl(\frac{w_i}{\alpha^2}\Bigr):Xw=y\Bigr\}, \\  q(z)=2-\sqrt{4+z^2}+z\,\mathrm{arcsinh}\frac z2 \end{gathered}`$

**Stability of a minimum.** Step size $`\eta`$; along the top eigenvector the error is multiplied by $`1-\eta\lambda`$.

$`\displaystyle \lambda_{\max}\bigl(\nabla^2L(\theta^\star)\bigr)>\frac2\eta\ \Longrightarrow\ \theta^\star\text{ is unstable for gradient descent}`$

[Back to the reference](#mathematical-reference) · [Open Unit 20](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-implicit-learn)

</details>

### [Unit 21. Initialization and normalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-learn)

How do we keep activations and gradients at useful scales as depth grows?

<details>
<summary>7 numbered entries · 6 terms · 3 formulas</summary>

**[21.1 Signals at initialization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-learn@forward)**

**Setting 21.1 (a random deep network).** Layers $`z^{\ell+1}=W^{\ell+1}\phi(z^\ell)+b^{\ell+1}`$ of width $`n`$, with independent entries $`W_{ij}\sim\mathcal N(0,\sigma_w^2/n)`$ and $`b_i\sim\mathcal N(0,\sigma_b^2)`$, and a fixed input.

*Why it matters.* Every network starts as such a random composition, and whether training can begin at all depends on what it does to signals.

**Proposition 21.2 (the variance recursion).** For every unit, $`\mathbb E\bigl[(z_i^{\ell+1})^2\bigr]=\sigma_w^2\,\mathbb E\bigl[\phi(z_j^\ell)^2\bigr]+\sigma_b^2`$. When the width is large, the units of a layer are approximately independent $`\mathcal N(0,q^\ell)`$, and the variances follow

$`\displaystyle q^{\ell+1}=\sigma_w^2\,\mathbb E_{z\sim\mathcal N(0,q^\ell)}\bigl[\phi(z)^2\bigr]+\sigma_b^2.`$

*Why it matters.* A whole random network is summarized by one scalar map, which says at a glance whether signals explode, vanish or settle.

**Corollary 21.3 (He and Glorot initialization).** For ReLU and a symmetric pre-activation of second moment $`q`$, $`\mathbb E[\mathrm{ReLU}(z)^2]=q/2`$, so with $`\sigma_b=0`$ the variance is multiplied by $`\sigma_w^2/2`$ in every layer and stays constant exactly when $`\sigma_w^2=2`$, the scale of He, Zhang, Ren and Sun (2015). For tanh, whose slope at 0 is 1, small signals keep their size when $`\sigma_w^2=1`$. Glorot and Bengio (2010) took $`\mathrm{Var}\,W_{ij}=2/(n_{\mathrm{in}}+n_{\mathrm{out}})`$ to balance the forward and backward passes when the widths differ.

*Why it matters.* They are the default initializations of deep learning libraries, and both are read off the variance recursion.

**[21.2 Gradients at initialization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-learn@backward)**

**Proposition 21.4 (the gradient recursion).** Treat the weights of the backward pass as independent of those of the forward pass, an approximation that becomes exact in the wide limit for many architectures. Then at a fixed point $`q`$ of the variance recursion the backpropagated signal satisfies

$`\displaystyle \begin{gathered} \mathbb E\|\delta^\ell\|^2=\chi\,\mathbb E\|\delta^{\ell+1}\|^2, \\ \chi=\sigma_w^2\,\mathbb E_{z\sim\mathcal N(0,q)}\bigl[\phi'(z)^2\bigr], \end{gathered}`$

so over $`L`$ layers gradients are multiplied by about $`\chi^L`$.

*Why it matters.* It is the quantitative form of vanishing and exploding gradients at initialization: over $`L`$ layers, gradients scale like $`\chi^{L/2}`$.

**[21.3 Order and chaos](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-learn@chaos)**

The ordered regime contracts differences between nearly identical inputs. In the chaotic regime small differences can grow. At the boundary the derivative of the correlation map at 1 is 1.

**Proposition 21.5 (the correlation map).** Let two inputs reach layer $`\ell`$ with variance $`q^\ast`$, a fixed point of the variance recursion, and correlation $`c^\ell`$. In the wide limit their correlation in the next layer is

$`\displaystyle c^{\ell+1}=\frac1{q^\ast}\Bigl(\sigma_w^2\,\mathbb E\bigl[\phi(u_1)\,\phi(u_2)\bigr]+\sigma_b^2\Bigr),`$

where $`(u_1,u_2)`$ is Gaussian with variances $`q^\ast`$ and correlation $`c^\ell`$. The value $`c=1`$ is always a fixed point, and the slope of the map there is $`\chi=\sigma_w^2\,\mathbb E[\phi'(z)^2]`$, the same factor as for gradients (Poole et al., 2016; Schoenholz et al., 2017).

*Why it matters.* The same number $`\chi`$ decides whether a deep network forgets its input, scrambles it, or keeps it, and whether its gradients vanish or explode.

**[21.4 Normalization layers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-learn@norm)**

**Definition 21.6 (batch and layer normalization).** A normalization layer replaces each pre-activation $`z`$ by $`\gamma\,\frac{z-\mu}{\sqrt{s^2+\epsilon}}+\beta`$ with learned $`\gamma`$ and $`\beta`$. **Batch normalization** takes the mean $`\mu`$ and variance $`s^2`$ of one unit over the examples of a mini-batch (Ioffe and Szegedy, 2015); **layer normalization** takes them over the units of one example (Ba, Kiros and Hinton, 2016).

*Why it matters.* Normalization layers made very deep networks trainable in practice, and layer normalization is in every transformer.

**Proposition 21.7 (scale invariance).** Suppose $`L(cw)=L(w)`$ for every $`c>0`$, as for the weights feeding a normalization layer with $`\epsilon=0`$. Then $`w\cdot\nabla L(w)=0`$ and $`\nabla L(cw)=\nabla L(w)/c`$. A gradient step therefore increases the norm, $`\|w-\eta\nabla L(w)\|^2=\|w\|^2+\eta^2\|\nabla L(w)\|^2`$, and moves the direction $`w/\|w\|`$ like a step of size $`\eta/\|w\|^2`$.

*Why it matters.* It explains why normalized networks tolerate a wide range of learning rates, and why weight decay matters for weights that do not change the function.

**Terms and notation**

- **Batch normalization.** A layer that normalizes each unit over the examples of a mini-batch, $`\gamma\,\frac{z-\mu_B}{\sqrt{s_B^2+\epsilon}}+\beta`$, with a learned scale $`\gamma`$ and shift $`\beta`$ (Ioffe and Szegedy, 2015). $`\mathrm{BN}(z)=\gamma\,\frac{z-\mu_B}{\sqrt{s_B^2+\epsilon}}+\beta`$.
- **Edge of chaos.** The boundary $`\chi=1`$, with $`\chi=\sigma_w^2\,\mathbb E[\phi'(z)^2]`$, between the ordered phase ($`\chi<1`$), where inputs merge with depth and gradients vanish, and the chaotic phase ($`\chi>1`$), where nearby inputs separate and gradients explode. Networks initialized near it can be trained at great depth. $`\chi=\sigma_w^2\,\mathbb E_{z\sim\mathcal N(0,q^\ast)}\bigl[\phi'(z)^2\bigr]=1`$.
- **He and Glorot initialization.** Weight variances chosen to keep the signal the same size from layer to layer: $`\mathrm{Var}\,W_{ij}=2/n_{\mathrm{in}}`$ for ReLU networks (He), and $`2/(n_{\mathrm{in}}+n_{\mathrm{out}})`$ to balance the forward and backward passes (Glorot).
- **Layer normalization.** A layer that normalizes the pre-activations of one example over the units of a layer, with a learned scale and shift. It does not depend on the other examples in the batch, and it is the normalization of transformers (Ba, Kiros and Hinton, 2016).
- **Scale invariance.** A loss with $`L(cw)=L(w)`$ for all $`c>0`$, as for the weights feeding a normalization layer. Then $`w\cdot\nabla L(w)=0`$, every gradient step increases $`\|w\|`$, and the direction moves with the effective step $`\eta/\|w\|^2`$. $`L(cw)=L(w)\ \Rightarrow\ w\cdot\nabla L(w)=0`$.
- **Variance recursion.** The map $`q^{\ell+1}=\sigma_w^2\,\mathbb E_{z\sim\mathcal N(0,q^\ell)}[\phi(z)^2]+\sigma_b^2`$ that gives the size of the pre-activations of a wide random network from layer to layer, at initialization. $`q^{\ell+1}=\sigma_w^2\,\mathbb E_{z\sim\mathcal N(0,q^\ell)}\bigl[\phi(z)^2\bigr]+\sigma_b^2`$.

**Formulas and conditions**

**Variance and gradient recursions.** $`z\sim\mathcal N(0,q)`$, $`W_{ij}\sim\mathcal N(0,\sigma_w^2/n)`$; for ReLU $`q^{\ell+1}=\frac{\sigma_w^2}2q^\ell`$ and $`\chi=\frac{\sigma_w^2}2`$.

$`\displaystyle \begin{gathered} q^{\ell+1}=\sigma_w^2\,\mathbb E\bigl[\phi(z)^2\bigr]+\sigma_b^2, \\ \chi=\sigma_w^2\,\mathbb E\bigl[\phi'(z)^2\bigr] \end{gathered}`$

**Correlation map.** $`(u_1,u_2)`$ Gaussian with variances $`q^\ast`$ and correlation $`c^\ell`$.

$`\displaystyle \begin{gathered} c^{\ell+1}=\frac{\sigma_w^2\,\mathbb E\bigl[\phi(u_1)\,\phi(u_2)\bigr]+\sigma_b^2}{q^\ast}, \\ \frac{dc^{\ell+1}}{dc^\ell}\Big|_{c^\ell=1}=\chi \end{gathered}`$

**Scale invariance.** Weights feeding a normalization layer; the direction moves with step $`\eta/\|w\|^2`$.

$`\displaystyle L(cw)=L(w)\ \Longrightarrow\ w\cdot\nabla L(w)=0,\qquad\|w-\eta\nabla L(w)\|^2=\|w\|^2+\eta^2\|\nabla L(w)\|^2`$

[Back to the reference](#mathematical-reference) · [Open Unit 21](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-init-learn)

</details>

### [Unit 22. Generative models and diffusion](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn)

What does a model learn when we train it to undo a small amount of noise?

<details>
<summary>9 numbered entries · 11 terms · 6 formulas</summary>

**[22.1 Learning a distribution](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn@likelihood)**

**Proposition 22.1 (maximum likelihood minimizes a KL divergence).** $`\mathbb E_{x\sim p_{\mathrm{data}}}\bigl[-\log p_\theta(x)\bigr]=\mathrm{KL}(p_{\mathrm{data}}\,\|\,p_\theta)+H(p_{\mathrm{data}})`$, and the entropy $`H(p_{\mathrm{data}})`$ does not depend on $`\theta`$.

*Why it matters.* It turns learning a distribution into minimizing a divergence from samples alone, and it is the yardstick for the other generative objectives.

**Proposition 22.2 (change of variables).** Let $`z\sim p_Z`$ and $`x=g(z)`$, with $`g`$ invertible and differentiable with a differentiable inverse. Then

$`\displaystyle \log p_X(x)=\log p_Z\bigl(g^{-1}(x)\bigr)+\log\bigl|\det Dg^{-1}(x)\bigr|.`$

*Why it matters.* It is what makes exact likelihoods possible for flexible models: normalizing flows are built so that this formula is cheap.

**[22.2 Variational autoencoders](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn@vae)**

The **reparameterization trick** writes a random draw as a differentiable transformation of independent noise. For a diagonal Gaussian use $`z=\mu(x)+\sigma(x)\odot\varepsilon`$ with $`\varepsilon\sim\mathcal N(0,I)`$. Holding the noise fixed lets us differentiate through the draw.

**Theorem 22.3 (the evidence lower bound).** For $`q(z\mid x)`$ supported where the posterior is positive, assuming the terms are finite,

$`\displaystyle \log p_\theta(x)=\mathbb E_q\bigl[\log p_\theta(x\mid z)\bigr]-\mathrm{KL}\bigl(q(z\mid x)\,\|\,p(z)\bigr)+\mathrm{KL}\bigl(q(z\mid x)\,\|\,p_\theta(z\mid x)\bigr),`$

so the ELBO is a lower bound on $`\log p_\theta(x)`$, tight exactly when $`q`$ is the posterior.

*Why it matters.* It replaces an intractable integral by a bound that can be estimated and differentiated, the principle behind variational autoencoders and the training loss of diffusion models.

**[22.3 Adversarial training](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn@gan)**

**Proposition 22.4 (the optimal discriminator).** For a fixed generator with density $`p_G`$, the best discriminator is $`D^\ast(x)=\frac{p_{\mathrm{data}}(x)}{p_{\mathrm{data}}(x)+p_G(x)}`$, and

$`\displaystyle V(G,D^\ast)=2\,\mathrm{JS}(p_{\mathrm{data}}\,\|\,p_G)-\log4,`$

where $`\mathrm{JS}(p\,\|\,q)=\frac12\mathrm{KL}(p\,\|\,m)+\frac12\mathrm{KL}(q\,\|\,m)`$ with $`m=\frac{p+q}2`$ is the Jensen-Shannon divergence. So against the best discriminator the generator minimizes a divergence that vanishes only at $`p_G=p_{\mathrm{data}}`$.

*Why it matters.* It says what adversarial training optimizes and explains its failures: no gradient when the supports are disjoint, and nothing that forces every mode to be covered.

**[22.4 Scores and denoising](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn@score)**

**Definition 22.5 (score).** The **score** of a density $`p`$ is $`s(x)=\nabla_x\log p(x)`$. It does not change when $`p`$ is multiplied by a constant, so it can be learned without ever normalizing a density.

*Why it matters.* Normalizing constants are what make densities hard to learn; the score avoids them and still determines the distribution.

**Proposition 22.6 (Langevin dynamics samples from $`p`$).** The diffusion $`dX_t=\nabla\log p(X_t)\,dt+\sqrt2\,dW_t`$ leaves $`p`$ invariant: if $`X_0\sim p`$ then $`X_t\sim p`$ for all $`t`$, and under mild conditions on $`p`$ the law of $`X_t`$ converges to $`p`$ from any start. Its Euler discretization $`x_{k+1}=x_k+\eta\,s(x_k)+\sqrt{2\eta}\,\xi_k`$, with $`\xi_k\sim\mathcal N(0,I)`$, samples approximately, with a bias that vanishes as $`\eta\to0`$.

*Why it matters.* It turns a score into samples. Its slowness between separated modes is one reason diffusion models use many noise levels.

**Proposition 22.7 (Tweedie's formula and denoising score matching).** Let $`\tilde x=x+\sigma\varepsilon`$ with $`x\sim p`$ and $`\varepsilon\sim\mathcal N(0,I)`$ independent, and let $`p_\sigma`$ be the density of $`\tilde x`$. Then

$`\displaystyle \mathbb E[x\mid\tilde x]=\tilde x+\sigma^2\nabla\log p_\sigma(\tilde x),`$

and for every function $`s_\theta`$,

$`\displaystyle \mathbb E\Bigl\|s_\theta(\tilde x)+\frac\varepsilon\sigma\Bigr\|^2=\mathbb E\bigl\|s_\theta(\tilde x)-\nabla\log p_\sigma(\tilde x)\bigr\|^2+C,`$

with $`C`$ independent of $`s_\theta`$ (Vincent, 2011). So a network trained to predict the added noise learns the score of the blurred data.

*Why it matters.* It turns learning a score into ordinary regression with a known target, which is how every diffusion model is trained.

**[22.5 Diffusion models](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn@diffusion)**

**Setting 22.8 (the forward process).** $`dX_t=-\frac12\beta(t)X_t\,dt+\sqrt{\beta(t)}\,dW_t`$ for $`0\le t\le T`$, started at the data. Given $`X_0`$, $`X_t`$ is $`\mathcal N\bigl(\sqrt{\bar\alpha_t}\,X_0,(1-\bar\alpha_t)I\bigr)`$ with $`\bar\alpha_t=\exp\bigl(-\int_0^t\beta\bigr)`$, so for large $`T`$ the law $`p_T`$ is close to $`\mathcal N(0,I)`$ whatever the data.

*Why it matters.* It connects the data to a Gaussian through distributions whose scores can each be learned by denoising.

**Theorem 22.9 (running the noise backward).** Let $`p_t`$ be the law of $`X_t`$. The reverse-time process $`Y_s=X_{T-s}`$ solves

$`\displaystyle dY_s=\Bigl[\tfrac12\beta(T-s)\,Y_s+\beta(T-s)\,\nabla\log p_{T-s}(Y_s)\Bigr]ds+\sqrt{\beta(T-s)}\,d\bar W_s`$

for a new Brownian motion $`\bar W`$ (Anderson, 1982), and the deterministic **probability flow ODE** $`\frac{dx}{dt}=-\frac12\beta(t)\bigl[x+\nabla\log p_t(x)\bigr]`$ has the same marginals $`p_t`$ (Song et al., 2021).

*Why it matters.* It is the mathematics of diffusion models: generation reduces to learning scores, and accurate scores give samples close in total variation after polynomially many steps.

**Terms and notation**

- **Denoising score matching.** Learning the score of noisy data by regression: $`\mathbb E\|s_\theta(x+\sigma\varepsilon)+\varepsilon/\sigma\|^2`$ is minimized by the score of the noisy distribution $`p_\sigma`$. It rests on Tweedie's formula $`\mathbb E[x\mid\tilde x]=\tilde x+\sigma^2\nabla\log p_\sigma(\tilde x)`$.
- **Diffusion model.** A generative model that blurs the data with noise by a forward process, learns the score $`\nabla\log p_t`$ at every noise level, and generates by integrating the reverse-time SDE or the probability flow ODE from pure noise back to the data. $`\frac{dx}{dt}=-\tfrac12\beta(t)\bigl[x+\nabla\log p_t(x)\bigr]`$.
- **Evidence lower bound.** The ELBO $`\mathbb E_q[\log p_\theta(x\mid z)]-\mathrm{KL}(q(z\mid x)\,\|\,p(z))`$, which equals $`\log p_\theta(x)-\mathrm{KL}(q(z\mid x)\,\|\,p_\theta(z\mid x))`$: a lower bound on the log-likelihood of a latent-variable model, tight when $`q`$ is the posterior.
- **Generative adversarial network.** A generator $`G`$ trained against a discriminator $`D`$ in the game $`\min_G\max_D\ \mathbb E_{\mathrm{data}}\log D+\mathbb E_G\log(1-D)`$. Against the best discriminator the generator minimizes $`2\,\mathrm{JS}(p_{\mathrm{data}}\,\|\,p_G)-\log4`$. $`\min_G\max_D\ \mathbb E_{x\sim p_{\mathrm{data}}}\log D(x)+\mathbb E_{x\sim p_G}\log\bigl(1-D(x)\bigr)`$.
- **Generative model.** A model of a probability distribution $`p_\theta`$, learned from samples, that can generate new samples, evaluate likelihoods, or both.
- **Jensen-Shannon divergence.** $`\mathrm{JS}(p\,\|\,q)=\frac12\mathrm{KL}(p\,\|\,m)+\frac12\mathrm{KL}(q\,\|\,m)`$ with $`m=\frac{p+q}2`$. It is symmetric, lies between 0 and $`\log2`$, and equals $`\log2`$ for distributions with disjoint supports. $`\mathrm{JS}(p\,\|\,q)=\tfrac12\mathrm{KL}(p\,\|\,m)+\tfrac12\mathrm{KL}(q\,\|\,m),\quad m=\tfrac{p+q}2`$.
- **Langevin dynamics.** The diffusion $`dX_t=\nabla\log p(X_t)\,dt+\sqrt2\,dW_t`$, which leaves $`p`$ invariant, and its discretization $`x_{k+1}=x_k+\eta\nabla\log p(x_k)+\sqrt{2\eta}\,\xi_k`$, which samples $`p`$ approximately. $`x_{k+1}=x_k+\eta\,\nabla\log p(x_k)+\sqrt{2\eta}\,\xi_k`$.
- **Normalizing flow.** A generative model $`x=g(z)`$ with $`g`$ invertible and $`z`$ Gaussian, trained by maximum likelihood through the change-of-variables formula. Its layers are chosen so that inverses and Jacobian determinants are cheap. $`\log p_X(x)=\log p_Z\bigl(g^{-1}(x)\bigr)+\log\bigl|\det Dg^{-1}(x)\bigr|`$.
- **Score.** The gradient of the log-density, $`s(x)=\nabla_x\log p(x)`$. It does not depend on the normalizing constant of $`p`$, so it can be learned and used without one.
- **Total variation distance.** $`\mathrm{TV}(p,q)=\sup_A|p(A)-q(A)|=\frac12\int|p-q|`$: the largest difference between the probabilities that two distributions give to one event. $`\mathrm{TV}(p,q)=\sup_A\bigl|p(A)-q(A)\bigr|=\tfrac12\int|p-q|`$.
- **Variational autoencoder.** A latent-variable model with a decoder $`p_\theta(x\mid z)`$ and an encoder $`q_\varphi(z\mid x)`$, trained by maximizing the ELBO; the reparameterization trick $`z=\mu_\varphi(x)+\sigma_\varphi(x)\odot\varepsilon`$ makes its gradient an average of ordinary gradients. $`z=\mu_\varphi(x)+\sigma_\varphi(x)\odot\varepsilon,\quad\varepsilon\sim\mathcal N(0,I)`$.

**Formulas and conditions**

**Change of variables.** $`x=g(z)`$ with $`g`$ invertible and differentiable both ways.

$`\displaystyle \log p_X(x)=\log p_Z\bigl(g^{-1}(x)\bigr)+\log\bigl|\det Dg^{-1}(x)\bigr|`$

**ELBO.** For every $`q(z\mid x)`$; the first two terms are the ELBO.

$`\displaystyle \log p_\theta(x)=\mathbb E_q\bigl[\log p_\theta(x\mid z)\bigr]-\mathrm{KL}\bigl(q\,\|\,p(z)\bigr)+\mathrm{KL}\bigl(q\,\|\,p_\theta(z\mid x)\bigr)`$

**Optimal discriminator.** For a fixed generator with density $`p_G`$.

$`\displaystyle \begin{gathered} D^\ast=\frac{p_{\mathrm{data}}}{p_{\mathrm{data}}+p_G}, \\  V(G,D^\ast)=2\,\mathrm{JS}(p_{\mathrm{data}}\,\|\,p_G)-\log4 \end{gathered}`$

**Tweedie and score matching.** $`\tilde x=x+\sigma\varepsilon`$ with $`\varepsilon\sim\mathcal N(0,I)`$.

$`\displaystyle \begin{gathered} \mathbb E[x\mid\tilde x]=\tilde x+\sigma^2\nabla\log p_\sigma(\tilde x), \\ \mathbb E\Bigl\|s_\theta(\tilde x)+\frac\varepsilon\sigma\Bigr\|^2=\mathbb E\bigl\|s_\theta(\tilde x)-\nabla\log p_\sigma(\tilde x)\bigr\|^2+C \end{gathered}`$

**Langevin step.** $`\xi_k\sim\mathcal N(0,I)`$; the bias vanishes as $`\eta\to0`$.

$`\displaystyle x_{k+1}=x_k+\eta\,\nabla\log p(x_k)+\sqrt{2\eta}\,\xi_k`$

**Reverse-time diffusion.** Forward $`dX=-\frac12\beta(t)X\,dt+\sqrt{\beta(t)}\,dW`$, so $`X_t\mid X_0\sim\mathcal N\bigl(\sqrt{\bar\alpha_t}X_0,(1-\bar\alpha_t)I\bigr)`$; in the reverse equation $`\beta=\beta(T-s)`$.

$`\displaystyle \begin{gathered} dY_s=\bigl[\tfrac12\beta Y_s+\beta\,\nabla\log p_{T-s}(Y_s)\bigr]ds+\sqrt\beta\,d\bar W_s, \\ \frac{dx}{dt}=-\tfrac12\beta\bigl[x+\nabla\log p_t(x)\bigr] \end{gathered}`$

[Back to the reference](#mathematical-reference) · [Open Unit 22](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-diffusion-learn)

</details>

### [Unit 23. Mean-field networks and feature learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn)

When do individual features move a nonvanishing distance as the width grows?

<details>
<summary>6 numbered entries · 3 terms · 2 formulas</summary>

**[23.1 Two ways to make a network wide](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn@scalings)**

**Proposition 23.1 (how far the units move).** With the output scale $`m^{-\alpha}`$ and gradients of the loss of order 1, the step size $`\eta\,m^{2\alpha-1}`$ makes the output change by order $`\eta`$ per step, whatever $`m`$ is. Each unit then moves by order $`\eta\,m^{\alpha-1}`$ per step: by $`m^{-1/2}`$ in the NTK scaling, so that the features freeze as $`m\to\infty`$, and by order 1 in the mean-field scaling, so that they keep moving.

*Why it matters.* It is the one-line reason why wide networks in the NTK scaling freeze their features and those in the mean-field scaling do not.

**[23.2 Units as interacting particles](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn@particles)**

For a distribution $`\rho`$ over units, the network output is $`\int\varphi(\theta;x)\,d\rho(\theta)`$. The **first variation** $`V(\theta;\rho)`$ measures the marginal change of risk when mass is added at $`\theta`$.

**Theorem 23.2 (the mean-field limit).** Let $`\varphi`$ be smooth with bounded derivatives (a smooth activation, bounded data), start the units independently from a distribution $`\rho_0`$, and let the step size tend to 0 with time $`t=k\eta`$. As $`m\to\infty`$ the empirical distribution $`\rho_m(t)`$ converges to the solution of

$`\displaystyle \partial_t\rho_t=\nabla_\theta\cdot\bigl(\rho_t\,\nabla_\theta V(\theta;\rho_t)\bigr),`$

the **Wasserstein gradient flow** of $`R`$, and $`R(\rho_m(t))\to R(\rho_t)`$ uniformly on bounded time intervals (Mei, Montanari and Nguyen, 2018; Chizat and Bach, 2018; Rotskoff and Vanden-Eijnden, 2018; Sirignano and Spiliopoulos, 2020).

*Why it matters.* It gives an infinite-width description of training in which the features move, where the NTK gives one in which they do not.

**[23.3 Convex in the right coordinates](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn@convexity)**

**Proposition 23.3 (the risk is convex in the distribution).** For the squared loss, $`R\bigl((1-s)\rho+s\rho'\bigr)\le(1-s)R(\rho)+sR(\rho')`$ for all distributions $`\rho,\rho'`$ and $`s\in[0,1]`$. If the output weight $`a`$ can take any real value, a minimizer $`\rho^\star`$ satisfies

$`\displaystyle \mathbb E\bigl[(f_{\rho^\star}(X)-Y)\,\sigma(w\cdot X)\bigr]=0\quad\text{for every }w,`$

so if the units $`\sigma(w\cdot x)`$ span a dense set of functions (Unit 3), the residual is zero.

*Why it matters.* The nonconvexity of training in the weights comes from the parameterization, not from the problem; this is the convex problem hiding behind it.

**Theorem 23.4 (global convergence).** Let the units be 2-homogeneous in their parameters, like $`\varphi(\theta;x)=a\,\mathrm{ReLU}(w\cdot x)`$, and let the initial distribution be spread over all directions: its support separates the origin from infinity, as a sphere centred at the origin does. If the Wasserstein gradient flow $`\rho_t`$ converges as $`t\to\infty`$, its limit minimizes $`R`$ (Chizat and Bach, 2018).

*Why it matters.* It explains why wide networks whose features move still find global minima, without the kernel approximation.

**[23.4 The maximal update parameterization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn@mup)**

In an **abc-parameterization** the width $`m`$ affects the layer multiplier $`m^{-a_\ell}`$, the initialization scale $`m^{-b_\ell}`$ and the learning rate $`\eta m^{-c}`$. Hyperparameter transfer asks which choices made on a smaller model carry over to a wider one.

**Theorem 23.5 (dynamical dichotomy).** Among the abc-parameterizations of a multilayer perceptron trained by SGD, every parameterization whose infinite-width limit is stable and nontrivial either learns features or is described by a kernel, not both. The standard and NTK parameterizations give kernel limits. The **maximal update parameterization** (μP) gives the limit in which every layer's features change by order 1 (Yang and Hu, 2021).

*Why it matters.* It turns a choice of scales into a choice of regime, and it is the basis for tuning learning rates on small models and transferring them to large ones.

**[23.5 What learned features buy](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn@features)**

In the **single-index model** $`y=g(u\cdot x)+\text{noise}`$, the unknown direction $`u`$ determines the relevant one-dimensional input. For a centered link and Gaussian inputs, $`k^\star`$ is its first nonzero Hermite degree. The two comparisons below concern different assumptions on the inputs and learner.

**Theorem 23.6 (kernels against learned features).**

1. With $`n\le d^{\,\ell+1-\delta}`$ samples, kernel ridge regression with a rotation-invariant kernel, including the NTK and random features with many features, fits only the part of the target of degree at most $`\ell`$: a target of degree $`k`$ needs about $`d^{\,k}`$ samples (Ghorbani, Mei, Misiakiewicz and Montanari, 2021, for inputs on the sphere).
2. Online SGD on a single neuron $`\sigma(w\cdot x)`$ with matching link recovers $`u`$ from about $`d^{\,k^\star-1}`$ samples when $`k^\star\ge3`$, $`d\log d`$ when $`k^\star=2`$ and $`d`$ when $`k^\star=1`$ (Ben Arous, Gheissari and Jagannath, 2021). Once $`u`$ is found, fitting $`g`$ is a problem in one dimension.

*Why it matters.* The two results isolate a difference between approximating a target in a fixed feature space and estimating its relevant direction. Their quantitative rates depend on the distribution and learner in each model.

**Terms and notation**

- **Information exponent.** For a target $`g(u\cdot x)`$ of one hidden direction with Gaussian inputs, the index of the first nonzero Hermite coefficient of $`g`$. It sets how many samples online SGD needs to find $`u`$: about $`d`$, $`d\log d`$ or $`d^{\,k^\star-1}`$.
- **Maximal update parameterization.** μP: the parameterization of a wide network, by initialization scales and per-layer learning rates, in which every layer's features change by order 1 at every width. Its best hyperparameters converge as the width grows, so they can be tuned on a small model and transferred.
- **Mean-field limit.** The infinite-width limit of a network scaled as an average over its units, $`\frac1m\sum_j\varphi(\theta_j;x)`$. Gradient descent moves the units like interacting particles, and their distribution follows the Wasserstein gradient flow of the risk. $`\partial_t\rho_t=\nabla_\theta\cdot\bigl(\rho_t\nabla_\theta V(\theta;\rho_t)\bigr)`$.

**Formulas and conditions**

**Mean-field limit.** $`V(\theta;\rho)=\mathbb E[(f_\rho(X)-Y)\varphi(\theta;X)]`$; gradient descent with step $`\eta m`$ on $`m`$ units, $`m\to\infty`$.

$`\displaystyle \begin{gathered} f_\rho(x)=\int\varphi(\theta;x)\,d\rho(\theta), \\ \partial_t\rho_t=\nabla_\theta\cdot\bigl(\rho_t\nabla_\theta V(\theta;\rho_t)\bigr) \end{gathered}`$

**How far units move.** Output scale $`m^{-\alpha}`$: $`\alpha=\frac12`$ (NTK) moves units by $`m^{-1/2}`$, $`\alpha=1`$ (mean field) by order 1.

$`\displaystyle \|\Delta\theta_j\|\sim\eta\,m^{\alpha-1}\quad\text{with step }\eta\,m^{2\alpha-1}`$

[Back to the reference](#mathematical-reference) · [Open Unit 23](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-meanfield-learn)

</details>

### [Unit 24. Random matrices, PCA in high dimensions and benign overfitting](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn)

What happens when the dimension and sample size grow at the same rate?

<details>
<summary>4 numbered entries · 4 terms · 4 formulas</summary>

**[24.1 The Marchenko-Pastur law](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn@mp)**

Take an $`n\times d`$ matrix $`X`$ of independent, identically distributed entries with mean zero and variance one. Set $`\hat\Sigma=X^\top X/n`$. The ratio $`d/n`$ stays of order one.

**Theorem 24.1 (Marchenko and Pastur, 1967).** As $`n,d\to\infty`$ with $`d/n\to\gamma\in(0,\infty)`$, the empirical distribution of the eigenvalues of $`\hat\Sigma`$ converges almost surely to the law $`\mu_\gamma`$ with density

$`\displaystyle \begin{gathered} p_\gamma(\lambda)=\frac{\sqrt{(\lambda_+-\lambda)(\lambda-\lambda_-)}}{2\pi\gamma\lambda}\ \text{ on }[\lambda_-,\lambda_+], \\ \lambda_\pm=(1\pm\sqrt\gamma)^2, \end{gathered}`$

together with an atom of mass $`1-1/\gamma`$ at 0 when $`\gamma>1`$. The entries need not be Gaussian in this independent, identically distributed setting.

*Why it matters.* Every high-dimensional linear method inverts or projects with a sample covariance; this law says how far it is from the truth.

**[24.2 PCA in high dimensions: the BBP transition](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn@spike)**

In the rank-one spiked model, the population covariance is $`I+\beta vv^\top`$ with $`\|v\|=1`$ and $`\beta>0`$. The overlap of the leading sample eigenvector with $`v`$ measures whether PCA finds this direction.

**Theorem 24.2 (the BBP transition).** As $`n,d\to\infty`$ with $`d/n\to\gamma`$, the largest eigenvalue of $`\hat\Sigma`$ converges to

$`\displaystyle \lambda_{\max}\to\begin{cases}(1+\sqrt\gamma)^2,&\beta\le\sqrt\gamma\quad\text{(stuck at the edge of the bulk)},\\[2pt](1+\beta)\Bigl(1+\dfrac\gamma\beta\Bigr),&\beta>\sqrt\gamma\quad\text{(separates from it)},\end{cases}`$

and the top eigenvector satisfies $`\langle\hat v,v\rangle^2\to0`$ below the threshold and

$`\displaystyle \langle\hat v,v\rangle^2\to\frac{1-\gamma/\beta^2}{1+\gamma/\beta}\qquad\text{above it}`$

(Baik, Ben Arous and Péché, 2005, for complex Gaussian data; Baik and Silverstein, 2006, and Paul, 2007, for real data and the eigenvector).

*Why it matters.* It is a sharp limit on what PCA, and spectral methods in general, can detect from a given number of samples.

**[24.3 Ridge, ridgeless and the peak](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn@ridge)**

Use isotropic linear regression $`y=X\beta+\varepsilon`$ with noise variance $`\sigma^2`$ and penalty $`n\lambda\|\beta\|^2`$ added to the sum of squares. Here $`m(z)=\int(t-z)^{-1}\,d\mu_\gamma(t)`$ is the Stieltjes transform of the limiting spectrum.

**Theorem 24.3 (ridge in high dimensions).** If $`\beta`$ is drawn uniformly from the sphere of radius $`r`$ and $`n,d\to\infty`$ with $`d/n\to\gamma`$, the excess risk $`\mathbb E[(x\cdot\hat\beta_\lambda-x\cdot\beta)^2\mid X]`$ converges to

$`\displaystyle R_\lambda(\gamma)=r^2\lambda^2\,m'(-\lambda)+\sigma^2\gamma\bigl(m(-\lambda)-\lambda\,m'(-\lambda)\bigr).`$

As $`\lambda\to0`$ this gives $`\sigma^2\frac{\gamma}{1-\gamma}`$ for $`\gamma<1`$ and $`r^2\bigl(1-\frac1\gamma\bigr)+\frac{\sigma^2}{\gamma-1}`$ for $`\gamma>1`$, and $`\lambda^\star=\gamma\sigma^2/r^2`$ minimizes the risk at every $`\gamma`$ (Dobriban and Wager, 2018; Hastie, Montanari, Rosset and Tibshirani, 2022).

*Why it matters.* As the aspect ratio approaches one, the unregularized variance term can become large. Positive ridge regularization damps the contribution of small sample eigenvalues in this model.

**[24.4 When fitting noise is harmless](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn@benign)**

**Theorem 24.4 (benign overfitting).** Let $`x\sim\mathcal N(0,\Sigma)`$, noise of variance $`\sigma^2`$, and $`k^\star=\min\{k\ge0:r_k(\Sigma)\ge bn\}`$ for a universal constant $`b`$. With high probability the minimum-norm interpolant satisfies, up to constants and logarithmic factors in the confidence,

$`\displaystyle R(\hat\beta)\lesssim\|\beta\|^2\|\Sigma\|\Bigl(\sqrt{\tfrac{r_0(\Sigma)}n}+\tfrac{r_0(\Sigma)}n\Bigr)+\sigma^2\Bigl(\frac{k^\star}n+\frac n{R_{k^\star}(\Sigma)}\Bigr),`$

and the variance term is also a lower bound. Interpolation is benign, with risk tending to 0, exactly when $`r_0(\Sigma)/n`$, $`k^\star/n`$ and $`n/R_{k^\star}(\Sigma)`$ all tend to 0 (Bartlett, Long, Lugosi and Tsigler, 2020).

*Why it matters.* It shows that fitting noise exactly is compatible with generalization, and says precisely what the data must look like for that.

**Terms and notation**

- **BBP transition.** The threshold $`\beta=\sqrt{d/n}`$ at which a spike of strength $`\beta`$ in a covariance becomes visible: below it the top sample eigenvalue sticks to the edge of the bulk and the top eigenvector is orthogonal to the spike; above it the eigenvalue separates and the eigenvector captures part of the spike. $`\langle\hat v,v\rangle^2\to\frac{1-\gamma/\beta^2}{1+\gamma/\beta}\ \text{for }\beta>\sqrt\gamma`$.
- **Effective rank.** Two measures of the tail of a covariance spectrum: $`r_k=\sum_{i>k}\lambda_i/\lambda_{k+1}`$, the tail's mass over its largest eigenvalue, and $`R_k=(\sum_{i>k}\lambda_i)^2/\sum_{i>k}\lambda_i^2`$, how evenly it is spread. They decide when minimum-norm interpolation is benign.
- **Marchenko-Pastur law.** The limiting distribution of the eigenvalues of a sample covariance $`\frac1nX^\top X`$ of isotropic data when $`d/n\to\gamma`$: a density on $`[(1-\sqrt\gamma)^2,(1+\sqrt\gamma)^2]`$, plus an atom at 0 when $`\gamma>1`$.
- **Stieltjes transform.** For a probability measure $`\mu`$ on the line, the function $`m(z)=\int\frac{d\mu(s)}{s-z}`$ off its support. Traces of resolvents such as $`\frac1d\mathrm{tr}(\hat\Sigma+\lambda I)^{-1}`$ converge to it, which is how ridge risks are computed in high dimensions.

**Formulas and conditions**

**Marchenko-Pastur.** Independent, identically distributed entries of mean zero and variance one, with $`d/n\to\gamma`$. There is an atom of mass $`1-1/\gamma`$ at zero if $`\gamma>1`$.

$`\displaystyle \begin{gathered} p_\gamma(\lambda)=\frac{\sqrt{(\lambda_+-\lambda)(\lambda-\lambda_-)}}{2\pi\gamma\lambda}, \\ \lambda_\pm=(1\pm\sqrt\gamma)^2 \end{gathered}`$

**BBP transition.** Covariance $`I+\beta vv^\top`$, $`d/n\to\gamma`$.

$`\displaystyle \begin{gathered}\lambda_{\max}\to(1+\beta)\Bigl(1+\frac\gamma\beta\Bigr)\\\langle\hat v,v\rangle^2\to\frac{1-\gamma/\beta^2}{1+\gamma/\beta}\end{gathered}`$

**Ridge risk in high dimensions.** $`m`$ the Stieltjes transform of Marchenko-Pastur; ridgeless: $`\frac{\sigma^2\gamma}{1-\gamma}`$ or $`r^2(1-\frac1\gamma)+\frac{\sigma^2}{\gamma-1}`$.

$`\displaystyle \begin{gathered}R_\lambda(\gamma)=r^2\lambda^2m'(-\lambda)+\sigma^2\gamma\bigl(m(-\lambda)-\lambda m'(-\lambda)\bigr), \\ \lambda^\star=\frac{\gamma\sigma^2}{r^2}\end{gathered}`$

**Benign overfitting.** $`k^\star=\min\{k:r_k\ge bn\}`$; benign iff $`r_0/n`$, $`k^\star/n`$, $`n/R_{k^\star}\to0`$.

$`\displaystyle R(\hat\beta)\lesssim\|\beta\|^2\|\Sigma\|\sqrt{\tfrac{r_0}n}+\sigma^2\Bigl(\frac{k^\star}n+\frac n{R_{k^\star}}\Bigr)`$

[Back to the reference](#mathematical-reference) · [Open Unit 24](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-rmt-learn)

</details>

### [Unit 25. Adaptive optimizers and schedules](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn)

How do rescaling a gradient and changing the learning rate affect training?

<details>
<summary>5 numbered entries · 7 terms · 3 formulas</summary>

**[25.1 Preconditioning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn@precond)**

**Proposition 25.1 (preconditioned gradient descent on a quadratic).** Let $`f(x)=\frac12x^\top Hx`$ with $`H\succ0`$, and let $`\mu_P\le L_P`$ be the extreme eigenvalues of $`P^{-1/2}HP^{-1/2}`$ and $`\kappa_P=L_P/\mu_P`$. With $`\eta=2/(\mu_P+L_P)`$,

$`\displaystyle \|x_k\|_P\le\Bigl(\frac{\kappa_P-1}{\kappa_P+1}\Bigr)^k\|x_0\|_P.`$

*Why it matters.* Every adaptive method is a cheap estimate of a good preconditioner; this says what a good one buys and why a diagonal one can fail.

**[25.2 AdaGrad](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn@adagrad)**

In **online convex optimization** the learner chooses a point before seeing each loss and compares cumulative loss to that of the best single point in hindsight. Diagonal preconditioning assigns one scale to each coordinate.

**Theorem 25.2 (the regret of AdaGrad).** For convex $`f_t`$ and a feasible set of $`\ell_\infty`$-diameter $`D_\infty`$, diagonal AdaGrad with $`\eta=D_\infty/\sqrt2`$ has

$`\displaystyle \sum_{t=1}^T\bigl(f_t(x_t)-f_t(x^\star)\bigr)\le\sqrt2\,D_\infty\sum_{i=1}^d\Bigl(\sum_{t=1}^Tg_{t,i}^2\Bigr)^{1/2}`$

(Duchi, Hazan and Singer, 2011).

*Why it matters.* It is the theoretical root of all adaptive methods, and it explains their advantage on sparse features.

**[25.3 RMSProp and Adam](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn@adam)**

RMSProp divides by a running root mean square of the gradients. Adam also averages the gradients in the numerator. AMSGrad keeps a running coordinatewise maximum of the second moment estimates. AdamW applies weight decay separately from the adaptive gradient step.

**Decoupled weight decay.** Weight decay applied outside the adaptive normalization, so that all weights shrink at the same rate.

*Why it matters.* An L2 penalty and weight decay coincide for SGD but not for Adam; the decoupled form is what modern training uses.

**Proposition 25.3 (what Adam is invariant to).** If every gradient is multiplied coordinatewise by a fixed positive diagonal matrix $`C`$, so that $`g_t\to Cg_t`$, the iterates of Adam with $`\varepsilon=0`$ do not change. With $`\beta_1=\beta_2=0`$ Adam is **sign descent**, $`x_{t+1}=x_t-\eta\,\mathrm{sign}(g_t)`$.

*Why it matters.* It is the default optimizer for networks; its invariance explains its robustness to badly scaled layers.

**Theorem 25.4 (Adam need not converge).** On $`\mathcal F=[-1,1]`$ let $`f_t(x)=Cx`$ when $`t\equiv1\pmod 3`$ and $`f_t(x)=-x`$ otherwise, with $`C>2`$. The best fixed point is $`x^\star=-1`$, since the losses add up to $`(C-2)x`$ every three rounds. Adam with $`\beta_1=0`$, $`\beta_2=1/(1+C^2)`$ and steps $`\eta/\sqrt t`$ converges to $`x=+1`$, so its average regret does not tend to 0 (Reddi, Kale and Kumar, 2018).

*Why it matters.* It shows that adaptivity can forget the information that matters, and it motivated AMSGrad and later convergence analyses.

**[25.4 Schedules, noise and batch size](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn@schedules)**

In the noisy quadratic model the loss in coordinate $`i`$ is $`h_i x_i^2/2`$ and the gradient noise has variance $`h_i/B`$ for batch size $`B`$. **Warmup** increases the step size early in training. Decay later reduces the residual noise.

**Proposition 25.5 (the noisy quadratic model).** With SGD at a constant step $`\eta<2/h_i`$, the second moment in direction $`i`$ evolves as

$`\displaystyle \mathbb Ex_{t+1,i}^2=(1-\eta h_i)^2\,\mathbb Ex_{t,i}^2+\frac{\eta^2h_i}B,`$

so the expected loss tends to the floor $`\frac12\sum_i\frac{\eta\,h_i}{B(2-\eta h_i)}`$, about $`\frac{\eta}{4B}\sum_ih_i`$ for small $`\eta`$.

*Why it matters.* An exactly solvable model that explains warmup, decay, the linear scaling rule and why adaptive methods tolerate larger batches.

**Terms and notation**

- **AdaGrad.** Gradient descent with a step for each coordinate divided by the root of that coordinate's accumulated squared gradients. Its regret is governed by the per-coordinate gradient sizes, which suits sparse features. $`x_{t+1,i}=x_{t,i}-\eta\frac{g_{t,i}}{\sqrt{\sum_{s\le t}g_{s,i}^2}}`$.
- **Adam.** An adaptive method with momentum: exponential averages of the gradients and of their squares, both corrected for their start at 0, and a step $`\eta\hat m_t/(\sqrt{\hat v_t}+\varepsilon)`$ per coordinate. It is invariant to the scale of each coordinate and close to sign descent; RMSProp is the version without momentum, AMSGrad a version that converges on convex problems. $`x_{t+1}=x_t-\eta\frac{\hat m_t}{\sqrt{\hat v_t}+\varepsilon}`$.
- **Critical batch size.** The batch size beyond which larger batches stop reducing the number of steps needed to reach a given loss: below it, the gradient noise limits progress; above it, the curvature does. Preconditioning raises it.
- **Decoupled weight decay.** Shrinking the weights by $`\eta\lambda x`$ at each step outside the adaptive normalization, as in AdamW, instead of adding $`\frac\lambda2\|x\|^2`$ to the loss, whose gradient Adam would divide by $`\sqrt{\hat v_t}`$. $`x_{t+1}=x_t-\eta\Bigl(\frac{\hat m_t}{\sqrt{\hat v_t}+\varepsilon}+\lambda x_t\Bigr)`$.
- **Learning-rate schedule.** A step size that changes during training: decayed in steps, linearly or along a cosine to lower the noise floor that a constant step leaves, often after a short warmup from a small value that protects the first steps.
- **Preconditioner.** A positive definite matrix $`P`$ used to rescale gradient steps, $`x-\eta P^{-1}\nabla f(x)`$. Gradient descent then behaves as on a problem with condition number that of $`P^{-1/2}HP^{-1/2}`$. Newton's method takes $`P=H`$; adaptive methods estimate a diagonal $`P`$ from the gradients. $`x_{k+1}=x_k-\eta P^{-1}\nabla f(x_k)`$.
- **Regret.** In online convex optimization, the total loss of the iterates minus that of the best fixed point in hindsight, $`\sum_tf_t(x_t)-\min_x\sum_tf_t(x)`$. Average regret tending to 0 gives convergence for stochastic convex problems. $`\sum_{t=1}^Tf_t(x_t)-\min_x\sum_{t=1}^Tf_t(x)`$.

**Formulas and conditions**

**AdaGrad regret.** Convex $`f_t`$, feasible set of $`\ell_\infty`$-diameter $`D_\infty`$, $`\eta=D_\infty/\sqrt2`$.

$`\displaystyle \sum_t\bigl(f_t(x_t)-f_t(x^\star)\bigr)\le\sqrt2\,D_\infty\sum_{i=1}^d\Bigl(\sum_tg_{t,i}^2\Bigr)^{1/2}`$

**Adam.** Defaults $`0.9`$, $`0.999`$, $`10^{-8}`$. AdamW adds $`-\eta\lambda x_t`$ outside the ratio.

$`\displaystyle \begin{gathered}m_t=\beta_1m_{t-1}+(1-\beta_1)g_t,\quad v_t=\beta_2v_{t-1}+(1-\beta_2)g_t^2\\x_{t+1}=x_t-\eta\frac{m_t/(1-\beta_1^t)}{\sqrt{v_t/(1-\beta_2^t)}+\varepsilon}\end{gathered}`$

**Noise floor of SGD.** Gradient noise of variance $`h_i/B`$; schedules lower the floor, batches help up to the critical size.

$`\displaystyle \mathbb Ex_{t+1,i}^2=(1-\eta h_i)^2\,\mathbb Ex_{t,i}^2+\frac{\eta^2h_i}B\ \Rightarrow\ L_\infty=\frac12\sum_i\frac{\eta h_i}{B(2-\eta h_i)}`$

[Back to the reference](#mathematical-reference) · [Open Unit 25](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-adaptive-learn)

</details>

### [Unit 26. Scaling laws](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-learn)

Given a fixed amount of computation, how should we divide it between model size and training data?

<details>
<summary>3 numbered entries · 3 terms · 2 formulas</summary>

**[26.1 Power laws in size, data and compute](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-learn@laws)**

**Definition 26.1 (a scaling law).** A **scaling law** in parameters and data is a fit of the form

$`\displaystyle L(N,D)=E+\frac A{N^\alpha}+\frac B{D^\beta},`$

with $`E`$ the loss that no model reaches, such as the entropy of the text itself (Hoffmann et al., 2022).

*Why it matters.* Smooth, predictable laws let small runs forecast large ones and decide where compute should go.

**[26.2 Spending a compute budget](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-learn@compute)**

**Proposition 26.2 (compute-optimal allocation).** Minimizing $`E+AN^{-\alpha}+BD^{-\beta}`$ subject to $`6ND=C`$ gives

$`\displaystyle \begin{gathered} N_{\mathrm{opt}}=G\Bigl(\frac C6\Bigr)^{\frac{\beta}{\alpha+\beta}}, \\  D_{\mathrm{opt}}=G^{-1}\Bigl(\frac C6\Bigr)^{\frac{\alpha}{\alpha+\beta}}, \\  G=\Bigl(\frac{\alpha A}{\beta B}\Bigr)^{\frac1{\alpha+\beta}}, \end{gathered}`$

and at the optimum the two reducible terms satisfy $`\alpha AN^{-\alpha}=\beta BD^{-\beta}`$.

*Why it matters.* The budget couples the two choices. Increasing the parameter count leaves fewer tokens at the same cost. The balance of the fitted exponents determines how the best allocation changes with the budget.

**[26.3 Where power laws come from](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-learn@theory)**

Take independent standard Gaussian features with signal powers $`s_k=c k^{-(1+a)}`$, where $`a>0`$. Fit the first $`N`$ features on $`n>N+1`$ observations with noise variance $`\sigma^2`$. The omitted power is $`\tau(N)=\sum_{k>N}s_k`$.

**Exponents from the intrinsic dimension of the data.** Carving a data manifold of dimension $`d`$ into $`N`$ linear pieces gives a squared error of order $`N^{-4/d}`$.

*Why it matters.* It ties the exponents of scaling laws to the approximation rates of Part II, through the dimension of the data rather than of the inputs.

**Proposition 26.3 (a power law from a power-law spectrum).** The expected excess test loss of least squares on the first $`N`$ features is exactly

$`\displaystyle L(N,n)=\tau(N)+\bigl(\sigma^2+\tau(N)\bigr)\frac{N}{n-N-1}.`$

For $`N\ll n`$, the best $`N`$ is about $`(cn/\sigma^2)^{1/(1+a)}`$, and the loss there is about $`\bigl(1+\frac1a\bigr)c^{\frac1{1+a}}\bigl(\frac{\sigma^2}n\bigr)^{\frac a{1+a}}`$: a power law in $`n`$, with exponent set by the spectrum.

*Why it matters.* It is the simplest mechanism that produces scaling laws, with the exponent set by the data.

**[26.4 Fitting and extrapolating](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-learn@practice)**

Scaling laws are fitted on small runs and extrapolated, so the form of the fit, its irreducible term and the noise in small runs decide how far it can be trusted.

**Terms and notation**

- **Compute-optimal.** The split of a fixed training budget $`C\approx6ND`$ between parameters and tokens that minimizes the loss; for the law $`E+AN^{-\alpha}+BD^{-\beta}`$ it gives $`N\propto C^{\beta/(\alpha+\beta)}`$ and $`D\propto C^{\alpha/(\alpha+\beta)}`$.
- **Intrinsic dimension.** The dimension of the manifold near which the data lie, which can be far smaller than the number of input coordinates. Approximation rates, and by one theory the exponents of scaling laws, about $`4/d`$, depend on it rather than on the ambient dimension.
- **Scaling law.** An empirical law for the test loss as a function of model size $`N`$, data $`D`$ and compute $`C`$, usually a sum of an irreducible term and power laws. It is a straight line on log-log axes only for the loss minus its irreducible part. $`L(N,D)=E+\frac A{N^\alpha}+\frac B{D^\beta}`$.

**Formulas and conditions**

**Compute-optimal allocation.** At the optimum $`\alpha AN^{-\alpha}=\beta BD^{-\beta}`$; equal exponents keep tokens per parameter fixed.

$`\displaystyle \begin{gathered}N_{\mathrm{opt}}=G\Bigl(\frac C6\Bigr)^{\frac\beta{\alpha+\beta}}, \\  D_{\mathrm{opt}}=G^{-1}\Bigl(\frac C6\Bigr)^{\frac\alpha{\alpha+\beta}}, \\  G=\Bigl(\frac{\alpha A}{\beta B}\Bigr)^{\frac1{\alpha+\beta}}\end{gathered}`$

**A power law from a spectrum.** Signal power $`k^{-(1+a)}`$ on feature $`k`$, $`\tau(N)`$ the tail beyond $`N`$; independent Gaussian features.

$`\displaystyle L(N,n)=\tau(N)+\bigl(\sigma^2+\tau(N)\bigr)\frac N{n-N-1},\qquad\min_NL\propto n^{-\frac a{1+a}}`$

[Back to the reference](#mathematical-reference) · [Open Unit 26](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-scaling-learn)

</details>

### [Unit 27. Definable networks and o-minimality](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn)

How can a restriction on the shapes of definable sets bound the capacity of a network?

<details>
<summary>8 numbered entries · 7 terms · 5 formulas</summary>

**[27.1 Definable sets and o-minimal structures](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn@structures)**

**Definition 27.1 (o-minimal structure).** A **structure** on the real field is a sequence $`\mathcal S=(\mathcal S_n)_{n\ge1}`$, where $`\mathcal S_n`$ is a collection of subsets of $`\mathbb R^n`$ closed under finite unions, intersections and complements, that contains the zero sets of all polynomials, is closed under Cartesian products, and is closed under projections $`\mathbb R^{n+1}\to\mathbb R^n`$. The sets in it are **definable**, and a function is definable if its graph is. The structure is **o-minimal** if the definable subsets of $`\mathbb R`$ are exactly the finite unions of points and intervals.

*Why it matters.* It is the precise sense in which a class of functions is tame: no infinite oscillation, uniformly in the parameters.

**Definition 27.2 (Pfaffian functions).** A sequence $`f_1,\dots,f_r`$ of $`C^1`$ functions on an open set of $`\mathbb R^n`$ is a **Pfaffian chain** if

$`\displaystyle \frac{\partial f_i}{\partial x_j}(x)=P_{ij}\bigl(x,f_1(x),\dots,f_i(x)\bigr)`$

for polynomials $`P_{ij}`$. A function $`Q(x,f_1(x),\dots,f_r(x))`$, with $`Q`$ a polynomial, is **Pfaffian** of **format** $`(r,\alpha,\beta)`$: chain length $`r`$, $`\alpha`$ the largest degree of the $`P_{ij}`$, $`\beta`$ the degree of $`Q`$.

*Why it matters.* Their formats give explicit bounds on the number of zeros, and through them polynomial VC-dimension bounds for sigmoid networks.

**[27.2 Finitely many pieces](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn@tame)**

**Theorem 27.3 (monotonicity).** In an o-minimal structure, every definable function $`f:(a,b)\to\mathbb R`$ has finitely many points $`a=a_0<a_1<\dots<a_k=b`$ such that on each interval $`(a_{i-1},a_i)`$ it is continuous and either constant or strictly monotone. Refining the points, it is $`C^p`$ on each interval, for any fixed $`p`$.

*Why it matters.* It is the one-variable form of tameness, and the reason a definable network cannot oscillate infinitely often.

**Theorem 27.4 (cell decomposition and uniform finiteness).** In an o-minimal structure, every definable subset of $`\mathbb R^n`$ is a finite disjoint union of **cells**. Cells are built inductively: a cell of $`\mathbb R^{n+1}`$ is the graph of a continuous definable function on a cell $`C`$ of $`\mathbb R^n`$, or the band over $`C`$ between two such functions (or $`\pm\infty`$). Every definable function is $`C^p`$ on each cell of some decomposition. And for every definable family $`\{A_y\}_{y\in\mathbb R^m}`$ of subsets of $`\mathbb R^n`$ there is an $`N`$ such that each finite $`A_y`$ has at most $`N`$ points (van den Dries, 1998).

*Why it matters.* Uniform finiteness, bounds that do not depend on the weights, is what turns into finite VC-dimension.

**[27.3 Which activations are definable](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn@activations)**

**Proposition 27.5 (definability of modern activations).**

1. The piecewise polynomial activations, namely ReLU, leaky and parametric ReLU, $`\mathrm{ReLU}^p`$, the hard threshold, hard tanh, the hard sigmoid and splines with finitely many knots as in Kolmogorov-Arnold networks, are semialgebraic, and so is softsign $`x/(1+|x|)`$.
2. The sigmoid and tanh are Pfaffian of format $`(1,2,1)`$ and softplus of format $`(2,2,1)`$; all three, and ELU, SELU and Mish, are definable in $`\mathbb R_{\exp}`$.
3. GELU, $`x\Phi(x)`$ with $`\Phi`$ the standard normal distribution function, is Pfaffian of format $`(2,2,2)`$, so definable in $`\mathbb R_{\mathrm{Pfaff}}`$, but not in $`\mathbb R_{\mathrm{an},\exp}`$. Its tanh approximation is definable in $`\mathbb R_{\exp}`$.
4. Swish $`x\,\sigma(\beta x)`$ with a trainable $`\beta`$ is Pfaffian of format $`(2,4,2)`$, and SwiGLU of format $`(2,4,3)`$.

*Why it matters.* It puts every architecture in use inside the theory, so the learnability and convergence results apply to them.

**[27.4 Definable networks are learnable](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn@learnability)**

**Proposition 27.6 (sine units shatter arbitrarily large finite sets).** The class $`\{x\mapsto\mathrm{sign}\,\sin(\theta x):\theta\in\mathbb R\}`$, with one parameter, shatters the points $`x_i=10^{-i}`$, $`i=1,\dots,n`$, for every $`n`$. Its VC-dimension is infinite.

*Why it matters.* One parameter can encode arbitrarily many signs on these specially chosen inputs. The construction proves infinite VC-dimension by exhibiting a shattered set of each size.

**Theorem 27.7 (definable classes have finite VC-dimension).** Let $`\Phi:\mathbb R^d\times\mathbb R^W\to\mathbb R`$ be definable in an o-minimal structure. Then the class $`\{x\mapsto\mathbf 1[\Phi(x;\theta)>0]:\theta\in\mathbb R^W\}`$ has finite VC-dimension (Laskowski, 1992; van den Dries, 1998). Consequently every fixed feedforward architecture whose layers are definable in one o-minimal structure, including multilayer perceptrons, convolutional and graph networks and transformers of fixed length, has finite sample complexity in the agnostic PAC model, with no bound on the size of its parameters (Kratsios, Cousins, Sáez de Ocáriz Borde, Kim and Brugiapaglia, 2026).

*Why it matters.* Learnability becomes a baseline for all architectures built from definable layers, whatever the size of their weights.

**[27.5 Tameness and training](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn@training)**

Definability restricts oscillations near critical values. To infer convergence of a training trajectory we still need hypotheses on the trajectory and on the descent method.

**Theorem 27.8 (the Kurdyka-Łojasiewicz inequality).** Let $`f:\mathbb R^n\to\mathbb R`$ be $`C^1`$ and definable in an o-minimal structure, and $`x^\star`$ a critical point. There are a neighborhood $`U`$ of $`x^\star`$, an $`\epsilon>0`$ and a continuous concave function $`\psi`$ on $`[0,\epsilon)`$ with $`\psi(0)=0`$ and $`\psi'>0`$, such that

$`\displaystyle \psi'\bigl(f(x)-f(x^\star)\bigr)\cdot\|\nabla f(x)\|\ \ge\ 1\qquad\text{for }x\in U,\ 0<f(x)-f(x^\star)<\epsilon`$

(Kurdyka, 1998).

*Why it matters.* It makes bounded gradient-flow trajectories of definable losses converge to single critical points, and underlies convergence of subgradient methods on networks.

**Terms and notation**

- **Cell decomposition.** The theorem that every definable subset of $`\mathbb R^n`$ in an o-minimal structure is a finite disjoint union of cells: graphs of continuous definable functions over cells of $`\mathbb R^{n-1}`$, or bands between two of them. On each cell of a suitable decomposition a definable function is $`C^p`$.
- **Definable set.** A set that belongs to a given structure: built from the basic sets of the structure by finite unions, intersections, complements, products and projections. A function is definable when its graph is. In an o-minimal structure definable functions are piecewise smooth and monotone, with finitely many pieces.
- **Kurdyka-Łojasiewicz inequality.** For a $`C^1`$ definable function $`f`$ near a critical point $`x^\star`$, a concave $`\psi`$ with $`\psi(0)=0`$ such that $`\psi'(f(x)-f(x^\star))\,\|\nabla f(x)\|\ge1`$. It makes every bounded gradient-flow trajectory of a definable loss have finite length and converge to one critical point. $`\psi'\bigl(f(x)-f(x^\star)\bigr)\,\|\nabla f(x)\|\ge1`$.
- **O-minimal structure.** A collection of definable subsets of each $`\mathbb R^n`$, closed under Boolean operations, products and projections and containing the semialgebraic sets, in which every definable subset of $`\mathbb R`$ is a finite union of points and intervals. Examples: the semialgebraic sets, $`\mathbb R_{\exp}`$, $`\mathbb R_{\mathrm{an},\exp}`$, Pfaffian structures.
- **Pfaffian function.** A function $`Q(x,f_1(x),\dots,f_r(x))`$, with $`Q`$ a polynomial and $`f_1,\dots,f_r`$ a Pfaffian chain: each $`\partial f_i/\partial x_j`$ is a polynomial in $`x`$ and $`f_1,\dots,f_i`$. Its format $`(r,\alpha,\beta)`$ is the chain length, the degree of those polynomials, and the degree of $`Q`$. Pfaffian functions generate an o-minimal structure. $`\frac{\partial f_i}{\partial x_j}=P_{ij}(x,f_1,\dots,f_i)`$.
- **Semialgebraic set.** A finite union of sets defined by polynomial equations and strict inequalities. By the Tarski-Seidenberg theorem their projections are again semialgebraic, so they form the smallest o-minimal structure. Piecewise polynomial functions such as ReLU are semialgebraic.
- **Uniform finiteness.** In an o-minimal structure, a definable family of finite sets has a uniform bound on their size, and a definable family of sets has a uniform bound on their number of connected components. For networks: however the weights are chosen, the zero set of a definable architecture on the line has a bounded number of pieces.

**Formulas and conditions**

**O-minimality.** Semialgebraic sets, $`\mathbb R_{\exp}`$ (Wilkie), $`\mathbb R_{\mathrm{an},\exp}`$, Pfaffian structures; not $`\sin`$ on $`\mathbb R`$.

$`\displaystyle A\subseteq\mathbb R\text{ definable}\ \Rightarrow\ A=\text{finitely many points and intervals}`$

**Pfaffian chain.** Format $`(r,\alpha,\beta)`$: tanh $`(1,2,1)`$, softplus $`(2,2,1)`$, GELU $`(2,2,2)`$, Swish $`(2,4,2)`$, SwiGLU $`(2,4,3)`$.

$`\displaystyle \frac{\partial f_i}{\partial x_j}=P_{ij}(x,f_1,\dots,f_i),\qquad\sigma'=\sigma-\sigma^2`$

**Sine shatters.** One parameter, infinite VC-dimension: smoothness does not bound capacity, tameness does.

$`\displaystyle \theta=\pi\Bigl(1+\sum_{i=1}^n\tfrac{1-y_i}2\,10^{\,i}\Bigr)\ \Rightarrow\ \mathrm{sign}\,\sin(\theta\,10^{-i})=y_i`$

**Definable VC bound.** Laskowski; Karpinski and Macintyre: $`W`$ weights, $`k`$ units. Every definable architecture has finite sample complexity.

$`\displaystyle \mathrm{VC}\bigl\{\mathbf 1[\Phi(\cdot;\theta)>0]\bigr\}<\infty,\qquad\mathrm{VC}=O\bigl((Wk)^2\bigr)`$

**Kurdyka-Łojasiewicz.** $`f`$ definable and $`C^1`$; $`\psi(t)=Ct^{1/2}`$ is the PL case.

$`\displaystyle \psi'\bigl(f(x)-f^\star\bigr)\,\|\nabla f(x)\|\ge1\ \Rightarrow\ \int_0^\infty\|\dot x\|\,dt\le\psi\bigl(f(x_0)-f^\star\bigr)`$

[Back to the reference](#mathematical-reference) · [Open Unit 27](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-definable-learn)

</details>

### [Unit 28. Circuits and algorithms as networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn)

How much depth and width does it take to implement an algorithm as a network?

<details>
<summary>5 numbered entries · 6 terms · 4 formulas</summary>

**[28.1 Circuits and their size](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn@basics)**

**Definition 28.1 (circuit).** A **circuit** over a set $`\mathcal B`$ of operations, its **basis**, is a finite directed acyclic graph. Nodes without incoming edges are the inputs $`x_1,\dots,x_d`$ or constants; every other node, a **gate**, applies an operation of $`\mathcal B`$ to the values on its incoming edges; some nodes are marked as outputs. Its **size** is the number of gates, and its **depth** the largest number of gates on a path from an input to an output. A circuit whose graph is a tree is a **formula**.

*Why it matters.* It is the common language of algorithms and networks: a ReLU network is a circuit, and circuits compile into networks.

**Theorem 28.2 (Shannon 1949, Lupanov 1958).** Almost every Boolean function of $`n`$ variables needs circuits of size of order $`2^n/n`$, and every Boolean function of $`n`$ variables has a circuit of that size.

*Why it matters.* Like the lower bounds of approximation theory it comes from counting: cheap functions are the rare ones with short descriptions.

**[28.2 From gates to units](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn@gates)**

Boolean gates act on bits, arithmetic gates compute sums and products, and min-plus gates compute minima and sums. A comparator outputs the smaller and larger of its two inputs. Each choice of gates changes the cost of representing a computation.

**Theorem 28.3 (circuits compile to ReLU networks).** Let $`f`$ be computed on a compact set $`K\subset\mathbb R^d`$ by a layered circuit of depth $`D`$ with $`N`$ gates, each an affine combination, a maximum or minimum, or a product of two values. Suppose that on $`K`$ every value of the circuit lies in $`[-M,M]`$ with $`M\ge1`$, and that each gate is $`L`$-Lipschitz on $`[-M-1,M+1]`$ in the maximum norm of its inputs, with $`L\ge1`$. Then for every $`\varepsilon\in(0,1)`$ there is a ReLU network $`\Phi`$ with

$`\displaystyle \sup_{x\in K}|\Phi(x)-f(x)|\le\varepsilon,\qquad O(N\ell),\qquad O(D\ell),\qquad\text{where }\ \ell=\log\frac{DML^D}\varepsilon.`$

*Why it matters.* It turns the size of an algorithm into the size of a network, independently of how smooth the computed function is.

**[28.3 Min-plus formulas, shortest paths and sorting](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn@minplus)**

**Proposition 28.4 (shortest paths as a ReLU network).** For complete directed graphs on $`k`$ vertices with finite weights and no negative cycles, the map from the $`k(k-1)`$ edge weights to the distances from a fixed source is computed exactly by a ReLU network with $`O(k\log k)`$ layers and $`O(k^3\log k)`$ units. As a function of the weights, the distance from $`s`$ to $`t`$ in the complete graph has one linear piece for each simple path from $`s`$ to $`t`$: $`\sum_{j=0}^{k-2}\frac{(k-2)!}{j!}\approx e\,(k-2)!`$ pieces.

*Why it matters.* Counting linear pieces or treating the map as a generic Lipschitz function would predict an enormous network; the algorithm shows otherwise.

**Theorem 28.5 (the 0-1 principle).** A comparator network on $`n`$ wires sorts every input in $`\mathbb R^n`$ if and only if it sorts the $`2^n`$ inputs in $`\{0,1\}^n`$.

*Why it matters.* Sorting networks are exact ReLU networks, and the principle certifies them with a finite check.

**[28.4 Numerical algorithms as networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn@numerics)**

**Iterative numerical algorithms as deep networks.** Power iteration, Newton's method and ODE steppers converge geometrically or faster, so they compile into networks of size polynomial in $`\log(1/\varepsilon)`$.

*Why it matters.* They are concrete targets where compiled networks beat the generic rates by an exponential margin.

**[28.5 How compilation is proved, and what it says](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn@surgery)**

A compilation theorem starts with an algorithm. Bound the cost of each elementary operation, track the error through the composition and add the costs along the computation graph.

**Terms and notation**

- **0-1 principle.** A comparator network sorts every real input if and only if it sorts all $`2^n`$ inputs of zeros and ones, because nondecreasing maps commute with comparators.
- **Circuit.** A finite directed acyclic graph whose nodes without inputs are variables or constants and whose other nodes, gates, apply operations from a basis such as AND, OR, NOT, or sums, products and minima. Its size is the number of gates and its depth the longest path; a circuit is an algorithm unrolled for a fixed input size.
- **Neural compilation.** Turning a circuit into a network that computes the same function to a prescribed accuracy, gate by gate: exact ReLU forms for affine maps, Boolean gates and maxima, approximate ones for products, with the errors tracked through the circuit. A layered circuit with $`N`$ gates and depth $`D`$ becomes a network with $`O(N\ell)`$ units and $`O(D\ell)`$ layers.
- **Power iteration.** The algorithm $`v_{t+1}=Av_t/\|Av_t\|`$ for the top eigenvector of a matrix. For a symmetric matrix the Rayleigh quotient $`v_T^\top Av_T`$ approaches $`\lambda_1`$ with error of order $`|\lambda_2/\lambda_1|^{2T}`$, so accuracy $`\varepsilon`$ takes $`O(\log(1/\varepsilon))`$ steps for a fixed gap. $`v_{t+1}=\frac{Av_t}{\|Av_t\|}`$.
- **Sorting network.** A circuit of comparators, each mapping $`(a,b)`$ to $`(\min(a,b),\max(a,b))`$ on two wires, that sorts every input. Its size is the number of comparators and its depth the number of parallel rounds; as a ReLU network each comparator is one unit plus carries. The smallest for 4, 5, 6, 7, 8 inputs have 5, 9, 12, 16, 19 comparators.
- **Tropical algebra.** Real numbers with $`\max`$ (or $`\min`$) as addition and $`+`$ as multiplication. Its polynomials $`\max_\alpha(c_\alpha+\alpha\cdot x)`$ are convex piecewise linear functions; differences of them are tropical rational functions, which are exactly what ReLU networks with integer weights compute. Shortest paths are min-plus linear algebra.

**Formulas and conditions**

**ReLU gates.** Products: $`xy=\frac14\bigl((x+y)^2-(x-y)^2\bigr)`$ with sawtooth squares, error $`4^{-(m+1)}`$ after $`m`$ layers.

$`\displaystyle \begin{gathered}x\wedge y=\mathrm{ReLU}(x+y-1),\ \ x\oplus y=x+y-2\,\mathrm{ReLU}(x+y-1),\\\min(a,b)=a-\mathrm{ReLU}(a-b)\end{gathered}`$

**Compiling a circuit.** Layered circuit: $`N`$ gates, depth $`D`$, values in $`[-M,M]`$, gates $`L`$-Lipschitz.

$`\displaystyle O(N\ell)\text{ units},\quad O(D\ell)\text{ layers},\qquad\ell=\log\frac{DML^D}\varepsilon`$

**Bellman-Ford.** $`k-1`$ rounds; an exact ReLU network with $`O(k^3\log k)`$ units, though the distance has about $`e(k-2)!`$ linear pieces.

$`\displaystyle d_t(v)=\min\Bigl(d_{t-1}(v),\ \min_u\bigl(d_{t-1}(u)+w_{uv}\bigr)\Bigr)`$

**Power iteration.** $`O(\log(1/\varepsilon))`$ steps; Newton's method needs $`O(\log\log(1/\varepsilon))`$ near a simple root.

$`\displaystyle \begin{gathered} v_{t+1}=\frac{Av_t}{\|Av_t\|}, \\ \bigl|v_T^\top Av_T-\lambda_1\bigr|\le C\Bigl|\frac{\lambda_2}{\lambda_1}\Bigr|^{2T} \end{gathered}`$

[Back to the reference](#mathematical-reference) · [Open Unit 28](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-circuits-learn)

</details>

### [Unit 29. Regularity, adaptivity and complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn)

Why can two functions of the same smoothness require very different numbers of parameters?

<details>
<summary>5 numbered entries · 6 terms · 4 formulas</summary>

**[29.1 Universality, and why size must grow](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn@universal)**

**Proposition 29.1 (fixed-size definable networks are not universal).** Fix an architecture whose activations are definable in one o-minimal structure. There is a continuous $`f:[0,1]\to[-1,1]`$ such that every network $`\Phi`$ of the architecture, whatever its weights, has $`\sup_{[0,1]}|\Phi-f|\ge1`$.

*Why it matters.* It is why approximation needs growing networks and rates, and why activations that avoid it must be untame.

**[29.2 Low regularity: continuous and Hölder functions](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn@continuous)**

**Theorem 29.2 (Shen, Yang and Zhang 2021).** ReLU networks of width $`O\bigl(\max\{d\lfloor N^{1/d}\rfloor,N+2\}\bigr)`$ and depth $`O(L)`$ approximate every $`\alpha`$-Hölder function on $`[0,1]^d`$ with constant $`\lambda`$ to uniform accuracy

$`\displaystyle O\Bigl(\lambda\sqrt d\,\bigl(N^2L^2\ln N\bigr)^{-\alpha/d}\Bigr),`$

and the rate is optimal, up to constants, in the width and in the depth separately.

*Why it matters.* Depth doubles the exponent and no more; the dimension still sits in it.

**[29.3 Moderate regularity: Besov spaces and free knots](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn@besov)**

**Besov spaces and adaptivity.** Spaces $`B^s_{p,q}`$ that measure smoothness on average in $`L^p`$, so isolated singularities cost little when $`p`$ is small.

*Why it matters.* Over Besov balls deep networks are minimax optimal and linear estimators are not.

**Proposition 29.3 (graded knots for a power singularity).** Let $`f(x)=x^\alpha`$ on $`[0,1]`$ with $`0<\alpha<1`$, and let $`g_n`$ interpolate $`f`$ linearly at the knots $`x_i=(i/n)^p`$, $`i=0,\dots,n`$. With equal pieces ($`p=1`$) the error $`\|f-g_n\|_\infty`$ is of order $`n^{-\alpha}`$. If $`p\ge2/\alpha`$, then $`\|f-g_n\|_\infty\le C_{\alpha,p}\,n^{-2}`$.

*Why it matters.* Placing the pieces after seeing the target is what networks do, and it is why they beat linear methods on spatially varying smoothness.

**[29.4 High regularity: analytic functions](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn@analytic)**

**Theorem 29.4 (Opschoor, Schwab and Zech 2022).** If $`f:[-1,1]^d\to\mathbb R`$ extends holomorphically to a product of Bernstein ellipses, there are ReLU networks $`\Phi_N`$ of size $`N`$ with

$`\displaystyle \|f-\Phi_N\|_{W^{1,\infty}}\le C\exp\bigl(-b\,N^{1/(d+1)}\bigr),`$

with $`b>0`$ depending on the sizes of the ellipses. Accuracy $`\varepsilon`$ costs of order $`\bigl(\log(1/\varepsilon)\bigr)^{d+1}`$ parameters.

*Why it matters.* At the top of the regularity ladder the cost is polylogarithmic in the accuracy, as for compiled algorithms.

**[29.5 Beyond smoothness: algorithmic complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn@complexity)**

Here $`B`$ is a standard Brownian motion on $`[0,1]`$. A code with $`b`$ bits can specify at most $`2^b`$ candidate functions. The probability estimate tests all of them at once.

**Proposition 29.5 (a Brownian path is incompressible).** For any $`2^b`$ continuous functions $`c_1,\dots,c_{2^b}`$ on $`[0,1]`$,

$`\displaystyle \mathbb P\Bigl(\min_j\|B-c_j\|_\infty\le\varepsilon\Bigr)\le2^b\,\mathbb P\bigl(\|B\|_\infty\le\varepsilon\bigr).`$

For standard Brownian motion on $`[0,1]`$, the small-ball estimate as $`\varepsilon\downarrow0`$ is

$`\displaystyle \mathbb P\bigl(\|B\|_\infty\le\varepsilon\bigr)\sim\frac4\pi e^{-\pi^2/(8\varepsilon^2)}.`$

So a family of $`2^b`$ functions that comes within $`\varepsilon`$ of most Brownian paths has $`b\ge\frac{\pi^2}{8\ln2}\,\varepsilon^{-2}-O(1)`$. In particular, networks with $`W`$ parameters stored in $`\beta`$ bits each need $`W\beta`$ of order at least $`\varepsilon^{-2}`$.

*Why it matters.* A small ball around any one fixed candidate captures only a tiny fraction of Brownian paths. A union bound over the codebook translates this fact into a lower bound on the required number of bits.

**Terms and notation**

- **Algorithmic complexity.** The size of the shortest description of a function to a given accuracy, for example the smallest circuit that computes it. By compilation it bounds the size of a network from above, and by counting arguments from below for targets without short descriptions, such as a Brownian path.
- **Bernstein ellipse.** The ellipse $`E_\rho`$ in the complex plane with foci $`\pm1`$ and semi-axes summing to $`\rho>1`$. A function holomorphic and bounded by $`M`$ inside it has Chebyshev coefficients decaying like $`\rho^{-n}`$, and polynomial approximations of degree $`n`$ with error $`2M\rho^{-n}/(\rho-1)`$.
- **Besov space.** The space $`B^s_{p,q}`$ of functions with smoothness $`s`$ measured in $`L^p`$ through the moduli $`\omega_r(f,t)_p`$ of $`r`$-th differences, combined over scales by an $`\ell^q`$ norm. Small $`p`$ forgives isolated singularities, so Besov classes capture smoothness that varies in space; nonlinear methods and deep networks approximate them at the rate $`N^{-s/d}`$.
- **Graded mesh.** Knots $`x_i=(i/n)^p`$ that crowd toward a singularity at 0. For $`x^\alpha`$ with $`p\ge2/\alpha`$, linear interpolation on them has error $`O(n^{-2})`$, against $`n^{-\alpha}`$ on equal pieces.
- **Nonlinear approximation.** Approximation by $`N`$ terms or pieces chosen after seeing the target, as with free-knot splines, the $`N`$ largest wavelet coefficients, or a network. It adapts to where the target is rough, and beats every fixed (linear) choice of $`N`$ functions on classes with spatially varying smoothness.
- **Superexpressive activation.** An activation, or a finite family of them, with which networks of a fixed size, depending only on the input dimension, approximate every continuous function to any accuracy. They exist (Maiorov and Pinkus; $`\sin`$ with $`\arcsin`$, Yarotsky), but none is definable in an o-minimal structure.

**Formulas and conditions**

**Graded knots.** $`g_n`$: linear interpolation on $`n`$ pieces; a two-layer ReLU network with $`n`$ units.

$`\displaystyle x_i=(i/n)^p,\ \ p\ge\frac2\alpha\ \Rightarrow\ \|x^\alpha-g_n\|_\infty\le C\,n^{-2}`$

**Hölder rates in width and depth.** $`f`$ $`\alpha`$-Hölder with constant $`\lambda`$ on $`[0,1]^d`$; optimal in width and depth separately (Shen, Yang and Zhang).

$`\displaystyle \|f-\Phi\|_\infty=O\Bigl(\lambda\sqrt d\,\bigl(N^2L^2\ln N\bigr)^{-\alpha/d}\Bigr)`$

**Analytic rate.** Opschoor, Schwab and Zech; in one variable from Chebyshev series, error $`2M\rho^{-n}/(\rho-1)`$.

$`\displaystyle \|f-\Phi_N\|_{W^{1,\infty}}\le C\exp\bigl(-bN^{1/(d+1)}\bigr)\ \Rightarrow\ N\approx\bigl(\log(1/\varepsilon)\bigr)^{d+1}`$

**Brownian incompressibility.** So about $`\varepsilon^{-2}`$ bits are needed; $`\sqrt x`$, as rough, needs $`O(\varepsilon^{-1/2})`$ units.

$`\displaystyle \mathbb P\Bigl(\min_{j\le2^b}\|B-c_j\|_\infty\le\varepsilon\Bigr)\le2^b\,\mathbb P\bigl(\|B\|_\infty\le\varepsilon\bigr)\approx2^b\,\frac4\pi e^{-\pi^2/(8\varepsilon^2)}`$

[Back to the reference](#mathematical-reference) · [Open Unit 29](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-regularity-learn)

</details>

### [Unit 30. Convolutional networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn)

How do filters, strides and nonlinearities change the frequencies in a signal?

<details>
<summary>7 numbered entries · 7 terms · 5 formulas</summary>

**[30.1 Convolutions are diagonal in the Fourier basis](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn@fourier)**

For periodic signals, the discrete Fourier transform writes the signal as a sum of complex waves. A low-pass filter attenuates high frequencies and a high-pass filter attenuates low ones. Composing linear filters multiplies their frequency responses.

**Theorem 30.1 (the convolution theorem).** For a filter $`w`$ and a signal $`x`$ in $`\mathbb C^n`$,

$`\displaystyle \widehat{w*x}_k=\hat w_k\ \hat x_k,\qquad k\in\mathbb Z_n.`$

Equivalently, the Fourier vectors $`\varphi^{(k)}_j=\omega^{jk}`$ are eigenvectors of every convolution, $`w*\varphi^{(k)}=\hat w_k\,\varphi^{(k)}`$, and the Fourier matrix diagonalizes every circulant matrix.

*Why it matters.* It turns questions about filters, stacking, strides and stability into statements about frequencies.

**[30.2 Receptive fields, theoretical and effective](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn@receptive)**

**Proposition 30.2 (the receptive field of a stack).** Let layer $`\ell=1,\dots,L`$ have filter width $`k_\ell`$, dilation $`d_\ell`$ (its taps are $`d_\ell`$ entries apart) and stride $`s_\ell`$. One output of layer $`L`$ depends on

$`\displaystyle r_L=1+\sum_{\ell=1}^{L}(k_\ell-1)\,d_\ell\ \prod_{m<\ell}s_m`$

consecutive inputs.

*Why it matters.* It says how deep a network must be to see a given context, and how strides and dilations buy that depth cheaply.

**Proposition 30.3 (the effective receptive field grows like the square root of the depth).** Let every layer use a filter $`w`$ on $`\{0,\dots,k-1\}`$ with $`w_j\ge0`$, $`\sum_jw_j=1`$, mean $`\mu=\sum_jjw_j`$ and variance $`\sigma^2=\sum_j(j-\mu)^2w_j>0`$. Then $`p_L=w^{*L}`$ is a probability distribution on $`\{0,\dots,(k-1)L\}`$ with mean $`L\mu`$ and variance $`L\sigma^2`$, and for every $`c>1`$

$`\displaystyle \sum_{|j-L\mu|\ge c\sigma\sqrt L}p_L(j)\le\frac1{c^2}.`$

So at least $`1-1/c^2`$ of the influence comes from a window whose share of the receptive field, $`2c\sigma\sqrt L/\bigl((k-1)L+1\bigr)`$, shrinks like $`1/\sqrt L`$.

*Why it matters.* The inputs that can affect an output are not the ones that do: most of the receptive field of a deep network contributes little.

**[30.3 Strides, pooling and aliasing](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn@aliasing)**

**Proposition 30.4 (subsampling folds frequencies).** For $`x\in\mathbb C^n`$ and $`m=n/s`$,

$`\displaystyle \widehat{D_sx}_k=\frac1s\sum_{r=0}^{s-1}\hat x_{k+rm},\qquad k\in\mathbb Z_m.`$

So the input frequencies $`k,k+m,\dots,k+(s-1)m`$ become indistinguishable after subsampling. $`D_s`$ commutes with shifts by multiples of $`s`$, $`D_sS^s=SD_s`$, but not with a shift by one sample.

*Why it matters.* It is why strided networks are not shift-invariant, and why blurring before the stride helps.

**[30.4 Stability to deformations: the scattering transform](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn@scattering)**

A deformation replaces $`x(u)`$ by $`x(u-\tau(u))`$. Wavelets measure variations at different positions and scales. Scattering alternates wavelet filtering and modulus before averaging.

**Theorem 30.5 (Mallat 2012).** With wavelets satisfying a Littlewood-Paley condition, the scattering transform is nonexpansive, $`\|S_Jx-S_Jy\|\le\|x-y\|`$; it becomes translation-invariant as the averaging scale $`2^J`$ grows; and it is Lipschitz continuous to the action of $`C^2`$ diffeomorphisms: $`\|S_JL_\tau x-S_Jx\|`$ is at most a constant, which depends on $`x`$ through a scattering norm, times the size of the deformation, measured by $`2^{-J}\|\tau\|_\infty`$, by $`\|\nabla\tau\|_\infty`$ up to a logarithmic factor, and by the Hessian $`\|H\tau\|_\infty`$ (Mallat, 2012).

*Why it matters.* It shows that the ingredients of a convolutional network, local filters, a contractive nonlinearity and pooling, suffice for stable invariant features.

**[30.5 Other symmetries, and what convolution buys](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn@groups)**

**Theorem 30.6 (equivariant linear maps are group convolutions).** A linear map $`L:\mathbb R^G\to\mathbb R^G`$ commutes with the action, $`L\lambda_g=\lambda_gL`$ for all $`g\in G`$, if and only if $`Lf=f\star\psi`$ for some $`\psi`$, namely $`\psi=L\delta_e`$.

*Why it matters.* Convolution is not one way to build in a symmetry but the only linear way, for translations, rotations or any other group.

**Theorem 30.7 (Li, Zhang and Arora 2021).** [Li, Zhang and Arora](https://arxiv.org/abs/2010.08515) construct a classification problem on $`\mathbb R^d`$ where a convolutional architecture can learn with $`O(1)`$ examples and an orthogonally invariant learner requires $`\Omega(d^2)`$. For one fixed target across input distributions, the comparison is $`O(1)`$ versus $`\Omega(d^2/\varepsilon)`$ for error $`\varepsilon`$. The orthogonal symmetry argument applies to gradient methods on fully connected networks with isotropic Gaussian initialization. The paper treats adaptive methods such as Adam separately using permutation symmetry.

*Why it matters.* The target and data distribution matter. A convolution can reuse a local pattern at many positions. A learner that ignores the relevant spatial structure can require more examples on this task.

**Terms and notation**

- **Aliasing.** The folding of frequencies by subsampling: after keeping every $`s`$-th of $`n`$ samples, the frequencies $`k,k+n/s,\dots`$ can no longer be told apart, so fast oscillations reappear as slow ones. A low-pass filter before the stride removes the frequencies that would fold. $`\widehat{D_sx}_k=\frac1s\sum_{r<s}\hat x_{k+rn/s}`$.
- **Dilated convolution.** A convolution whose filter taps are $`d`$ entries apart. It covers a span of $`(k-1)d+1`$ inputs with $`k`$ weights, so dilations that double from layer to layer make the receptive field grow exponentially with depth, without a stride.
- **Effective receptive field.** The part of the receptive field that actually carries most of the influence on an output. For $`L`$ stacked averaging filters the influence is the distribution of a sum of $`L`$ independent offsets, so it is nearly Gaussian with width of order $`\sqrt L`$, while the receptive field grows like $`L`$. $`\mathrm{sd}=\sigma\sqrt L`$.
- **Frequency response.** The discrete Fourier transform $`\hat w_k=\sum_jw_je^{-2\pi ijk/n}`$ of a filter: the factor by which convolution with $`w`$ multiplies frequency $`k`$ of its input. A low-pass filter has a response near 1 at low frequencies and near 0 at high ones; a high-pass filter the reverse. $`\widehat{w*x}_k=\hat w_k\,\hat x_k`$.
- **Group convolution.** The convolution of signals on a group $`G`$, $`(f\star\psi)(g)=\sum_hf(h)\psi(h^{-1}g)`$. The linear maps that commute with the action of $`G`$ are exactly the group convolutions, and networks built from them, such as group equivariant CNNs, are equivariant to $`G`$ by construction. $`(f\star\psi)(g)=\sum_{h\in G}f(h)\,\psi(h^{-1}g)`$.
- **Scattering transform.** A cascade of wavelet filters and moduli, averaged at every layer: $`x*\phi_J`$, $`|x*\psi_{j_1}|*\phi_J`$, $`\bigl||x*\psi_{j_1}|*\psi_{j_2}\bigr|*\phi_J`$, and so on. It is a convolutional network with fixed filters that is nonexpansive, translation-invariant at large scales and Lipschitz to small deformations (Mallat, 2012).
- **Stride.** Keeping only every $`s`$-th output of a layer. It divides the resolution by $`s`$, multiplies the growth of all later receptive fields by $`s`$, and folds frequencies above the new Nyquist frequency onto lower ones, so a strided layer commutes only with shifts by multiples of $`s`$.

**Formulas and conditions**

**Convolution theorem.** On $`\mathbb Z_n`$ with $`\hat x_k=\sum_jx_je^{-2\pi ijk/n}`$; the Fourier vectors are eigenvectors of every convolution.

$`\displaystyle \widehat{w*x}_k=\hat w_k\,\hat x_k,\qquad\widehat{w^{*L}}_k=\hat w_k^{\,L}`$

**Receptive field of a stack.** The receptive field grows like $`L`$, the effective one like $`\sqrt L`$ (Chebyshev or the central limit theorem).

$`\displaystyle \begin{gathered} r_L=1+\sum_{\ell=1}^L(k_\ell-1)\,d_\ell\prod_{m<\ell}s_m, \\ \text{90\% of the weight within }\approx2\times1.645\,\sigma\sqrt L \end{gathered}`$

**Subsampling folds frequencies.** Band-limited signals, $`|q|<n/(2s)`$, survive subsampling; otherwise blur first (Zhang, 2019).

$`\displaystyle \widehat{D_sx}_k=\frac1s\sum_{r=0}^{s-1}\hat x_{k+rn/s},\qquad D_sS^s=SD_s`$

**Scattering.** Mallat: translation-invariant at large scales and Lipschitz to $`C^2`$ deformations.

$`\displaystyle \begin{gathered} S_Jx=\bigl(x*\phi_J,\ |x*\psi_{j_1}|*\phi_J,\ \bigl||x*\psi_{j_1}|*\psi_{j_2}\bigr|*\phi_J,\dots\bigr), \\ \|S_Jx-S_Jy\|\le\|x-y\| \end{gathered}`$

**Group convolution.** Kondor and Trivedi: for compact groups, convolution is necessary and sufficient for equivariance.

$`\displaystyle (f\star\psi)(g)=\sum_{h\in G}f(h)\,\psi(h^{-1}g),\qquad L\lambda_g=\lambda_gL\iff Lf=f\star L\delta_e`$

[Back to the reference](#mathematical-reference) · [Open Unit 30](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-convnets-learn)

</details>

### [Unit 31. Recurrent networks and state space models](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn)

How can a recurrent model retain distant inputs and still train in parallel?

<details>
<summary>8 numbered entries · 8 terms · 5 formulas</summary>

**[31.1 Gates and gradient paths](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn@gates)**

Truncated backpropagation stops the gradient after a fixed number of time steps. Gradient clipping caps its norm. Neither operation can recover information that has already left the hidden state.

**Proposition 31.1 (the identity path of a gate).** In the GRU, $`\dfrac{\partial h_t}{\partial h_{t-1}}=\mathrm{diag}(1-z_t)+E_t`$, where every term of $`E_t`$ contains a factor $`z_t`$ or a derivative of $`z_t`$. If along a stretch of steps the update gates are near 0 and insensitive to the state, then $`\partial h_t/\partial h_s\approx\prod_{u=s+1}^t\mathrm{diag}(1-z_u)\approx I`$, and the gradient travels back without decay. The memory cell of the LSTM has the same structure, with $`\mathrm{diag}(f_t)`$ in place of $`\mathrm{diag}(1-z_t)`$.

*Why it matters.* An update gate near zero lets information pass through a step with little change. The approximation to the identity is useful over a stretch of steps only when the accumulated changes stay small.

**[31.2 What a recurrent network can compute](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn@computation)**

**Theorem 31.2 (Siegelmann and Sontag 1995).** Recurrent networks with rational weights and the saturated linear activation $`\sigma(t)=\min(1,\max(0,t))`$ can simulate every Turing machine; multi-stack machines are simulated in real time, each machine step taking a bounded number of network steps. A fixed network of about a thousand units computes a universal partial recursive function (Siegelmann and Sontag, 1995).

*Why it matters.* It locates the power of recurrence in unbounded exact state, which practical networks do not have.

**Proposition 31.3 (a stack in one number).** Encode a stack of bits $`b_1`$ (the top), $`b_2,\dots,b_m`$ as $`q=\sum_{i=1}^m(2b_i+1)\,4^{-i}\in[0,1)`$, and the empty stack as $`q=0`$. Then

$`\displaystyle \begin{gathered} \mathrm{top}=\sigma(4q-2), \\  q\mapsto\tfrac q4+\tfrac{2b+1}4, \\  q\mapsto4q-2\,\mathrm{top}-1, \\ \sigma(4q)=\mathbf 1[\text{nonempty}]. \end{gathered}`$

Each operation is an affine map followed by $`\sigma`$, so a recurrent network of saturated linear units performs it in one or two steps.

*Why it matters.* It is the mechanism of the Turing-completeness proof, and it needs as many bits as the stack is deep.

**Proposition 31.4 (finite precision means finite automata).** If each of the $`m`$ units of a recurrent network is stored with $`b`$ bits, the network is a finite automaton with at most $`2^{bm}`$ states. In particular it cannot decide, for every $`n`$, whether its input is $`a^nb^n`$.

*Why it matters.* It is the fine print of Turing completeness: what matters in practice is memory and learnability.

**[31.3 Linear recurrences and the curse of memory](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn@memory)**

For $`h_t=Ah_{t-1}+Bx_t`$, $`h_0=0`$ and $`y_t=Ch_t`$, the influence of an input $`k`$ time steps ago is $`CA^kB`$. The exponential tail bound uses a diagonalizable $`A`$ and $`0\le\rho<1`$.

**Proposition 31.5 (a linear recurrence is a convolution).** $`y_t=\sum_{k=0}^{t-1}K_k\,x_{t-k}`$ with the kernel $`K_k=CA^kB`$. If $`A=V\mathrm{diag}(\lambda_1,\dots,\lambda_m)V^{-1}`$, then $`K_k=\sum_{i=1}^mc_i\lambda_i^k`$ with $`c_i=(CV)_{:,i}(V^{-1}B)_{i,:}`$: a sum of $`m`$ damped exponentials and oscillations.

*Why it matters.* It is the bridge between recurrent networks and convolutions that state space models exploit for training.

**Proposition 31.6 (exponential tails).** If $`|\lambda_i|\le\rho<1`$ for all $`i`$, then $`\sum_{k\ge T}|K_k|\le\dfrac{\rho^T}{1-\rho}\sum_i|c_i|`$. So if the input at lag $`T`$ is to have weight $`|K_T|\ge\tau`$ with $`\sum_i|c_i|\le M`$, some eigenvalue must satisfy $`|\lambda_i|\ge(\tau/M)^{1/T}\ge1-\log(M/\tau)/T`$: within about $`\log(M/\tau)/T`$ of the unit circle.

*Why it matters.* It is why long memory is expensive for recurrent networks and why state space models choose their eigenvalues with care.

**[31.4 State space models: HiPPO, S4, Mamba](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn@ssm)**

S4 exploits a structured state matrix to compute a convolution efficiently. A selective model such as Mamba makes the update depend on the current input, so the same convolution kernel no longer works at every time.

**Structured state spaces trained as convolutions.** A time-invariant state space model with the HiPPO matrix and a learned step, whose convolution kernel is computed fast from a normal-plus-low-rank structure.

*Why it matters.* It was the first model to solve every task of the Long Range Arena, including Path-X.

**Selective state space models: the step as a gate.** Mamba makes $`\Delta`$, $`B`$ and $`C`$ depend on the input: a large step resets the state, a small one keeps it.

*Why it matters.* Selection lets a recurrence decide what to remember, which time-invariant models cannot.

**Proposition 31.7 (HiPPO-LegS).** Let $`g_n(s)=\sqrt{2n+1}\,P_n(2s/t-1)`$, with $`P_n`$ the Legendre polynomials, which are orthonormal for the uniform probability measure on $`[0,t]`$, and let $`c_n(t)=\frac1t\int_0^tu(s)\,g_n(s)\,ds`$. Then

$`\displaystyle \frac d{dt}c(t)=-\frac1t\,A\,c(t)+\frac1t\,B\,u(t),`$

where

$`\displaystyle A_{nk}=\begin{cases}\sqrt{(2n+1)(2k+1)}&n>k\\n+1&n=k\\0&n<k\end{cases},\qquad B_n=\sqrt{2n+1},`$

and $`\sum_{n<N}c_n(t)\,g_n`$ is the best approximation of $`u`$ on $`[0,t]`$ by polynomials of degree less than $`N`$ in mean square.

*Why it matters.* It gives a principled memory: a linear recurrence whose state rebuilds the whole past as well as $`N`$ polynomials can.

**[31.5 Training in parallel: the scan](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn@scan)**

**Proposition 31.8 (linear recurrences are associative scans).** For the recurrence $`h_t=a_t\odot h_{t-1}+b_t`$ with $`a_t,b_t\in\mathbb R^m`$ and elementwise products, represent step $`t`$ by the pair $`(a_t,b_t)`$, meaning the map $`h\mapsto a_t\odot h+b_t`$. Composition of such maps is

$`\displaystyle (a_2,b_2)\bullet(a_1,b_1)=(a_2\odot a_1,\ a_2\odot b_1+b_2),`$

an associative operation, and $`h_t`$ is the second entry of $`(a_t,b_t)\bullet\dots\bullet(a_1,b_1)`$ when $`h_0=0`$. All the states $`h_1,\dots,h_T`$ can therefore be computed with $`O(T)`$ operations in $`O(\log T)`$ parallel rounds.

*Why it matters.* It is why input-dependent linear recurrences train as fast as convolutions, while nonlinear ones cannot.

**Terms and notation**

- **Backpropagation through time.** Backpropagation applied to a recurrent network unrolled over the sequence. The gradient sums, over pairs of times $`s\le t`$, products of the Jacobians $`\partial h_t/\partial h_s`$, which vanish or explode as the lag grows unless the architecture prevents it.
- **Curse of memory.** For linear recurrent networks learning targets with slowly decaying memory, the number of units needed and the slowdown of gradient-descent training grow exponentially with the memory (Li, Han, E and Li, 2020). Long memory needs eigenvalues near the unit circle.
- **Gated recurrent unit.** A recurrent cell with an update gate $`z_t`$ and a reset gate $`r_t`$: $`h_t=(1-z_t)\odot h_{t-1}+z_t\odot\tanh\bigl(W(r_t\odot h_{t-1})+Ux_t\bigr)`$. Where the update gate is near 0, the state and its gradient pass through almost unchanged. $`h_t=(1-z_t)\odot h_{t-1}+z_t\odot\tilde h_t`$.
- **HiPPO.** A choice of the state matrix that makes the state of a linear system the coefficients of the best polynomial approximation of the whole input history. For the uniform weight on $`[0,t]`$ (HiPPO-LegS) the coefficients obey $`\dot c=-\frac1tAc+\frac1tBu`$ with an explicit lower-triangular $`A`$. $`\dot c(t)=-\tfrac1tAc(t)+\tfrac1tBu(t)`$.
- **Linear recurrence.** A recurrence $`h_t=Ah_{t-1}+Bx_t`$ with output $`y_t=Ch_t`$. It is a causal convolution whose kernel $`K_k=CA^kB`$ is a sum of exponentials in the eigenvalues of $`A`$, so its memory fades at rates set by those eigenvalues. $`y_t=\sum_{k\ge0}CA^kB\,x_{t-k}`$.
- **Parallel scan.** An algorithm that computes all prefixes $`a_1,\ a_2\bullet a_1,\ \dots`$ of an associative product in $`O(\log T)`$ parallel rounds with $`O(T)`$ operations. Linear recurrences are such products, $`(a_2,b_2)\bullet(a_1,b_1)=(a_2a_1,a_2b_1+b_2)`$, so they train in parallel along the sequence. $`(a_2,b_2)\bullet(a_1,b_1)=(a_2a_1,\,a_2b_1+b_2)`$.
- **Selective state space model.** A state space model whose step $`\Delta`$ and matrices $`B`$, $`C`$ depend on the current input, as in Mamba. A large step resets the state to the input and a small one carries the state forward, so the step acts as a gate; the model is computed by a parallel scan.
- **State space model.** A sequence layer built from a continuous-time linear system $`\dot h=Ah+Bu`$, $`y=Ch+Du`$, discretized with a step $`\Delta`$ into a linear recurrence. It can be trained as a convolution or as a scan and run as a recurrence. $`\bar A=e^{\Delta A},\quad\bar B=A^{-1}(e^{\Delta A}-I)B`$.

**Formulas and conditions**

**Linear recurrence as convolution.** Weight $`\tau`$ at lag $`T`$ needs an eigenvalue with $`|\lambda|\ge(\tau/M)^{1/T}\approx1-\log(M/\tau)/T`$.

$`\displaystyle y_t=\sum_{k\ge0}CA^kB\,x_{t-k},\qquad K_k=\sum_ic_i\lambda_i^k`$

**Zero-order hold.** Small $`\Delta`$: keep the state; large $`\Delta`$: reset it to the input. With an input-dependent $`\Delta_t`$ this is Mamba's gate.

$`\displaystyle \bar A=e^{\Delta A},\quad\bar B=A^{-1}\bigl(e^{\Delta A}-I\bigr)B,\qquad h_t=\bar Ah_{t-1}+\bar Bu_t`$

**HiPPO-LegS.** Rebuild the past as $`\sum_{n<N}c_n(t)\sqrt{2n+1}\,P_n(2s/t-1)`$.

$`\displaystyle \begin{gathered}\dot c=-\tfrac1tAc+\tfrac1tBu,\\A_{nk}=\sqrt{(2n+1)(2k+1)}\ (n>k),\ \ A_{nn}=n+1,\ \ B_n=\sqrt{2n+1}\end{gathered}`$

**Scan operator.** Associative: all prefixes in $`O(\log T)`$ rounds and $`O(T)`$ work; not available for $`h\mapsto\tanh(Wh+Ux)`$.

$`\displaystyle (a_2,b_2)\bullet(a_1,b_1)=(a_2\odot a_1,\ a_2\odot b_1+b_2)`$

**Stack in a number.** $`\sigma(t)=\min(1,\max(0,t))`$; Siegelmann and Sontag: exact rational states make recurrent networks Turing complete.

$`\displaystyle q=\sum_i(2b_i+1)4^{-i},\quad\mathrm{top}=\sigma(4q-2),\quad q\mapsto\tfrac q4+\tfrac{2b+1}4,\quad q\mapsto4q-2\,\mathrm{top}-1`$

[Back to the reference](#mathematical-reference) · [Open Unit 31](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-sequence-learn)

</details>

### [Unit 32. Transformers](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn)

When can attention implement a recurrence or a gradient step?

<details>
<summary>4 numbered entries · 10 terms · 5 formulas</summary>

**[32.1 Attention as kernel smoothing](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn@kernel)**

**Softmax attention is a Nadaraya-Watson estimator.** Attention averages values with weights from a kernel of queries and keys; for keys of equal length the kernel is Gaussian, with the temperature as its bandwidth.

*Why it matters.* It connects attention to kernel regression and associative memory, with their bias-variance trade-off.

**[32.2 Positions](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn@positions)**

**Proposition 32.1 (rotary embeddings see only relative positions).** Split $`q,k\in\mathbb R^d`$ into $`d/2`$ planes and let $`R_m`$ rotate plane $`i`$ by the angle $`m\theta_i`$. With $`q_m=R_mq`$ and $`k_n=R_nk`$ for tokens at positions $`m`$ and $`n`$,

$`\displaystyle q_m^\top k_n=q^\top R_m^\top R_n\,k=q^\top R_{n-m}\,k.`$

*Why it matters.* It encodes order in the scores without breaking the translation structure of the sequence.

**[32.3 Depth: rank collapse, residuals and normalization](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn@depth)**

The row diameter $`\mathrm{diam}(X)=\max_{i,j}\|x_i-x_j\|`$ measures how different the token representations are. This calculation isolates attention before adding residual paths or other layers.

**Where layer normalization goes.** At initialization, Post-LN transformers have large gradients near the output and need a warm-up; Pre-LN transformers do not.

*Why it matters.* A placement decision changes whether a deep transformer trains without tricks.

**Proposition 32.2 (pure attention contracts tokens together).** Let $`P`$ be an $`n\times n`$ row-stochastic matrix with all entries at least $`\delta>0`$, and $`W`$ a $`d\times d`$ matrix. Then

$`\displaystyle \mathrm{diam}(PXW)\le(1-n\delta)\,\|W\|\ \mathrm{diam}(X).`$

Softmax attention whose scores lie in $`[-B,B]`$ has $`n\delta\ge e^{-2B}`$. So $`L`$ attention layers with value matrices of norm at most $`\gamma`$ shrink the spread of the tokens by $`\bigl(\gamma(1-e^{-2B})\bigr)^L`$; when this factor is below 1, all tokens converge to one vector and $`X`$ to a matrix of rank one.

*Why it matters.* It shows what skip connections and fully connected sublayers are for in a transformer.

**[32.4 In-context learning](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn@incontext)**

**Induction heads and the emergence of in-context learning.** Heads that complete $`[A][B]\dots[A]\to[B]`$ form at the same point in training as a sharp rise in in-context learning.

*Why it matters.* They are a concrete circuit proposed as the main mechanism of in-context learning in language models.

**Proposition 32.3 (one layer of linear attention is one step of gradient descent).** Put each example in a token $`z_i=(x_i,y_i)\in\mathbb R^{d+1}`$ and the query in $`z_q=(x_q,0)`$. Use linear attention, without softmax, with a residual connection:

$`\displaystyle z_q\mapsto z_q+\frac1n\sum_{i=1}^n(W_Vz_i)\,(z_i^\top W_{KQ}z_q),\qquad W_{KQ}=\begin{pmatrix}I_d&0\\0&0\end{pmatrix},\quad W_Vz=\begin{pmatrix}0\\\eta\,y\end{pmatrix}.`$

The last entry of the output is $`\hat y_q=\frac\eta n\sum_iy_i\,x_i^\top x_q=w_1^\top x_q`$, where $`w_1`$ is one step of gradient descent with step size $`\eta`$ from $`w_0=0`$ on the loss $`L(w)=\frac1{2n}\sum_i(w^\top x_i-y_i)^2`$.

*Why it matters.* It gives a mechanism by which a forward pass can learn from examples in its context.

**[32.5 What transformers cannot do, and linear attention](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn@limits)**

**Log-precision transformers are constant-depth threshold circuits.** Fixed-depth transformers with $`O(\log n)`$-bit numbers are in $`\mathsf{TC}^0`$; chain of thought with polynomially many steps reaches exactly $`\mathsf P`$.

*Why it matters.* It explains which problems need sequential steps, and what writing intermediate tokens buys.

**Proposition 32.4 (causal linear attention is a recurrence).** With $`\mathrm{sim}(q,k)=\phi(q)^\top\phi(k)`$ for a feature map $`\phi:\mathbb R^{d_k}\to[0,\infty)^r`$, when the normalizer is positive, causal attention $`y_t=\sum_{s\le t}\mathrm{sim}(q_t,k_s)\,v_s\big/\sum_{s\le t}\mathrm{sim}(q_t,k_s)`$ satisfies

$`\displaystyle \begin{gathered} S_t=S_{t-1}+\phi(k_t)\,v_t^\top, \\  z_t=z_{t-1}+\phi(k_t), \\  y_t=\frac{S_t^\top\phi(q_t)}{z_t^\top\phi(q_t)}, \end{gathered}`$

so each new token costs $`O(rd_v)`$ operations, whatever the length of the sequence.

*Why it matters.* The two running sums are sufficient for every future query. The state size depends on the feature dimension and the value dimension, so no list of all earlier tokens is needed for this attention rule.

**Terms and notation**

- **Chain of thought.** Letting a model write intermediate tokens before its answer, which adds sequential steps to a fixed-depth computation. With a linear number of steps transformers recognize every regular language, and with a polynomial number exactly the problems in $`\mathsf P`$ (Merrill and Sabharwal, 2024).
- **In-context learning.** Learning a task from examples given in the input, with no change to the weights. Trained transformers learn linear functions in context about as well as least squares, and a layer of linear attention can carry out a step of gradient descent on the examples.
- **Induction head.** An attention head that completes patterns of the form $`[A][B]\dots[A]\to[B]`$: it attends from the current token to earlier tokens whose predecessor matches it, and copies what followed. Induction heads form at the same time as a sharp rise in in-context learning ability (Olsson et al., 2022).
- **Linear attention.** Attention with the kernel $`\phi(q)^\top\phi(k)`$ for a feature map $`\phi`$ instead of $`e^{q\cdot k}`$. Causal linear attention is a linear recurrence with a matrix state $`S_t=S_{t-1}+\phi(k_t)v_t^\top`$, linear in the sequence length. $`S_t=S_{t-1}+\phi(k_t)\,v_t^\top`$.
- **Modern Hopfield network.** An associative memory with the update $`\xi\mapsto K\,\mathrm{softmax}(\beta K^\top\xi)`$ for stored patterns $`K`$. It stores exponentially many patterns, retrieves well-separated ones in one update, and one update is exactly an attention layer (Ramsauer et al., 2021).
- **Nadaraya-Watson estimator.** The kernel smoother $`\hat f(x)=\sum_j\kappa(x,x_j)y_j/\sum_j\kappa(x,x_j)`$, a weighted average of the observed values. Softmax attention is this estimator with the kernel $`e^{q\cdot k/\tau}`$, which for keys of equal length is a Gaussian kernel of width $`\sqrt\tau`$. $`\hat f(x)=\frac{\sum_j\kappa(x,x_j)\,y_j}{\sum_j\kappa(x,x_j)}`$.
- **Pre-LN and Post-LN.** The two placements of layer normalization in a transformer: inside each residual branch before the sublayer (Pre-LN), or after the residual addition (Post-LN, the original design). At initialization Post-LN has large gradients near the output and needs a warm-up; Pre-LN does not (Xiong et al., 2020).
- **Rank collapse.** The tendency of pure attention layers to average the tokens together until all rows of the token matrix are equal, a matrix of rank one. Each layer shrinks the spread of the tokens by a factor $`1-n\delta`$; skip connections and fully connected sublayers prevent the collapse. $`\mathrm{diam}(PXW)\le(1-n\delta)\|W\|\,\mathrm{diam}(X)`$.
- **Rotary position embedding.** A positional encoding that rotates each plane of the query and key of a token at position $`m`$ by the angle $`m\theta_i`$. Since $`R_m^\top R_n=R_{n-m}`$, the attention scores depend only on relative positions. $`(R_mq)^\top(R_nk)=q^\top R_{n-m}k`$.
- **Threshold circuits.** Boolean circuits of gates that output 1 when a weighted sum of their inputs exceeds a threshold. Those of constant depth and polynomial size form the class $`\mathsf{TC}^0`$, which contains every log-precision transformer of fixed depth (Merrill and Sabharwal, 2023).

**Formulas and conditions**

**Attention as a kernel smoother.** The temperature is a bandwidth: high averages (bias), low copies the nearest key (variance).

$`\displaystyle \begin{gathered} \hat y(q)=\frac{\sum_je^{q\cdot k_j/\tau}v_j}{\sum_je^{q\cdot k_j/\tau}}, \\  e^{q\cdot k_j/\tau}\propto e^{-\|q-k_j\|^2/(2\tau)} \end{gathered}`$

**RoPE.** Rotations of the same plane add their angles.

$`\displaystyle (R_mq)^\top(R_nk)=q^\top R_{n-m}\,k,\qquad\theta_i=10000^{-2i/d}`$

**Attention contracts.** Pure attention collapses to rank one; skip connections, $`X+PXW`$, keep the tokens apart.

$`\displaystyle \mathrm{diam}(PXW)\le(1-n\delta)\,\|W\|\,\mathrm{diam}(X),\qquad n\delta\ge e^{-2B}`$

**In-context gradient step.** von Oswald et al.; $`k`$ layers can take $`k`$ steps, approaching the minimum-norm least-squares fit.

$`\displaystyle \hat y_q=\frac\eta n\sum_iy_i\,x_i^\top x_q=w_1^\top x_q,\quad w_1=-\eta\nabla L(0)`$

**Linear attention recurrence.** Katharopoulos et al.: $`O(rd_v)`$ per token, linear in the sequence length.

$`\displaystyle S_t=S_{t-1}+\phi(k_t)v_t^\top,\quad z_t=z_{t-1}+\phi(k_t),\qquad y_t=\frac{S_t^\top\phi(q_t)}{z_t^\top\phi(q_t)}`$

[Back to the reference](#mathematical-reference) · [Open Unit 32](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-transformers-learn)

</details>

### [Unit 33. Graph neural networks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn)

What can a node infer from its neighbors, and what information disappears with depth?

<details>
<summary>6 numbered entries · 9 terms · 6 formulas</summary>

**[33.1 Message passing and aggregation](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn@aggregation)**

**Proposition 33.1 (sum can be injective, mean and max cannot).**

1. For a countable set $`\mathcal X`$ and an integer $`N\ge2`$ there is $`f:\mathcal X\to\mathbb R`$ such that $`S\mapsto\sum_{x\in S}f(x)`$ is injective on the multisets of elements of $`\mathcal X`$ with fewer than $`N`$ elements.
2. Whatever map $`\varphi`$ is applied to the elements first, the mean of $`\varphi`$ is the same on $`\{a,b\}`$ and $`\{a,a,b,b\}`$, and the maximum is the same on $`\{a,b\}`$ and $`\{a,a,b\}`$.

*Why it matters.* The mean cannot see uniform replication and the maximum cannot see repeated copies. An appropriate sum records multiplicities, which matters when two nodes have the same neighbor types in different counts.

**[33.2 Expressive power beyond Weisfeiler-Leman](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn@power)**

**Proposition 33.2 (regular graphs look alike).** If $`G`$ and $`H`$ are $`d`$-regular graphs with the same number of nodes, color refinement gives every node of both graphs the same color in every round, so no message passing network distinguishes them.

*Why it matters.* It gives concrete limits, such as counting triangles, and motivates higher-order networks and random features.

**[33.3 Spectral graph convolutions](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn@spectral)**

For the adjacency matrix $`A`$, add self-loops to get $`\tilde A=A+I`$ and let $`\tilde D`$ be its degree matrix. The propagation matrix is $`\hat A=\tilde D^{-1/2}\tilde A\tilde D^{-1/2}`$. Graph frequencies are eigenvalues of the normalized Laplacian.

**Proposition 33.3 (polynomial filters are local).** For a polynomial $`g`$ of degree $`K`$, $`g(\mathcal L)_{uv}=0`$ whenever the distance between $`u`$ and $`v`$ in the graph exceeds $`K`$. So $`x\mapsto g(\mathcal L)x`$ combines each node's $`K`$-hop neighborhood, with $`K+1`$ parameters, at the cost of $`K`$ multiplications by a sparse matrix.

*Why it matters.* It connects spectral filtering to message passing and makes graph convolutions cheap.

**Proposition 33.4 (the GCN layer is a low-pass filter).** $`\hat A=I-\tilde{\mathcal L}`$, where $`\tilde{\mathcal L}`$ is the normalized Laplacian of the graph with self-loops. The eigenvalues of $`\hat A`$ lie in $`(-1,1]`$, the eigenvalue 1 belongs to the vectors $`\tilde D^{1/2}\mathbf 1_C`$ for the connected components $`C`$, and $`\hat A`$ multiplies a signal at graph frequency $`\lambda`$ by $`1-\lambda`$.

*Why it matters.* It explains both why graph convolutions denoise features and why too many of them oversmooth.

**[33.4 Oversmoothing](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn@oversmoothing)**

**Proposition 33.5 (repeated propagation converges geometrically).** Let the graph be connected, and let $`\lambda<1`$ be the largest modulus of an eigenvalue of $`\hat A`$ other than 1. For every $`X`$,

$`\displaystyle \begin{gathered} \bigl\|\hat A^KX-\Pi X\bigr\|_F\le\lambda^K\,\bigl\|X-\Pi X\bigr\|_F, \\ \Pi=\frac{\tilde D^{1/2}\mathbf 1\mathbf 1^\top\tilde D^{1/2}}{\mathbf 1^\top\tilde D\mathbf 1}, \end{gathered}`$

so every feature converges to a multiple of $`\tilde D^{1/2}\mathbf 1`$, and after many rounds a node's features depend on the graph only through its degree. The **Dirichlet energy** $`E(X)=\mathrm{tr}(X^\top\tilde{\mathcal L}X)`$, which measures how much features vary across edges, satisfies $`E(\hat A^KX)\le\lambda^{2K}E(X)`$.

*Why it matters.* It is why deep graph convolutional networks lose the information that distinguishes nodes, and what teleportation fixes.

**[33.5 Oversquashing and bottlenecks](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn@oversquashing)**

A bottleneck forces messages from many distant nodes through few edges. Rewiring changes the available paths. Oversquashing concerns the effect of distant inputs, while oversmoothing concerns the loss of differences among node representations.

**Proposition 33.6 (sensitivity is bounded by paths).** Let $`h^{(\ell+1)}=\sigma\bigl(\hat Ah^{(\ell)}W_\ell\bigr)`$ with $`|\sigma'|\le1`$, $`\|W_\ell\|\le w`$ and $`h^{(0)}=X`$, the state of node $`v`$ being row $`v`$. For all nodes $`u`$ and $`v`$,

$`\displaystyle \Bigl\|\frac{\partial h^{(r)}_v}{\partial x_u}\Bigr\|\le w^r\ (\hat A^r)_{vu}.`$

*Why it matters.* It explains why graph networks fail on long-range tasks and motivates rewiring and graph transformers.

**Terms and notation**

- **Dirichlet energy.** The quantity $`E(X)=\mathrm{tr}(X^\top\tilde{\mathcal L}X)`$, a weighted sum over edges of the squared differences of degree-normalized features. It measures how much features vary across the graph, and repeated propagation shrinks it like $`\lambda^{2K}`$. $`E(X)=\mathrm{tr}\bigl(X^\top\tilde{\mathcal L}X\bigr)`$.
- **Graph convolutional network.** The layer $`H\mapsto\sigma(\hat AHW)`$ with $`\hat A=\tilde D^{-1/2}(A+I)\tilde D^{-1/2}`$ (Kipf and Welling, 2017). Spectrally, $`\hat A`$ multiplies frequency $`\lambda`$ by $`1-\lambda\in(-1,1]`$: a low-pass filter. $`H^{(\ell+1)}=\sigma\bigl(\hat AH^{(\ell)}W_\ell\bigr)`$.
- **Graph Laplacian.** The normalized graph Laplacian $`\mathcal L=I-D^{-1/2}AD^{-1/2}`$. Its eigenvalues, in $`[0,2]`$, are the graph frequencies, and $`x^\top\mathcal Lx`$ measures how much a signal varies across edges; its eigenvectors play the role of the Fourier basis.
- **Multiset.** A set in which elements may repeat, such as the states of a node's neighbors. A sum $`\sum_{x\in S}f(x)`$ with a suitable $`f`$ is injective on multisets of bounded size; a mean sees only proportions and a maximum only which elements occur.
- **Oversmoothing.** The convergence of node features to a subspace that depends only on the connected components and the degrees, as propagation layers are stacked. Repeated propagation contracts towards it at the rate $`\lambda^K`$, so deep graph convolutional networks lose the information that distinguishes nodes.
- **Oversquashing.** The compression of information from an exponentially growing neighborhood into a vector of fixed size. The sensitivity of node $`v`$ to node $`u`$ after $`r`$ rounds is at most $`w^r(\hat A^r)_{vu}`$, which is tiny across bottlenecks; rewiring the graph relieves it. $`\Bigl\|\frac{\partial h_v^{(r)}}{\partial x_u}\Bigr\|\le w^r(\hat A^r)_{vu}`$.
- **Personalized PageRank propagation.** Propagation with a teleport back to the input, $`X_{k+1}=(1-\alpha)\hat AX_k+\alpha X_0`$, which converges to $`\alpha\bigl(I-(1-\alpha)\hat A\bigr)^{-1}X_0`$ instead of the degree vector, so large neighborhoods can be used without oversmoothing (Gasteiger et al., 2019).
- **Random node features.** Random initial features attached to the nodes of a graph before message passing. They make all nodes distinguishable, so message passing networks with them are universal on graphs of a given size, with high probability, at the price of invariance only in distribution (Abboud et al., 2021).
- **Spectral filter.** A linear map on graph signals that multiplies each graph frequency $`\lambda`$ by $`g(\lambda)`$: $`x\mapsto Ug(\Lambda)U^\top x`$. Polynomial filters of degree $`K`$ combine only $`K`$-hop neighborhoods and need no eigendecomposition.

**Formulas and conditions**

**Injective sum.** Xu et al. (GIN): sum and a multilayer perceptron reach the Weisfeiler-Leman test; mean and max do not.

$`\displaystyle f(x_k)=N^{-k}\ \Rightarrow\ S\mapsto\sum_{x\in S}f(x)\text{ injective}`$

**Graph Fourier.** A polynomial $`g`$ of degree $`K`$ is $`K`$-hop local (Defferrard et al.: Chebyshev polynomials).

$`\displaystyle \mathcal L=I-D^{-1/2}AD^{-1/2}=U\Lambda U^\top,\qquad x\mapsto Ug(\Lambda)U^\top x`$

**GCN layer.** Eigenvalues of $`\hat A`$ in $`(-1,1]`$: a low-pass filter.

$`\displaystyle \begin{gathered} H^{(\ell+1)}=\sigma\bigl(\hat AH^{(\ell)}W_\ell\bigr), \\ \hat A=\tilde D^{-1/2}(A+I)\tilde D^{-1/2}=I-\tilde{\mathcal L} \end{gathered}`$

**Oversmoothing rate.** $`\lambda`$: the largest modulus of an eigenvalue of $`\hat A`$ other than 1, on a connected graph.

$`\displaystyle \bigl\|\hat A^KX-\Pi X\bigr\|_F\le\lambda^K\bigl\|X-\Pi X\bigr\|_F,\qquad E(\hat A^KX)\le\lambda^{2K}E(X)`$

**PPR propagation.** Gasteiger et al.: a large neighborhood without oversmoothing.

$`\displaystyle X_{k+1}=(1-\alpha)\hat AX_k+\alpha X_0\ \longrightarrow\ \alpha\bigl(I-(1-\alpha)\hat A\bigr)^{-1}X_0`$

**Oversquashing bound.** Topping et al.: negatively curved edges are the bottlenecks; rewiring adds edges there.

$`\displaystyle \Bigl\|\frac{\partial h_v^{(r)}}{\partial x_u}\Bigr\|\le w^r\,(\hat A^r)_{vu}`$

[Back to the reference](#mathematical-reference) · [Open Unit 33](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-graphs-learn)

</details>

### [Unit 34. Neural operators](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn)

How can a network learn a map from one function to another and work on different grids?

<details>
<summary>3 numbered entries · 7 terms · 5 formulas</summary>

**[34.1 Learning operators](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn@learning)**

An operator takes a function as its input and returns a function. The grid describes how the functions are sampled. A discretization-invariant model can use the same learned parameters on different grids.

**Learning maps between function spaces.** Models that map input functions to output functions and share parameters across discretizations.

*Why it matters.* They learn the solution map of a whole family of problems, replacing a solver call by a forward pass.

**Theorem 34.1 (Chen and Chen 1995).** Let $`\sigma`$ be continuous and not a polynomial, $`K_1`$ a compact subset of a Banach space, $`K_2\subset\mathbb R^d`$ compact, $`V\subset C(K_1)`$ compact, and $`\mathcal G:V\to C(K_2)`$ continuous. For every $`\varepsilon>0`$ there are integers $`n,p,m`$, points $`x_1,\dots,x_m\in K_1`$ and constants $`c^k_i,\xi^k_{ij},\theta^k_i,\zeta_k\in\mathbb R`$ and $`w_k\in\mathbb R^d`$ such that, for all $`u\in V`$ and $`y\in K_2`$,

$`\displaystyle \Bigl|\mathcal G(u)(y)-\sum_{k=1}^p\sum_{i=1}^nc^k_i\,\sigma\Bigl(\sum_{j=1}^m\xi^k_{ij}u(x_j)+\theta^k_i\Bigr)\ \sigma(w_k\cdot y+\zeta_k)\Bigr|<\varepsilon.`$

*Why it matters.* It is the operator analogue of the universal approximation theorem, and the blueprint of DeepONet.

**[34.2 DeepONet and the limits of a linear decoder](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn@deeponet)**

**Branch and trunk networks.** $`\mathcal G_\theta(u)(y)=\sum_kb_k(u(x_1),\dots,u(x_m))\,t_k(y)+b_0`$, with deep branch and trunk networks.

*Why it matters.* It learns operators such as integrals, fractional Laplacians and solution maps of differential equations from modest data.

**Proposition 34.2 (the reconstruction bound).** Let $`u`$ be random with $`\mathbb E\|\mathcal G(u)\|^2<\infty`$ in $`L^2`$, and let $`\lambda_1\ge\lambda_2\ge\dots`$ be the eigenvalues of the second-moment operator $`\Sigma=\mathbb E\bigl[\mathcal G(u)\otimes\mathcal G(u)\bigr]`$ of the outputs. Every model whose predictions lie in a fixed $`p`$-dimensional space, such as a DeepONet with $`p`$ trunk functions and no bias, satisfies

$`\displaystyle \mathbb E\bigl\|\mathcal G(u)-\mathcal G_\theta(u)\bigr\|^2\ \ge\ \sum_{k>p}\lambda_k,`$

with equality when the trunk spans the top $`p`$ eigenfunctions and the branch outputs the coefficients of $`\mathcal G(u)`$ on them.

*Why it matters.* It shows that smoothing operators compress well and transport does not, whatever the branch network.

**[34.3 The Fourier neural operator](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn@fno)**

**Fourier layers learn multipliers on low frequencies.** Layers that multiply the low Fourier modes by learned matrices and add a pointwise linear term, then apply a nonlinearity.

*Why it matters.* Its parameters are indexed by frequencies, so it transfers across resolutions and is fast to evaluate.

**Proposition 34.3 (the heat flow is one Fourier layer).** On the circle $`[0,1)`$, the solution of $`\partial_tv=\nu\,\partial_{xx}v`$ with $`v(\cdot,0)=u`$ has Fourier coefficients $`\hat v_k(T)=e^{-4\pi^2\nu k^2T}\hat u_k`$. So the linear Fourier layer with $`R(k)=e^{-4\pi^2\nu k^2T}`$ for $`|k|\le k_{\max}`$ represents the solution operator at every resolution, with error

$`\displaystyle \bigl\|v(\cdot,T)-\mathcal F^{-1}(R\cdot\hat u)\bigr\|_{L^2}\le e^{-4\pi^2\nu(k_{\max}+1)^2T}\,\|u\|_{L^2}.`$

*Why it matters.* Each frequency solves a scalar differential equation. Multiplying the Fourier coefficients by the heat factors advances all modes to time $`t`$ in one operation.

**[34.4 Error estimates and the curse of parametric complexity](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn@complexity)**

**The curse of parametric complexity.** For operators characterized only by their regularity, neural operators suffer an infinite-dimensional curse of dimensionality.

*Why it matters.* It explains why structure, not smoothness, is what makes operator learning feasible.

**[34.5 Physics in the loss, and choosing a method](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn@physics)**

**Physics-informed neural operators.** A Fourier neural operator trained with data and the PDE residual, possibly at different resolutions or from the equation alone.

*Why it matters.* It combines the data efficiency of PINNs with the speed and resolution transfer of neural operators.

**Terms and notation**

- **Curse of parametric complexity.** For operators characterized only by $`C^r`$ or Lipschitz regularity, neural operators such as PCA-Net, DeepONet and the FNO need a number of parameters that grows like the infinite-dimensional analogue of the curse of dimensionality; extra structure, as in HJ-Net, can avoid it (Lanthaler and Stuart, 2023).
- **DeepONet.** The deep operator network $`\mathcal G_\theta(u)(y)=\sum_{k=1}^pb_k\bigl(u(x_1),\dots,u(x_m)\bigr)t_k(y)+b_0`$, with a branch net reading the input at sensors and a trunk net reading the output location. Its predictions lie in the span of the $`p`$ trunk functions. $`\mathcal G_\theta(u)(y)=\sum_kb_k(u)\,t_k(y)+b_0`$.
- **Discretization invariance.** The property that a model defines a map between functions rather than between grids: its parameters are shared across discretizations, and its outputs on finer and finer grids converge to one function. It allows training at one resolution and evaluating at another.
- **Fourier neural operator.** A neural operator whose layers are $`v\mapsto\sigma\bigl(Wv+\mathcal F^{-1}(R\cdot\mathcal Fv)\bigr)`$, with learned multipliers $`R(k)`$ on the frequencies $`|k|\le k_{\max}`$. Its parameters are indexed by frequencies, so it can be evaluated on any grid that resolves them. $`v_{\ell+1}=\sigma\bigl(Wv_\ell+\mathcal F^{-1}(R_\ell\cdot\mathcal Fv_\ell)\bigr)`$.
- **Neural operator.** A model that maps functions to functions, such as the coefficients or initial data of a PDE to its solution, defined so that its discretizations on finer and finer grids converge to one map. Neural operators compose integral operators with learned kernels and pointwise nonlinearities. $`v\mapsto\sigma\Bigl(Wv+\int\kappa_\theta(\cdot,y)\,v(y)\,dy\Bigr)`$.
- **Physics-informed neural operator.** A neural operator trained on input-output data together with the residual of the PDE, possibly at different resolutions, so that it respects the equation where data are missing; it can be trained from the equation alone (Li et al., 2021).
- **Universal approximation theorem for operators.** Chen and Chen (1995): every continuous operator from a compact set of continuous functions to continuous functions is approximated uniformly by $`\sum_kb_k(u(x_1),\dots,u(x_m))\,t_k(y)`$, with branch and trunk functions that are one-hidden-layer networks.

**Formulas and conditions**

**Chen-Chen.** $`\sigma`$ continuous and not a polynomial; branch and trunk are one-hidden-layer networks.

$`\displaystyle \Bigl|\mathcal G(u)(y)-\sum_{k=1}^pb_k\bigl(u(x_1),\dots,u(x_m)\bigr)\,t_k(y)\Bigr|<\varepsilon`$

**DeepONet.** Lu, Jin, Pang, Zhang and Karniadakis; error = encoding + approximation + reconstruction.

$`\displaystyle \mathcal G_\theta(u)(y)=\sum_{k=1}^pb_k\bigl(u(x_1),\dots,u(x_m)\bigr)\ t_k(y)+b_0`$

**Reconstruction bound.** $`\lambda_k`$: eigenvalues of $`\mathbb E[\mathcal G(u)\otimes\mathcal G(u)]`$; equality for the principal components (Ky Fan).

$`\displaystyle \mathbb E\bigl\|\mathcal G(u)-\mathcal G_\theta(u)\bigr\|^2\ge\sum_{k>p}\lambda_k`$

**Fourier layer.** Parameters indexed by frequencies: train at one resolution, evaluate at another.

$`\displaystyle v_{\ell+1}=\sigma\bigl(Wv_\ell+\mathcal F^{-1}(R_\ell\cdot\mathcal Fv_\ell)\bigr)`$

**Heat multiplier.** One linear Fourier layer represents the heat flow exactly at every resolution.

$`\displaystyle \hat v_k(T)=e^{-4\pi^2\nu k^2T}\,\hat u_k,\qquad\text{error}\le e^{-4\pi^2\nu(k_{\max}+1)^2T}\|u\|`$

[Back to the reference](#mathematical-reference) · [Open Unit 34](https://michellejdong.github.io/AMATH-deep-learning-course-tutorial/#u-operators-learn)

</details>
