# Research in Causal Inference Applications

The following repository has the main goal of doing personal exploration of classical and most common used techniques and approaches used in Causal Inference designs and applications.

The main goal is to combine an overall understanding of open public datasets, data processing, exploration and analysis and the application of different approaches and techniques used in causal inference. 

In causal inference there are the main 2 components of an experiment vs observational approach which must be very clear and carefully understood with the notebooks.

---

To be aware of: The datasets used in the notebook are open public datasets, no real industry information was applied. Here the dataset applied with each citation reference:

| File | Dataset Name | Primary Source | Citation |
| :--- | :--- | :--- | :--- |
| `california_prop99.csv` | **California Proposition 99** | [synthdid (GitHub)](https://github.com) | Abadie, A., Diamond, A., & Hainmueller, J. (2010). Synthetic Control Methods for Comparative Case Studies: Estimating the Effect of California’s Tobacco Control Program. *Journal of the American Statistical Association*, 105(490), 493–505. https://doi.org |
| `card_krueger_did.csv` | **Card & Krueger (1994) Minimum Wage** | [Replication Repo (GitHub)](https://github.com) | Card, D., & Krueger, A. B. (1994). Minimum Wages and Employment: A Case Study of the Fast-Food Industry in New Jersey and Pennsylvania. *American Economic Review*, 84(4), 772–793. |
| `lalonde_cps_controls.csv` | **LaLonde CPS Observational Controls** | [NBER Dehejia-Wahba Data](https://users.nber.org/~rdehejia/data/.nswdata2.html) | LaLonde, R. J. (1986). Evaluating the Econometric Evaluations of Training Programs with Experimental Data. *American Economic Review*, 76(4), 604–620. <br>*(Processed subset: Dehejia, R. H., & Wahba, S. (1999). Causal Effects in Nonexperimental Studies. JASA, 94(448), 1053–1062.)* |
| `lalonde_nsw_rct.csv` | **LaLonde National Supported Work (NSW)** | [NBER Dehejia-Wahba Data](https://users.nber.org/~rdehejia/data/.nswdata2.html) | LaLonde, R. J. (1986). Evaluating the Econometric Evaluations of Training Programs with Experimental Data. *American Economic Review*, 76(4), 604–620. |
| `mpdta_staggered_did.csv` | **County Teen Employment (`mpdta`)** | [`did` R Package Docs](https://bcallaway11.github.io/did/reference/mpdta.html) | Callaway, B., & Sant'Anna, P. H. C. (2021). Difference-in-Differences with Multiple Time Periods. *Journal of Econometrics*, 225(2), 200–230. https://doi.org |

---

Some example output from the notebooks to understand each analysis dataset, study and modelling approach applied. In some cases like explained to explore and learn the approaches, some simulations were introduced as datasets to be used.

### Effect of a difference causal:
<img width="945" height="371" alt="image" src="https://github.com/user-attachments/assets/d0b7a25f-58b1-4a44-a6c4-d09f7450f185" />

### Difference in difference methods:
<img width="1548" height="419" alt="image" src="https://github.com/user-attachments/assets/ba768056-c074-4d19-8a1a-ab2b713d7b37" />
