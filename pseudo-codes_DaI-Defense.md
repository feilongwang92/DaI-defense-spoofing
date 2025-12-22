
ALGORITHM **DaI-Enabled Defense against GPS Spoofing **

**INPUT:** parameters to train / test: $({w\_i},{\sigma\_i},\tau)$; vehicle trajectories; attack parameters $(t\_s,t\_{dur},attackValue,attackType)$; sensor rates; RSU deployment parameters; road type set (local/highway); other parameters for sensitivity analysis.\
**OUTPUT:** per-run detection results (F1, confusion matrix, detection delay, localization error) and logs.\
**INITIALIZATION:** load historical trajectories (HT) for each OD/vehicle; load vehicle “intended” trajectory; load trained kernel parameters $({w\_i},{\sigma\_i},\tau)$; initialize feature set storage for `supp_history`, `imu_history`, `rsu_history`, decisions, and performance metrics.

BEGIN

1. **Prepare HT library and trajectories (per experiment, per vehicle)**

- Load mapped historical trajectories for the vehicle’s OD pair (HT set).
- Generate the ground-truth waypoint trajectory (IMU-rate) and derive GPS-rate samples; place RSUs along the route with spacing `rsuSpaceInterv` and coverage `serviceRange`.

2. **Generate attacked GPS trajectory (per attack setting)**

- For each $(t\_s,t\_{dur},attackValue,attackType)$, create a spoofed GPS path by injecting a biased/stealthy displacement during $(t\_s, t\_s+t\_{dur})$.
- Keep RSU ground-truth trajectory unchanged (infrastructure remains trusted).

3. **Run simulation loop and compute multi-source anomaly features (online, per time step)**

- At each IMU tick: propagate the vehicle-side fusion filter and the RSU-side predictor using IMU measurements.
- At each GPS tick (every `imuFs/gpsFs` IMU ticks):\
  (a) **HT-based prediction (supp\_history):** map current GPS to grid and augmentation; use latest trajectory window and HT set to compute support score and residual $supp_k$ using TAIBOAT matching; append to `supp_history`.\
  (b) **IMU-based prediction (imu\_history):** compute GPS residual vs vehicle-side filter and obtain $NEES\_k$; append to `imu_history`.\
  (c) **RSU-based prediction (rsu\_history):** compute residual between GPS and RSU-side predictor; use residual magnitude (and/or its covariance/confidence) as RSU score; append to `res_history`.\
  (d) **Joint likelihood (Gaussian convolution fusion):** for each source $i\in{HT,IMU,RSU}$, transform recent scores via the CDF $Q\_i(\cdot)$, convolve with Gaussian kernel $G\_i(\sigma\_i,w)$, then fuse into the joint anomaly likelihood.\
  (e) **Attack decision:** declare “attack” if $L_k \ge \tau$, else “normal”.\
  (f) **Correction policy:** if attack is detected, ignore GPS updates and correct/maintain state using the RSU-side predictor; if not detected and RSU is unavailable, fuse GPS normally.

4. **Evaluate detection performance (per run)**

- Construct ground-truth attack labels from $(t\_s,t\_s+t\_{dur})$.
- Compute F1, confusion matrix (TP/FP/TN/FN), F1 during attack window, and detection delay (“whenDetected”); log mean/peak localization error.
- Save per-run metrics and aggregate results to CSV.

RETURN aggregated performance statistics and logs together with the parameters for optimation purpose\
END
