# Time-varying MAR parameters

## Time-varying MAR models

In this case study, we will use MARSS to fit a time-varying MAR model, that is a MAR model in which the parameters are time-varying.  In the economics literature, such models are known as time-varying VAR models (TVAR).  In this example, we use a time-varying MAR to model a stage-structured population with stage-specific survivals and fecundity that vary with time according to an auto-regressive process. We assume for this case study that the data do not have observation error; that is, that the observations are the true population size. The models in this chapter are a form of dynamic linear model (DLM).

### Univariate model
Before doing the multivariate case (time-varying MAR), we show a univariate case or the time-varying AR model using a simple population model with exponential growth. This model is typically written as follows:
[$C = \alpha + \beta Y^{\gamma} + \epsilon$]

\begin{equation}
n_t = n_{t-1}(\lambda \times exp(w_t))
\label{tmar:se}\end{equation}
