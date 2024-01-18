# Create the Android App

First step is to create an Android application using the "New Project" wizard from Android Studio.

## Template

Since we are not creating a complex UI let's choose a "Bottom Navigation Views Activity" so we can start up with some sort of navigation between the list of cats and the favorites screen.

## Minimum SDK

As of January of 2024, this is the current [Android version marketshare distribution](https://gs.statcounter.com/android-version-market-share/mobile-tablet/worldwide/#monthly-202312-202401) (Percentage values).

|Date|13.0                         |12.0  |11.0                                         |10.0|9.0 Pie|14.0|8.0 Oreo|8.1 Oreo|7.0 Nougat|6.0 Marshmallow|5.1 Lollipop|7.1 Nougat|4.4 KitKat|5.0 Lollipop|23.1|4.3 Jelly Bean|4.2 Jelly Bean|4.1 Jelly Bean|4.0 Ice Cream Sandwich|2.2 Froyo|11.4|Other|
|----|-----------------------------|------|---------------------------------------------|----|-------|----|--------|--------|----------|---------------|------------|----------|----------|------------|----|--------------|--------------|--------------|----------------------|---------|----|-----|
|2023-12|35.44                        |17.67 |17.09                                        |8.96|6.2    |4.68|2.89    |2.21    |1.41      |1.4            |0.87        |0.45      |0.29      |0.19        |0.07|0.04          |0.03          |0.02          |0.02                  |0.01     |0.01|0.07 |
|2024-01|33.19                        |17.41 |16.57                                        |8.86|6      |8.28|2.84    |2.11    |1.44      |1.32           |0.83        |0.44      |0.26      |0.19        |0.08|0.04          |0.03          |0.02          |0.01                  |0.01     |0.01|0.06 |

Since our application is very simple let's maximize the compatibility by using the API 23 ("Marshmallow"; Android 6.0) as our minimum SDK. We could go even lower at this point, but it seems a good balance for the purposes of this project.

