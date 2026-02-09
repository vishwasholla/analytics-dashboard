# Comprehensive CSV Data Analysis and Test Cases Report

## Executive Summary

This report provides a comprehensive analysis of the Electric Vehicle Population Data CSV file containing **1,50,482 records** from Washington state. The analysis includes detailed statistics, independent filter test cases, and group filter combinations with human-readable descriptions.

---

## Comprehensive Data Analysis Results

### Basic Statistics
- **Total Vehicles**: 1,50,482
- **Total BEV (Battery Electric Vehicles)**: 1,16,807 (77.62%)
- **Total PHEV (Plug-in Hybrid Electric Vehicles)**: 33,675 (22.38%)
- **Average Electric Range**: 126.44 miles

### Geographic Coverage
- **States**: 41 (WA, CA, IL, NE, MO, AZ, VA, KY, NC, MD, DC, WY, GA, OR, FL, MS, TX, AL, HI, CO, CT, LA, MT, NV, NY, NJ, OH, DE, PA, IN, NH, BC, AR, ID, UT, SC, KS, AK, AP, MA, MN)
- **Counties**: 184 unique counties
- **Cities**: 684 unique cities

### Vehicle Diversity
- **Unique Makes**: 37 different manufacturers
- **Unique Models**: 127 different vehicle models

### Top 10 Vehicle Makes by Count
1. **TESLA**: 68,983 vehicles (45.84%)
2. **NISSAN**: 13,497 vehicles (8.97%)
3. **CHEVROLET**: 12,026 vehicles (7.99%)
4. **FORD**: 7,614 vehicles (5.06%)
5. **BMW**: 6,439 vehicles (4.28%)
6. **KIA**: 6,198 vehicles (4.12%)
7. **TOYOTA**: 5,223 vehicles (3.47%)
8. **VOLKSWAGEN**: 4,074 vehicles (2.71%)
9. **VOLVO**: 3,536 vehicles (2.35%)
10. **JEEP**: 3,292 vehicles (2.19%)

### Vehicle Distribution by Year (Top 10)
1. **2024**: 642 vehicles (0.43%)
2. **2023**: 37,079 vehicles (24.64%)
3. **2022**: 27,799 vehicles (18.47%)
4. **2021**: 18,684 vehicles (12.42%)
5. **2020**: 11,294 vehicles (7.51%)
6. **2019**: 10,717 vehicles (7.12%)
7. **2018**: 14,441 vehicles (9.60%)
8. **2017**: 8,574 vehicles (5.70%)
9. **2016**: 5,650 vehicles (3.75%)
10. **2015**: 4,934 vehicles (3.28%)

### Top 10 Counties by Vehicle Count
1. **King County**: 79,075 vehicles (52.55%)
2. **Snohomish County**: 17,307 vehicles (11.50%)
3. **Pierce County**: 11,542 vehicles (7.67%)
4. **Clark County**: 8,855 vehicles (5.88%)
5. **Thurston County**: 5,403 vehicles (3.59%)
6. **Kitsap County**: 4,923 vehicles (3.27%)
7. **Spokane County**: 3,690 vehicles (2.45%)
8. **Whatcom County**: 3,668 vehicles (2.44%)
9. **Benton County**: 1,801 vehicles (1.20%)
10. **Skagit County**: 1,658 vehicles (1.10%)

### Top 10 Cities by Vehicle Count
1. **Seattle**: 25,675 vehicles (17.06%)
2. **Bellevue**: 7,691 vehicles (5.11%)
3. **Redmond**: 5,502 vehicles (3.66%)
4. **Vancouver**: 5,310 vehicles (3.53%)
5. **Bothell**: 4,861 vehicles (3.23%)
6. **Kirkland**: 4,622 vehicles (3.07%)
7. **Sammamish**: 4,436 vehicles (2.95%)
8. **Renton**: 4,043 vehicles (2.69%)
9. **Olympia**: 3,634 vehicles (2.41%)
10. **Tacoma**: 3,121 vehicles (2.07%)

---

## Independent Filter Test Cases


### Test Case 1: Model Year
- **Description**: Vehicles with model year greater than 2020 and less than 2023
- **Filter Criteria**: `Model Year >= 2020 AND Model Year <= 2023`
- **Total Vehicles**: 94,856
- **BEV Count**: 79,486 (83.8%)
- **PHEV Count**: 15,370 (16.2%)
- **Average Range**: 126.12 miles
- **States**: 37 (WA, CA, IL, MO, AZ, VA, NC, MD, DC, NE, WY, MS, TX, FL, CO, LA, OR, MT, HI, NJ, NV, OH, DE, GA, PA, CT, IN, NH, AR, KY, AL, ID, NY, SC, AK, MA, KS)
- **Counties**: 138
- **Cities**: 573
- **Makes**: 29
- **Models**: 91
- **Status**: PASS
- **Top Makes**: TESLA (50192), KIA (4584), CHEVROLET (4162), FORD (4054), BMW (3296)
- **Sample Results**:
  1. 2020 HYUNDAI KONA (BEV) - 258 miles - Seattle, King County
  2. 2022 JEEP GRAND CHEROKEE (PHEV) - 25 miles - Bothell, King County
  3. 2023 JEEP GRAND CHEROKEE (PHEV) - 25 miles - Yakima, Yakima County
  4. 2020 TESLA MODEL 3 (BEV) - 266 miles - Marysville, Snohomish County
  5. 2020 TESLA MODEL Y (BEV) - 291 miles - Woodinville, King County


### Test Case 2: Model Year
- **Description**: Vehicles from 2015 to 2018 (inclusive)
- **Filter Criteria**: `Model Year >= 2015 AND Model Year <= 2018`
- **Total Vehicles**: 33,599
- **BEV Count**: 22,004 (65.49%)
- **PHEV Count**: 11,595 (34.51%)
- **Average Range**: 127.14 miles
- **States**: 26 (WA, NE, CA, IL, KY, GA, OR, MD, TX, HI, NC, DC, CT, MO, NY, VA, AZ, CO, SC, KS, FL, IN, NV, MA, UT, NJ)
- **Counties**: 104
- **Cities**: 457
- **Makes**: 20
- **Models**: 48
- **Status**: PASS
- **Top Makes**: TESLA (12444), NISSAN (5137), CHEVROLET (4715), BMW (2172), FORD (2146)
- **Sample Results**:
  1. 2018 TESLA MODEL 3 (BEV) - 215 miles - Kirkland, King County
  2. 2018 BMW I3 (PHEV) - 97 miles - Olympia, Thurston County
  3. 2017 CHRYSLER PACIFICA (PHEV) - 33 miles - Kent, King County
  4. 2018 TESLA MODEL 3 (BEV) - 215 miles - Coupeville, Island County
  5. 2018 TESLA MODEL 3 (BEV) - 215 miles - Kirkland, King County


### Test Case 3: Electric Range
- **Description**: Vehicles with electric range greater than 200 miles and less than 300 miles
- **Filter Criteria**: `Electric Range > 200 AND Electric Range < 300`
- **Total Vehicles**: 28,010
- **BEV Count**: 28,010 (100%)
- **PHEV Count**: 0 (0%)
- **Average Range**: 234.13 miles
- **States**: 24 (WA, MO, IL, NE, CA, FL, AL, HI, VA, NC, GA, TX, NV, OR, DC, MD, NJ, BC, CO, NY, IN, UT, MN, AZ)
- **Counties**: 85
- **Cities**: 416
- **Makes**: 9
- **Models**: 14
- **Status**: PASS
- **Top Makes**: TESLA (21913), CHEVROLET (3709), KIA (848), AUDI (650), NISSAN (243)
- **Sample Results**:
  1. 2020 HYUNDAI KONA (BEV) - 258 miles - Seattle, King County
  2. 2018 TESLA MODEL 3 (BEV) - 215 miles - Kirkland, King County
  3. 2020 TESLA MODEL 3 (BEV) - 266 miles - Marysville, Snohomish County
  4. 2020 TESLA MODEL Y (BEV) - 291 miles - Woodinville, King County
  5. 2018 TESLA MODEL 3 (BEV) - 215 miles - Coupeville, Island County


### Test Case 4: Electric Range
- **Description**: Vehicles with electric range between 100 and 150 miles (inclusive)
- **Filter Criteria**: `Electric Range >= 100 AND Electric Range <= 150`
- **Total Vehicles**: 3,899
- **BEV Count**: 3,729 (95.64%)
- **PHEV Count**: 170 (4.36%)
- **Average Range**: 130.41 miles
- **States**: 4 (WA, CA, AR, TX)
- **Counties**: 39
- **Cities**: 222
- **Makes**: 10
- **Models**: 10
- **Status**: PASS
- **Top Makes**: NISSAN (2681), VOLKSWAGEN (624), BMW (270), MINI (124), KIA (74)
- **Sample Results**:
  1. 2014 TOYOTA RAV4 (BEV) - 103 miles - Seattle, King County
  2. 2019 VOLKSWAGEN E-GOLF (BEV) - 125 miles - Kirkland, King County
  3. 2019 NISSAN LEAF (BEV) - 150 miles - Renton, King County
  4. 2020 NISSAN LEAF (BEV) - 149 miles - Redmond, King County
  5. 2013 TOYOTA RAV4 (BEV) - 103 miles - Seattle, King County


### Test Case 5: Electric Range
- **Description**: Vehicles with electric range less than 50 miles
- **Filter Criteria**: `Electric Range > 0 AND Electric Range < 50`
- **Total Vehicles**: 29,844
- **BEV Count**: 10 (0.03%)
- **PHEV Count**: 29,834 (99.97%)
- **Average Range**: 26.27 miles
- **States**: 25 (WA, CA, NE, AZ, VA, KY, OR, MD, TX, NC, FL, CT, MO, MT, HI, NV, NJ, IL, CO, IN, NY, UT, KS, SC, GA)
- **Counties**: 108
- **Cities**: 483
- **Makes**: 24
- **Models**: 62
- **Status**: PASS
- **Top Makes**: TOYOTA (5034), FORD (3706), BMW (3318), JEEP (3292), CHRYSLER (2642)
- **Sample Results**:
  1. 2022 JEEP GRAND CHEROKEE (PHEV) - 25 miles - Bothell, King County
  2. 2023 JEEP GRAND CHEROKEE (PHEV) - 25 miles - Yakima, Yakima County
  3. 2017 CHRYSLER PACIFICA (PHEV) - 33 miles - Kent, King County
  4. 2016 FORD FUSION (PHEV) - 19 miles - Port Orchard, Kitsap County
  5. 2017 TOYOTA PRIUS PRIME (PHEV) - 25 miles - Port Orchard, Kitsap County


### Test Case 6: Make
- **Description**: Tesla vehicles only
- **Filter Criteria**: `Make = TESLA`
- **Total Vehicles**: 68,983
- **BEV Count**: 68,983 (100%)
- **PHEV Count**: 0 (0%)
- **Average Range**: 240.52 miles
- **States**: 35 (WA, CA, MO, IL, NC, MD, DC, WY, VA, FL, MS, AL, HI, TX, CO, LA, GA, NY, NV, DE, OR, PA, CT, AZ, NH, NJ, BC, AR, ID, SC, AK, IN, MA, KS, MN)
- **Counties**: 124
- **Cities**: 515
- **Makes**: 1
- **Models**: 5
- **Status**: PASS
- **Top Makes**: TESLA (68983)
- **Sample Results**:
  1. 2018 TESLA MODEL 3 (BEV) - 215 miles - Kirkland, King County
  2. 2020 TESLA MODEL 3 (BEV) - 266 miles - Marysville, Snohomish County
  3. 2020 TESLA MODEL Y (BEV) - 291 miles - Woodinville, King County
  4. 2018 TESLA MODEL 3 (BEV) - 215 miles - Coupeville, Island County
  5. 2023 TESLA MODEL Y (BEV) - 0 miles - Bellevue, King County


### Test Case 7: Make
- **Description**: Nissan vehicles only
- **Filter Criteria**: `Make = NISSAN`
- **Total Vehicles**: 13,497
- **BEV Count**: 13,497 (100%)
- **PHEV Count**: 0 (0%)
- **Average Range**: 103.93 miles
- **States**: 13 (WA, MD, GA, CA, DC, VA, AZ, IL, AP, OH, CO, AR, TX)
- **Counties**: 52
- **Cities**: 307
- **Makes**: 1
- **Models**: 2
- **Status**: PASS
- **Top Makes**: NISSAN (13497)
- **Sample Results**:
  1. 2015 NISSAN LEAF (BEV) - 84 miles - Seattle, King County
  2. 2014 NISSAN LEAF (BEV) - 84 miles - Poulsbo, Kitsap County
  3. 2015 NISSAN LEAF (BEV) - 84 miles - Olympia, Thurston County
  4. 2015 NISSAN LEAF (BEV) - 84 miles - Seattle, King County
  5. 2011 NISSAN LEAF (BEV) - 73 miles - Seattle, King County


### Test Case 8: Make
- **Description**: BMW vehicles only
- **Filter Criteria**: `Make = BMW`
- **Total Vehicles**: 6,439
- **BEV Count**: 1,796 (27.89%)
- **PHEV Count**: 4,643 (72.11%)
- **Average Range**: 47.26 miles
- **States**: 11 (WA, CA, OR, NC, TX, VA, WY, MD, KS, AZ, CO)
- **Counties**: 48
- **Cities**: 243
- **Makes**: 1
- **Models**: 11
- **Status**: PASS
- **Top Makes**: BMW (6439)
- **Sample Results**:
  1. 2018 BMW I3 (PHEV) - 97 miles - Olympia, Thurston County
  2. 2018 BMW X5 (PHEV) - 13 miles - Kent, King County
  3. 2023 BMW 330E (PHEV) - 20 miles - Port Orchard, Kitsap County
  4. 2014 BMW I3 (PHEV) - 72 miles - Bainbridge Island, Kitsap County
  5. 2022 BMW X5 (PHEV) - 30 miles - Bremerton, Kitsap County


### Test Case 9: EV Type
- **Description**: Battery Electric Vehicles (BEV) only
- **Filter Criteria**: `Electric Vehicle Type = BEV`
- **Total Vehicles**: 1,16,807
- **BEV Count**: 1,16,807 (100%)
- **PHEV Count**: 0 (0%)
- **Average Range**: 194.91 miles
- **States**: 40 (WA, IL, CA, MO, NC, MD, DC, NE, WY, GA, VA, FL, MS, AL, HI, TX, CO, LA, AZ, NY, NV, OH, DE, OR, PA, CT, NH, NJ, BC, AR, KY, ID, SC, AK, AP, IN, MA, KS, UT, MN)
- **Counties**: 149
- **Cities**: 591
- **Makes**: 27
- **Models**: 67
- **Status**: PASS
- **Top Makes**: TESLA (68983), NISSAN (13497), CHEVROLET (7136), KIA (4148), VOLKSWAGEN (4074)
- **Sample Results**:
  1. 2020 HYUNDAI KONA (BEV) - 258 miles - Seattle, King County
  2. 2018 TESLA MODEL 3 (BEV) - 215 miles - Kirkland, King County
  3. 2020 TESLA MODEL 3 (BEV) - 266 miles - Marysville, Snohomish County
  4. 2020 TESLA MODEL Y (BEV) - 291 miles - Woodinville, King County
  5. 2018 TESLA MODEL 3 (BEV) - 215 miles - Coupeville, Island County


### Test Case 10: EV Type
- **Description**: Plug-in Hybrid Electric Vehicles (PHEV) only
- **Filter Criteria**: `Electric Vehicle Type = PHEV`
- **Total Vehicles**: 33,675
- **BEV Count**: 0 (0%)
- **PHEV Count**: 33,675 (100%)
- **Average Range**: 30.66 miles
- **States**: 26 (WA, CA, NE, AZ, VA, KY, OR, MD, TX, NC, FL, CT, MO, MT, HI, NV, NJ, IL, CO, IN, NY, UT, SC, KS, MA, GA)
- **Counties**: 110
- **Cities**: 492
- **Makes**: 25
- **Models**: 63
- **Status**: PASS
- **Top Makes**: TOYOTA (5034), CHEVROLET (4890), BMW (4643), FORD (3706), JEEP (3292)
- **Sample Results**:
  1. 2022 JEEP GRAND CHEROKEE (PHEV) - 25 miles - Bothell, King County
  2. 2023 JEEP GRAND CHEROKEE (PHEV) - 25 miles - Yakima, Yakima County
  3. 2018 BMW I3 (PHEV) - 97 miles - Olympia, Thurston County
  4. 2017 CHRYSLER PACIFICA (PHEV) - 33 miles - Kent, King County
  5. 2016 FORD FUSION (PHEV) - 19 miles - Port Orchard, Kitsap County


### Test Case 11: County
- **Description**: Vehicles registered in King County
- **Filter Criteria**: `County = King`
- **Total Vehicles**: 79,075
- **BEV Count**: 63,625 (80.46%)
- **PHEV Count**: 15,450 (19.54%)
- **Average Range**: 133.95 miles
- **States**: 1 (WA)
- **Counties**: 1
- **Cities**: 46
- **Makes**: 35
- **Models**: 123
- **Status**: PASS
- **Top Makes**: TESLA (39519), NISSAN (6590), CHEVROLET (4888), BMW (3805), FORD (2897)
- **Sample Results**:
  1. 2020 HYUNDAI KONA (BEV) - 258 miles - Seattle, King County
  2. 2022 JEEP GRAND CHEROKEE (PHEV) - 25 miles - Bothell, King County
  3. 2018 TESLA MODEL 3 (BEV) - 215 miles - Kirkland, King County
  4. 2017 CHRYSLER PACIFICA (PHEV) - 33 miles - Kent, King County
  5. 2020 TESLA MODEL Y (BEV) - 291 miles - Woodinville, King County


### Test Case 12: County
- **Description**: Vehicles registered in Snohomish County
- **Filter Criteria**: `County = Snohomish`
- **Total Vehicles**: 17,307
- **BEV Count**: 14,115 (81.56%)
- **PHEV Count**: 3,192 (18.44%)
- **Average Range**: 131.69 miles
- **States**: 1 (WA)
- **Counties**: 1
- **Cities**: 24
- **Makes**: 34
- **Models**: 117
- **Status**: PASS
- **Top Makes**: TESLA (9137), NISSAN (1552), CHEVROLET (1120), FORD (927), KIA (647)
- **Sample Results**:
  1. 2020 TESLA MODEL 3 (BEV) - 266 miles - Marysville, Snohomish County
  2. 2019 TESLA MODEL 3 (BEV) - 220 miles - Mukilteo, Snohomish County
  3. 2018 TESLA MODEL S (BEV) - 249 miles - Marysville, Snohomish County
  4. 2017 TOYOTA PRIUS PRIME (PHEV) - 25 miles - Lake Stevens, Snohomish County
  5. 2019 TESLA MODEL 3 (BEV) - 220 miles - Bothell, Snohomish County


### Test Case 13: County
- **Description**: Vehicles registered in Clark County
- **Filter Criteria**: `County = Clark`
- **Total Vehicles**: 8,855
- **BEV Count**: 6,439 (72.72%)
- **PHEV Count**: 2,416 (27.28%)
- **Average Range**: 114.33 miles
- **States**: 2 (WA, NV)
- **Counties**: 1
- **Cities**: 13
- **Makes**: 33
- **Models**: 110
- **Status**: PASS
- **Top Makes**: TESLA (3609), NISSAN (803), CHEVROLET (782), TOYOTA (598), FORD (531)
- **Sample Results**:
  1. 2017 FIAT 500 (BEV) - 84 miles - Vancouver, Clark County
  2. 2023 RIVIAN R1T (BEV) - 0 miles - Vancouver, Clark County
  3. 2023 TESLA MODEL Y (BEV) - 0 miles - La Center, Clark County
  4. 2019 NISSAN LEAF (BEV) - 150 miles - Vancouver, Clark County
  5. 2023 TESLA MODEL Y (BEV) - 0 miles - Brush Prairie, Clark County


### Test Case 14: CAFV Eligibility
- **Description**: Vehicles eligible for Clean Alternative Fuel Vehicle incentives
- **Filter Criteria**: `CAFV Eligibility = Clean Alternative Fuel Vehicle Eligible`
- **Total Vehicles**: 62,951
- **BEV Count**: 47,100 (74.82%)
- **PHEV Count**: 15,851 (25.18%)
- **Average Range**: 156.65 miles
- **States**: 32 (WA, NE, MO, IL, VA, KY, MD, WY, GA, CA, FL, AL, HI, TX, DC, CT, OR, NC, AZ, NV, NY, CO, NH, NJ, BC, AR, SC, AP, IN, MA, UT, MN)
- **Counties**: 126
- **Cities**: 522
- **Makes**: 29
- **Models**: 57
- **Status**: PASS
- **Top Makes**: TESLA (25898), NISSAN (11003), CHEVROLET (8849), BMW (3423), KIA (2705)
- **Sample Results**:
  1. 2020 HYUNDAI KONA (BEV) - 258 miles - Seattle, King County
  2. 2018 TESLA MODEL 3 (BEV) - 215 miles - Kirkland, King County
  3. 2018 BMW I3 (PHEV) - 97 miles - Olympia, Thurston County
  4. 2020 TESLA MODEL 3 (BEV) - 266 miles - Marysville, Snohomish County
  5. 2017 CHRYSLER PACIFICA (PHEV) - 33 miles - Kent, King County


### Test Case 15: CAFV Eligibility
- **Description**: Vehicles not eligible due to low battery range
- **Filter Criteria**: `CAFV Eligibility = Not eligible due to low battery range`
- **Total Vehicles**: 17,833
- **BEV Count**: 9 (0.05%)
- **PHEV Count**: 17,824 (99.95%)
- **Average Range**: 19.82 miles
- **States**: 23 (WA, CA, AZ, OR, TX, MD, NC, MO, MT, HI, NJ, IN, VA, CT, NY, IL, UT, KS, FL, SC, NV, GA, CO)
- **Counties**: 85
- **Cities**: 413
- **Makes**: 18
- **Models**: 46
- **Status**: PASS
- **Top Makes**: TOYOTA (3469), FORD (3375), JEEP (3292), BMW (1777), VOLVO (1534)
- **Sample Results**:
  1. 2022 JEEP GRAND CHEROKEE (PHEV) - 25 miles - Bothell, King County
  2. 2023 JEEP GRAND CHEROKEE (PHEV) - 25 miles - Yakima, Yakima County
  3. 2016 FORD FUSION (PHEV) - 19 miles - Port Orchard, Kitsap County
  4. 2017 TOYOTA PRIUS PRIME (PHEV) - 25 miles - Port Orchard, Kitsap County
  5. 2013 FORD FUSION (PHEV) - 19 miles - Rochester, Thurston County


---

## Group Filter Test Cases (3 Combined Filters)


### Group Test Case 1: Recent Tesla BEV vehicles with high range
- **Combined Filter Criteria**: `Model Year >= 2020 AND Make = TESLA AND Electric Range > 250`
- **Filter Categories**: Model Year + Make + Electric Range
- **Total Vehicles**: 7,107
- **BEV Count**: 7,107 (100%)
- **PHEV Count**: 0 (0%)
- **Average Range**: 296.93 miles
- **States**: 16 (WA, MO, WY, TX, NV, DC, CT, GA, NH, VA, FL, AR, MD, CA, CO, IL)
- **Counties**: 55
- **Cities**: 268
- **Makes**: 1
- **Models**: 4
- **Status**: PASS
- **Analysis**: This filter identifies recent tesla bev vehicles with high range.
- **Top Makes**: TESLA (7107)
- **Sample Results**:
  1. 2020 TESLA MODEL 3 (BEV) - 266 miles - Marysville, Snohomish County
  2. 2020 TESLA MODEL Y (BEV) - 291 miles - Woodinville, King County
  3. 2020 TESLA MODEL 3 (BEV) - 322 miles - Silverdale, Kitsap County
  4. 2020 TESLA MODEL S (BEV) - 330 miles - Kingston, Kitsap County
  5. 2020 TESLA MODEL Y (BEV) - 291 miles - Tumwater, Thurston County


### Group Test Case 2: Older PHEV vehicles from King County
- **Combined Filter Criteria**: `Model Year < 2018 AND Electric Vehicle Type = PHEV AND County = King`
- **Filter Categories**: Model Year + EV Type + County
- **Total Vehicles**: 4,603
- **BEV Count**: 0 (0%)
- **PHEV Count**: 4,603 (100%)
- **Average Range**: 32.14 miles
- **States**: 1 (WA)
- **Counties**: 1
- **Cities**: 42
- **Makes**: 14
- **Models**: 24
- **Status**: PASS
- **Analysis**: This filter identifies older phev vehicles from king county.
- **Top Makes**: CHEVROLET (1323), FORD (1067), BMW (802), TOYOTA (763), AUDI (254)
- **Sample Results**:
  1. 2017 CHRYSLER PACIFICA (PHEV) - 33 miles - Kent, King County
  2. 2017 AUDI A3 (PHEV) - 16 miles - Bellevue, King County
  3. 2014 BMW I3 (PHEV) - 72 miles - Kent, King County
  4. 2017 BMW I3 (PHEV) - 97 miles - Bellevue, King County
  5. 2016 VOLVO XC90 (PHEV) - 13 miles - Seattle, King County


### Group Test Case 3: Mid-range BEV vehicles from 2019-2021 eligible for CAFV incentives
- **Combined Filter Criteria**: `Model Year >= 2019 AND Model Year <= 2021 AND Electric Vehicle Type = BEV AND CAFV Eligibility = Eligible`
- **Filter Categories**: Model Year + EV Type + CAFV Eligibility
- **Total Vehicles**: 18,822
- **BEV Count**: 18,822 (100%)
- **PHEV Count**: 0 (0%)
- **Average Range**: 244.47 miles
- **States**: 22 (WA, MO, NE, WY, FL, AL, TX, VA, NV, HI, DC, CT, GA, NH, MD, CA, NJ, AR, BC, IL, CO, MN)
- **Counties**: 72
- **Cities**: 363
- **Makes**: 14
- **Models**: 19
- **Status**: PASS
- **Analysis**: This filter identifies mid-range bev vehicles from 2019-2021 eligible for cafv incentives.
- **Top Makes**: TESLA (11832), NISSAN (2006), CHEVROLET (1947), KIA (848), AUDI (650)
- **Sample Results**:
  1. 2020 HYUNDAI KONA (BEV) - 258 miles - Seattle, King County
  2. 2020 TESLA MODEL 3 (BEV) - 266 miles - Marysville, Snohomish County
  3. 2020 TESLA MODEL Y (BEV) - 291 miles - Woodinville, King County
  4. 2019 TESLA MODEL 3 (BEV) - 220 miles - Mukilteo, Snohomish County
  5. 2019 TESLA MODEL 3 (BEV) - 220 miles - Redmond, King County


---

*Report generated on: 2026-02-09T11:06:02.349Z*
*Total processing time: <1 minute*
*Data source: Electric_Vehicle_Population_Data.csv (1,50,482 records)*
