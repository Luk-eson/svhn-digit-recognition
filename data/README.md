# Dataset

The notebook expects the file `SVHN_single_grey1.h5` in this folder. It is not part of the repository.

The file holds a grayscale subset of the Street View House Numbers (SVHN) dataset: 32 × 32 pixel images in the arrays `X_train` / `y_train` (42,000 images) and `X_test` / `y_test` (18,000 images). It was provided as part of the course. The arrays `X_val` / `y_val` in the file are not used.

The original dataset is available at http://ufldl.stanford.edu/housenumbers. It comes in a different format (`.mat` files, colour images, other splits), so it does not work with this notebook without conversion.

SVHN is available for non-commercial use only. Reference:

> Yuval Netzer, Tao Wang, Adam Coates, Alessandro Bissacco, Bo Wu, Andrew Y. Ng: Reading Digits in Natural Images with Unsupervised Feature Learning. NIPS Workshop on Deep Learning and Unsupervised Feature Learning, 2011.
