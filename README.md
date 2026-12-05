# Hypothesis Test Visualizer

An interactive page that lets students see any hypothesis test using the **rejection-region method**, the **p-value method**, or **both side by side**.

- Distributions: standard Normal (z), Student's t, chi-square (χ²), and F
- Left-tailed, right-tailed, or two-tailed tests at any α
- Shades the rejection region and/or the p-value area, marks the critical value(s) and the test statistic, and writes out each step
- A slider for the test statistic, so students can watch the decision flip from "fail to reject" to "reject"
- Optional helper that computes the test statistic from summary data: one-sample mean (it picks z or t depending on whether σ or s is given), one-sample proportion, difference in two means, and a regression coefficient
- Shareable links: the settings are stored in the URL, so you can post a specific example in Canvas
- Accessible: works with the keyboard, has a text description of every graph for screen readers, and doesn't rely on color alone (the rejection region is hatched, and the p-value area is labeled)

It is a single `index.html` file with no outside libraries. All distribution math (CDFs and quantiles) is computed in the page, so it also works offline.

## Hosting on GitHub Pages

1. Create a new public repository on GitHub, for example `hypothesis-test-visualizer`.
2. Upload `index.html` (and this README) to the repository's main branch.
3. Go to **Settings → Pages**. Under "Build and deployment," set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and click **Save**.
4. After a minute or so, the site is live at `https://<your-username>.github.io/hypothesis-test-visualizer/`.

## Linking to a specific example

Set up the example you want and click **Copy link to this example**. The link looks like this:

```
https://<your-username>.github.io/hypothesis-test-visualizer/#m=both&d=t&tail=two&a=0.05&s=2.45&df=20
```

| Key | Meaning | Values |
|---|---|---|
| `m` | method | `rr`, `pv`, `both` |
| `d` | distribution | `z`, `t`, `chi2`, `f` |
| `tail` | alternative hypothesis | `left`, `right`, `two` |
| `a` | α | e.g. `0.05` |
| `s` | test statistic | any number |
| `df` | degrees of freedom (t, χ²) | positive number |
| `df1`, `df2` | numerator / denominator df (F) | positive numbers |

## Notation

Critical values use upper-tail subscripts: z<sub>0.025</sub> = 1.960 means P(Z > 1.960) = 0.025. For two-tailed χ² and F tests, α/2 goes in each tail, and the p-value is twice the smaller tail area.
