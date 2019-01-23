# Overview
ShelterTech data is provided via an API endpoint. The whole data is fetched using only one request and its result should consist all data gathered by the ShelterTech.

Data can be provided in .json files as well and uploaded using 'Upload data' view.

# Organizations
| Provider field    | Example value                                                                                                                                                      | Mapped to                                   |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| alternate_name    | "SHORTNAME"                                                                                                                                                        | Organization.alternateName                  |
| certified         | true                                                                                                                                                               | **ignore**                                      |
| email             | "info@example.com, https://facebook.com/example"                                                                                                                   | Organization.email                          |
| id                | 159                                                                                                                                                                | Organization.externalDbId                   |
| legal_status      | "Non-profit"                                                                                                                                                       | Organization.legalStatus                    |
| long_description  | "Nonprofit organization that promotes solar power for low-income homeowners, communties, and governments, including no-cost solar installations and job training." | Organization.description                    |
| name              | "Power Alternatives"                                                                                                                                               | Organization.name                           |
| short_description | "Nonprofit organization that promotes alternatives."                                                                                                               | igno**ignore**re                                      |
| status            | "approved"                                                                                                                                                         | Organization.active                         |
| verified_at       | "2018-09-07T02:41:53.743Z"                                                                                                                                         | **ignore**                                      |
| website           | "https://companywebsite.org"                                                                                                                                       | Organization.url                            |
| certified_at      | "2018-09-07T02:41:53.743Z"                                                                                                                                         | **ignore**                                      |
| services          | An array of Service objects.                                                                                                                                       | Organization.services                       |
| schedule          | [Schedule](https://github.com/benetech/ServiceNet/wiki/ShelterTech-Data-Mapping#schedule)                                                                                                                                                           | **ignore**                                      |
| phones            | An array of [Phone](https://github.com/benetech/ServiceNet/wiki/ShelterTech-Data-Mapping#phone) objects.                                                                                                                                               | Every phone is assigned to the Organization |
| address           | Address                                                                                                                                                            | Organization.location                       |
| notes             | An array of [Note](https://github.com/benetech/ServiceNet/wiki/ShelterTech-Data-Mapping#note) objects.                                                                                                                                          | **ignore**                                      |
| categories        | An array of [Category](https://github.com/benetech/ServiceNet/wiki/ShelterTech-Data-Mapping#category) objects.                                                                                                                                      | **ignore**                                      |
| ratings           | An empty array.                                                                                                                                                    | **ignore**                                      |

[Address](https://github.com/benetech/ServiceNet/wiki/ShelterTech-Data-Mapping#address)

# Services
| Provider field          | Example value                                                                                                                               | Mapped to                  |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|----------------------------|
| alternate_name          | "PAPHI"                                                                                                                                     | Service.alternateName      |
| application_process     | "To make an appointment in San Francisco, call […]"                                                                                         | Service.applicationProcess |
| certified               | false                                                                                                                                       | Service.status             |
| eligibility             | "randomName, randomName2. If you don’t have insurance, they will try to help you get it. English & Spanish."                                | Service.eligibility        |
| email                   | "info@example.com, https://facebook.com/example"                                                                                            | Service.email              |
| fee                     | "Insurance or sliding scale"                                                                                                                | Service.fees               |
| id                      | 22                                                                                                                                          | Service.externalDbId       |
| interpretation_services | "Spanish"                                                                                                                                   | **ignore**                     |
| long_description        | "Office Hours:\nMonday through Friday from 6:30am-1:00pm\nSaturday from 6:30am-12:00pm\nOffice closed first and third Monday of the month." | Service.description        |
| name                    | "Job Placement"                                                                                                                             | Service.name               |
| required_documents      | "No documentation required"                                                                                                                 | Service.docs               |
| url                     | "http://www.companywebsite.org/locationsStockton.html"                                                                                      | Service.url                |
| verified_at             | "2018-01-03T21:39:14.414Z"                                                                                                                  | **ignore**                     |
| wait_time               | "Numbers at 8:30, Food at 10:30", "Priority is given to disabled, seniors, families"                                                        | Service.waitTime           |
| certified_at            | "2018-01-03T21:39:14.414Z"                                                                                                                  | **ignore**                     |
| schedule                | [Schedule](https://github.com/benetech/ServiceNet/wiki/ShelterTech-Data-Mapping#schedule)                                                                                                                                    | Service.regularSchedule    |
| notes                   | An array of [Note](https://github.com/benetech/ServiceNet/wiki/ShelterTech-Data-Mapping#note) objects.                                                                                                                   | **ignore**                     |
| categories              | An array of [Category](https://github.com/benetech/ServiceNet/wiki/ShelterTech-Data-Mapping#category) objects.                                                                                                               | **ignore**                     |
| eligibilities           | An array of [Eligibility](https://github.com/benetech/ServiceNet/wiki/ShelterTech-Data-Mapping#eligibility) objects.                                                                                                            | **ignore**                     |

# Address
| Provider field | Example value       | Mapped to                                                       |
|----------------|---------------------|-----------------------------------------------------------------|
| id             | 626                 | Location.externalDbId                                           |
| attention      | null                | PhysicalAddress.attention, PostalAddress.attention              |
| address_1      | "1234 Ocean Avenue" | Location.name, PhysicalAddress.address1, PostalAddress.address1 |
| address_2      | "City Name"         | **ignore**                                                          |
| address_3      | "CA"                | **ignore**                                                          |
| address_4      | "12345"             | **ignore**                                                          |
| city           | "City Name"         | PhysicalAddress.city, PostalAddress.city                        |
| state_province | "CA"                | PhysicalAddress.stateProvince, PostalAddress.stateProvince      |
| postal_code    | "12345"             | PhysicalAddress.postalCode, PostalAddress.postalCode            |
| country        | "USA"               | PhysicalAddress.country, PostalAddress.country                  |
| latitude       | "38.123456"         | Location.latitude                                               |
| longitude      | "-120.123456"       | Location.longitude                                              |

# Schedule
| Provider field | Example value       | Mapped to                                                       |
|----------------|---------------------|-----------------------------------------------------------------|
| id             | 626                 | **ignore**                                                          |
| schedule_days  | An array of [ScheduleDays](https://github.com/benetech/ServiceNet/wiki/ShelterTech-Data-Mapping#scheduledays) objects. | RegularSchedule.openingHours |

# ScheduleDays
| Provider field | Example value       | Mapped to                                                       |
|----------------|---------------------|-----------------------------------------------------------------|
|id              |626                  |**ignore**                                                       |
|day             |"Wednesday" etc.     |OpeningHours.weekday                                             |
|opens_at        |900                  |OpeningHours.opensAt                                             |
|closes_at       |1300                 |OpeningHours.closesAt                                            |

# Phone
|**Provider field**|**Example value**|**Mapped to**|
|------------------|-----------------|-------------|
|id|1780|**ignore**|
|number|"(123) 123-1234"|Phone.number|
|extension|"11"|Phone.extension|
|service_type|"Ext 501"|Phone.type|
|country_code|"US"|Phone.language|

# Note
|**Provider field**|**Example value**|**Mapped to**|
|------------------|-----------------|-------------|
|id|123|**ignore**|
|note| "Apply in person Wed 4-6:45pm.  If accepted, you will be mailed card which you must bring with you to pick up food every Wed.  You must live in zip code 12345, 12345, 12345, or 12345. Must bring ID."|**ignore**|

# Eligibility
|**Provider field**|**Example value**|**Mapped to**|
|------------------|-----------------|-------------|
|name|"Mental Illness", "Mental Illness"|**ignore**|
|id|123|**ignore**|

# Category
|**Provider field**|**Example value**|**Mapped to**|
|------------------|-----------------|-------------|
|name|"Technology"|**ignore**|
|id|123|**ignore**|
|top_level|false|**ignore**|
|featured|false|**ignore**|

# Entities relationships
To ensure all required relationships between entities are set, each of them is listed below.<br>
<br>
* 