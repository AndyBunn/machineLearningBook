# Machine Learning for Environmental Science

*An R-Based Introduction*

**Read it here: [ml.andybunn.org](https://ml.andybunn.org/)**

This is a book in progress. It started as notes for ESCI 506, a graduate machine learning studio at Western Washington University. It's free to read online and openly licensed.

## What it covers

- **Learning to Evaluate** - bootstrapping, permutation, and cross-validation
- **Models You Can Read** - k-nearest neighbors, decision trees, and regression trees
- **Models You Can't** - neural networks and ensemble methods
- **Reducing Dimensions** - principal components, eigenfaces, and leaves

Evaluation comes first because a model you can't evaluate is a model you can't trust. The emphasis is on doing the analysis in R and building intuition, not on mathematical derivation.

The example data lives in `data/`. Every build bundles it into a [`data.zip`](https://ml.andybunn.org/data.zip) you can download from the site.

## How it's built

The book is written in [Quarto](https://quarto.org). Every push to `main` triggers a GitHub Actions workflow that renders the book and deploys it to [ml.andybunn.org](https://ml.andybunn.org/).

To build it locally you'll need R, Quarto, and the packages listed in `DESCRIPTION`. From the project root:

```sh
quarto render
```

Found an error or have a suggestion? Open an issue, or use the "Edit this page" link on any chapter.

## License

The book is dual-licensed (see [LICENSE.md](LICENSE.md)):

- **Prose and figures** under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
- **Code** under the [MIT License](https://opensource.org/licenses/MIT).
