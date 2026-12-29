# MNIST Golf

Draw a digit and see how [Miles Cranmer’s 154-byte NumPy classifier](https://x.com/MilesCranmer/status/2137236204248764563) reads it. Explore 100 mistakes, inspect the 57 features, or rerun the full benchmark in your browser.

[Live demo](https://paznip.github.io/mnist-golf-web-tweet)

## MNIST test results

| Input | Correct | Accuracy |
| --- | ---: | ---: |
| Original | 9,511 / 10,000 | 95.11% |
| Enhanced | 9,568 / 10,000 | **95.68%** |

Centering, deskewing and selective sharpening fixed 152 mistakes and introduced 95 new ones. Both modes use the same weights.

## Credits

- Original Python code and seed © Miles Cranmer.
- Web demo by [PazNip](https://github.com/paznip). MIT covers original web contributions only.
- [MNIST](https://keras.io/api/datasets/mnist/) © Yann LeCun and Corinna Cortes · [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
