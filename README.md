# tamrin2-MLE
theta0 <- rep(0,8)

fit <- optim(
  par = theta0,
  fn = nloglik_loglinear,
  Sa = crab$Sa,
  C2 = crab$C2,
  C3 = crab$C3,
  C4 = crab$C4,
  S2 = crab$S2,
  S3 = crab$S3,
  W  = crab$W,
  Wt = crab$Wt,
  method="BFGS",
  hessian=TRUE
)

fit$par
