
# API
We are using the Bridge Interactive API which enables us to fetch data from Zillow.

## The API supports the following paths:

**GET:** https://api.bridgedataoutput.com/api/v2/{dataset}/listings?access_token={access_token}
## Description:
Gets all listings for the specified dataset (we have access only to Bridge’s test dataset)
This query supports various filtering criteria like the number of bathroom units, the number of bedrooms, days on market along with various operators like greater than, less than, and equal to.<br /><br />
**Note:** For the purposes of this project, we are using the test dataset which has limited data, so, we have fewer results to display on the search page, but at the same time, we have incorporated all the requirements of the Project.

## Search criteria, Summary results, and Details results
We are searching the results by cities first and then we fetch the details related to that property and display that on the details page.

## Example
**Get:** https://api.bridgedataoutput.com/api/v2/test/listings?access_token=6baca547742c6f96a6ff71b138424f21&City.in=Destineyhaven <br />
**Result:** We get a JSON object, which contains all the details related to all the properties in the city of "Destineyhaven". For example, we get the number of bedrooms, bathrooms, etc available in each property. We also get images for the property and so on. The data that we get is quite verbose.

**Get:** https://api.bridgedataoutput.com/api/v2/test/listingsaccess_token=6baca547742c6f96a6ff71b138424f21&ListingId.in=5dba1fb94aa4055b9f296970 <br />
**Result:** We get a JSON object, which contains all the details related to this one particular property that has the listing ID as specified above in the URL as opposed to the details of all the properties in the city that we were getting in the case of the first URL.