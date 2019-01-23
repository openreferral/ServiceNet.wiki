# Overview
ShelterTech data is provided via an API endpoint. The whole data is fetched using only one request and its result should consist all data gathered by the ShelterTech.

Data can be provided in .json files as well and uploaded using 'Upload data' view.

# Organizations
|**Provider field**|**Example value**|**Mapped to**|
|------------------|-----------------|-------------|
|alternate_name|SHORTNAME|Organization.alternateName|
|certified|true|**ignore**|
|email|info@example.com, https://facebook.com/example|Organization.email|
|id|159|Organization.externalDbId|
|legal_status|Non-profit|Organization.legalStatus|
|long_description|Nonprofit organization that promotes solar power for low-income homeowners, communties, and governments, including no-cost solar installations and job training.|Organization.description|
|name|Power Alternatives|Organization.name|
|short_description|Nonprofit organization that promotes alternatives.|**ignore**|
|status|approved|Organization.active|
|verified_at|2018-09-07T02:41:53.743Z|**ignore**|
|website|https://companywebsite.org|Organization.url|
|certified_at|2018-09-07T02:41:53.743Z|**ignore**|
|services|An array of Service objects.|Organization.services|
|schedule|Schedule|**ignore**|
|phones|An array of Phone objects.|Evry phone is assigned to the Organization|
|address|Address|Organization.location|
|notes|An array of Note objects.|**ignore**|
|categories|An array of Category objects.|**ignore**|
|ratings|An empty array.|**ignore**|
# Organizations
|**Provider field**|**Example value**|**Mapped to**|
|------------------|-----------------|-------------|
|alternate_name|||
|alternate_name|||
|alternate_name|||
|alternate_name|||
|alternate_name|||

# Entities relationships
To ensure all required relationships between entities are set, each of them is listed below.<br>
<br>
* Each Language has a reference to the Service and Location
* Eligibility has a reference to the Service
* Each Phone has a reference to the Service
* PhysicalAddress has a reference to the Location
* PostalAddress has a reference to the Location
* Service has a reference to the Organization
* Organization has a reference to the Location and the Source Document
* Each OpeningHours has a reference to the RegularSchedule
* RegularSchedule has a reference to the Serivce or Location
* Funding has a reference to the Service or Location
* Each Contact has a reference to the Service or Organization
* Each Program has a reference to the Organization
* HolidaySchedule has reference to the Service or Location