# ECO-3630-Project
Rents Across Chicago

  For this project, we wanted to explore just how much of an effect crime has on the rent prices across Chicago. We chose to analyze Chicago specifically because unlike most cities in the United States, where there are clear borderlines between areas of the city that are dangerous and areas that are safe, in Chicago, dangerous neighborhoods tend to be directly adjacent to "good" neighborhoods. This makes an analysis more interesting, as there is now room for a whole new set of variables, one being spill-over crimes.
(As of 12/10/2026)
  We created a linear regression plot based off of the Zillow Observed Rent Index (ZORI) and a standardized per-neighborhood crime statistic, which is the combination of both a population by neighborhood dataset and a crime by neighborhood dataset. We then regressed the data, trimmed off plots with extremely high /low values (although these are *not* outliers), and ran a second regression to see how that altered the line fit. 
  Future plans involve including more factors which most people use to determine the desireablity of an area, not limited to but including access to transportation, various demographics (age, income, historical political identity, distance from central business districts, etc), and building a more extensive regression model including those factors.

*** Start up Instructions ***
1. Run the code that will import and load the appropriate python llibraries, these will be located at the very top of the Colab Notebook
2. Import the datasets (.csv files) into the Colab notebook session storage, so the code can pull from said resources
3. After completing steps 1 and 2, you should be able to run the code that will output the models, along with relevant values (r-squared, slope, etc...)
