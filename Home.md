# Impact of Weather on Carrier Delivery Performance

Our company has millions of records of actual carrier performance stretching several years in the past.  We would like to combine this data with public weather data, from perhaps http://www.data.gov/climate/, to analyze the effect weather has on carrier on-time delivery performance.

The carrier data we have contains records for millions of individual packages, with millions more records each representing a tracking event for a package.  These tracking events contain rough location and time information, which we should be able to correlate with the weather.  Furthermore, we also know if the package was delivered on time or not, and if not how late it was (usually by days, but sometimes by hours).  We hope to combine all of this into a a predictive model for the lateness of a package based on weather.

The package data will require some massaging to account for missing data, as well as filtering out irrelevant data.  It is also possible that wrangling the weather data into a format where it can be easily correlated with the package data will be required.