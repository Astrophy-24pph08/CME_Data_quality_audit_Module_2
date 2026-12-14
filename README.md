# Perihelion_week_2

Catalog: M2M_CATALOG

Data Level: 0 (real-time)

Submitted: 2013-08-09T19:48:40Z by Dhanesh Krishnarao

CME: 3059 / 1

Start Time: 2011-04-24T21:36:00Z

Time @ Height 21.5 Rs: 2011-04-25T04:55:00Z

Speed (km/s): 455 

=================================================================

# CME Data Quality Audit 

## 1. Data

This audit uses CME data from two catalogues: NASA's DONKI catalogue and the SOHO/LASCO CDAW catalogue.

The selected period is 1 January to 31 December 2011.

DONKI: 231 CME events were collected using the NASA DONKI API.
CDAW: 1,991 CME events were identified for 2011 from the full CDAW catalogue.

The DONKI data contains information such as CME start time, speed, angular width, latitude, longitude and source location. 
The CDAW data contains CME measurements such as position angle, width, linear speed and acceleration.

## 2. Method

The data was collected using Python and processed using Pandas.

The following steps were performed:

  1. The event times were converted into UTC datetime format.
  2. Speed, angular width, latitude and longitude were converted into numerical values.
  3. The full angular width was calculated as twice the DONKI half-angle.
  4. Missing values were kept as NaN instead of replacing them with zero.
  5. CME records were linked to their analysis records using the event ID. When multiple analyses were available, the most accurate analysis was selected.
  6. The data was checked for missing values and duplicate records.

For the halo classification, the following width limits were used:

  1. Non-halo: width below 120°.
  2. Partial halo: width from 120° to below 360°.
  3. Full halo: width of 360° or more.
  4. Unknown: width was missing.

These limits were used as the classification rule for this audit.

## 3. Results

### 3.1 Missing values

The DONKI dataset contained 231 events. The following missing values were found:

  Speed - 1 missig value
  Half-angle - 1 missig value
  Latitude - 1 missig value 
  Longitude - 1 missig value

The CDAW dataset contained 1,991 events. One event had a missing acceleration value, which is approximately 0.05%.

### 3.2 Speed and angular-width distributions

Histograms were plotted to study the distribution of CME speeds and angular widths. Different bin sizes were also tested to see how they affected the appearance of the distributions.

### 3.3 Halo classification

The DONKI events were classified using their full angular widths.

  Non-halo - 216 events (93.51%)
  Partial halo - 14 events (6.06%)
  Full halo -  0 event (0%)
  Unknown - 1 event (0.43%)

### 3.4 DONKI and CDAW speed comparison

A scatter plot was created to compare DONKI CME speeds with CDAW linear speeds for matched events. A diagonal line was added to show where both catalogues would report exactly the same speed.

The points do not lie exactly on the diagonal. Some events have higher speeds in DONKI, while others have higher speeds in CDAW.

## 4. Findings

Three main observations were made:

1. Most DONKI events in 2011 were classified as non-halo CMEs. There were 14 partial-halo events and no full-halo events under the classification rule used in this audit.

2. The missing-value percentages for speed, half-angle, latitude and longitude were low. However, missing source-location information needs to be checked carefully.

3. DONKI and CDAW do not always report the same CME speed. This may be due to differences in the instruments, images, viewing angles and methods used to calculate the speeds.

## 5. Limitations

Some CME measurements may not be completely reliable because the catalogues use different instruments and measurement methods.

CME speed is one field that should be treated with caution. CDAW calculates linear speed using height-time measurements from SOHO/LASCO images. DONKI uses its own analysis tools and may use observations from different instruments. Therefore, the two speed values may differ for the same event.

The speed comparison also depends on correctly matching the same CME in both catalogues. Matching events using a time tolerance does not always guarantee that they are the same physical event.

Another limitation is that the halo classification depends on the angular-width limits selected for this audit. Different classification rules may produce different results.

## Conclusion

This audit examined 2011 CME data from DONKI and CDAW. Most DONKI events were classified as non-halo CMEs, and the missing percentages for the main numerical fields were low. The speed comparison showed differences between the two catalogues, which highlights the importance of understanding how CME measurements are obtained before comparing them.



