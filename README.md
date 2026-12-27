# Local manifests for the Pantech Krait devices on the mainline kernel

Devices:

- EF56 (VEGA LTE-A, IM-A880S), MSM8974
- EF59 (VEGA Secret Note, IM-A890S/K/L), MSM8974
- EF60 (VEGA Secret Up, IM-A900S/K/L), MSM8974
- EF63 (VEGA IRON 2, IM-A910S/K/L), MSM8974
- EF65 (VEGA Pop-up Note, IM-A920S), MSM8974, not tested on a phone yet

Branches:

- `lineage-19.1`: LineageOS 19.1 (Android 12)

```
repo init -u https://github.com/LineageOS/android.git -b lineage-19.1 --git-lfs
git clone -b lineage-19.1 https://github.com/Pantech-device-mainline-project/local_manifests_krait .repo/local_manifests
repo sync
```
